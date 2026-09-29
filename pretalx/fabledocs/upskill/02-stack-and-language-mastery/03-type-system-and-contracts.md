# Types and Contracts in a Dynamically-Typed Codebase

pretalx is **lightly annotated** Python: occasional return annotations (`-> bool`, `-> float | None` — [median_score](../../../src/pretalx/submission/models/submission.py#L548-L553)), no mypy in CI ([pyproject.toml](../../../pyproject.toml) dev extras have ruff, not mypy). That's a real-world posture you must be able to work in *and* argue about. This file teaches where the contracts actually live when annotations don't carry them.

## 1. Where contracts live here (in order of strength)

| Contract carrier | Example | Strength |
| --- | --- | --- |
| **DB schema** | `state` max_length + choices ([submission.py L126-L131](../../../src/pretalx/submission/models/submission.py#L126-L131)); unique/PROTECT constraints | enforced always |
| **Enums** | `SubmissionStates` + grouped tuples ([enums.py L11-L31](../../../src/pretalx/submission/enums.py#L11-L31)) | enforced where used |
| **Keyword-only signatures** | `def create_submission(*, submission, user, orga=False, …)` ([domain/submission.py L36-L45](../../../src/pretalx/submission/domain/submission.py#L36-L45)) — callers must name arguments; adding params is non-breaking | structural |
| **Exception-type protocols** | `SubmissionError` = veto; `Retry` must pass through ([mail/tasks.py L27-L55](../../../src/pretalx/mail/tasks.py#L27-L55)) | conventional, documented |
| **Docstring contracts** | "State changes must go through set_submission_state" ([submission.py L89-L95](../../../src/pretalx/submission/models/submission.py#L89-L95)); `alters_data = True` markers ([L408](../../../src/pretalx/submission/models/submission.py#L408)) telling the *template engine* not to call it | advisory |
| **Serializers/forms** | field types + required-ness = the API's public type system ([api/serializers/](../../../src/pretalx/api/serializers/)) | enforced at the boundary |
| **Tests** | the de-facto type checker: factories pin shapes | enforced in CI |

Transferable lesson: "typed" is a spectrum. A staff engineer asks *where does each invariant live and what enforces it*, not "does it have annotations."

## 2. Duck typing as design — and its tax

`getattr(obj, "submission", obj)` in predicates ([has_reviewer_access](../../../src/pretalx/submission/rules.py#L147-L162), [can_be_reviewed L137-L144](../../../src/pretalx/submission/rules.py#L137-L144)) lets one predicate serve Submission *and* Review objects — polymorphism without a class hierarchy. The tax: pass the wrong object and you get a **silent False**, not a TypeError. In a permission system, silent False is fail-closed (safe-ish); the same idiom in a data path would be a bug generator. Judge the idiom by its failure direction.

Same idea in `LogMixin` ([mixins.py L82-L89](../../../src/pretalx/common/models/mixins.py#L82-L89)): `getattr(self, "event", None)` — any model with an `event` attribute gets event-scoped logs. Structural typing by attribute convention: cheap, greppable, undeclared.

## 3. i18n strings — the sneakiest type in the repo

`LazyI18nString` / `I18nCharField` values are *not* str until coerced. See the careful handling in [get_instance_data](../../../src/pretalx/common/models/mixins.py#L127-L131) (dict-or-string duality) and `str(template.text)` coercions in [send_initial_mails](../../../src/pretalx/submission/domain/submission.py#L415-L421). Rule: coerce at the boundary (JSON, mail body, comparison), never store coerced values back. Similarly `gettext_lazy` titles resolve per-request-language — comparing them to strings before activation is a classic bug. If you touch any user-visible string in this repo, you are touching this type system.

## 4. JSON columns — schema-less by choice, with guardrails

`feature_flags`, `anonymised`, `draft_additional_speakers`, `ActivityLog.data` are JSONFields. Guardrails the repo adds: accessor functions with code defaults ([get_feature_flag](../../../src/pretalx/event/models/event.py#L734-L737)), `json_roundtrip` before persisting log data ([mixins.py L80](../../../src/pretalx/common/models/mixins.py#L80)) so non-JSON-safe values fail *at write time* in your stack frame, not at read time in someone else's, and type-checking asserts ([log_action raises TypeError on non-dict](../../../src/pretalx/common/models/mixins.py#L72-L76)). When you add a JSON field, copy all three habits.

## 5. If you were to add typing here — the mid-level judgment call

Highest ROI first: domain function signatures (`submission: Submission`, `-> Schedule`), enums as `Literal` unions at API boundaries, `TypedDict` for the recipient dicts in [bulk_create_drafts](../../../src/pretalx/mail/domain/queue.py#L49-L57) (a shaped dict crossing a Celery boundary — exactly where runtime surprises live). Lowest ROI: annotating Django model internals (the ORM's descriptor magic fights static analysis; django-stubs helps but costs). Be able to argue both sides: annotations document and catch drift; they also rot without CI enforcement, and this repo chose test-and-review enforcement instead.

## Interview angle

1. "How do you keep contracts in untyped Python?" — the table above *is* your answer; name three carriers with examples. (Cross-link: [Q11](../08-interview-prep/01-python-django-deep-dive.md).)
2. "Would you add mypy to a mature untyped codebase?" — gradual adoption strategy: boundaries first, `# type: ignore` budget, CI gate on changed files only. Reference the keyword-only + enum discipline as existing partial contracts.
3. "What's a TypedDict for?" — the Celery-recipient-dict example is concrete and memorable.
4. "Tell me about a bug type systems wouldn't catch" — tenancy scoping; permission predicate on wrong object type returning False. Shows you know typing's limits.

Drill: write full signatures (params + return types, `Optional` where real) for `set_submission_state`, `freeze_schedule`, and `bulk_create_drafts` from their bodies alone. Self-grade — Basic: types compile in your head. Solid: kwargs-only preserved, unions correct (`Schedule` tuple return!). Strong: you noticed `freeze_schedule` returns `(schedule, wip_schedule)` and `bulk_create_drafts` returns `(list[QueuedMail], int)` and can say why tuple returns are a smell worth a dataclass at 3+ elements.
