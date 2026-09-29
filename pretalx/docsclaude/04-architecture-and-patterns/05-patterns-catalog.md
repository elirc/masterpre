# Patterns Catalog

These patterns recur throughout pretalx. Recognizing them makes reading unfamiliar code faster.

---

## Pattern 1: Factory Function over Constructor

Pretalx rarely uses `Model(**kwargs)` directly in business code. Instead, factory functions in the domain layer create objects with all required side effects.

**Why:** `Submission(**data).save()` creates a submission but skips signal dispatch, audit logging, access code redemption, and initial mail scheduling. The factory function `create_submission(...)` does all of these.

**Recognition:** Any domain function named `create_*` or `make_*` is a factory function. Call the factory, never the constructor directly.

**Example:** [src/pretalx/submission/domain/submission.py:36-103](src/pretalx/submission/domain/submission.py#L36-L103) — `create_submission` takes a pre-constructed `Submission` instance (to allow callers to set fields) and applies all side effects.

This is a variant of the factory pattern: the object is built first, then the factory finalizes it. The rationale is that the domain function can't know all field values (they may depend on user input via forms/serializers), so it accepts a partially-built instance.

---

## Pattern 2: Mixin Composition over Inheritance

Pretalx models inherit from several mixins rather than a deep class hierarchy:

```python
class Submission(GenerateCode, PretalxModel):
    ...

# PretalxModel is itself composed:
class PretalxModel(LogMixin, TimestampedModel, FileCleanupMixin, RulesModelMixin, ...):
    ...
```

Each mixin contributes one responsibility:
- `LogMixin` → `log_action()`, `get_instance_data()`, `logged_actions()`
- `TimestampedModel` → `created`, `updated` fields
- `FileCleanupMixin` → `save()` override for file deletion scheduling
- `GenerateCode` → `code` field generation with uniqueness guarantee
- `RulesModelMixin` → `get_perm()` class method

Mixins are composed horizontally (no mixin inherits from another mixin in the chain). This avoids MRO complexity and makes each mixin independently testable.

**When to add a mixin vs. a base class:** If the behavior applies to a well-defined set of models and is always active (not configured), it's a mixin. If it requires configuration or is only sometimes applicable, it's a function or a protocol.

---

## Pattern 3: Manager + QuerySet Pair

Custom managers and querysets centralize query logic:

```python
# from src/pretalx/person/models/auth_token.py:59-63
class UserApiTokenManager(models.Manager):
    def active(self):
        return self.get_queryset().filter(
            Q(expires__isnull=True) | Q(expires__gt=now())
        )
```

The manager method `active()` returns a filtered queryset. Any code that needs active tokens calls `UserApiToken.objects.active()` — the filter is defined once and reused everywhere.

**The split between Manager and QuerySet:** If a method chains further (`.filter().order_by()`), put it on `QuerySet`. If it's a starting point, put it on `Manager`. In practice, pretalx uses both:

```python
class SubmissionQuerySet(models.QuerySet):
    def with_sorted_speakers(self):
        return self.prefetch_related(sorted_speakers_prefetch())

class SubmissionManager(ScopedManager(event="event")):
    ...
```

`with_sorted_speakers()` is on the QuerySet so it can be chained: `event.submissions.with_sorted_speakers().filter(state="accepted")`.

---

## Pattern 4: `nonmember` Enum Values

Python enums don't allow class attributes that aren't enum members. The `nonmember` wrapper is the standard way to add class-level data to an enum:

```python
# from src/pretalx/submission/enums.py (approximate)
class SubmissionStates(models.TextChoices):
    SUBMITTED = "submitted", _("Submitted")
    ACCEPTED = "accepted", _("Accepted")
    ...

    accepted_states = nonmember(
        (SUBMITTED, ACCEPTED, CONFIRMED)
    )
    log_actions = nonmember({
        SUBMITTED: "pretalx.submission.state.submitted",
        ACCEPTED: "pretalx.submission.state.accepted",
        ...
    })
```

`accepted_states` contains the states from which a submission can be accepted. `log_actions` maps each state to the corresponding log action string. This co-location — putting the metadata next to the values it describes — prevents the kind of divergence where the state enum and its metadata table drift apart over time.

**Why not a separate dict?** A dict at module level can't reference the enum values before the enum is defined (without forward references). `nonmember` inside the enum class avoids this ordering problem.

---

## Pattern 5: Prefetch Object for Complex Relations

When a queryset needs to prefetch a relation with custom ordering or filtering, a `Prefetch` object is used:

```python
# from src/pretalx/submission/domain/queries/submission.py
def sorted_speakers_prefetch():
    return Prefetch(
        "speakers",
        queryset=SpeakerRole.objects.select_related("user").order_by("position"),
        to_attr="sorted_speakers",
    )
```

`to_attr="sorted_speakers"` stores the prefetched result as `submission.sorted_speakers` (a list) instead of the default manager. Code that needs speakers in order uses `submission.sorted_speakers`; code that just needs the speakers (for any access pattern) uses `submission.speakers.all()`.

**Why a function?** The prefetch object needs to be constructed fresh each time — `Prefetch` objects are not reusable across querysets in all cases. The function `sorted_speakers_prefetch()` ensures a new instance is created on each call.

---

## Pattern 6: Keyword-Only Arguments for Domain Functions

Domain functions use keyword-only arguments (`*`) for every argument except the primary object:

```python
# from src/pretalx/submission/domain/submission.py
def create_submission(
    *,
    submission,
    user,
    orga=False,
    speakers=(),
    tags=(),
    invite_addresses=(),
    send_initial_mails=False,
):
```

All arguments are keyword-only (after `*`). This prevents accidentally passing arguments in the wrong order. `create_submission(submission=s, user=u)` is unambiguous; `create_submission(s, u)` is a `TypeError`.

This is especially important for boolean flags. `create_submission(submission=s, user=u, orga=True)` is clear. If `orga` were a positional argument, `create_submission(s, u, True)` would be cryptic.

---

## Pattern 7: Signal as Extension Point

Pretalx's signals that plugins can hook into:

- `before_submission_state_change` — plugins can veto state transitions
- `submission_state_change` — plugins react after state changes
- `cfp_steps` — plugins inject steps into the CfP wizard
- `activitylog_display` — plugins provide human-readable descriptions of their log entries

Each signal is defined once, sent by the core, and received by zero or more plugins. The plugin author registers a receiver; the core doesn't know the plugin exists.

**The veto pattern:** Signals that allow vetoes use `send_robust` and check responses for `SubmissionError` instances. This is different from Django's `pre_save` signal, which cannot veto (you can't prevent the save from a `pre_save` receiver without raising an exception that breaks the caller).

---

## Pattern 8: `ScopedManager` for Multi-Tenancy

Every model that belongs to an event uses `ScopedManager`:

```python
# The pattern throughout the codebase
objects = ScopedManager(event="event")
all_objects = models.Manager()
```

`ScopedManager(event="event")` wraps the default manager so all queries are automatically filtered by the current scope's event. `all_objects` provides unscoped access for code that genuinely needs cross-event data.

The presence of both managers is a signal: `all_objects` is for exceptional use (admin, middleware, cross-event reporting). If you find yourself using `all_objects` in a view or domain function, verify it's intentional.

---

## Pattern 9: `update_fields` for Partial Saves

Model saves that only change specific fields use `update_fields`:

```python
submission.state = new_state
submission.save(update_fields=["state"])
```

This generates `UPDATE submission SET state = %s WHERE id = %s` instead of updating all columns. Benefits:
1. **Performance:** Fewer bytes sent to the DB.
2. **Concurrency safety:** Concurrent partial writes to different fields don't overwrite each other.
3. **Signal clarity:** `post_save` receivers can check `update_fields` to know what changed.

**The pitfall:** Forgetting to include all changed fields in `update_fields`. If you change `state` and `duration` but only include `state` in `update_fields`, `duration` is silently dropped.

---

## Pitfall Checklist

- Calling model constructors directly instead of factory functions. This bypasses side effects that the factory guarantees.
- Writing query logic directly in views instead of in manager methods or query functions. Query logic that lives in views can't be reused or tested independently.
- Using `send()` instead of `send_robust()` for veto-pattern signals. A plugin exception in `send()` propagates immediately, preventing other plugins from being notified.
- Using class-level defaults in mixin `__init__` methods instead of Python's mutable default argument protection. Use `None` defaults and initialize in the method body.
- Chaining manager methods that return managers, not querysets. `Model.objects.active().with_sorted_speakers()` only works if `active()` returns a QuerySet that has `with_sorted_speakers()` defined on it.
