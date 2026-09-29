# Transactions and Audit Logging

Two invariants that hold throughout pretalx:

1. Multi-step writes that must succeed or fail together are wrapped in `transaction.atomic()`.
2. Every write that matters is recorded in the `ActivityLog`.

These are not enforced by a linter or a test — they're maintained by convention. Understanding why they exist helps you maintain them when you add new code.

---

## `transaction.atomic()`: Atomicity Guarantee

```python
# from src/pretalx/submission/domain/submission.py:148-155
def submit_draft(submission, *, user, invite_addresses=()):
    with transaction.atomic():
        set_submission_state(submission, SubmissionStates.SUBMITTED, person=user)
        if submission.access_code:
            redeem_access_code(submission.access_code)
        submission.log_action(".create", person=user)
        apply_invite_addresses(submission, invite_addresses, sender=user)
    queue_initial_mails(submission, person=user)
    return submission
```

`submit_draft` does four things inside `atomic()`:
1. Changes the state to SUBMITTED
2. Redeems the access code (decrements its `remaining_uses`)
3. Writes the audit log entry
4. Creates submission invitations for additional speakers

If any of these fail, the entire group rolls back. The access code is not decremented if the state change fails. The audit log entry is not written if the invitation creation fails.

`queue_initial_mails` is outside the `atomic()` block intentionally — it uses `transaction.on_commit()` internally. More on this below.

---

## `transaction.on_commit()`: Safe Task Enqueuing

```python
# from src/pretalx/submission/domain/submission.py:163-168
def queue_initial_mails(submission, *, person):
    transaction.on_commit(
        lambda: task_send_initial_mails.apply_async(
            kwargs={"submission_id": submission.pk, "person_id": person.pk},
            countdown=60,
        )
    )
```

`on_commit` registers a callback that runs after the outermost `atomic()` block commits to the database. The callback is not run if the transaction rolls back.

**Why this matters:** If the task were enqueued inside `atomic()`, and then the transaction rolled back, the Celery worker would pick up the task, try to fetch `submission_id`, find nothing, and fail. With `on_commit`, the task is only enqueued when the submission definitely exists in the DB.

**The 60-second countdown:** The mail is sent 60 seconds after the task is enqueued. This allows speakers to correct typos in their submission before the acknowledgment email is sent. It's a UX consideration that affects the task design.

---

## `FileCleanupMixin`: The Same Pattern for Files

```python
# from src/pretalx/common/models/mixins.py:179-184
def _schedule_file_cleanup(self, *, field, path):
    kwargs = {...}
    transaction.on_commit(
        functools.partial(
            task_cleanup_file.apply_async, kwargs=kwargs, countdown=10
        )
    )
```

When a file field is replaced (e.g., a speaker uploads a new profile photo), the old file needs to be deleted from disk. But deleting it synchronously during `save()` is wrong: if the transaction rolls back, the old file is gone but the DB record still points to it.

The solution: schedule the file cleanup with `on_commit`. The old file is deleted only after the DB change commits. A 10-second countdown gives the DB a moment to propagate before the file system is modified.

---

## Savepoints: Nested `atomic()`

Django supports nested `atomic()` blocks:

```python
with transaction.atomic():        # outer transaction
    ...
    with transaction.atomic():    # savepoint
        ...                       # may fail; only this part rolls back
    ...                           # continues if inner block fails
```

The inner `atomic()` creates a database savepoint. If the inner block raises an exception, the savepoint rolls back but the outer transaction continues.

**Pretalx's schedule release** is one place where this matters — the release transaction is complex enough that some steps might individually fail while others succeed. Savepoints allow partial recovery.

---

## `ActivityLog`: The Audit Trail

```python
# from src/pretalx/common/models/mixins.py:40-89
class LogMixin:
    def log_action(self, action, data=None, person=None, orga=False, ...):
        if not self.pk or not isinstance(self.pk, int):
            return  # can't log unsaved objects
        if action.startswith("."):
            if self.log_prefix:
                action = f"{self.log_prefix}{action}"
            else:
                return  # model has no log_prefix, skip
        ...
        return ActivityLog.objects.create(
            event=getattr(self, "event", None),
            person=person,
            content_object=self,
            action_type=action,
            data=data,
            is_orga_action=orga,
        )
```

`log_action` is called on any `PretalxModel` instance. The `action` string is either:
- An absolute string: `"pretalx.submission.create"` — used as-is
- A relative string starting with `.`: `".create"` — prepended with `self.log_prefix`

`log_prefix` is defined per model:
- `Submission.log_prefix = "pretalx.submission"` → `".create"` becomes `"pretalx.submission.create"`
- Models without `log_prefix` silently skip relative log actions — no error, no log

**The `data` dict:** Arbitrary JSON stored with the log entry. `compute_log_changes(old_data, new_data)` diffs two snapshots (produced by `get_instance_data()`) and stores only the changed fields. This is how the orga dashboard shows "title changed from X to Y."

**Sensitive keys:** Fields containing `password`, `secret`, or `api_key` in their name are automatically redacted to `"********"` before storage. This prevents credentials from appearing in the audit log.

---

## Guaranteed Audit Logging in the API

`PretalxViewSetMixin.perform_create` and `perform_update` call `log_action` automatically:

```python
# from src/pretalx/api/views/mixins.py:49-57
def perform_create(self, serializer):
    super().perform_create(serializer)
    serializer.instance.log_action(".create", person=self.request.user, orga=True)

def perform_update(self, serializer):
    old_data = serializer.instance.get_instance_data()
    super().perform_update(serializer)
    new_data = serializer.instance.get_instance_data()
    serializer.instance.log_action(".update", old_data=old_data, new_data=new_data, ...)
```

No ViewSet needs to call `log_action` explicitly — it happens in the mixin. This is a guarantee: it's impossible for a correctly-implemented ViewSet to forget to log.

The guarantee breaks down if:
1. A ViewSet overrides `perform_create` without calling `super()` — log is skipped
2. A domain function is called directly from a task or management command without going through a ViewSet — the caller must call `log_action`

The pattern is consistent: every code path that writes data must either go through a view mixin (guaranteed logging) or explicitly call `log_action`.

---

## Reading the Audit Log

```python
# Find all log entries for a submission
submission.logged_actions()

# From the ActivityLogMixin endpoint: GET /api/.../submissions/{code}/log/
```

The `logged_actions()` method on `LogMixin` returns a queryset of `ActivityLog` entries for that specific object. It uses Django's `ContentType` framework to find logs for any model type.

Log entries are displayed in the orga UI via the `activitylog_display` signal — each app can register a signal receiver that knows how to display its own log entries with human-readable descriptions.

---

## Pitfall Checklist

- Enqueuing a Celery task inside `transaction.atomic()` without using `on_commit`. If the transaction rolls back, the task still runs. Use `transaction.on_commit(lambda: task.apply_async(...))`.
- Using `on_commit` outside of an active transaction. `on_commit` in Django's autocommit mode (no explicit `atomic()`) runs immediately on the next statement — not after a transaction commit. This is subtly different from the atomic case.
- Not calling `log_action` in management commands that modify data. Management commands bypass views and their logging guarantees. Any management command that changes state must explicitly call `log_action`.
- Calling `log_action` before `save()`. The log entry is created successfully, but if `save()` then fails, the log entry persists while the data change doesn't. Always call `log_action` after the successful `save()`.
- Wrapping a read-only operation in `atomic()`. Transactions have overhead; don't use them for reads unless you need a consistency snapshot.
- Assuming `on_commit` callbacks run in the order they were registered. Django does execute them in registration order, but this is an implementation detail — don't build logic that depends on it.
