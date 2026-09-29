# Forms and Validation

**Reference:** [Django forms documentation](https://docs.djangoproject.com/en/6.0/topics/forms/)

Django's form system is the primary validation layer for web input. Understanding how it works prevents a class of bugs where invalid data reaches the database, and a class of frustrations where valid data fails validation unnecessarily.

---

## The Validation Pipeline

When a form is submitted (POST), Django runs this sequence:

1. `form = MyForm(request.POST, request.FILES)`
2. `form.is_valid()` triggers:
   a. `form._raw_value(field)` — extract raw POST data for each field
   b. `field.to_python(value)` — convert string to Python type
   c. `field.validate(value)` — run field-level validators (e.g., max_length)
   d. `field.run_validators(value)` — run custom validator functions
   e. `form.clean_<fieldname>(value)` — per-field custom validation
   f. `form.clean()` — cross-field validation
3. If any step raises `ValidationError`, the field's `errors` dict is populated.
4. `form.cleaned_data` contains the validated values for all fields without errors.

The **order matters.** `clean()` only runs if all individual field validations passed (for that field). Cross-field validation in `clean()` can assume that `self.cleaned_data["fieldname"]` is a valid Python value.

---

## `ModelForm`: Django's ORM Bridge

`ModelForm` generates a form from a model's field definitions. Pretalx uses it extensively for the organiser interface:

```python
# from src/pretalx/common/forms/mixins.py:20-31
class ReadOnlyFlag:
    def __init__(self, *args, read_only=False, **kwargs):
        super().__init__(*args, **kwargs)
        self.read_only = read_only
        if read_only:
            for field in self.fields.values():
                field.disabled = True

    def clean(self):
        if self.read_only:
            raise forms.ValidationError(_("You are trying to change read-only data."))
        return super().clean()
```

`ReadOnlyFlag` is a mixin applied to forms that can appear in read-only state (e.g., after deadline). It disables all fields in the UI AND adds a `clean()` guard to prevent valid-looking but unauthorized writes if someone constructs a raw POST.

This is a defense-in-depth pattern: disabling in the UI prevents accidental submission; validating in `clean()` prevents malicious direct POST. Both are necessary.

> **Senior aside:** *A common mistake is to only disable fields in the UI (preventing the form from submitting) without validating in `clean()`. A sufficiently motivated user can submit any POST data to any URL. Defense-in-depth means: UI disabled AND backend rejected.*

---

## `HierarkeyMixin`: Settings Forms

```python
# from src/pretalx/common/forms/mixins.py:66-79
class HierarkeyMixin:
    def __init__(self, *args, obj, attribute_name="settings", **kwargs):
        self.obj = obj
        self.attribute_name = attribute_name
        self._s = getattr(obj, attribute_name)
        base_initial = self._s.freeze()
        base_initial.update(**kwargs["initial"])
        kwargs["initial"] = base_initial
        super().__init__(*args, **kwargs)
```

`django-hierarkey` is a settings library that stores key-value pairs in a JSONField, with inheritance from parent objects (e.g., an event can inherit from its organiser, which can inherit from global settings). `HierarkeyMixin` bridges this to Django's form system by loading initial values from the hierarkey settings store.

When a user saves such a form, only changed fields are persisted — unchanged fields keep their inherited values. This is a non-trivial behavior that the mixin encapsulates.

---

## `JsonSubfieldMixin`: JSON Field Forms

```python
# from src/pretalx/common/forms/mixins.py:34-63
class JsonSubfieldMixin:
    def __init__(self, *args, **kwargs):
        obj = kwargs.pop("obj", None)
        super().__init__(*args, **kwargs)
        ...
        for field, path in self.Meta.json_fields.items():
            data_dict = getattr(self.instance, path) or {}
            if field in data_dict:
                self.fields[field].initial = data_dict.get(field)

    def save(self, *args, **kwargs):
        ...
        for field, path in self.Meta.json_fields.items():
            data_dict = getattr(instance, path) or {}
            data_dict[field] = self.cleaned_data.get(field)
            setattr(instance, path, data_dict)
        if kwargs.get("commit", True):
            instance.save()
        return instance
```

Some pretalx models store configuration in JSONFields (e.g., `CfP.settings`, `Event.mail_settings`). `JsonSubfieldMixin` allows a `ModelForm` to treat individual JSON keys as form fields — loading them on init and saving them back on save. The `Meta.json_fields` dict maps form field names to JSON path names.

This is a form of "virtual fields" — the form looks like it edits real model fields, but the data lives in a JSON blob.

---

## `clean()` for Cross-Field Validation

The `clean()` method is for validations that depend on multiple fields:

```python
# Illustrative of the pattern used in event forms
def clean(self):
    cleaned_data = super().clean()
    start = cleaned_data.get("date_from")
    end = cleaned_data.get("date_to")
    if start and end and start > end:
        raise forms.ValidationError(
            _("The event cannot end before it starts.")
        )
    return cleaned_data
```

Common mistake: accessing `self.cleaned_data["field"]` in `clean()` instead of `cleaned_data.get("field")`. If a field failed its own validation, it is not in `self.cleaned_data`. `.get()` returns `None` safely; dict access raises `KeyError`.

---

## Form Mixin Stack

Pretalx forms often combine multiple mixins:

```python
# Illustrative of the pattern
class EventSettingsForm(
    HierarkeyMixin,
    I18nModelForm,
    ReadOnlyFlag,
    forms.ModelForm,
):
    ...
```

Python's MRO (Method Resolution Order) resolves which `__init__`, `clean()`, and `save()` to call for each mixin. Each mixin calls `super().__init__()` at the right point in its own `__init__`. If any mixin forgets to call `super()`, the chain breaks.

To understand the call order, use `ClassName.__mro__` in the shell. The MRO is a tuple of classes in the order Django will search for methods.

---

## `I18nModelForm` and Internationalized Fields

Pretalx uses `django-i18nfield` for translatable text:

```python
# from src/pretalx/submission/models/submission.py:140
abstract = MarkdownField(null=True, blank=True, verbose_name=_("Abstract"))
```

`MarkdownField` is a custom field (likely inheriting from `I18nTextField`). When displayed in a form, it renders a separate text input for each of the event's configured languages. Submitting saves a JSON dict `{"en": "text in english", "de": "text in german"}`.

Forms for these fields use `I18nModelForm` which knows how to handle multi-language field widgets. Using `forms.ModelForm` directly with an i18n field produces a form that saves only one language.

---

## Django Forms in CfP: The Wizard Pattern

The CfP submission flow is a multi-step wizard, not a single form. Each step renders a form, validates it, and stores the data in the session. The final step assembles all step data and calls `create_submission`.

```python
# from src/pretalx/cfp/flow/flow.py:22-65
class CfPFlow:
    """An event's CfPFlow contains the list of CfP steps."""
    STEP_INFO = "info"
    STEP_QUESTIONS = "questions"
    STEP_USER = "user"
    STEP_PROFILE = "profile"
```

The wizard is a linked list of `BaseCfPStep` instances (`_previous` and `_next` pointers set in `__init__`). Each step knows what data it collects, how to validate it, and what form to render.

This is a custom implementation, not Django's `formtools.wizard` (though `formtools` is listed as a dependency and used elsewhere). The custom implementation gives more control over step rendering, data storage, and plugin extensibility (plugins can inject steps via the `cfp_steps` signal).

---

## Pitfall Checklist

- Accessing `self.cleaned_data["field"]` in `clean()` instead of `self.cleaned_data.get("field")`. Raises `KeyError` if the field failed its own validation.
- Forgetting to call `super().clean()` in a mixin's `clean()`. Breaks the validation chain; other mixins' validations don't run.
- Calling `form.save()` without calling `form.is_valid()` first. `cleaned_data` does not exist; `save()` uses unvalidated data.
- Using `commit=False` without understanding its implications. `form.save(commit=False)` returns an unsaved instance; ManyToMany fields are not saved unless you call `form.save_m2m()` afterward.
- Trusting client-side validation. Always validate server-side; JavaScript is optional and bypassable.
- Using `form.save()` to save settings that use `HierarkeyMixin` — the hierarkey save path is different from the standard Django model save path.
- Sending `form.errors` to the client in an API response without sanitizing it. Error messages may leak internal field names or schema details.
- Not handling `ValidationError` from `form.save()`. `ModelForm.save()` can raise if the model's `full_clean()` fails.
- Rendering a form without CSRF protection (`{% csrf_token %}`). Django's `CsrfViewMiddleware` will reject the POST with 403.
- Using `initial` to set values that should be `cleaned_data`. `initial` is only for display; it does not set values for validation unless the user actually submits them.

---

## Drills

1. Find a `clean_<fieldname>` method in `src/pretalx/cfp/` or `src/pretalx/submission/`. Trace what happens if it raises `ValidationError`. Does the form still allow saving?

2. Read `src/pretalx/common/forms/mixins.py:20-31` (`ReadOnlyFlag`). Write a test that submits a POST to a read-only form and verifies it rejects with a validation error.

3. In the Django shell, create a `SubmissionForm` for a test event. Call `form.is_valid()` with empty data. Inspect `form.errors`. What fields are required?

4. Find an `I18nModelForm` subclass in `src/pretalx/event/interfaces/forms/`. Submit data with only one language. Does it save the other languages with empty strings or `None`?

5. Trace the CfP wizard: read `src/pretalx/cfp/flow/steps.py` and identify the forms used in `STEP_INFO`. What fields does each form validate?
