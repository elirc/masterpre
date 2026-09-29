# Key Flows

## Flow: CFP submission wizard
**Why this flow matters:** This is the cleanest example of a multi-step user flow that crosses validation, draft persistence, account identity, and optional resources.
**Open these files first:**
- `src/pretalx/cfp/urls.py:32-38` - submit entry routes.
- `src/pretalx/cfp/views/wizard.py:46-123` - dispatch, per-step handling, finalization.
- `src/pretalx/cfp/flow/steps.py:196-262` - info-step persistence behavior.
- `src/tests/cfp/views/integration/test_wizard.py:30-87` - accessibility of the flow.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| User opens submit | CFP routing | `src/pretalx/cfp/views/wizard.py:20-34` | Temp ID created, redirected to first step | query params + tmpid | losing state between steps |
| Wizard dispatch | CFP view | `src/pretalx/cfp/views/wizard.py:46-103` | checks access code, CFP openness, step applicability, draft action | request + wizard storage | bypassing closed CFP |
| Info step save | CFP step | `src/pretalx/cfp/flow/steps.py:196-262` | creates or updates submission/draft, resources, invites | form cleaned data | partial persistence |
| User step save | CFP step | `src/pretalx/cfp/flow/steps.py:339-371` | logs in existing user or registers new one | speaker identity | duplicate accounts |
| Profile step save | CFP step | `src/pretalx/cfp/flow/steps.py:390-439` | saves speaker profile and avatar intent | profile form + session | stale session state |
| Final done | CFP view | `src/pretalx/cfp/views/wizard.py:105-123` | validates all steps, saves user first, then others | wizard forms | invalid later steps after user creation |

**Validation and authorization:**
CFP openness is checked in dispatch unless an access code grants override (`src/pretalx/cfp/views/wizard.py:61-70`, `src/tests/cfp/views/integration/test_wizard.py:52-87`). Step applicability is recomputed, which prevents users from forcing themselves into irrelevant steps (`src/pretalx/cfp/views/wizard.py:76-80`).

**Persistence and side effects:**
Submission creation and draft handling happen in the info step (`src/pretalx/cfp/flow/steps.py:218-254`). Additional speaker mail failures are tolerated rather than breaking submission success (`src/tests/cfp/views/integration/test_wizard.py:129-138`).

**Tests that cover it:**
- `src/tests/cfp/views/integration/test_wizard.py:30-87`
- `src/tests/cfp/views/integration/test_wizard.py:109-126`
- `src/tests/cfp/views/integration/test_wizard.py:413-486`

**What juniors usually miss:**
- Draft and submitted paths are deliberately different.
- Resource visibility is enforced to avoid leaking other submissions.

**What seniors notice:**
- Wizard storage is stateful, so ordering and revalidation matter.
- The access-code branch is an authorization exception and needs focused tests.

**Drill:**
Explain why the final `done` method saves the `user` step before the rest (`src/pretalx/cfp/views/wizard.py:115-123`).

**Self-grade:**
- Basic: can name the order.
- Solid: can explain the dependency between speaker identity and later saves.
- Strong: can propose a regression test for account-creation edge cases.

## Flow: API submission read/write
**Why this flow matters:** It teaches external contract design, queryset shaping, token scopes, and object permissions.
**Open these files first:**
- `src/pretalx/api/urls.py:40-105` - API route registration.
- `src/pretalx/api/auth.py:10-25` - token auth.
- `src/pretalx/api/permissions.py:18-72` - permission layering.
- `src/pretalx/api/views/submission.py:171-482` - submission API surface.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| Request authenticated | API auth | `src/pretalx/api/auth.py:10-25` | token resolves active user and event scope | token -> user/events | stale or overbroad token |
| Viewset entered | API viewset | `src/pretalx/api/views/submission.py:171-268` | serializer choice and queryset setup | DRF request | wrong serializer for actor |
| Permission checks | API permission class | `src/pretalx/api/permissions.py:18-72` | event scope, endpoint perms, object perms | request + view + token | cross-event data exposure |
| Action mutation | API/domain bridge | `src/pretalx/api/views/submission.py:317-432` | accept, reject, add speaker, resource changes | serializer input | bypassing domain invariants |

**Validation and authorization:**
API permissions check token event membership first, then enforce endpoint permission and object permission. Reviewer token expansions that could leak speaker names are explicitly blocked (`src/pretalx/api/permissions.py:29-47`).

**Persistence and side effects:**
Mutating actions call domain helpers such as `set_submission_state`, `invite_speaker`, and `delete_resource` rather than reimplementing logic in the view layer (`src/pretalx/api/views/submission.py:54-59`, `337-432`).

**Tests that cover it:**
- No single one-stop file was inspected for complete coverage here. Investigate API submission tests before changing this surface.

**What juniors usually miss:**
- Serializer validation is not the whole security story.
- Token scope and model permission both matter.

**What seniors notice:**
- Backward compatibility is visible in the old `/talks/` redirect and legacy serializers.
- Expand parameters can become privacy bugs if authz is too coarse.

**Drill:**
Trace what should happen if a reviewer token requests a speaker-expanding endpoint it should not see.

**Self-grade:**
- Basic: names `api/permissions.py`.
- Solid: explains the specific anti-leak guard.
- Strong: identifies where a test should pin this contract.

## Flow: Schedule release
**Why this flow matters:** It is a compact example of transactional thinking, race avoidance, and publish-vs-edit separation.
**Open these files first:**
- `src/pretalx/schedule/domain/release.py:36-89` - release logic.
- `src/pretalx/event/models/event.py:575-612` - schedule accessors.
- `src/tests/schedule/domain/test_release.py:51-220` - invariant coverage.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| Validate version | Schedule domain | `src/pretalx/schedule/domain/release.py:36-50` | rejects reserved or duplicate names | version string | broken public URLs |
| Publish transaction | Schedule domain | `src/pretalx/schedule/domain/release.py:52-89` | create new WIP, publish slots, copy visible slots | schedule/slots | race conditions |
| Event readers update | Event model | `src/pretalx/event/models/event.py:575-612` | current vs WIP access changes | event -> schedule | stale reads |
| Public read path | Agenda view | `src/pretalx/agenda/views/schedule.py:46-83` | resolves version/current/latest | route params | wrong schedule served |

**Validation and authorization:**
This flow is organizer-owned; the public read path only consumes released versions.

**Persistence and side effects:**
Speaker notifications are optional (`src/pretalx/schedule/domain/release.py:83-84`). Cache-like unreleased-change state is reset as part of release behavior, which tests cover (`src/tests/schedule/domain/test_release.py:194-220`).

**Tests that cover it:**
- `src/tests/schedule/domain/test_release.py:51-220`
- `src/tests/agenda/views/integration/test_schedule.py:231-315`

**What juniors usually miss:**
- “Publish” is not just flipping one boolean.
- Visibility rules are separate from slot copying.

**What seniors notice:**
- The transaction boundary is the real feature here.
- Releasing only confirmed submissions protects public trust.

**Drill:**
Name three user-visible bugs that could happen if slot copying were done outside the transaction.

**Self-grade:**
- Basic: mentions duplicate or missing slots.
- Solid: includes race or stale WIP/public confusion.
- Strong: ties each bug to a line in tests.

## Flow: Organizer schedule editor mutation
**Why this flow matters:** It shows how a JS client mutates server state through focused JSON endpoints rather than owning business rules itself.
**Open these files first:**
- `src/pretalx/orga/views/schedule.py:312-484` - JSON list/update endpoints and quick form.
- `src/pretalx/frontend/schedule-editor/src/main.js:1-15` - editor boot.
- `src/pretalx/frontend/package.json:1-20` - build/dev commands.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| Editor boots | Vue app | `src/pretalx/frontend/schedule-editor/src/main.js:1-15` | mounts app with gettext locale | DOM dataset | frontend/server mismatch |
| Talk list requested | Orga view | `src/pretalx/orga/views/schedule.py:312-340` | returns widget data | JSON | stale source of truth |
| Slot created or changed | Orga view | `src/pretalx/orga/views/schedule.py:346-429` | creates breaks, patches or deletes slots | JSON payload | invalid slot state |
| Follow-up side effect | Orga view/task | `src/pretalx/orga/views/schedule.py:369-384`, `420-429` | queues unreleased-change recalculation | async task trigger | silent inconsistency |

**Validation and authorization:**
These endpoints live in organizer space and rely on that permission boundary. `Investigate`: the JSON endpoint dispatch methods are marked `csrf_exempt` (`src/pretalx/orga/views/schedule.py:343-345`, `417-419`), so understand the threat model before changing them.

**Persistence and side effects:**
Mutations immediately queue schedule-unreleased-change updates, which is a sign that derived state exists outside a single row write.

**Tests that cover it:**
- No direct schedule-editor endpoint tests were inspected during this pass. Investigate before refactoring.

**What juniors usually miss:**
- The frontend is a client of server-owned invariants.

**What seniors notice:**
- The `csrf_exempt` boundary deserves explicit scrutiny.
- Async recalculation means failure visibility matters.

**Drill:**
List what data you would log if a slot edit “succeeds” but unreleased-change indicators stop updating.

**Self-grade:**
- Basic: mentions request payload and slot ID.
- Solid: adds event, schedule version, task enqueue result.
- Strong: adds correlation to worker-side logs or task retries.

## Flow: Review scoring and phase progression
**Why this flow matters:** This is where time windows, score category invariants, and aggregate behavior meet.
**Open these files first:**
- `src/pretalx/submission/models/review.py:31-150`
- `src/pretalx/submission/domain/review.py:11-87`
- `src/pretalx/orga/views/review.py:108-134`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| Category invariant | Review model | `src/pretalx/submission/models/review.py:31-71` | keeps score category rules coherent | category model | invalid scoring system |
| Score recompute | Review domain | `src/pretalx/submission/domain/review.py:11-33` | weighted score recalculated | review + m2m scores | stale aggregates |
| Phase validation | Review domain | `src/pretalx/submission/domain/review.py:36-51` | overlapping windows rejected | date windows | undefined active phase |
| Dashboard read | Orga view | `src/pretalx/orga/views/review.py:108-134` | count and score annotations shape the list | queryset | misleading ranking |

**Validation and authorization:**
Review actions depend on both review openness and reviewer visibility rules (`src/pretalx/submission/rules.py:124-162`).

**Persistence and side effects:**
Score recomputation persists a derived value on the review row (`src/pretalx/submission/domain/review.py:17-23`), which means callers must know when recomputation is required.

**Tests that cover it:**
- `src/tests/submission/interfaces/forms/test_review.py:84-138`

**What juniors usually miss:**
- Derived fields need lifecycle ownership.

**What seniors notice:**
- Time windows and ranking logic create trust-sensitive UX.

**Drill:**
What could go wrong if a score category is removed without recalculating review scores?

**Self-grade:**
- Basic: says scores become wrong.
- Solid: explains who sees wrong data.
- Strong: proposes repair and regression strategy.

## Flow: Mail send and retry
**Why this flow matters:** It teaches idempotency-adjacent thinking, retry discipline, and separating “compose” from “send.”
**Open these files first:**
- `src/pretalx/mail/domain/compose.py:4-50`
- `src/pretalx/mail/tasks.py:21-220`
- `src/pretalx/celery_app.py:22-49`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| Compose | Mail domain | `src/pretalx/mail/domain/compose.py:22-50` | synchronous or async task payload prepared | email metadata | mixed responsibilities |
| Task executes | Mail task | `src/pretalx/mail/tasks.py:58-220` | draft or queued mail sent, failures classified | queued mail/task args | duplicate or lost mail |
| Retry logic | Mail task | `src/pretalx/mail/tasks.py:21-55` | retryable SMTP errors retried with backoff | exception/code | noisy failures or suppressed errors |
| Worker failure visibility | Celery app | `src/pretalx/celery_app.py:22-49` | admin mail on task failure | task failure event | silent async breakage |

**Validation and authorization:**
Authorization is usually upstream in organizer flows; this layer focuses on delivery correctness.

**Persistence and side effects:**
`QueuedMail` tracks sent/failed state and exposes helpers (`src/pretalx/mail/models/queued_mail.py:49-199`).

**Tests that cover it:**
- `src/tests/mail/test_tasks.py:93-295`
- `src/tests/orga/views/integration/test_mails.py:1202-1404`

**What juniors usually miss:**
- Retry logic should be selective, not blanket.
- “Send mail” is an external side effect that can succeed after the original request is gone.

**What seniors notice:**
- Async failure visibility is part of feature correctness.

**Drill:**
Explain why the repo has both synchronous team mail and async session mail pathways (`src/pretalx/mail/domain/compose.py:4-13`).

**Self-grade:**
- Basic: names “immediate” vs “queued.”
- Solid: explains why those two workloads differ.
- Strong: adds operational and retry implications.

