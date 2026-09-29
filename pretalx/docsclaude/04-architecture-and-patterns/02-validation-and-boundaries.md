# Validation and Boundaries

**Reference:** [Django form validation](https://docs.djangoproject.com/en/6.0/ref/forms/validation/), [DRF serializer validation](https://www.django-rest-framework.org/api-guide/serializers/#validation)

Validation in pretalx happens at multiple layers. This is not redundancy — each layer catches a different class of error from a different source.

---

## The Validation Stack

```
Browser/API input
  → Serializer/Form validation  (shape, types, required fields)
  → Domain function validation  (business rules, state constraints)
  → Database constraints        (unique, FK, NOT NULL)
```

Removing any layer creates a hole:
- Without form/serializer validation, bad types reach the domain layer.
- Without domain validation, invalid state transitions succeed.
- Without DB constraints, concurrent writes can produce inconsistency even if each individual write was valid.

---

## Layer 1: Serializer/Form Validation

DRF serializers and Django forms perform the same role: convert external strings to Python types and reject malformed input.

**DRF serializer validation** happens in phases:
1. `field.run_validators(value)` — field-level validators (max_length, regex)
2. `validate_<field>(value)` — per-field method on the serializer
3. `validate(attrs)` — cross-field validation on the whole object

```python
# Illustrative pattern for cross-field validation
class SubmissionSerializer(FlexFieldsModelSerializer):
    def validate(self, attrs):
        if attrs.get("duration") and not attrs.get("submission_type"):
            raise serializers.ValidationError("Duration requires a submission type.")
        return attrs
```

**Django form validation** works similarly:
1. `Field.clean()` — type coercion and field validators
2. `Form.clean_<field>()` — per-field hook
3. `Form.clean()` — cross-field validation

If any phase raises `ValidationError`, the serializer or form is invalid. The view should check `serializer.is_valid()` and return a 400 if not.

**What the interface layer does NOT validate:** business rules that require database reads. "Does this access code exist and is it not expired?" is a business rule, not a shape check. It belongs in the domain layer.

---

## Layer 2: Domain Validation

Domain functions validate the business state before making changes.

**Signal-based veto:** Before a state transition, pretalx sends `before_submission_state_change`:

```python
# from src/pretalx/submission/domain/submission.py:72-80
responses = before_submission_state_change.send_robust(
    submission.event,
    submission=submission,
    new_state=submission.state,
    user=user,
)
exceptions = [r[1] for r in responses if isinstance(r[1], SubmissionError)]
if exceptions:
    raise exceptions[0]
```

Plugins can connect to this signal and raise `SubmissionError` to veto the transition. The domain function checks all responses and raises the first error.

`send_robust` is used here (not `send`) so a plugin exception doesn't prevent other plugins from being notified. Each response is checked independently.

**State machine validation:** Some transitions are structurally impossible. The `SubmissionStates.accepted_states` property (on the enum value via `nonmember`) lists valid preceding states. If a submission is already `ACCEPTED`, attempting to accept it again is either a no-op or an error — the domain function defines this.

**Access code validation:** `redeem_access_code` in [src/pretalx/submission/domain/access_code.py](src/pretalx/submission/domain/access_code.py) checks that the code exists, is not expired, has remaining uses, and belongs to the current event. These checks require DB reads — they can't happen in the serializer.

---

## Layer 3: Database Constraints

Database constraints are the last line of defense. They catch errors that all application-level validation missed — usually due to race conditions.

**Unique constraints:** `UserApiToken.token` has `unique=True`. Even if two concurrent requests both generate a token before saving, the database ensures only one succeeds. The other gets `IntegrityError`.

**Foreign key constraints:** A `Submission` references an `Event` with a FK. The database prevents creating submissions for nonexistent events, even if application code has a bug.

**NOT NULL constraints:** Required fields can't be stored as NULL. This enforces that "required in the application" actually means "required in storage."

**Django's interaction:** Django's ORM respects DB constraints. An `IntegrityError` from the DB bubbles up as a Python exception. Domain functions that do multi-step writes use `transaction.atomic()` to ensure the DB is left consistent if any step fails.

---

## Where Validation Is Intentionally Absent

Pretalx deliberately skips validation in some cases:

**Internal function arguments:** Domain functions don't validate that arguments are the right type. `set_submission_state(submission, new_state, person)` assumes `submission` is a `Submission` instance. This is trusting the caller — appropriate for internal function calls, not for external input.

**Celery task arguments:** Tasks receive PKs, not objects. `task_send_initial_mails(submission_id=pk)` fetches the object from the DB inside the task. It doesn't validate that `pk` refers to an existing submission — it will raise `Submission.DoesNotExist` if the submission was deleted between task enqueue and execution. This is intentional: tasks should fail explicitly, not silently succeed with bad data.

---

## The `clean()` Method: Model-Level Validation

Django models have a `clean()` method called before `full_clean()`, which is called by forms before saving. It is NOT called automatically by `save()`.

```python
# from src/pretalx/person/models/auth_token.py:87-90
def clean(self):
    super().clean()
    if not any(self.endpoints.values()):
        raise ValidationError(_("Please select at least one endpoint permission."))
```

This validation runs when a `UserApiToken` is saved via a form (admin interface, API token creation form). It does NOT run when code calls `token.save()` directly — bypassing the form bypasses `clean()`.

This is a common Django footgun: developers assume model validation is always enforced, but `save()` bypasses `clean()`. If a domain function creates a token directly, it must either call `full_clean()` explicitly or duplicate the validation.

---

## Validation at the `cfp/flow` Layer

The CfP wizard has a third kind of validation: step-level validation that gates progress through the wizard.

```python
# Illustrative — each step's is_completed determines wizard progress
class BaseCfPStep:
    @property
    def is_completed(self):
        return self.submission.pk is not None

    def get_next_step(self):
        step = self.next_step
        while step and not step.is_applicable:
            step = step.next_step
        return step
```

A step is "applicable" if the current event configuration requires it (e.g., the track step is not applicable if the event has no tracks). A step is "completed" if its data has been saved. The wizard does not allow skipping to the final step without completing all applicable steps.

This is validation as flow control: the form doesn't just reject bad input, it prevents the user from reaching the submission endpoint without providing all required data.

---

## Pitfall Checklist

- Calling `serializer.data` before `serializer.is_valid()`. This returns the raw (unvalidated) input data, not the validated Python objects. Using it for business logic produces unpredictable behavior.
- Assuming `form.save()` calls `model.clean()`. It does not — `ModelForm.save()` calls `full_clean()` which includes `clean()`, but plain `model_instance.save()` does not.
- Putting DB-read validation in serializer field validators. This works but runs outside of any transaction — the data can change between validation and save. Put it in `validate()` or in the domain function.
- Not wrapping domain validation in `transaction.atomic()`. If the signal veto check passes but the subsequent DB write fails, the state is inconsistent.
- Catching all `ValidationError` without inspecting which field raised. Field-specific errors need to be re-raised with the field name for DRF to format them correctly.
- Skipping `full_clean()` when creating objects programmatically. Tests that call `Submission(**data).save()` bypass model validation entirely.
