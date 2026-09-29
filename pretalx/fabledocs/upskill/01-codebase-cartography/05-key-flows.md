# Key Flows

Six end-to-end traces through pretalx. Every other module reuses these; learn them here once. Each trace pairs the repo's concrete path with the transferable pattern it demonstrates.

Vocabulary used below: an **invariant** is a condition the code promises is always true (e.g. "released schedules never change"); a **boundary** is a line where responsibility changes owner (e.g. view vs. domain layer); **idempotency** means running an operation twice has the same effect as once.

---

## Flow 1: A speaker submits a talk (UI → wizard → domain → DB)

Why this flow matters: it is the product's front door, and it demonstrates a multi-step form wizard, plugin extension points, draft semantics, and side-effect sequencing — all classic interview material.

Open these files first:
- [cfp/views/wizard.py](../../../src/pretalx/cfp/views/wizard.py#L46-L103) — the wizard dispatcher
- [cfp/flow/flow.py](../../../src/pretalx/cfp/flow/flow.py#L45-L65) — how steps are assembled
- [submission/domain/submission.py](../../../src/pretalx/submission/domain/submission.py#L36-L103) — `create_submission`

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | cfp view | [wizard.py L20-34](../../../src/pretalx/cfp/views/wizard.py#L20-L34) | `SubmitStartView` mints a random `tmpid`, redirects to first step | session key per draft-in-progress | tmpid collisions are 6 chars — acceptable, session-scoped |
| 2 | cfp view | [wizard.py L47-L61](../../../src/pretalx/cfp/views/wizard.py#L47-L61) | `dispatch` (whole request in `@transaction.atomic`); access code looked up `iexact`, validated; CfP-closed check | `request.access_code` or None | closed CfP + valid access code still allows entry |
| 3 | flow | [flow.py L45-L65](../../../src/pretalx/cfp/flow/flow.py#L45-L65) | `CfPFlow` builds steps: defaults + plugin steps via `cfp_steps` signal, sorted by priority, linked list | `steps_dict` OrderedDict | a plugin exception is logged and skipped (`send_robust`) |
| 4 | cfp view | [wizard.py L62-L71](../../../src/pretalx/cfp/views/wizard.py#L62-L71) | Walks steps; marks earlier steps `is_before`; 404 if URL points at an already-passed step | per-step form data in session | step completion is re-checked from session, not trusted from URL |
| 5 | cfp view | [wizard.py L105-L124](../../../src/pretalx/cfp/views/wizard.py#L105-L124) | `done()`: re-validates *every* applicable step; redirects back to first incomplete; then calls each step's `done()`, user step first | forms → model fields | user step must run first: later steps need `request.user` |
| 6 | domain | [submission.py L36-L103](../../../src/pretalx/submission/domain/submission.py#L36-L103) | `create_submission`: save, slots reconciled, tags, speakers, `.create` audit log, image processing task, access-code redemption, invitations | `Submission` row + M2Ms | draft nuances — see below |
| 7 | domain | [submission.py L159-L168](../../../src/pretalx/submission/domain/submission.py#L159-L168) | speaker acknowledgment mail queued via `transaction.on_commit`, Celery `countdown=60` | Celery message | mail lost if broker down at commit time (fire-and-forget) |

Validation and authorization: form validation lives in each step's form ([cfp/flow/steps.py](../../../src/pretalx/cfp/flow/steps.py)); the CfP-open/access-code gate is in the view ([wizard.py L57-L61](../../../src/pretalx/cfp/views/wizard.py#L57-L61)); track/type availability is a domain query ([available_tracks_for_submitter](../../../src/pretalx/submission/domain/submission.py#L619-L632)) so the form can't offer what the speaker may not pick.

Persistence and side effects: DRAFT proposals deliberately *defer* three side effects until real submission — access-code redemption, the `.create` audit log (silently dropped by [`Submission.log_action`](../../../src/pretalx/submission/models/submission.py#L628-L630) while DRAFT), and speaker invitations (parked in `draft_additional_speakers`, [L171-L190](../../../src/pretalx/submission/domain/submission.py#L171-L190)). `submit_draft` ([L138-L156](../../../src/pretalx/submission/domain/submission.py#L138-L156)) replays all three inside one transaction.

Tests that cover it: `src/tests/cfp/flow/` (test_flow.py, test_steps.py), `src/tests/cfp/views/e2e/`, `src/tests/submission/domain/test_submission.py`.

What juniors usually miss: the wizard's whole `dispatch` is one DB transaction (L47) — a form error rolls everything back; and drafts are invisible through the default manager ([SubmissionManager](../../../src/pretalx/submission/models/submission.py#L55-L57)).

What seniors notice: the 60-second mail delay is a cheap undo window; `transaction.on_commit` prevents the classic "worker reads row before commit" race; plugin steps run arbitrary third-party code inside the request transaction — a slow plugin step holds a DB transaction open (possible risk, not confirmed as a problem in practice).

Interview angle: "Design a multi-step form" and "how do you sequence side effects with DB transactions" both fall out of this flow. Mid answer: name `transaction.on_commit`. Senior answer: also name the failure mode (broker down at commit = silent mail loss) and the compensation (the mail also exists as an outbox row — Flow 4).

Drill: draw the state of the DB after a speaker saves a draft, then submits it. Which rows/fields differ? Self-grade — Basic: draft flag flips. Solid: names deferred access-code redemption and invitation parking. Strong: also names the replayed `.create` log entry and why the audit trail would otherwise show drafts the orga should never see.

---

## Flow 2: An organiser accepts a proposal (state machine + side effects)

Why this flow matters: it is the cleanest state-machine example in the repo and the best "walk me through a non-trivial business operation" interview story: one function owns the transition, everything else is orchestration.

Open these files first:
- [orga/views/submission.py L181-L240](../../../src/pretalx/orga/views/submission.py#L181-L240) — `SubmissionStateChange` view
- [submission/domain/submission.py L193-L261](../../../src/pretalx/submission/domain/submission.py#L193-L261) — `set_submission_state`
- [submission/enums.py L11-L31](../../../src/pretalx/submission/enums.py#L11-L31) — states and log actions

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | orga view | [submission.py L181-L212](../../../src/pretalx/orga/views/submission.py#L181-L212) | URL name (`….accept`) picks target state from `TARGETS`; permission `submission.state_change_submission` checked declaratively | action string → `SubmissionStates` | — |
| 2 | orga view | [submission.py L217-L230](../../../src/pretalx/orga/views/submission.py#L217-L230) | `form_valid` under `@transaction.atomic`; no-op guard with "somebody else was faster" message | — | lost-update guard is *message-level*, not a DB lock (possible risk: two different targets can still race) |
| 3 | domain | [submission.py L215-L225](../../../src/pretalx/submission/domain/submission.py#L215-L225) | `before_submission_state_change` veto signal — a plugin raising `SubmissionError` aborts | signal responses | plugin becomes part of the write path |
| 4 | domain | [submission.py L227-L239](../../../src/pretalx/submission/domain/submission.py#L227-L239) | state + `pending_state=None` persisted with `update_fields`; `is_featured` cleared on reject/cancel/withdraw | 2-3 columns | `update_fields` keeps writes narrow |
| 5 | domain | [submission.py L264-L297](../../../src/pretalx/submission/domain/submission.py#L264-L297) | `update_talk_slots`: WIP slots created/deleted to match `slot_count`; visibility = CONFIRMED | `TalkSlot` rows | slots only touch the WIP schedule — released versions are immutable |
| 6 | domain | [submission.py L241-L254](../../../src/pretalx/submission/domain/submission.py#L241-L254) | audit log with `previous` state; accept/reject queues the decision mail (un-confirm skips it) | `ActivityLog` + `QueuedMail` DRAFT | decision mails go to the outbox, not straight out — human review step |
| 7 | domain | [submission.py L256-L261](../../../src/pretalx/submission/domain/submission.py#L256-L261) | `submission_state_change` signal for plugins/receivers | — | `send_robust`: listener errors don't break the transition |

Validation and authorization: the view's `permission_required` resolves through `rules_permissions["state_change"]` → [`orga_or_reviewer_can_change_submission`](../../../src/pretalx/submission/rules.py#L48-L50) — reviewers may change state only when the active review phase allows it ([reviewer_can_change_submissions](../../../src/pretalx/submission/rules.py#L20-L25)).

Persistence and side effects: note the **pending state** variant: an orga can stage decisions (`set_pending_state`, [L376-L384](../../../src/pretalx/submission/domain/submission.py#L376-L384)) and apply them later in bulk ([apply_pending_state](../../../src/pretalx/submission/domain/submission.py#L387-L401)) — decisions become visible to speakers only when applied, an intentional consistency choice (decide-in-private, announce-at-once).

Tests that cover it: `src/tests/submission/domain/test_submission.py`, `src/tests/submission/test_rules.py`, orga view tests under `src/tests/orga/`.

What juniors usually miss: `accept()` on the model is a thin shim ([models/submission.py L410-L417](../../../src/pretalx/submission/models/submission.py#L410-L417)) — the real logic is in the domain module; and same-state transitions short-circuit ([L210-L212](../../../src/pretalx/submission/domain/submission.py#L210-L212)).

What seniors notice: the invariant "all state changes flow through `set_submission_state`" is documented on the model docstring ([L89-L95](../../../src/pretalx/submission/models/submission.py#L89-L95)) but enforced only by convention — a raw `.save()` can violate it (see risk register). The veto signal deliberately *skips* initial draft/submit transitions so plugins can't block speakers.

Interview angle: "How would you implement a state machine in a CRUD app?" Mid answer: enum + single transition function + side effects inside. Senior answer: veto hooks, pending/staged states, what's transactional vs. post-commit, and how you prevent bypass (DB constraint? model save override? code review convention?).

Drill: list every side effect of REJECTED → ACCEPTED and of ACCEPTED → CONFIRMED. Self-grade — Basic: state field changes. Solid: slots, log, mail differences between the two. Strong: notices REJECTED → ACCEPTED sends a *new* decision mail while CONFIRMED → ACCEPTED does not ([L249-L254](../../../src/pretalx/submission/domain/submission.py#L249-L254)), and can say why.

---

## Flow 3: Releasing a schedule version (immutable snapshots)

Why this flow matters: versioned, immutable releases with a mutable working copy is a senior-level data-modeling pattern (think git commits, or blue/green config). This is the repo's most interview-worthy design.

Open these files first:
- [schedule/domain/release.py L36-L89](../../../src/pretalx/schedule/domain/release.py#L36-L89) — `freeze_schedule`
- [schedule/models/schedule.py L26-L44](../../../src/pretalx/schedule/models/schedule.py#L26-L44) — `version`/`published` fields
- [event/models/event.py L583-L612](../../../src/pretalx/event/models/event.py#L583-L612) — `wip_schedule` / `current_schedule`

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | domain | [release.py L39-L46](../../../src/pretalx/schedule/domain/release.py#L39-L46) | guards: reserved names (`wip`, `latest`), already-versioned, empty name | — | name is a free string; uniqueness per event enforced elsewhere (*investigate*: DB constraint?) |
| 2 | domain | [release.py L48-L57](../../../src/pretalx/schedule/domain/release.py#L48-L57) | in one transaction: stamp `version`+`published`, **create the new WIP first** ("dodge race conditions on event.wip_schedule"), audit log | new `Schedule` row | `wip_schedule` is `get_or_create(version__isnull=True)` — ordering matters |
| 3 | domain | [release.py L59-L65](../../../src/pretalx/schedule/domain/release.py#L59-L65) | visibility invariant: everything hidden, then CONFIRMED talks + breaks with a start time made visible | `is_visible` flags | unconfirmed-but-accepted talks silently drop off the public schedule |
| 4 | domain | [release.py L67-L74](../../../src/pretalx/schedule/domain/release.py#L67-L74) | every slot copied into the new WIP via `bulk_create`; blockers deleted from the released version | N `TalkSlot` rows | bulk_create skips model `save()`/signals — fine here, slots are plain |
| 5 | domain | [release.py L76-L78](../../../src/pretalx/schedule/domain/release.py#L76-L78) | speaker notifications generated **after** the transaction, from a re-fetched schedule | `QueuedMail` drafts | crash between commit and notify = released but un-notified (manual recovery) |
| 6 | domain | [release.py L80-L87](../../../src/pretalx/schedule/domain/release.py#L80-L87) | cached properties invalidated, `schedule_release` plugin signal, unreleased-changes flag reset | — | `del` on `cached_property` under `suppress(AttributeError)` — easy to forget for new caches |

Validation and authorization: release is orga-only via schedule rules ([schedule/models/schedule.py](../../../src/pretalx/schedule/models/schedule.py) Meta / [orga/views/schedule.py](../../../src/pretalx/orga/views/schedule.py)); version-name guards are `ValueError`s in the domain function — the form layer translates them.

Persistence and side effects: the **invariant** to remember: `version IS NULL` ⇔ this is the (single) WIP schedule; `published IS NOT NULL` ⇔ immutable snapshot. `event.wip_schedule` even self-heals duplicate WIPs ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) — evidence the invariant was violated in production at least once ("No idea how this happens").

Tests that cover it: `src/tests/schedule/domain/` (release tests), `src/tests/schedule/models/`.

What juniors usually miss: the current public schedule is *computed* (newest `published`), not a foreign key — [event.py L603-L612](../../../src/pretalx/event/models/event.py#L603-L612) — and the middleware pre-computes it per request with a subquery annotation ([middleware/event.py L69-L78](../../../src/pretalx/common/middleware/event.py#L69-L78)).

What seniors notice: `unfreeze_schedule` ([release.py L92-L120](../../../src/pretalx/schedule/domain/release.py#L92-L120)) implements rollback as "copy old version's slots into a fresh WIP," preserving history — rollback creates new state rather than mutating old, the same philosophy as `git revert`.

Interview angle: "Design schedule/config versioning with drafts and publish." Junior: add a `published` boolean. Mid: snapshot tables, WIP copy, visibility rules. Senior: race on concurrent releases, cache invalidation, notification diffing between versions ([schedule/domain/changes.py](../../../src/pretalx/schedule/domain/changes.py) computes them).

Drill: without reading further, predict how "what changed between v1 and v2" must be computed, then read [changes.py](../../../src/pretalx/schedule/domain/changes.py) and grade yourself. Basic: compare slots by talk. Solid: new/canceled/moved categories keyed by submission. Strong: also handles breaks and multi-slot talks.

---

## Flow 4: Sending event email (outbox + Celery + retries)

Why this flow matters: it is a production-quality **reliable async** design — persistent outbox rows, a state machine (DRAFT → SENDING → SENT, failure back to DRAFT), classified retries with exponential backoff, and a stale-row reaper. This one flow answers half of all "how do you make background jobs reliable" interview questions.

Open these files first:
- [mail/domain/send.py L53-L99](../../../src/pretalx/mail/domain/send.py#L53-L99) — `send_draft`
- [mail/tasks.py L27-L86](../../../src/pretalx/mail/tasks.py#L27-L86) — `retryable_smtp` + `task_send_draft`
- [mail/domain/queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175) — the stale reaper

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | domain | [queue.py L24-L46](../../../src/pretalx/mail/domain/queue.py#L24-L46) | `save_draft` persists a rendered `QueuedMail` as DRAFT with recipient M2Ms | outbox row | drafts wait for an organiser action — human-in-the-loop by design |
| 2 | domain | [send.py L61-L64](../../../src/pretalx/mail/domain/send.py#L61-L64) | double-send guard: SENT/SENDING raises `ValidationError` | — | guard is read-then-write, not a DB-level lock (*possible risk*: race between two orga clicks) |
| 3 | domain | [send.py L68-L81](../../../src/pretalx/mail/domain/send.py#L68-L81) | in a transaction: `queuedmail_pre_send` signal (a plugin may deliver itself), else state → SENDING, errors cleared | row state | pre-send hook lets plugins replace delivery |
| 4 | domain | [send.py L83-L90](../../../src/pretalx/mail/domain/send.py#L83-L90) | Celery dispatch **outside** the atomic block — their comment: "so the worker observes the SENDING row instead of racing the commit. Do not move this back inside." | broker message | broker down → `mark_failed`, row returns to DRAFT with error data |
| 5 | worker | [tasks.py L58-L86](../../../src/pretalx/mail/tasks.py#L58-L86) | `task_send_draft` loads the row (`scopes_disabled` — no request scope in a worker), delivers via SMTP | SMTP session | missing row logged, not retried |
| 6 | worker | [tasks.py L24-L55](../../../src/pretalx/mail/tasks.py#L24-L55) | `retryable_smtp`: retryable SMTP codes (421, 452, …) → `task.retry` with `countdown=2**(retries*2)`, max 5; anything else → raise → `mark_failed` | — | retry budget exhaustion falls through to failure — no dead-letter queue, but the row *is* the dead letter |
| 7 | model | [queued_mail.py L177-L190](../../../src/pretalx/mail/models/queued_mail.py#L177-L190) | `mark_sent` / `mark_failed(exception)` — failure returns the row to DRAFT with `error_data` for the orga to see and resend | row state | failure is *visible in the UI*, the key observability choice |
| 8 | cron/worker | [queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175) | `expire_stale_queued_mails`: rows stuck in SENDING > 1h reset to DRAFT with a timeout error | bulk UPDATE | reconciliation for the "worker died mid-send" gap |

Validation and authorization: outbox access is orga-gated in [orga/views/mails.py](../../../src/pretalx/orga/views/mails.py); rendering failures in bulk sends are counted and skipped ([bulk_create_drafts, queue.py L49-L114](../../../src/pretalx/mail/domain/queue.py#L49-L114)) rather than aborting the batch.

Persistence and side effects: contrast the three send paths — `send_draft` (persisted, logged, signalled), `send_transient` ([send.py L102-L144](../../../src/pretalx/mail/domain/send.py#L102-L144): no row, best-effort), and `send_system_mail` ([send.py L147-L181](../../../src/pretalx/mail/domain/send.py#L147-L181): always pinned to the *global* SMTP backend so a broken event SMTP can't block password resets). Choosing the right path per mail class is an **ownership** decision: who must be able to see/retry this mail later?

Tests that cover it: `src/tests/mail/test_tasks.py`, `src/tests/mail/test_smtp.py`, `src/tests/mail/domain/`.

What juniors usually miss: `mark_failed` goes back to **DRAFT**, not a FAILED terminal state — failed mail is automatically editable/resendable.

What seniors notice: the dispatch-outside-transaction comment is load-bearing; `bulk_create_drafts` dedupes identical `(user, subject, text)` triples ([queue.py L104-L107](../../../src/pretalx/mail/domain/queue.py#L104-L107)) so a speaker with three accepted talks gets one mail; **idempotency** of the reaper comes from the state filter in its UPDATE.

Interview angle: "Design reliable email sending." Junior: call SMTP in the request. Mid: queue + worker + retries. Senior: outbox rows as source of truth, state machine with reconciliation, retry classification, per-tenant vs. global backends, and what the human sees when it fails.

Drill: the worker crashes after SMTP accepted the message but before `mark_sent` commits. What happens? Basic: row stuck in SENDING. Solid: reaper resets to DRAFT after 1h → orga may resend → **duplicate email** (at-least-once delivery). Strong: proposes exactly-once mitigation (Message-ID dedup, or accept duplicates as the correct tradeoff for mail).

---

## Flow 5: Multi-tenancy and authorization (the security boundary)

Why this flow matters: every request crosses it. Four independent layers keep one event's data invisible to another event's users — understanding where each layer lives (and what happens if one is missing) is the highest-value security lesson in this repo.

Open these files first:
- [common/middleware/event.py L53-L142](../../../src/pretalx/common/middleware/event.py#L53-L142) — event resolution + `scope()`
- [submission/models/submission.py L209-L210, L218-L258](../../../src/pretalx/submission/models/submission.py#L209-L258) — `ScopedManager` + `rules_permissions`
- [api/permissions.py L18-L72](../../../src/pretalx/api/permissions.py#L18-L72) — the DRF permission stack

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | middleware | [event.py L62-L94](../../../src/pretalx/common/middleware/event.py#L62-L94) | event slug from URL → `request.event` (with performance annotations), inside `scopes_disabled()` | `Event` instance | slug lookup is `iexact` |
| 2 | middleware | [event.py L134-L138](../../../src/pretalx/common/middleware/event.py#L134-L138) | the rest of the request runs inside `scope(event=event)` | thread-local scope | **isolation layer 1**: `ScopedManager` querysets auto-filter to this event; unscoped access *raises* instead of leaking |
| 3 | model | [submission.py L209-L210](../../../src/pretalx/submission/models/submission.py#L209-L210) | `objects = ScopedManager(event="event")` | — | a model with a plain `models.Manager` would silently bypass layer 1 |
| 4 | rules | [submission/rules.py L37-L44](../../../src/pretalx/submission/rules.py#L37-L44) | **isolation layer 2**: object-level predicates — `orga_can_change_submissions` checks team permissions *for that event* | boolean per (user, obj) | predicates read `obj.event` — wrong obj type = silent False |
| 5 | teams | [person/models/user.py L316-L351](../../../src/pretalx/person/models/user.py#L316-L351) | permissions come from `Team` membership per organiser/event, cached per request | permission set | **layer 3**: team model is the ownership source of truth |
| 6 | API | [api/permissions.py L36-L55](../../../src/pretalx/api/permissions.py#L36-L55) | **layer 4** (API only): token must include the event; endpoint+method permission on the token; reviewers who may not see speaker names are refused entirely (anonymisation guard) | token scopes | the `?expand=` leak rationale is written in the comment — read it |
| 7 | view | e.g. [orga/views/submission.py L165-L178](../../../src/pretalx/orga/views/submission.py#L165-L178) | querysets additionally narrowed per user (`submissions_for_user`, reviewer track limits) | queryset | belt-and-suspenders: queryset narrowing *and* object checks |

Validation and authorization: **authentication** (who are you — session or [API token](../../../src/pretalx/api/auth.py)) is separate from **authorization** (what may you do — rules + teams). The rules predicates compose with `|` and `&` ([submission/models/submission.py L218-L258](../../../src/pretalx/submission/models/submission.py#L218-L258)) into a readable permission table on the model itself.

Persistence and side effects: none — this flow is pure gatekeeping; but note `scopes_disabled()` appears wherever code legitimately crosses events (workers: [mail/tasks.py L71](../../../src/pretalx/mail/tasks.py#L71); middleware bootstrap: [event.py L64](../../../src/pretalx/common/middleware/event.py#L64)). Every `scopes_disabled()` is a hole deliberately cut in the fence — grep for it and you have the audit list.

Tests that cover it: `src/tests/submission/test_rules.py`, `src/tests/api/test_permissions.py`, the conftest scope hooks ([conftest.py L38-L60](../../../src/tests/conftest.py#L38-L60)).

What juniors usually miss: django-scopes makes forgetting the tenant filter a *crash* (fail-closed) instead of a data leak (fail-open) — that inversion is the entire point of the library.

What seniors notice: `has_reviewer_access` ([rules.py L147-L162](../../../src/pretalx/submission/rules.py#L147-L162)) encodes track-limited reviewing and assignment-based visibility — the subtlest predicate; and the API layer's anonymisation guard shows a **contract**: expansion parameters must never widen what a role can see.

Interview angle: "How do you implement multi-tenancy?" Junior: add a `tenant_id` column and filter. Mid: enforce it centrally (middleware + scoped managers), fail closed. Senior: also object-level authz, token scoping, the places you must *disable* scoping (workers, cross-event admin), and how tests keep you honest.

Drill: find three `scopes_disabled()` call sites and justify each. Basic: finds them. Solid: correct justification (worker has no request; middleware runs pre-scope). Strong: identifies which one would be dangerous if the code inside grew (e.g. a worker iterating all events while writing).

---

## Flow 6: Reading submissions through the API (DRF + versioning)

Why this flow matters: it demonstrates a mature REST surface — viewsets with per-action serializers, filter classes, expansion (`?expand=speakers`), schema-first documentation, API versioning with legacy serializers, and rate-limit-free read paths for the public schedule.

Open these files first:
- [api/views/submission.py L85-L150](../../../src/pretalx/api/views/submission.py#L85-L150) — the viewset + OpenAPI decorators
- [api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py) — orga vs. public serializers
- [api/versions.py](../../../src/pretalx/api/versions.py) + [api/serializers/legacy.py](../../../src/pretalx/api/serializers/legacy.py) — versioning

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | middleware | [event.py L111-L115](../../../src/pretalx/common/middleware/event.py#L111-L115) | `/api/` paths are CORS-exempt; scope still applies | — | — |
| 2 | auth | [api/auth.py L10-L25](../../../src/pretalx/api/auth.py#L10-L25) | token auth (`UserTokenAuthentication`); only `.active()` tokens resolve | `UserApiToken` | token expiry enforced by the `.active()` queryset |
| 3 | permission | [api/permissions.py L28-L72](../../../src/pretalx/api/permissions.py#L28-L72) | token-event membership → endpoint permission → object permission via `rules` | — | see Flow 5 |
| 4 | view | [api/views/submission.py](../../../src/pretalx/api/views/submission.py) | queryset built per role (`submissions_for_user`); filterset `SubmissionFilter`; `?expand=` prefetches | paginated JSON | expansion lists are whitelisted in the schema decorators |
| 5 | serializer | [api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py) | public vs. orga vs. reviewer serializers expose different fields | JSON contract | field exposure *is* the security review surface |
| 6 | versioning | [api/versions.py](../../../src/pretalx/api/versions.py), [serializers/legacy.py](../../../src/pretalx/api/serializers/legacy.py) | LEGACY version selects old serializer shapes | — | dual maintenance until legacy removal |

Validation and authorization: writes go through the same viewset with serializer validation, then call **domain functions**, not model saves — e.g. state actions call `set_submission_state` and translate `SubmissionError` ([api/views/submission.py L46-L61 imports](../../../src/pretalx/api/views/submission.py#L46-L61)). The API and the HTML views share one domain layer — that is the **boundary** paying rent.

Persistence and side effects: identical to Flows 1-2 because the domain layer is shared. An API accept sends the same decision mail a UI accept does.

Tests that cover it: `src/tests/api/views/integration/test_submission.py`, `src/tests/api/views/unit/test_submission.py`, serializer tests in `src/tests/api/serializers/`.

What juniors usually miss: there are *three* serializer families (public/orga/legacy) — adding a field means deciding who sees it in each; API-created submissions skip notification mails by documented design ([create docstring, api/views/submission.py L119-L124](../../../src/pretalx/api/views/submission.py#L119-L124)).

What seniors notice: `?expand=` is a controlled N+1 valve — expansion is whitelisted per endpoint, so clients can't force unbounded joins; the OpenAPI schema is generated from the code (`just api-docs`), making the docs a build artifact, not a wiki page.

Interview angle: "How do you version an API?" Junior: /v2/ prefix. Mid: version-selected serializers, deprecation window. Senior: contract testing, schema generation as source of truth, and what forces a version bump vs. an additive change.

Drill: pick one field on the public submission serializer and trace who can see it via public vs. orga serializer vs. `?expand=`. Basic: finds the field. Solid: maps all three serializer families. Strong: states the rule for when a new field needs a serializer split vs. a permission check.
