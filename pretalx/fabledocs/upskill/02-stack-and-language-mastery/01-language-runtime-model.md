# The Python Runtime Model

Mental model from first principles, each piece anchored to code you've already met (or will in the drills). Target: predict behavior without running it.

## 1. Everything is an object; names are bindings

Class attributes vs. instance attributes explain two repo idioms:
- `GenerateCode.code_charset` ([mixins.py L272-L275](../../../src/pretalx/common/models/mixins.py#L272-L275)) is class-level configuration — subclasses override by *shadowing*, instances never copy it.
- `cached_property` works by writing into `instance.__dict__`, which then shadows the descriptor on the class ([event.wip_schedule](../../../src/pretalx/event/models/event.py#L583-L601)). `del instance.attr` removes the shadow, re-arming the property — exactly what [freeze_schedule does](../../../src/pretalx/schedule/domain/release.py#L80-L83).

Sharp edge: mutable class attributes are shared. `code_charset = list(...)` is a list on the class — safe only because nobody mutates it. Pitfall checklist: default `[]`/`{}` in signatures; class-level mutables; `copy` vs `deepcopy` (see [copy_to_draft](../../../src/pretalx/mail/domain/queue.py#L117-L133) using `deepcopy` then forcing `pk=None`, `_state.adding=True` — the canonical "clone a Django instance" dance and its traps).

## 2. Import time is execution time

Importing a module *runs* it. Django models register themselves at import; signals connect at import ([receivers.py files](../../../src/pretalx/submission/receivers.py) are imported from app configs for exactly this side effect — check [submission/apps.py](../../../src/pretalx/submission/apps.py)). Consequences:
- Circular imports are a *timing* problem: module A partially initialized when B imports it back. The repo's escape is call-time imports, each with an audited `# noqa: PLC0415` reason ([Submission.confirm](../../../src/pretalx/submission/models/submission.py#L401-L408); enforcement: [tools/check_plc0415_reasons.py](../../../tools/check_plc0415_reasons.py)).
- Module-level state persists per process: `_RETRYABLE_SMTP_CODES` ([mail/tasks.py L24](../../../src/pretalx/mail/tasks.py#L24)) is built once; so are loggers.

Drill: trace why `from pretalx.submission.models import Submission` inside `mail/domain/queue.py` at module top ([queue.py L19](../../../src/pretalx/mail/domain/queue.py#L19)) is fine, but the reverse direction (models importing domain at top) is not. Draw the arrow diagram.

## 3. The GIL, threads, and why this app scales anyway

One interpreter lock serializes *bytecode*, not I/O — network/DB/file waits release it. A Django request spends most wall time in I/O, so multi-threaded/multi-process WSGI servers scale fine. CPU-heavy or must-survive-restart work goes to Celery **processes** ([mail/tasks.py](../../../src/pretalx/mail/tasks.py), image processing via [task_process_image](../../../src/pretalx/common/models/mixins.py#L228-L237)). Python 3.13+ offers a free-threaded build (this repo requires ≥3.13 — [pyproject.toml](../../../pyproject.toml)); the durable reasons for task queues (retries, deploy isolation, backpressure) outlive the GIL. pretalx uses no `asyncio` in the backend (WSGI, not ASGI — [wsgi.py](../../../src/pretalx/wsgi.py)): a deliberate boring choice; know what ASGI would buy (websockets, long-poll) and cost (async ORM discipline, colored functions).

## 4. Exceptions as control flow — deliberately

Python culture: EAFP (try/except) over LBYL (check-then-act). The repo uses exceptions *as protocol* in three escalating ways:
1. Translate: `User.DoesNotExist` → create user ([invite_speaker](../../../src/pretalx/submission/domain/submission.py#L456-L463)).
2. Veto contract: plugins raise `SubmissionError` to abort a state change; other exceptions are logged and ignored ([set_submission_state L219-L225](../../../src/pretalx/submission/domain/submission.py#L219-L225)) — the *type* is the API.
3. Sentinel: `DummyRollbackError` raised on purpose to force a rollback ([rolledback_transaction](../../../src/pretalx/common/models/transaction.py#L9-L32)).

Sharp edges to name in review: bare `except Exception` (only acceptable at terminal boundaries with logging — [task_send_draft L83-L84](../../../src/pretalx/mail/tasks.py#L83-L84) documents why); `contextlib.suppress` breadth (compare `suppress(AttributeError)` for cache-del — precise — vs `suppress(Exception)` in [delete_files](../../../src/pretalx/common/models/mixins.py#L217-L222) — best-effort cleanup, would hide real bugs elsewhere).

## 5. Descriptors, decorators, metaclasses — the framework substrate

You don't write these daily; you must *read* them:
- Decorators: `@rules.predicate` wraps functions into composable permission objects supporting `|`/`&` ([submission/rules.py L11-L17](../../../src/pretalx/submission/rules.py#L11-L17)) — operator overloading on function wrappers.
- Context managers as policy: [retryable_smtp](../../../src/pretalx/mail/tasks.py#L27-L55).
- Metaclass: `RulesModelBase` ([PretalxModel](../../../src/pretalx/common/models/mixins.py#L240-L247)) reads `Meta.rules_permissions` at class creation and registers rules — that's why the permission table can live in `Meta`.
- MRO: `Submission(GenerateCode, PretalxModel)` — every mixin's `save()` chains `super().save()`; ordering is behavior (drill in [08-interview-prep Q10](../08-interview-prep/01-python-django-deep-dive.md)).

## 6. Iteration and laziness

Generators separate producing from consuming ([_collect_content_fields](../../../src/pretalx/submission/domain/submission.py#L560-L601)); querysets are the same idea at the SQL layer. Walrus in comprehensions appears throughout (`if (line := r.as_markdown)` — [get_instance_data](../../../src/pretalx/submission/models/submission.py#L389-L399)). Know: single-pass exhaustion, `any()` short-circuiting over a generator ([is_speaker](../../../src/pretalx/submission/rules.py#L65-L70) — deliberately iterates `speakers.all()` so a prefetch is reused instead of issuing a new query — *that's* a senior detail).

---

## Pitfall checklist (print this)

- [ ] Mutable default arguments / shared class-level mutables
- [ ] Import cycle "fixed" by moving an import without a stated reason
- [ ] `cached_property` read after the underlying data changed
- [ ] Celery task taking model *objects* instead of pks (serialization + staleness)
- [ ] `except Exception` above the terminal boundary
- [ ] Generator consumed twice
- [ ] Cloned instance without resetting `pk` *and* `_state.adding`

## Interview angle

1. "What does the GIL actually lock, and when does it matter?" → [Q1](../08-interview-prep/01-python-django-deep-dive.md).
2. "Explain a context manager you'd write" → [Q2](../08-interview-prep/01-python-django-deep-dive.md).
3. "How does `cached_property` work under the hood?" → [Q3](../08-interview-prep/01-python-django-deep-dive.md).
4. "Why do circular imports happen and how do you fix them properly?" → [Q4](../08-interview-prep/01-python-django-deep-dive.md).
5. "EAFP vs LBYL — show judgment, not dogma" → use the veto-signal example.

Drill: in a Python shell (no Django needed), reimplement a 10-line `cached_property` and a 10-line `@predicate` supporting `p1 | p2`. Self-grade: Basic — works; Solid — matches descriptor protocol (`__get__`, instance dict); Strong — explains why `|` needs a wrapper class, not a function.
