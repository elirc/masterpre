# System Design From This Repo: "Design a Conference Management Platform"

This file reverse-engineers pretalx into a whiteboard exercise. Practice it as a full 45-minute mock: requirements → API sketch → data model → flows → scaling → tradeoffs. At every step you get three things: what a junior/mid/senior answer sounds like, what **pretalx actually chose** (with anchors), and a stronger-or-simpler alternative.

The meta-skill: you are not reciting pretalx. You are using a real system you've read as *evidence* for your design instincts. Interviewers reward "in a production system I've studied, they did X because Y" far more than textbook diagrams.

---

## Step 1 — Requirements (5 min)

Prompt: *"Design a system where conference organisers run a call for proposals, reviewers score submissions, organisers accept talks and publish a schedule."*

- **Junior** lists features. **Mid** separates actors (speaker, reviewer, organiser, attendee) and read/write asymmetry. **Senior** names the hard invariants up front: tenant isolation, review anonymity, published-schedule stability, and email reliability — because those drive the architecture more than any feature.

Functional: CfP with custom questions; proposal lifecycle; team-based review with phases; schedule builder; versioned public schedule; templated bulk email. Non-functional: multi-tenant isolation (events must never leak), public read traffic ≫ organiser write traffic, self-hostable (boring dependencies), extensible (plugins).

What pretalx chose: a modular Django monolith — presentation apps (`cfp`, `orga`, `agenda`, `api`) over domain apps (`submission`, `schedule`, `mail`, `person`, `event`), one Postgres, Celery, no microservices. For the actual scale (thousands of proposals per event, not millions) this is the *senior* choice, not the naive one — say that explicitly.

## Step 2 — API sketch (5 min)

- **Junior**: CRUD endpoints per table. **Mid**: resources per actor surface + lifecycle actions as verbs (`POST /submissions/{code}/accept`). **Senior**: also versioning, token scoping per endpoint, and an expansion mechanism instead of ad-hoc nested payloads.

What pretalx chose: DRF viewsets per resource with custom actions for state transitions ([api/views/submission.py L85-L150](../../../src/pretalx/api/views/submission.py#L85-L150)), whitelisted `?expand=` for nested data (a controlled N+1 valve), schema generated from code (`just api-docs`), and a LEGACY version routed to old serializers ([api/versions.py](../../../src/pretalx/api/versions.py), [serializers/legacy.py](../../../src/pretalx/api/serializers/legacy.py)).

Alternative: GraphQL solves expansion natively but gives up the cheap per-endpoint token permission model ([ApiPermission](../../../src/pretalx/api/permissions.py#L18-L72)) and makes rate limiting/authz harder — a defensible "simpler stays" argument.

## Step 3 — Data model (10 min)

Core entities: Organiser → Event; Event → Submission (state, type, track); SpeakerProfile (per event, not global!); Review + ReviewPhase; Schedule → TalkSlot; QueuedMail; Team (permissions); ActivityLog.

- **Junior** draws tables. **Mid** gets the two subtle relationships right: *speakers are per-event profiles over a global user* and *schedule versions are snapshot rows, not mutations*. **Senior** narrates invariants and where they're enforced:

| Invariant | pretalx enforcement | Stronger alternative |
| --- | --- | --- |
| One event's data never visible to another | thread-local scope + `ScopedManager` ([middleware L134-L138](../../../src/pretalx/common/middleware/event.py#L134-L138)) | Postgres RLS (DB-enforced, survives app bugs) |
| State changes only via one function | convention + docstring ([models/submission.py L89-L95](../../../src/pretalx/submission/models/submission.py#L89-L95)) | DB trigger or CHECK on legal transitions |
| Exactly one WIP schedule per event | `get_or_create` + self-heal ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) | partial unique index `WHERE version IS NULL` |
| Released schedules immutable | code discipline (writes only target WIP) | separate read-model table, no UPDATE grants |
| Drafts invisible by default | manager excludes DRAFT ([submission.py L55-L57](../../../src/pretalx/submission/models/submission.py#L55-L57)) | row-level policy |

Practice saying one full row of this table out loud — enforcement *and* alternative. That contrast ("app-enforced, here's the DB-enforced upgrade") is the single highest-signal senior move in a design interview.

## Step 4 — Key flows (10 min)

Pick two and go deep (the interviewer will steer):

**Proposal lifecycle**: wizard → `create_submission` side effects → state machine with staged `pending_state` (decide privately, announce atomically — [domain/submission.py L376-L401](../../../src/pretalx/submission/domain/submission.py#L376-L401)). Junior: update a status column. Mid: single transition function + transactional side effects. Senior: veto hooks for extensions, `transaction.on_commit` for enqueues, and the decision-mail-goes-to-outbox choice (human review before send).

**Schedule publish**: freeze = stamp version + copy slots forward to new WIP + visibility rules ([release.py L48-L74](../../../src/pretalx/schedule/domain/release.py#L48-L74)); notifications diffed between versions ([changes.py](../../../src/pretalx/schedule/domain/changes.py)). This is your versioning story; rollback (`unfreeze`) creates new state instead of mutating history.

**Email**: outbox rows with DRAFT→SENDING→SENT, failure back to editable DRAFT, classified SMTP retries with backoff, stale-row reaper ([send.py L53-L99](../../../src/pretalx/mail/domain/send.py#L53-L99), [tasks.py L24-L86](../../../src/pretalx/mail/tasks.py#L24-L86), [queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175)). Name the delivery guarantee: at-least-once, duplicates possible and acceptable for email.

## Step 5 — Scaling and operations (10 min)

Realistic load: public schedule reads dominate (conference day spikes), writes are modest. 

- **Junior**: "add more servers and Redis." **Mid**: cache the public schedule aggressively (immutable versions are trivially cacheable — that's *why* immutability pays), CDN static exports, read replicas. **Senior**: pretalx already has an **HTML export** of the whole schedule ([agenda/html_export.py](../../../src/pretalx/agenda/html_export.py)) — the ultimate cache: serve the conference-day spike as static files, zero DB. Also: per-request permission caching ([user.py L316-L351](../../../src/pretalx/person/models/user.py#L316-L351)), middleware subquery annotations to keep hot pages at O(1) queries ([middleware L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91)), Celery for everything slow.

Observability: failed mail is *user-visible* (outbox row with error), not just logged — design for operator-visible failure states, then mention logs/metrics.

## Step 6 — Tradeoffs recap (5 min)

Close the interview by naming three decisions and their costs, unprompted:

1. **Monolith + plugins over services**: one deploy, plugins run in-process (extension without forks) — cost: plugin code shares your transactions and latency ([cfp_steps inside the wizard's atomic dispatch](../../../src/pretalx/cfp/views/wizard.py#L47)).
2. **App-level tenancy (django-scopes) over DB-level (RLS)**: portable across SQLite/Postgres, fail-closed in tests — cost: `scopes_disabled()` escape hatches must be audited by hand.
3. **Human-in-the-loop email** over fully automated: outbox drafts before send — cost: organisers must remember to flush the outbox; benefit: no mass-mail disasters.

---

## Variation prompts (practice each as a 10-minute delta)

1. **"Now make it multi-region."** Immutable schedule versions replicate trivially; the write path (one Postgres) stays single-region; mail workers per region with the outbox as the coordination point. What breaks: `get_or_create` WIP uniqueness across regions.
2. **"Add real-time schedule updates to attendees."** New releases are the natural event: publish a version-changed message on `schedule_release` ([release.py L85](../../../src/pretalx/schedule/domain/release.py#L85)); clients poll/subscribe to version number, then fetch the immutable version — no per-slot streaming needed. Junior answer streams every edit; senior answer streams only *releases*.
3. **"10× the traffic."** Identify the actual hot path (public agenda reads) → static export + CDN; the orga/write path doesn't scale with attendees at all. Show you can refuse to scale what doesn't need it.
4. **"Anonymous review as a hard requirement."** pretalx already has anonymisation fields ([submission.anonymised](../../../src/pretalx/submission/models/submission.py#L196)) and an API guard refusing reviewers who could deanonymise via expansion ([api/permissions.py L40-L47](../../../src/pretalx/api/permissions.py#L40-L47)) — generalize: anonymity is a *view-layer projection* plus *leak-path audit*, not a column.
5. **"Make proposals collaboratively editable."** Discuss optimistic locking vs. OT/CRDT; note pretalx ships `diff-match-patch` as a dependency ([pyproject.toml](../../../pyproject.toml)) — used for text diffs; a senior answer scopes collaboration to non-realtime (lock + merge) for a CfP tool.

## Grading yourself

- **Basic**: coherent tables and endpoints; tenancy mentioned.
- **Solid**: invariants table from Step 3 with at least three rows; one flow narrated with transaction/side-effect ordering; immutable-version caching insight.
- **Strong**: unprompted tradeoffs with costs; at least two "here's the stronger alternative and why they didn't need it" contrasts; variation prompts answered by *reshaping* the design rather than adding boxes.

Cross-links: architecture rationale in [03-architecture-and-patterns/06-architecture-critique.md](../03-architecture-and-patterns/06-architecture-critique.md); the underlying flows in [01-codebase-cartography/05-key-flows.md](../01-codebase-cartography/05-key-flows.md).
