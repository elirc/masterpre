# Django (and Celery/DRF) Mental Models

The framework as machinery you can predict, not incant. Each model: how it works → where pretalx uses it well → sharp edges → drill.

## 1. The request lifecycle — middleware is an onion

WSGI server → middleware stack (each wraps the next) → URL resolution → view → response back through the onion. pretalx's [EventPermissionMiddleware](../../../src/pretalx/common/middleware/event.py#L53-L142) is the perfect specimen: it resolves the URL *itself* (before Django's dispatcher does — a deliberate double-resolution cost), attaches `request.event` with performance annotations, activates the tenancy scope *around* `self.get_response(request)` — meaning **every inner middleware, the view, and template rendering all run inside the scope** — and post-processes CORS headers on the way out.

Sharp edges: middleware ordering in settings is a dependency graph nobody drew (security middleware wants to be outside; scope must wrap views); code in middleware runs for *every* route including 404s.

Drill: list what `request` carries by the time a cfp view runs (`event`, `organiser?`, `access_code?` — set by the view, `LANGUAGE_CODE`, `timezone`, `uses_custom_domain`) and who set each.

## 2. The ORM — a query *compiler* you feed lazily

QuerySets are immutable descriptions; each `.filter()` returns a new one; SQL executes at iteration/len/bool. Master the composition tools the repo leans on:
- `Subquery`/`OuterRef`/`Exists` to fold N queries into annotations — [middleware L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91).
- `select_related` (JOIN, to-one) vs `prefetch_related` (2nd query, to-many) — contrast [orga list view](../../../src/pretalx/orga/views/submission.py#L165-L178) with [with_sorted_speakers](../../../src/pretalx/submission/models/submission.py#L46-L52) (a `Prefetch` built in the domain-queries layer).
- Q-object algebra for business rules in SQL — [available_tracks_for_submitter](../../../src/pretalx/submission/domain/submission.py#L619-L632), [active_resources](../../../src/pretalx/submission/models/submission.py#L572-L583).
- Managers as policy: default-manager filtering ([drafts hidden](../../../src/pretalx/submission/models/submission.py#L55-L57)), `ScopedManager` tenancy.
- `update_fields` for narrow writes ([set_submission_state L227-L238](../../../src/pretalx/submission/domain/submission.py#L227-L238)) — fewer race windows, clearer intent, and `auto_now` fields *don't* update unless listed.
- `bulk_create`/`bulk_update` skip `save()`/signals — fine for [slot copies](../../../src/pretalx/schedule/domain/release.py#L67-L71), wrong for anything with save-side logic (FileCleanup!).

Sharp edge that *will* bite you here: `.delete()` on a queryset skips per-instance `delete()` — which is why [delete_submission](../../../src/pretalx/submission/domain/submission.py#L106-L135) loops answers/resources one by one (file cleanup lives in instance delete). Read that docstring until it hurts.

Drill: predict the SQL query count for `create_submission` with 2 speakers and 3 tags. Then instrument in a test and compare.

## 3. Transactions — atomic blocks, savepoints, on_commit

`atomic()` = transaction or savepoint (when nested). Three repo idioms form the complete playbook: whole-operation atomicity ([submit_draft](../../../src/pretalx/submission/domain/submission.py#L149-L156)), enqueue-after-commit via `on_commit` ([queue_initial_mails](../../../src/pretalx/submission/domain/submission.py#L159-L168)), and claim-state-then-dispatch-outside ([send_draft](../../../src/pretalx/mail/domain/send.py#L68-L90)). Plus the exotic: [rolledback_transaction](../../../src/pretalx/common/models/transaction.py#L9-L32) for previews.

Sharp edges: `ATOMIC_REQUESTS`-style whole-request transactions (the wizard does this per-view — [wizard.py L47](../../../src/pretalx/cfp/views/wizard.py#L47)) hold locks for the request duration; signals fired inside atomic blocks run *inside* the transaction (veto signals rely on this; notification listeners doing HTTP calls inside would be a bug).

## 4. Forms and validation layers

Django's triad — field validation → `clean_<field>` → `clean()` — then model `full_clean()` *only if called*. pretalx layers: form/serializer validation (per surface) → domain guards (ValueError/SubmissionError in [release.py L39-L46](../../../src/pretalx/schedule/domain/release.py#L39-L46)) → model `clean()` for cross-field normalization ([Submission.clean locale fallback](../../../src/pretalx/submission/models/submission.py#L380-L387)) → DB constraints (unique, PROTECT). Know which layer *owns* which rule: UX rules in forms; invariants in domain/DB. Full map in [03-architecture/03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md).

Sharp edge: `Model.save()` does **not** run validators or `clean()` — a serializer or shell write bypasses form rules entirely. That's why the locale fallback lives on the model.

## 5. Signals — three species

(1) Django lifecycle signals (`post_save` …): pretalx mostly avoids them for business logic. (2) Domain signals as plugin API ([submission_state_change](../../../src/pretalx/submission/domain/submission.py#L256-L261)). (3) Registration signals collecting contributions ([cfp_steps](../../../src/pretalx/cfp/flow/flow.py#L50-L55), [activitylog_display](../../../src/pretalx/common/models/log.py#L62-L72)). Always `send_robust` at plugin boundaries. If you're connecting a receiver to your *own* app's model saves, stop and call a function instead.

## 6. Celery — semantics, not magic

A task call site serializes **arguments** (pass pks, never instances), a broker stores the message, a worker imports your module and executes. Delivery is at-least-once ⇒ tasks must be idempotent or their damage acceptable. The repo's discipline: `bind=True` for retry access, explicit names (`pretalx.mail.send_draft` — survive module moves), `ignore_result=True` where nobody reads results, scope re-establishment inside the task ([mail/tasks.py L180-L186](../../../src/pretalx/mail/tasks.py#L180-L186)), and compatibility shims for in-flight tasks across deploys ([mail_send_task L89-L108](../../../src/pretalx/mail/tasks.py#L89-L108)) — that shim is a masterclass in *deploy-time thinking*: old web code may enqueue under old names while new workers run.

Sharp edges: eager mode in dev ([settings.py L187-L194](../../../src/pretalx/settings.py#L187-L194)) hides serialization errors and races; `countdown` is best-effort scheduling, not a guarantee.

## 7. DRF — serializers are contracts, viewsets are routers

Serializer classes define the public shape (three families here: public/orga/legacy — [api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py), [legacy.py](../../../src/pretalx/api/serializers/legacy.py)); viewsets bind queryset+serializer+permissions; custom `@action`s host lifecycle verbs calling domain functions ([api/views/submission.py](../../../src/pretalx/api/views/submission.py)). Permission classes run twice on detail routes (with/without object — [ApiPermission's early-out comment](../../../src/pretalx/api/permissions.py#L57-L60)).

## Interview angle

1. "Trace a Django request from socket to template" → use the onion + scope story ([Q13](../08-interview-prep/01-python-django-deep-dive.md)).
2. "select_related vs prefetch_related" → [Q5](../08-interview-prep/01-python-django-deep-dive.md) — answer with the orga-list anchors, not definitions.
3. "What are Django signals good and bad for?" → [Q8](../08-interview-prep/01-python-django-deep-dive.md).
4. "How do transactions interact with Celery?" → [Q7](../08-interview-prep/01-python-django-deep-dive.md) — the three idioms above *are* the answer.
5. "Why must Celery tasks be idempotent?" → at-least-once + the reaper/resend story ([03-architecture/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)).

Drill (predict-and-verify): does `submission.tags.set(tags)` in `create_submission` fire any signal a plugin could hear? Find the answer in Django's m2m_changed docs and grep the repo for `m2m_changed`. Basic: finds the signal name. Solid: correct yes/no with evidence. Strong: states the plugin-API consequence either way.
