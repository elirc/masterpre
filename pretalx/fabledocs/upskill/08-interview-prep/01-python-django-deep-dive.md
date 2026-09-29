# Python / Django Deep-Dive Question Cards

Fourteen cards for the technical screen and deep-dive rounds. Every card is anchored to a place this repo exercises the concept, so your answers cite working production code instead of trivia. Format per card: what it tests, the anchor, junior/mid/senior answer contrast, follow-ups, drill.

---

## Q1: Python is "single-threaded because of the GIL" — so why does this app use Celery instead of threads?

Round: Python deep-dive.
What it's really testing: do you understand what the GIL actually serializes (bytecode execution, not I/O), and process-level vs. thread-level concurrency.
Repo anchor: [mail/tasks.py L58-L86](../../../src/pretalx/mail/tasks.py#L58-L86) — SMTP delivery in a worker process, not a request thread.
Junior answer sounds like: "The GIL means Python can't do things in parallel, so you need Celery."
Mid-level answer adds: the GIL releases during I/O, so threads *would* work for SMTP; Celery is chosen for durability (broker survives restarts), retries, and isolation from web-process deploys — not to escape the GIL.
Senior answer includes: the real invariant is *request latency and reliability*: mail must survive a crashed web process, hence a persisted outbox row plus a broker ([send.py L83-L90](../../../src/pretalx/mail/domain/send.py#L83-L90)); also names Python 3.13's free-threaded build as the current state of the GIL story, and when a thread pool beats a task queue (low-latency fan-out with no durability need).
Likely follow-ups: "When would `asyncio` be the right choice here?" "What happens to in-flight tasks on deploy?"
Practice drill: say aloud, 90 seconds, why `send_draft` writes SENDING *before* enqueueing.

## Q2: Explain a context manager you'd write in real code — not `open()`.

Round: Python deep-dive.
What it's really testing: `__enter__/__exit__`/`@contextmanager` semantics, exception flow through `yield`.
Repo anchor: [retryable_smtp, mail/tasks.py L27-L55](../../../src/pretalx/mail/tasks.py#L27-L55) — a retry policy as a context manager; also [rolledback_transaction, common/models/transaction.py L9-L32](../../../src/pretalx/common/models/transaction.py#L9-L32).
Junior answer sounds like: "with-blocks close files automatically."
Mid-level answer adds: `@contextmanager` turns a generator into one; code after `yield` is your `finally`/`except`; exceptions raised in the with-body surface at the `yield` and can be caught, transformed, or re-raised.
Senior answer includes: the subtle contract in `retryable_smtp`: `celery.Retry` must pass through *untouched* while other exceptions are logged and re-raised — callers must catch `Exception` excluding `Retry` — and why encoding policy in a context manager beats copy-pasted try/except in every task.
Likely follow-ups: "What does `suppress()` do and when is it dangerous?" (see [FileCleanupMixin.delete_files, mixins.py L217-L222](../../../src/pretalx/common/models/mixins.py#L217-L222) — a broad `suppress(Exception)` around cleanup: deliberate best-effort, but *investigate*-grade if copied elsewhere).
Practice drill: rewrite `rolledback_transaction` from memory, then diff.

## Q3: What does `cached_property` do, and what's the failure mode?

Round: Python deep-dive.
What it's really testing: descriptors, instance-dict memoization, cache invalidation discipline.
Repo anchor: [event.wip_schedule / current_schedule, event/models/event.py L583-L612](../../../src/pretalx/event/models/event.py#L583-L612); invalidation by `del` in [freeze_schedule, release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83).
Junior answer sounds like: "It caches the property so it's faster."
Mid-level answer adds: it's a non-data descriptor that writes the computed value into `instance.__dict__` on first access; per-instance, lives as long as the instance; invalidate with `del obj.attr`.
Senior answer includes: staleness is the tax — `freeze_schedule` must manually `del` two caches after changing what they'd return, guarded by `suppress(AttributeError)` for the never-accessed case; every new cached property creates an invalidation obligation, and in Django the instance usually dies with the request, which is what makes the pattern safe *by default*.
Likely follow-ups: "Difference from `functools.lru_cache` on a method?" (lru_cache keys on `self` → keeps instances alive; wrong tool).
Practice drill: find a third cached_property in `event.py` whose staleness could matter mid-request.

## Q4: Why do you see imports inside functions in good codebases?

Round: Python deep-dive.
What it's really testing: import-time vs. call-time execution, circular imports, app-registry constraints.
Repo anchor: [Submission.confirm, models/submission.py L401-L408](../../../src/pretalx/submission/models/submission.py#L401-L408) — `from pretalx.submission.domain.submission import set_submission_state` inside the method, tagged `# noqa: PLC0415`; the lint exemption is *audited* by [tools/check_plc0415_reasons.py](../../../tools/check_plc0415_reasons.py) (justfile `noqa-reasons-check`).
Junior answer sounds like: "To make startup faster."
Mid-level answer adds: it breaks a cycle — models ↔ domain layer import each other; deferring one edge to call time resolves it; also Django models can't import things that need the app registry before it's ready.
Senior answer includes: the repo treats every deferred import as *tech debt requiring a stated reason*, enforced by a custom lint script in CI — turning a code smell into a governed exception is the senior move worth quoting.
Likely follow-ups: "How else can you break an import cycle?" (invert the dependency; extract a shared module; import at the interface layer).
Practice drill: map the actual cycle: who imports whom between `submission.models` and `submission.domain`?

## Q5: Explain Django QuerySet laziness with a concrete bug it causes or prevents.

Round: Django deep-dive.
What it's really testing: when SQL executes, queryset chaining vs. evaluation, N+1s.
Repo anchor: the middleware's subquery annotations ([middleware/event.py L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91)) build one query from several lazy pieces (`Subquery`, `Exists`, `OuterRef`); [available_submission_types_for_submitter, domain/submission.py L635-L670](../../../src/pretalx/submission/domain/submission.py#L635-L670) collects `pks` via `values_list` then refilters — deliberate evaluation points.
Junior answer sounds like: "QuerySets don't run until you loop them."
Mid-level answer adds: chaining builds SQL; evaluation triggers on iteration/len/bool/list; `select_related` (JOIN) vs. `prefetch_related` (second query) for N+1; laziness lets the middleware compose annotations before a single execution.
Senior answer includes: laziness as a *contract* problem — returning querysets across a boundary means the caller controls when (and under which scope/transaction!) SQL runs; under django-scopes, a queryset built inside `scope()` but evaluated outside it raises — laziness interacts with tenancy.
Likely follow-ups: "What does `Exists(OuterRef(…))` compile to?" "When does prefetch break?" (slicing, further filtering).
Practice drill: predict the query count of the middleware block, then explain each.

## Q6: How do you attach the same business rule to both HTML views and a REST API without duplicating it?

Round: Django deep-dive.
What it's really testing: separation of concerns, DRY authorization, framework integration points.
Repo anchor: `rules_permissions` on the model ([models/submission.py L218-L258](../../../src/pretalx/submission/models/submission.py#L218-L258)) consumed by DRF via [ApiPermission._has_permission L62-L72](../../../src/pretalx/api/permissions.py#L62-L72) and by orga views via `permission_required` strings ([orga/views/submission.py L183](../../../src/pretalx/orga/views/submission.py#L183)).
Junior answer sounds like: "Put the check in a helper function and call it in both places."
Mid-level answer adds: object-level permission backends — the `rules` library registers predicates with Django's `has_perm`, so any surface asking `user.has_perm("submission.state_change_submission", obj)` gets one answer.
Senior answer includes: the *residual* duplication that permissions can't solve — queryset narrowing must mirror object checks (list endpoints filter with [submissions_for_user](../../../src/pretalx/orga/views/submission.py#L165-L178) *and* rely on per-object rules) — and how the two drift if untested.
Likely follow-ups: "Perf cost of per-object checks in a list?" (cache: [user.py L193-L203](../../../src/pretalx/person/models/user.py#L193-L203)).
Practice drill: trace `"state_change"` from the Meta table to the view attribute string — where does the `submission.` prefix come from?

## Q7: `transaction.atomic` — what does it actually guarantee, and where does it break?

Round: Django deep-dive.
What it's really testing: transaction scope, on_commit, the async-task race.
Repo anchor: [submit_draft, domain/submission.py L149-L156](../../../src/pretalx/submission/domain/submission.py#L149-L156) (multi-write atomicity) vs. [queue_initial_mails L159-L168](../../../src/pretalx/submission/domain/submission.py#L159-L168) (`on_commit`) vs. the explicit dispatch-after-commit in [send.py L83-L90](../../../src/pretalx/mail/domain/send.py#L83-L90).
Junior answer sounds like: "Everything inside either happens or doesn't."
Mid-level answer adds: atomicity covers *DB writes on that connection only* — Celery enqueues, file writes, and HTTP calls inside the block are not rolled back; hence `transaction.on_commit` for enqueues that read committed rows.
Senior answer includes: the two distinct races (task-before-commit; task-for-rolled-back-write), the crash window between commit and on_commit callback (lost enqueue → this is *why* the mail row exists first: outbox), and nesting semantics (savepoints).
Likely follow-ups: "The wizard wraps the whole request in atomic ([wizard.py L47](../../../src/pretalx/cfp/views/wizard.py#L47)) — costs?" (long transactions, plugin code inside, lock duration).
Practice drill: for each of the three anchors, state what fails if you move the enqueue inside/outside.

## Q8: Django signals — when are they the right tool, and how do you keep them from becoming spooky action?

Round: Django deep-dive.
What it's really testing: observer pattern judgment.
Repo anchor: veto signal [before_submission_state_change, domain/submission.py L219-L225](../../../src/pretalx/submission/domain/submission.py#L219-L225); step contribution [cfp_steps, flow.py L50-L55](../../../src/pretalx/cfp/flow/flow.py#L50-L55).
Junior answer sounds like: "Signals decouple code; use post_save to send emails."
Mid-level answer adds: the classic critique — hidden control flow, ordering issues, and post_save firing mid-transaction; pretalx avoids `post_save` for business logic and instead fires *named domain signals* at explicit points, with `send_robust` so third-party crashes don't break core writes.
Senior answer includes: signals here are a **plugin API contract**, not internal decoupling — first-party code calls functions directly; only extension points get signals; the veto pattern (raise `SubmissionError` to abort) is a designed protocol with an exception-type contract.
Likely follow-ups: "Why send_robust vs send?" "How would you test a veto?"
Practice drill: grep `send_robust` in `src/pretalx` and classify five call sites as veto/contribution/notification.

## Q9: What's a generator good for besides saving memory?

Round: Python deep-dive.
What it's really testing: lazy pipelines, separation of production and formatting.
Repo anchor: [_collect_content_fields, domain/submission.py L560-L601](../../../src/pretalx/submission/domain/submission.py#L560-L601) — yields `(name, value)` pairs consumed by two different formatters (plain/HTML) in [_content_for_mail_placeholder L604-L616](../../../src/pretalx/submission/domain/submission.py#L604-L616).
Junior answer sounds like: "They don't build the whole list in memory."
Mid-level answer adds: they separate *what to produce* from *how to consume* — one producer, multiple renderings; also early-exit iteration and streaming.
Senior answer includes: generators as API design — the caller controls evaluation (ties back to queryset laziness), plus the hazards: single-use exhaustion, exceptions surfacing at consumption time far from the producer.
Likely follow-ups: "generator vs list comp — when is the list *better*?" (multiple passes, len, error locality).
Practice drill: refactor the producer/consumer split in your head to return a list — what got worse?

## Q10: Explain Python's MRO with a real diamond.

Round: Python deep-dive.
What it's really testing: cooperative multiple inheritance, `super()` discipline, metaclasses in passing.
Repo anchor: [PretalxModel, common/models/mixins.py L240-L255](../../../src/pretalx/common/models/mixins.py#L240-L255) — `LogMixin, TimestampedModel, FileCleanupMixin, RulesModelMixin, models.Model` with `RulesModelBase` metaclass; both `FileCleanupMixin.save` ([L186-L208](../../../src/pretalx/common/models/mixins.py#L186-L208)) and `GenerateCode.save` ([mixins.py L335-L354](../../../src/pretalx/common/models/mixins.py#L335-L354), mixed into `Submission` at [models/submission.py L89](../../../src/pretalx/submission/models/submission.py#L89)) chain via `super().save(*args, **kwargs)`.
Junior answer sounds like: "Python looks left to right for methods."
Mid-level answer adds: C3 linearization; every mixin's `save` must call `super().save()` with compatible signatures or the chain silently drops later mixins; `Submission(GenerateCode, PretalxModel)` means code generation wraps file cleanup wraps the real save.
Senior answer includes: the *ordering is behavior* — GenerateCode's retry loop wraps the whole downstream save in `transaction.atomic` ([mixins.py L344-L354](../../../src/pretalx/common/models/mixins.py#L344-L354)), so an IntegrityError in *any* later mixin triggers a code regeneration attempt; and the metaclass requirement (RulesModelBase) is what lets `Meta.rules_permissions` register at class creation.
Likely follow-ups: "Print `Submission.__mro__` — what order?" "What breaks if a mixin forgets `**kwargs`?"
Practice drill: write the MRO of `Submission` on paper, then check in a shell.

## Q11: How would you store money/enums/states in Django — and what did this repo choose for states?

Round: Django deep-dive.
What it's really testing: data modeling with constraints vs. app-level choices.
Repo anchor: [SubmissionStates(models.TextChoices), enums.py L11-L31](../../../src/pretalx/submission/enums.py#L11-L31) with `nonmember` groupings (`accepted_states`) and a state→log-action map; column sized by `get_max_length()` ([models/submission.py L126-L131](../../../src/pretalx/submission/models/submission.py#L126-L131)).
Junior answer sounds like: "Use choices on a CharField."
Mid-level answer adds: TextChoices gives readable DB values (debuggability) at the cost of storage; `choices=` validates only in forms/full_clean, *not* at the DB — a raw update can write garbage; grouping related states as class-level tuples keeps predicates readable.
Senior answer includes: when to add a DB CHECK constraint for states, why the transition *matrix* (not just the value set) is the real invariant, and the `nonmember` trick to keep helper collections off the enum's member list.
Likely follow-ups: "IntegerChoices vs TextChoices tradeoff?" "Where would you enforce legal transitions?"
Practice drill: write the Django `CheckConstraint` for valid state values.

## Q12: A request is slow. Walk me through finding out why, in Django, without guessing.

Round: Django deep-dive / debugging.
What it's really testing: measurement-first discipline.
Repo anchor: the repo's own mitigations show where bodies are buried — middleware pre-annotation ([event.py L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91)), `with_sorted_speakers()` prefetch ([models/submission.py L46-L52](../../../src/pretalx/submission/models/submission.py#L46-L52)), heavy `select_related` in the orga list ([orga/views/submission.py L165-L178](../../../src/pretalx/orga/views/submission.py#L165-L178)).
Junior answer sounds like: "Add select_related everywhere."
Mid-level answer adds: reproduce → measure (django-debug-toolbar / `connection.queries` / `assertNumQueries`) → classify (query count vs. single slow query vs. Python time) → fix the class, not the symptom.
Senior answer includes: query-count *regression tests* (the conftest pre-initializes GlobalSettings precisely to stabilize query-count assertions — [conftest.py L63-L68](../../../src/tests/conftest.py#L63-L68)), and the ceiling: when ORM shaping loses to a denormalized read model or static export.
Likely follow-ups: "How do you catch N+1 in CI?" — point at that conftest fixture as evidence this repo does query-count testing.
Practice drill: narrate the full diagnosis for "orga submission list is slow with 2,000 proposals."

## Q13: `ScopedManager` raises if no scope is active. Why is crashing *good* design?

Round: Python/Django deep-dive / security.
What it's really testing: fail-closed vs. fail-open thinking.
Repo anchor: [ScopedManager on Submission L209-L210](../../../src/pretalx/submission/models/submission.py#L209-L210); the deliberate escape hatches ([mail/tasks.py L71](../../../src/pretalx/mail/tasks.py#L71); [conftest scope hooks L46-L60](../../../src/tests/conftest.py#L46-L60)).
Junior answer sounds like: "So you don't forget to filter."
Mid-level answer adds: the failure-mode inversion — forgetting the tenant filter becomes a loud exception in the first test run instead of a silent cross-tenant leak in production; the cost is explicit `scopes_disabled()` in legitimately cross-tenant code.
Senior answer includes: this is a general principle — make the dangerous default impossible, make the exception auditable (grep `scopes_disabled` = your audit list); compare to Postgres RLS (enforcement below the app) and to "just be careful" (enforcement nowhere).
Likely follow-ups: "Where must scoping be disabled and why?" (workers, cross-event dashboards, fixture setup).
Practice drill: 90 seconds aloud: "How do you make tenant isolation the default rather than a convention?"

## Q14: How do you safely handle user file uploads and their lifecycle?

Round: Python/Django deep-dive.
What it's really testing: storage semantics, orphaned files, transaction-file coupling.
Repo anchor: [FileCleanupMixin, mixins.py L160-L237](../../../src/pretalx/common/models/mixins.py#L160-L237) — old files scheduled for deletion via Celery `on_commit` with `countdown=10`; hashed upload paths ([submission_image_path, models/submission.py L38-L43](../../../src/pretalx/submission/models/submission.py#L38-L43)).
Junior answer sounds like: "Save it to /media and store the path."
Mid-level answer adds: files are outside the transaction — deleting eagerly on save means a rollback leaves a dangling row pointing at a deleted file; hence delete only after commit, via a task, with a grace delay.
Senior answer includes: the remaining gaps (crash between commit and task = orphaned file → needs a periodic sweep; task races a re-save within the 10s window), plus validation concerns (content-type sniffing, image re-encoding — [common/image.py](../../../src/pretalx/common/image.py)) and why upload paths are hashed (unguessable URLs as a soft authz layer — and its limits).
Likely follow-ups: "Why `countdown=10`?" "What if storage is S3?"
Practice drill: enumerate the three crash windows in save-with-file-replacement and their consequences.

---

Cross-links: [02-frontend-framework-questions.md](02-frontend-framework-questions.md), [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md), rubric in [../09-reference/learning-rubrics.md](../09-reference/learning-rubrics.md).
