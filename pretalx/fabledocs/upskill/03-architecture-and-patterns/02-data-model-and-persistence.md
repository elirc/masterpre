# Data Model and Persistence

## The entity map

```
Organiser 1──* Team *──* User
    │                     │
    1──* Event            1──* SpeakerProfile (per event!)
              │                     │
              1──* Submission *──*──┘  (via SpeakerRole, ordered)
              │        │ 1──* Answer (custom questions)
              │        │ 1──* Review 1──* Answer(review)
              │        │ 1──* Resource / Feedback / Comment
              │        │ *──1 SubmissionType, *──1 Track?, *──* Tag
              1──* Schedule (version=NULL ⇔ WIP) 1──* TalkSlot *──1 Room
              1──* QueuedMail *──* User / Submission
              1──* MailTemplate (roles), ReviewPhase, Question, AccessCode
              1──* ActivityLog (generic FK to anything)
```

Key modeling decisions and what each buys:

1. **SpeakerProfile per (user, event)** ([person/models/profile.py](../../../src/pretalx/person/models/profile.py); created lazily by [User.get_speaker](../../../src/pretalx/person/models/user.py#L209-L235)) — names/bios differ per conference; reviewer anonymisation and per-event data deletion become tractable. Cost: every "the speaker" lookup needs the event in hand.
2. **Ordered M2M through-model**: `SpeakerRole(position)` ([models/submission.py L64-L86](../../../src/pretalx/submission/models/submission.py#L64-L86)) with `unique_together`, position maintained by domain code ([add_speaker L481-L512](../../../src/pretalx/submission/domain/submission.py#L481-L512)). The standard answer to "M2M with extra data" — know it cold.
3. **Snapshot versioning**: Schedule/TalkSlot as copied rows per release (Flow 3) — storage traded for immutability and trivial cacheability.
4. **State + staged state**: `state` and `pending_state` columns ([models/submission.py L126-L139](../../../src/pretalx/submission/models/submission.py#L126-L139)).
5. **JSON for per-tenant config**, accessor-guarded ([feature_flags](../../../src/pretalx/event/models/event.py#L734-L737)); hierarchical settings via django-hierarkey on top ([common/models/settings.py](../../../src/pretalx/common/models/settings.py)).
6. **Human-facing codes as natural keys** (`Submission.code`, globally unique, URL-safe — Pattern 11) alongside numeric pks.

## Indexes and lookup discipline

Explicit `db_index` is rare; uniqueness (`code`, `unique_together`) and FKs provide most indexes. `ActivityLog.object_id` and `timestamp` are indexed ([log.py L39-L41](../../../src/pretalx/common/models/log.py#L39-L41)) — the two access patterns (per-object history, per-event timeline). *Investigate before optimizing*: EXPLAIN the orga list under realistic row counts; missing composite indexes (e.g. `(event, state)` on Submission) would show up there first.

## Deletion semantics — the part juniors get wrong

`on_delete` choices here are a policy document:
- `PROTECT`: Submission→Event, →SubmissionType, →Track ([models/submission.py L105-L122](../../../src/pretalx/submission/models/submission.py#L105-L122)) — you cannot delete an event/type that still owns proposals; deletion must be *orchestrated*.
- `CASCADE`: SpeakerRole, Favourite, Invitation — pure children.
- The orchestrator: [delete_submission](../../../src/pretalx/submission/domain/submission.py#L106-L135) deletes answers/resources **one by one** because file cleanup lives in instance `delete()` (FileCleanupMixin) and bulk/cascade deletes bypass it; slots are PROTECT'd and dropped first; reviewer answers need an explicit pass. Read its docstring — it is the best deletion-ordering lesson in the repo.
- Deletion is *logged on the parent* (`log_parent`/`delete(log_kwargs=…)` — [mixins.py L146-L157](../../../src/pretalx/common/models/mixins.py#L146-L157)) so history survives the row.

Transferable rule: for every FK you add, decide PROTECT/CASCADE/SET_NULL *as policy*, and ask "does any per-row cleanup make bulk deletion illegal?"

## Transaction boundaries and consistency expectations

Where atomicity is drawn, deliberately:
- Whole-request: the CfP wizard ([wizard.py L47](../../../src/pretalx/cfp/views/wizard.py#L47)) — multi-step `done()` must be all-or-nothing.
- Whole-operation: `submit_draft`, `freeze_schedule`, the orga state-change view (`@transaction.atomic form_valid`).
- **Not** wrapped: `set_submission_state` itself — atomicity is the *caller's* job (worth saying in review when you see a new caller).
- Post-commit sequencing: `on_commit` for enqueues; notifications after freeze.
Consistency model in one sentence: single Postgres, read-committed, no distributed writes — cross-request consistency is achieved by *design* (immutable snapshots, staged states, outbox) rather than locks; the few read-then-write guards (send_draft, freeze guards) are known soft spots ([risk register](../09-reference/risk-register.md)).

## Migrations: how to change the schema safely here

Mechanics (**inferred**): `just run makemigrations`, `just run migrate`; per-app `migrations/` dirs; CI runs both DBs — your migration must work on SQLite *and* Postgres.
Safety checklist for a mid-level PR touching schema:
1. Additive first (nullable column / new table), backfill as a **separate** data migration, constraint-tighten last — three deploys for a NOT NULL on a hot table.
2. No Python model imports in data migrations (`apps.get_model` only) — historical models don't have your methods or managers (and note: **ScopedManager scoping does not protect migrations** — write explicit event filters).
3. Every index/unique added = write the failure story first (what duplicate data might already exist?). The duplicate-WIP self-heal ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) means a partial-unique-index migration *must* dedupe first — a perfect worked example.
4. **Rollback plan**: can `migrate <app> <previous>` run without data loss? If not, say so in the PR.
5. Self-hosted reality: instances upgrade across many versions at once — migrations must chain cleanly from old releases; never edit a shipped migration.

## Interview angle

- "Model an ordered many-to-many" / "model versioned published data" / "PROTECT vs CASCADE" — you now hold a concrete example of each.
- "How do you deploy a breaking schema change with zero downtime?" — recite the three-phase additive plan; mention dual-DB CI as a constraint multiplier.
- Cross-links: [08/03 API & data modeling cards](../08-interview-prep/03-api-and-data-modeling-questions.md) Q6-Q10.

Drill: design the migration plan (steps + SQL sketch) to enforce "one WIP schedule per event" as a partial unique index, including the dedupe backfill and the rollback story. Self-grade — Basic: correct index. Solid: dedupe-first ordering with the same keep-rule the self-heal uses. Strong: names what to do with the self-heal code after (keep one release as a guard, then delete it) and how to verify on SQLite (which lacks partial indexes pre-3.8 — check! that's the point of the exercise).
