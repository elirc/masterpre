# Module 02 Exercises

---

## Exercise 1: ORM Query Tracing

**Task:** Without running the code, predict the number of SQL queries the following code generates. Then run it with `django.db.connection.queries` to verify.

```python
# Setup: enable DEBUG and import connection
from django.db import connection
settings.DEBUG = True

# Code to analyze
from pretalx.submission.models import Submission
from django_scopes import scope

with scope(event=event):
    submissions = list(Submission.objects.filter(state="submitted"))
    for s in submissions:
        print(s.event.name)   # (a)
        print(s.speakers.count())  # (b)
```

Before running: What is your prediction for query count? (a) and (b) each generate one query per loop iteration.

**Self-grading rubric:**
- Score 3: Predicts 1 (submissions) + N (events) + N (speaker counts) = 1 + 2N queries. Explains that `.event.name` and `.speakers.count()` each hit the DB per iteration.
- Score 2: Knows it's N+1 but can't give exact count.
- Score 1: Predicts 1 or 3 queries (underestimates).

**Fix:** Rewrite using `select_related("event")` and `annotate(speaker_count=Count("speakers"))`. Verify the query count drops to 1.

---

## Exercise 2: Middleware Sequence

**Task (conceptual):** Given this middleware order in `settings.MIDDLEWARE`:

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "pretalx.common.middleware.event.EventPermissionMiddleware",
    ...
]
```

A request comes in for `/pycon2024/orga/submissions/`. Answer:
1. Which middleware runs first?
2. At what point is `request.event` set?
3. If `SessionMiddleware` fails (e.g., invalid session), does `EventPermissionMiddleware` run?

**Self-grading rubric:**
- Score 3: `SecurityMiddleware` runs first. `request.event` is set in `EventPermissionMiddleware.__call__`. `EventPermissionMiddleware` does NOT run if `SessionMiddleware` raises — middleware is a stack and exceptions propagate up.
- Score 2: Correct ordering, uncertain about exception behavior.
- Score 1: Thought middleware runs in reverse order.

---

## Exercise 3: Form Validation Order

**Task:** Trace what happens when this form is submitted with `deadline=""` (empty) when the event has a deadline in the past.

```python
class SubmissionTypeForm(forms.ModelForm):
    class Meta:
        model = SubmissionType
        fields = ["name", "deadline", "duration"]

    def clean_deadline(self):
        deadline = self.cleaned_data.get("deadline")
        if deadline and deadline < now():
            raise ValidationError("Deadline cannot be in the past.")
        return deadline
```

Predict: does `clean_deadline` run? Does validation pass?

**Self-grading rubric:**
- Score 3: `clean_deadline` runs with `deadline=None` (empty string was converted to `None` by the `DateTimeField`). The `if deadline and ...` guard means the check is skipped. Validation passes. Explains the ordering: `DateTimeField.to_python("")` → `None`, then `clean_deadline(None)` → guard skips, returns `None`.
- Score 2: Correct result but unsure why `deadline` is `None` not `""`.
- Score 1: Expected a validation error.

---

## Exercise 4: Signal Receiver Isolation

**Task:** Read [src/pretalx/submission/signals.py](src/pretalx/submission/signals.py) and then:

1. List all signals defined in the submission app.
2. For `submission_state_change`, find all receivers connected to it using grep.
3. Describe what would happen if one receiver raises a `RuntimeError` and the sender uses `send` (not `send_robust`).

**Self-grading rubric:**
- Score 3: Correctly lists signals. Finds receivers in `receivers.py` files across multiple apps. Explains that `send` propagates exceptions — the state change completes but the view gets a 500 error, and subsequent receivers in the chain do not run.
- Score 2: Lists signals but misses some receivers.
- Score 1: Unsure what `send_robust` does differently from `send`.

---

## Exercise 5: CBV Method Resolution

**Task:** Given this view:

```python
class SubmissionEditView(
    PermissionRequiredMixin,
    ReadOnlyFlag,    # <- hypothetical mixin
    FormSignalMixin,
    UpdateView,
):
    permission_required = "submission.update_submission"
    form_class = SubmissionForm
    template_name = "cfp/submission_edit.html"
```

In the Python shell, run `SubmissionEditView.__mro__` and answer:
1. What is the MRO order?
2. When `form_valid()` is called, which class's `form_valid` runs first?
3. If `FormSignalMixin.form_valid()` does not call `super().form_valid()`, what happens?

**Self-grading rubric:**
- Score 3: MRO is linearized left-to-right then base classes. `FormSignalMixin.form_valid` (if defined) runs first due to MRO. If it skips `super()`, the chain breaks: `UpdateView.form_valid` (which does the actual save) never runs.
- Score 2: Understands MRO ordering but not the consequence of skipping `super()`.
- Score 1: Couldn't compute the MRO.

---

## Exercise 6: Template Variable Security

**Task:** Find one template in `src/pretalx/cfp/templates/` that renders user-provided content (e.g., a submission abstract). Answer:

1. Is the content escaped by default?
2. Is it rendered as Markdown? Through which template tag?
3. What sanitization happens before display?

**Self-grading rubric:**
- Score 3: Default `{{ variable }}` is HTML-escaped. If rendered through `{% rich_text %}`, it goes through `markdown()` then `bleach.clean()`. Correctly identifies the sanitizer and the tags it allows.
- Score 2: Knows about autoescaping but isn't sure about the Markdown path.
- Score 1: Didn't realize templates escape by default.

---

## AI-Coaching Prompt

> "I'm learning Django's ORM lazy evaluation. Quiz me: show me 5 snippets of Django ORM code, one at a time, and ask me how many SQL queries each one generates. Don't show me the answer until I attempt one. After each attempt, explain what I got right and what I missed. Include at least one select_related example and one N+1 example."
