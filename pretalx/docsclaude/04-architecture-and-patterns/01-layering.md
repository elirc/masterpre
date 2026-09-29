# Layering: Models, Domain, Interfaces, Views

Pretalx uses a four-layer architecture. Each layer has a clear responsibility and a clear rule about what it can depend on.

```
views/           ← HTTP handlers (Django CBVs, DRF ViewSets)
interfaces/      ← Forms, serializers, signals — boundary objects
domain/          ← Business logic, state transitions, orchestration
models/          ← Data definition, storage, managers
```

Each layer depends only on layers below it. Views import from interfaces and domain. Domain imports from models. Models import from nothing except Django itself and the common library.

---

## Layer 1: Models

Models define the shape of data. They do not contain business logic.

What belongs in a model:
- Field definitions
- Custom managers and querysets
- Simple computed properties that are always true given the data (e.g., `@property def is_expired(self): return self.expires < now()`)
- Abstract base classes (`PretalxModel`, `TimestampedModel`)
- `clean()` for field-level validation that Django enforces at the model layer

What does NOT belong in a model:
- State transitions (no `submission.accept()` method on the model)
- Email sending
- Permission checks
- ORM queries that join across models outside of queryset methods

**Example:** `Submission` has no `accept()` or `reject()` method on the model. The transition logic lives in `domain/submission.py:set_submission_state`. The model knows what states exist; the domain knows what it means to change between them.

---

## Layer 2: Domain

Domain functions contain business logic. They orchestrate the model layer and produce side effects.

```
src/pretalx/submission/domain/
├── submission.py   # create_submission, set_submission_state, submit_draft
├── review.py       # recalculate_submission_scores
├── invitation.py   # send_invitation
├── access_code.py  # redeem_access_code
└── queries/
    └── submission.py  # sorted_speakers_prefetch, information_for_user
```

Domain functions:
- Take plain Python arguments (not HTTP requests, not serializer instances)
- Call model methods and other domain functions
- Handle transactions
- Schedule Celery tasks (via `transaction.on_commit`)
- Write to the audit log

**Example:** `create_submission` in [src/pretalx/submission/domain/submission.py:36-103](src/pretalx/submission/domain/submission.py#L36-L103) does all of: saving the submission, firing state-change signals, adding speakers, writing the audit log entry, scheduling initial emails. None of this logic exists in the model or the view — it's centralized in the domain function.

**Why centralize it?** If the submission creation logic were in the view, any other code that creates submissions (API, management command, test fixture) would have to duplicate it. By putting it in the domain layer, all callers get the same behavior.

---

## Layer 3: Interfaces

Interfaces are boundary objects: forms and serializers. They translate between external representations (HTML form data, JSON) and the internal Python types that domain functions expect.

Forms in `cfp/forms/`, `orga/forms/`:
- Validate user input
- Do not contain business logic (no state transitions in form `save()`)
- Call domain functions in the view's `form_valid()`, not inside the form

Serializers in `api/serializers/`:
- Validate API input
- Do not contain business logic
- Views call domain functions after serializer validation

**The interface layer's job ends at validation.** Once input is valid Python data, the interface hands it to a domain function and gets out of the way.

---

## Layer 4: Views

Views handle HTTP: routing, authentication context, response formatting.

What belongs in a view:
- `get_queryset()` — define what data this user can see
- `get_context_data()` — build the template context
- `form_valid()` — call domain function with validated data, redirect or render response
- Permission checks via `PermissionRequiredMixin`

What does NOT belong in a view:
- Direct ORM updates (`submission.state = "accepted"; submission.save()` in a view is wrong)
- Email logic
- Business rules

**Why the constraint?** Logic in views is hard to test (requires HTTP test clients), hard to reuse (only callable via HTTP), and bypasses the domain layer's transaction guarantees.

---

## Queries Sub-Layer

Inside the domain layer, there is a `queries/` subdirectory for complex queryset construction:

```
src/pretalx/submission/domain/queries/
├── submission.py   # sorted_speakers_prefetch, FEATURED_HIDDEN_STATES
└── question.py     # questions_for_user
```

These are functions that return `QuerySet` objects or `Prefetch` objects. They do not execute queries themselves — callers decide when to evaluate.

```python
# from src/pretalx/submission/domain/queries/submission.py
def sorted_speakers_prefetch():
    return Prefetch(
        "speakers",
        queryset=SpeakerRole.objects.select_related("user").order_by("position"),
        to_attr="sorted_speakers",
    )
```

Query objects separate the "what to query" from "when to query." A view can call `sorted_speakers_prefetch()` and pass the result to `prefetch_related()`, controlling evaluation.

---

## Anti-Patterns This Architecture Prevents

**Fat model anti-pattern:** Business logic accumulates on model methods. Models become god objects with dozens of methods. Testing requires database fixtures for every test. Pretalx avoids this by putting business logic in the domain layer.

**Fat view anti-pattern:** Views contain business logic. Every new caller (API, management command) must reimplement it. Bugs get fixed in one view but not another. Pretalx avoids this by making views thin — they validate input and call domain functions.

**Anemic domain anti-pattern:** Domain functions are just CRUD wrappers with no real logic. This is not the issue here — the domain functions in pretalx do substantial work: signal dispatch, transaction management, side effect coordination.

---

## Tracing a State Transition End to End

A submission acceptance flows like this:

```
HTTP PATCH /api/events/{event}/submissions/{code}/
  → DRF router → SubmissionViewSet.partial_update()
  → ApiPermission checks (token event, endpoint, user permission)
  → SubmissionSerializer.is_valid() validates incoming data
  → SubmissionViewSet.perform_update()
    → PretalxViewSetMixin.perform_update() captures old_data
    → serializer.save() → Serializer.update()
      → domain function: set_submission_state(submission, new_state, person=user)
        → signals: before_submission_state_change (plugins may veto)
        → submission.state = new_state; submission.save(update_fields=["state"])
        → signals: submission_state_change (plugins react)
        → send_state_mail (mail domain function)
    → log_action called with old_data, new_data
  → 200 Response with updated serializer data
```

The domain function (`set_submission_state`) does not know it was called from the API. It operates on Python objects. This is the point of layering.

---

## Pitfall Checklist

- Calling `submission.save()` directly in a view instead of going through a domain function. This bypasses signal dispatch, audit logging, and any business rules in the domain function.
- Importing domain functions from model files. Domain imports models; models should not import domain (circular dependency risk).
- Putting complex ORM queries directly in view `get_queryset()` methods. These belong in the queries sub-layer.
- Adding business logic to serializer `validate_*` methods. Serializers validate shape and types; business rule checking belongs in the domain.
- Mixing layers: a model method that calls a Celery task is mixing model and domain responsibilities.
