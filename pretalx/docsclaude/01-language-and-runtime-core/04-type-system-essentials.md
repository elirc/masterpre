# Type System Essentials: Python Without Annotations

**Reference:** [Python type system overview (PEP 484)](https://peps.python.org/pep-0484/)

Pretalx has a deliberate policy: no type annotations (`ANN` rules disabled in ruff). This is not laziness — it is a maintenance tradeoff for a solo-maintained open-source project. But "no annotations" does not mean "no type discipline." Pretalx enforces contracts through runtime mechanisms: Django's model validation, form validation, custom validators, and the `rules` library for authorization.

Understanding how Python's type system works — even without annotations — lets you reason about what can go wrong at runtime.

---

## Dynamic Typing: The Baseline

Python resolves method and attribute names at runtime. There is no compile-time check that `obj.name` exists. If you call `submission.nonexistent_field`, you get `AttributeError` at runtime, not at the static analysis stage.

This means the discipline of "what does this parameter accept?" lives in:
1. Docstrings and comments (documentation)
2. Validator functions (enforcement at runtime)
3. Django form/serializer validation (enforcement at the HTTP boundary)
4. Rules predicates (enforcement at the authorization boundary)
5. Tests (enforcement via examples)

Pretalx is reasonably disciplined about all five. The domain functions have clear docstrings:

```python
# from src/pretalx/submission/domain/submission.py:36-66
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
    """Persist a new Submission and apply create-time side effects.

    ``user`` is the creator (for log attribution); ``orga=True`` marks the
    creation as an organiser action in the log.
    ...
    """
```

The docstring tells you: `submission` must be a `Submission` instance, `user` must be a `User`. These constraints are not checked at the function boundary. If you pass the wrong types, you get an `AttributeError` somewhere inside the function when it tries to access `submission.event` or `user.pk`.

---

## Keyword-Only Arguments: The `*` Pattern

The `*` in the function signature above (`create_submission(*, submission, user, ...)`) makes all subsequent arguments keyword-only. They cannot be passed positionally.

```python
# Illustrative — not from the repo
create_submission(my_submission, my_user)  # TypeError: too many positional arguments
create_submission(submission=my_submission, user=my_user)  # OK
```

Pretalx uses this extensively in domain functions. The rationale: positional argument mistakes are a silent failure mode. If `def f(user, submission)` is called as `f(submission, user)` (wrong order), Python accepts it and you get mysterious `AttributeError`s. With keyword-only arguments, wrong ordering is a `TypeError` immediately.

This is a type-discipline technique that costs nothing and catches a real class of bugs.

> **Senior aside:** *Keyword-only arguments also make signatures stable across refactors. If you need to add a parameter between existing ones, positional callers would silently break. Keyword-only callers break loudly with a `TypeError` on the first incorrect call, which is safe. This is why library APIs tend to use `*` aggressively.*

---

## Django's Model Field Validation

Django models declare their fields with type information embedded in the field class:

```python
# from src/pretalx/submission/models/submission.py:126-131
state = models.CharField(
    max_length=SubmissionStates.get_max_length(),
    choices=SubmissionStates.choices,
    default=SubmissionStates.SUBMITTED,
    verbose_name=_("Proposal state"),
)
```

This field is a `CharField` (strings only), constrained to `max_length` characters, with a `choices` list. These constraints are:
- Enforced at the database level (schema constraint for `max_length`, not for `choices`)
- Enforced at form validation (`forms.ModelForm` validates choices)
- NOT enforced when you write directly via the ORM: `submission.state = "invalid_state"; submission.save()` will succeed unless you call `submission.full_clean()` first

This is Django's fundamental contract: ORM writes bypass form validation. If you write to a model field from non-form code (API, management commands, tests), you are responsible for validation.

---

## `SubmissionStates` as a Type-Rich Enum

Django's `models.TextChoices` gives enum-style type discipline to string fields:

```python
# from src/pretalx/submission/enums.py:11-36
class SubmissionStates(models.TextChoices):
    SUBMITTED = "submitted", pgettext_lazy("proposal status", "submitted")
    ACCEPTED = "accepted", _("accepted")
    CONFIRMED = "confirmed", _("confirmed")
    REJECTED = "rejected", _("rejected")
    CANCELED = "canceled", _("Cancelled")
    WITHDRAWN = "withdrawn", _("withdrawn")
    DRAFT = "draft", pgettext_lazy("proposal status", "Draft")

    accepted_states = nonmember(("accepted", "confirmed"))
    public_review_states = nonmember(("submitted", "draft", *accepted_states))
    log_actions = nonmember({
        "submitted": ".make_submitted",
        "accepted": ".accept",
        ...
    })
```

Key design choices here:
1. Each member is a two-tuple `(db_value, human_label)`. The DB always stores `"submitted"`, not `"SUBMITTED"` or a number. This survives database migrations without data conversion.
2. `nonmember(...)` is a Python 3.11+ enum feature that stores class-level data that is not itself an enum member. `accepted_states` is not a member of `SubmissionStates` — it is a tuple of strings attached to the class. `SubmissionStates.accepted_states` is accessible but `SubmissionStates("accepted_states")` would raise `ValueError`.
3. `log_actions` is a dict mapping state values to log action strings. This co-locates the enum definition with its derived behavior — the state and its log action are defined together.

Without annotations, the `SubmissionStates` enum IS the type system for this domain. Code that does `submission.state in SubmissionStates.accepted_states` is more readable and maintainable than comparing against bare strings.

---

## Django's `cached_property` and the Validation Pattern

Complex computed properties use `@cached_property`:

```python
# from src/pretalx/common/models/log.py:57-60
@cached_property
def json_data(self):
    # Kept for backwards compatibility, as well as to avoid None-checks
    return self.data or {}
```

The docstring explains a validation/normalization pattern: callers used to get `None` and had to guard against it; now they get `{}` and can iterate safely. The `cached_property` memoizes this so the `or {}` default construction happens once.

This is a common Python pattern for providing a clean interface over ambiguous data: the model stores `null` in the DB (for backward compatibility) but the property presents a consistent non-null value to callers.

---

## Validators: Runtime Contract Enforcement

The validators in `src/pretalx/common/forms/validators.py` are functions that raise `ValidationError` on invalid input:

```python
# from src/pretalx/common/forms/validators.py:10-18
class MinDateValidator(MinValueValidator):
    def __call__(self, value):
        try:
            return super().__call__(value)
        except forms.ValidationError as e:
            e.params["limit_value"] = date_format(
                e.params["limit_value"], "SHORT_DATE_FORMAT"
            )
            raise
```

This wraps Django's built-in `MinValueValidator` and reformats the error message to show the date in the user's locale. The pattern: inherit from a base validator, override the behavior by modifying the exception, re-raise. The type contract (`value` must be a date) is inherited from the base class.

App-level validators in `submission/validators/` are more specific:

```python
# Illustrative of the pattern — check src/pretalx/submission/validators/submission.py
def validate_deadline_not_in_past(event, deadline):
    if deadline and deadline < now():
        raise ValidationError(_("You cannot set a deadline in the past."))
```

These are called from form `clean_*` methods or domain functions, providing belt-and-suspenders validation.

---

## Duck Typing in Practice

Python's duck typing means "if it walks like a duck and quacks like a duck, it's a duck." Functions that accept a `submission` do not check `isinstance(submission, Submission)` — they just call `submission.state`, `submission.event`, etc. This works if the caller passes anything with those attributes.

In pretalx, this is used legitimately in tests — factory-built test instances and real model instances have the same attributes, so the domain functions work on both. It is used accidentally when someone passes the wrong object type and gets a confusing `AttributeError` three call frames deep.

The `rules` library predicates sometimes handle this defensively:

```python
# from src/pretalx/submission/rules.py:53-56
@rules.predicate
def is_cfp_open(user, obj):
    event = getattr(obj, "event", None)
    return event and event.is_public and event.cfp.is_open
```

`getattr(obj, "event", None)` handles the case where `obj` might not have an `event` attribute — for example, if a predicate is called with an `Event` directly rather than a `Submission`. This defensive pattern is common in rules predicates because they are called polymorphically with different object types.

---

## Pitfall Checklist

- Calling `model.save()` after mutating a field without calling `full_clean()` first. The ORM does not validate `choices` constraints.
- Comparing against bare string states (`submission.state == "accepted"`) instead of enum members (`submission.state == SubmissionStates.ACCEPTED`). Works, but breaks if the string value ever changes.
- Assuming `cached_property` returns the current value of the underlying data. It returns the value at first access.
- Using `isinstance()` to check field types instead of reading the model's field definition. The field definition is authoritative.
- Passing `None` to a function that expects an iterable, when the function has `for x in argument` inside. Use `()` or `[]` as the default, not `None`, if iteration is expected.
- Trusting that keyword-only arguments prevent all type errors. They prevent ordering mistakes but not wrong types.
- Misreading `nonmember` enum attributes as enum members. `SubmissionStates.accepted_states` is a tuple, not an enum member; `SubmissionStates("accepted_states")` raises `ValueError`.
- Using `choices` for validation in non-form code. `choices` validates in forms and admin, not in raw ORM writes.
- Shadowing a built-in name (`type`, `id`, `list`) with a local variable. These are common names in Django code.
- Returning `None` implicitly where a value is expected. Python functions without a `return` return `None`. Callers that don't check will get `AttributeError` when they try to use the result.

---

## Drills

1. In [src/pretalx/submission/enums.py:19-24](src/pretalx/submission/enums.py#L19-L24), `accepted_states` is used as `nonmember((...))`). In the Django shell, confirm that `"accepted" in SubmissionStates.accepted_states` evaluates to `True`. Now try `SubmissionStates("accepted_states")` — what error do you get?

2. Find three domain functions in `src/pretalx/submission/domain/` that use `*` to make all arguments keyword-only. For each, identify: what happens if a caller passes arguments positionally?

3. Read `src/pretalx/submission/validators/submission.py`. For each validator, identify: where is it called (forms or domain functions)? Is it called in both places?

4. In `src/pretalx/common/models/log.py`, `ActivityLog.json_data` is a `cached_property`. Find a test that creates an `ActivityLog` with `data=None` and accesses `json_data`. Does it return `{}` or `None`?

5. Read `src/pretalx/submission/rules.py:66-70` (`is_speaker`). It uses `obj.speakers.all()` in a loop. What happens if `obj` does not have a `speakers` attribute? Find the rule's usage in views and confirm what type `obj` is expected to be.
