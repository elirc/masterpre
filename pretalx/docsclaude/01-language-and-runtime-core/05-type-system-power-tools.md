# Type System Power Tools

**Reference:** [Python enum module](https://docs.python.org/3/library/enum.html), [dataclasses](https://docs.python.org/3/library/dataclasses.html), [contextlib](https://docs.python.org/3/library/contextlib.html)

These are the advanced Python features that experienced engineers use to build robust contracts without formal type annotations. Pretalx uses several of them. Understanding them lets you read the code without being surprised and use them correctly in your own contributions.

---

## `TextChoices` and `nonmember`: Encoding Domain States

Django's `TextChoices` is built on Python's `enum.Enum`. The Django extension adds:
- Automatic `.label` (human-readable) property
- `.choices` property (list of `(value, label)` tuples for form fields)
- `.values` property (list of string values)

Python 3.11 added `nonmember()` — a way to attach class-level data to an enum without it becoming a member:

```python
# from src/pretalx/submission/enums.py:11-31
class SubmissionStates(models.TextChoices):
    SUBMITTED = "submitted", pgettext_lazy("proposal status", "submitted")
    ...
    DRAFT = "draft", pgettext_lazy("proposal status", "Draft")

    accepted_states = nonmember(("accepted", "confirmed"))
    public_review_states = nonmember(("submitted", "draft", *accepted_states))
    log_actions = nonmember({
        "submitted": ".make_submitted",
        "accepted": ".accept",
        ...
    })
```

`accepted_states` and `log_actions` are class attributes, not enum members. `SubmissionStates.accepted_states` works. Iterating `SubmissionStates` does not yield them.

**Why co-locate state data on the enum?** The states, their labels, the sets of states with shared semantics, and their corresponding log actions are all facets of the same concept. Scattering them across multiple files means a future maintainer adding a new state must find and update five different places. Co-locating them means one file to update, and the relationship is self-documenting.

The `log_actions` dict is used in `set_submission_state`:

```python
# from src/pretalx/submission/domain/submission.py:242-247
submission.log_action(
    SubmissionStates.log_actions[new_state],
    person=person,
    orga=orga,
    data={"previous": previous, "from_pending": from_pending},
)
```

If a new state is added without a corresponding `log_actions` entry, this line raises `KeyError`. That is the correct behavior — a missing key means a developer forgot to complete the state addition.

> **Senior aside:** *Using a dict lookup (instead of a `match` statement or `if/elif` chain) is a common Python "dispatch table" pattern. It keeps the enum and its behavior co-located, is O(1) lookup instead of O(n) comparison, and fails loudly on missing keys rather than silently falling through.*

---

## Context Managers: `@contextlib.contextmanager`

Python's `with` statement works on objects with `__enter__` and `__exit__` methods. The `@contextmanager` decorator turns a generator into a context manager, which is much more readable:

```python
# from src/pretalx/mail/tasks.py:27-55
@contextmanager
def retryable_smtp(task):
    try:
        yield
    except SMTPResponseException as exception:
        if exception.smtp_code in _RETRYABLE_SMTP_CODES:
            with suppress(task.MaxRetriesExceededError):
                task.retry(...)
        logger.exception("Error sending email")
        raise
    except Exception:
        logger.exception("Error sending email")
        raise
```

The code before `yield` is `__enter__`. The code after `yield` (in `except` or `finally`) is `__exit__`. The `yield` itself is where the `with` block's body runs.

```python
# from src/pretalx/common/models/transaction.py:9-32
@contextlib.contextmanager
def rolledback_transaction():
    """Runs your code in a transaction that will be rolled back."""
    class DummyRollbackError(Exception):
        pass
    try:
        with transaction.atomic():
            yield
            raise DummyRollbackError
    except DummyRollbackError:
        pass
```

This is elegant: the `DummyRollbackError` forces a rollback, then is caught and swallowed. The caller's code (inside the `with rolledback_transaction():` block) runs, the DB sees the writes, but the transaction commits as a rollback. Useful for "what would happen if I ran this?" simulations without persisting anything.

---

## `suppress`: Exception-Swallowing Context Manager

`from contextlib import suppress` creates a context manager that silently ignores specified exception types:

```python
# from src/pretalx/schedule/domain/release.py:80-83
with suppress(AttributeError):
    del wip_schedule.event.wip_schedule
with suppress(AttributeError):
    del wip_schedule.event.current_schedule
```

`del obj.attr` raises `AttributeError` if the attribute does not exist. Here, the code wants to invalidate `cached_property` values, but is not sure they were ever accessed (and thus stored). `suppress(AttributeError)` makes the invalidation idempotent.

Use `suppress` when:
- The exception indicates "nothing to do" rather than an error.
- You have already handled the error case (e.g., you checked for existence before deleting).
- The exception is from a third-party API that uses exceptions for control flow.

Do not use `suppress` to hide errors you should handle properly.

---

## `functools.partial` and Currying

`functools.partial` creates a new callable with some arguments pre-applied:

```python
# from src/pretalx/mail/tasks.py:185-186
bulk_create_drafts(
    template, recipients, progress=partial(progress_callback, self)
)
```

`progress_callback` has signature `(task, current, total)`. `partial(progress_callback, self)` creates a new callable with `task=self` already filled in; calling it with `(current, total)` calls the original with `(self, current, total)`.

This is function currying — creating specialized versions of general functions. It is more readable than lambda when the applied argument is not immediately obvious.

```python
# Illustrative — not from the repo
# Less clear:
lambda current, total: progress_callback(self, current, total)

# More clear (self is explicitly the task):
partial(progress_callback, self)
```

`partial` is also used in `transaction.on_commit` in [src/pretalx/common/models/mixins.py:180-184](src/pretalx/common/models/mixins.py#L180-L184):

```python
# from src/pretalx/common/models/mixins.py:180-184
transaction.on_commit(
    functools.partial(
        task_cleanup_file.apply_async, kwargs=kwargs, countdown=10
    )
)
```

`on_commit` expects a zero-argument callable. `partial` fills in the arguments ahead of time.

---

## `NamedTuple`: Structured Return Values

Python's `typing.NamedTuple` creates immutable, attribute-accessible tuples:

```python
# from src/pretalx/schedule/domain/changes.py:14-17
from typing import NamedTuple

class MovedTalk(NamedTuple):
    ...
```

(The exact `NamedTuple` usage here is in the changes module.)

`NamedTuple` is better than returning bare tuples when:
- The tuple has 3+ elements (positional access becomes confusing)
- The elements have different semantic meanings
- The caller will use the returned data in multiple places

It is better than a dict when:
- You want attribute access (`result.submission_code`) instead of key access (`result["submission_code"]`)
- You want immutability (you cannot accidentally mutate the return value)

It is better than a `dataclass` when:
- You need tuple unpacking
- You need hashability (for use as dict keys or set members)

---

## Generators and Lazy Evaluation

Python generators are functions that `yield` values one at a time, evaluated lazily. This is relevant in pretalx for large data processing:

```python
# from src/pretalx/submission/domain/submission.py:560-601
def _collect_content_fields(submission):
    """Yield (field_name, field_value) strings for every non-empty field."""
    ...
    for field in ("title", "abstract", "description", ...):
        value = getattr(submission, field, None)
        if not value:
            continue
        ...
        yield name, display(value)
    for answer in submission.answers.select_related("question").order_by("question__position"):
        ...
        yield str(answer.question.question), display(value)
```

This generator produces one `(name, value)` pair at a time. The caller (in `_content_for_mail_placeholder`) iterates it with `for name, value in _collect_content_fields(submission)`. Nothing is computed eagerly; each pair is produced on demand.

For this use case (building an email body), the laziness doesn't matter much — the whole email is built before sending. But the generator pattern avoids building an intermediate list of all fields in memory.

When generators matter for real: processing large QuerySets with `iterator()` instead of evaluating the entire queryset at once.

```python
# Illustrative — not from the repo
# Loads all submissions into memory at once — bad for large events
for s in Submission.objects.filter(event=event):
    process(s)

# Yields one row at a time — good for large datasets
for s in Submission.objects.filter(event=event).iterator():
    process(s)
```

---

## `dataclass`: Structured Data Without a Model

Python 3.7+ dataclasses are similar to NamedTuple but mutable and with more features. Pretalx does not use dataclasses extensively, but the `changes` module uses NamedTuples in a similar role.

The key distinction from Django models:
- `dataclass` has no database backing
- Ideal for intermediate calculation results, function return values, in-memory data structures
- Cannot use Django ORM operations (`.filter()`, `.save()`, etc.)

---

## Pitfall Checklist

- Assuming `nonmember` attributes are enum members. `for state in SubmissionStates` does not yield `accepted_states`.
- Using `suppress` to hide errors that should be handled. Always check: is this exception genuinely "nothing to do"?
- Forgetting that `contextmanager` generators must yield exactly once. Two `yield` statements or no `yield` both cause `RuntimeError`.
- Confusing `partial` with lambda. `partial(f, x)` is slightly more efficient and makes the pre-applied argument obvious; `lambda: f(x)` evaluates `x` at lambda definition time.
- Using generators when you need to iterate the result twice. Generators are exhausted after one pass.
- Creating a `NamedTuple` when you need mutability. Use a `dataclass` instead.
- Not handling the `Retry` exception in Celery tasks that use `task.retry()`. The exception must propagate to Celery.
- Calling `full_clean()` on a model without wrapping in `transaction.atomic()`. If `full_clean` raises, you want any preceding saves to roll back.
- Misusing the dispatch table pattern with a defaultdict (auto-creates on missing key). A missing key in `log_actions` should raise `KeyError`, not silently create a default.
- Shadowing the `suppress` name from contextlib with a local variable. This breaks the `with suppress(...)` usage downstream.

---

## Drills

1. Read [src/pretalx/submission/enums.py:20-31](src/pretalx/submission/enums.py#L20-L31). Add `POSTPONED = "postponed", _("postponed")` to `SubmissionStates` in a local branch. What else must you update to avoid a `KeyError` in `set_submission_state`?

2. In the Django shell, verify: `SubmissionStates.accepted_states` returns a tuple; `list(SubmissionStates)` does not include it. Confirm `SubmissionStates("accepted")` returns the `ACCEPTED` member.

3. Read [src/pretalx/common/models/transaction.py](src/pretalx/common/models/transaction.py). Write a shell script that uses `rolledback_transaction()` to preview what would happen if you accepted a submission, without actually saving the state change.

4. Find every `functools.partial` usage in the codebase. For each, identify what argument is being pre-applied and why it cannot be passed directly at the call site.

5. Read [src/pretalx/submission/domain/submission.py:560-601](src/pretalx/submission/domain/submission.py#L560-L601). Rewrite `_collect_content_fields` as a function that returns a list instead of a generator. What behavior changes? (Hint: consider what happens if an exception is raised mid-iteration.)
