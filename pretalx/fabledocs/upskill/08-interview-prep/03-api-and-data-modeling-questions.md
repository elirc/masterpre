# API and Data-Modeling Question Cards

Twelve cards, all repo-anchored. Format: what it tests → anchor → junior/mid/senior contrast → follow-ups → drill.

## Q1: Design the endpoint for "accept a submission." REST purists say no verbs — do you?
Anchor: [POST …/submissions/{code}/accept as a DRF @action](../../../src/pretalx/api/views/submission.py#L139-L143).
Junior: `PATCH {state: accepted}`.
Mid: state transitions are *operations with side effects*, not field writes — a verb action gives one place for authorization (`state_change`), validation (legal transitions), and side effects (mail, slots), while PATCH invites clients to write any state. Purity loses to contract clarity.
Senior: the PATCH design also *couples clients to the state machine's internals*; a verb keeps the machine private. Names the alternative done well (a `/transitions` subresource) and when it pays (audit-visible transition history as a resource).
Follow-ups: idempotency of re-accepting (the repo: same-state = no-op — [set_submission_state L210-L212](../../../src/pretalx/submission/domain/submission.py#L210-L212)); status code for a vetoed transition.
Drill: write the OpenAPI stanza for `accept` including error shapes.

## Q2: Why does this API have three serializers for one model?
Anchor: public/orga/reviewer + legacy families ([api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py), [legacy.py](../../../src/pretalx/api/serializers/legacy.py)).
Junior: "Different fields for different users."
Mid: field exposure is authorization — `internal_notes`, `pending_state`, reviewer identities must never depend on a client-side filter; separate classes make the contract reviewable and diffable.
Senior: exposure-matrix governance (every new field = explicit decision × N families — [ticket M10](../06-contribution-practice/02-mid-level-feature-tickets.md)); contrasts with field-level permission frameworks (dynamic, harder to audit) and GraphQL (moves the problem to resolver authz).
Drill: for `anonymised`, decide exposure per family and defend it.

## Q3: `?expand=speakers.answers` — design tradeoffs of expansion parameters?
Anchor: whitelisted expands per endpoint ([api/views/submission.py L85-L118](../../../src/pretalx/api/views/submission.py#L85-L118)), drf-flex-fields in deps.
Junior: "Saves round trips."
Mid: expansion is a *controlled* N+1 valve — whitelisting bounds query cost and keeps the schema documentable; contrast unbounded `?include=` (query bombs) and fixed nesting (over-fetching).
Senior: expansion × permissions is the leak surface — the reviewer-anonymisation guard exists precisely because expand could join to speaker data ([api/permissions.py L40-L47](../../../src/pretalx/api/permissions.py#L40-L47)); each whitelisted expand needs its own prefetch plan or it's a perf trap.
Drill: pick one expand and trace its prefetch in the viewset.

## Q4: How do you version an API you can't break?
Anchor: LEGACY version routing to frozen serializers ([api/versions.py](../../../src/pretalx/api/versions.py), [shims.py](../../../src/pretalx/api/shims.py)).
Junior: "/v1/, /v2/".
Mid: version selection (header or param) mapping to serializer families; additive changes don't bump; the legacy family is *frozen code*, not branched docs; deprecation window with telemetry on legacy usage.
Senior: the real cost center is dual maintenance — every bugfix asks "does legacy get it?"; schema-from-code (`just api-docs`) keeps docs honest; knows when to *not* version (internal APIs, move fast + fix callers).
Drill: classify five changes as breaking/additive (rename field; new optional filter; tightened validation; changed error shape; new enum value). The enum one is the trap — discuss.

## Q5: Where do you put pagination, filtering, search — and what leaks if you get it wrong?
Anchor: [api/pagination.py](../../../src/pretalx/api/pagination.py), [api/filters/submission.py](../../../src/pretalx/api/filters/submission.py), search docs built into the schema ([build_search_docs](../../../src/pretalx/api/views/submission.py#L88-L89)).
Junior: "DRF has classes for it."
Mid: filter fields are contract + injection surface (filter on FKs by id/code only, never raw lookups); pagination mandatory on unbounded sets; consistent envelope.
Senior: **filtering is authorization's evil twin** — a filter on a hidden field (e.g. `?pending_state=accepted`) is an oracle leaking staged decisions even if the field isn't serialized. Every filterable field needs the same exposure review as a serialized one. (Check SubmissionFilter for this property — good audit drill.)
Drill: audit [SubmissionFilter](../../../src/pretalx/api/filters/submission.py) for exactly that oracle.

## Q6: Model "a talk can have several speakers, ordered, with per-pair metadata."
Anchor: [SpeakerRole through-model](../../../src/pretalx/submission/models/submission.py#L64-L86) + position maintenance ([add_speaker](../../../src/pretalx/submission/domain/submission.py#L481-L512)).
Junior: M2M and hope.
Mid: explicit through-model with `position` + `unique_together`; ordering maintained at write (max+1) with a bulk reorder op; `Meta.ordering` for reads.
Senior: concurrency on position writes (two adds → same position: last-write-wins here, harmless — *say why it's acceptable*); when position gaps beat dense ints (fractional indexing for high-churn lists).
Drill: write the reorder endpoint's validation (unknown ids → ValueError — the repo raises exactly that, [L520-L523](../../../src/pretalx/submission/domain/submission.py#L520-L523)).

## Q7: Model "published versions of a mutable draft."
Anchor: Schedule versioning (Flow 3) — [release.py](../../../src/pretalx/schedule/domain/release.py).
Junior: `is_published` boolean.
Mid: snapshot rows + single WIP invariant + copy-forward on release; immutability enables caching/permalinks.
Senior: enforcement gap (app-level singleton — [critique R1](../03-architecture-and-patterns/06-architecture-critique.md)) and the fix (partial unique index); storage growth math; diff computation between versions as a first-class feature.
Drill: whiteboard the tables + the partial index in 3 minutes, timed.

## Q8: When do you denormalize?
Anchor: mostly *not* here — but `median_score`/`mean_score` computed per read ([submission.py L548-L560](../../../src/pretalx/submission/models/submission.py#L548-L560)) and the middleware's annotation strategy ([event.py L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91)) are the "compute, don't store" stance.
Junior: "Denormalize for speed."
Mid: default normalized; compute via annotations; denormalize only with a measured hotspot AND an ownership answer (what updates the copy? what fixes drift?).
Senior: the repo's third way — *materialize at publish time* (schedule snapshots, HTML export): denormalization aligned with an immutability boundary needs no drift repair. That framing wins design rounds.
Drill: someone proposes storing `review_count` on Submission. Interrogate it (write frequency? read frequency? drift repair?) and counter-propose annotation.

## Q9: Transactions in an API — what's atomic, what must not be?
Anchor: the three idioms ([02/02 §3](../02-stack-and-language-mastery/02-framework-mental-models.md)); API actions calling domain functions that own their writes.
Junior: "Wrap the view in a transaction."
Mid: atomic = the invariant-preserving write set; external side effects (mail, tasks) sequenced after commit; ATOMIC_REQUESTS as a blunt default with lock-duration costs.
Senior: idempotency keys for retried POSTs; the outbox pattern when "write + notify" must both survive crashes; can point at [send_draft's claim-then-dispatch](../../../src/pretalx/mail/domain/send.py#L68-L90) as the worked example.
Drill: narrate what's inside/outside the transaction for the accept endpoint, from memory.

## Q10: How should an API expose errors?
Anchor: [api/exceptions.py](../../../src/pretalx/api/exceptions.py); domain `SubmissionError` translated at the boundary ([api/views/submission.py imports](../../../src/pretalx/api/views/submission.py#L45)).
Junior: "Return 400 with a message."
Mid: stable machine-readable shape (code + field errors + human message); domain exceptions mapped at one boundary layer; 403 vs 404 as an information-disclosure decision (404 for objects you may not know exist — tenancy!).
Senior: error contracts are versioned API too (changing an error shape breaks clients — Q4's trap list); veto-signal errors surface as *plugin-defined* messages — sanitization question worth raising.
Drill: design the error body for a vetoed accept and a cross-tenant 404.

## Q11: Auth for a public API: tokens, scopes, or OAuth?
Anchor: `UserApiToken` with event + endpoint×method scoping ([api/auth.py](../../../src/pretalx/api/auth.py#L10-L25), [permissions L36-L55](../../../src/pretalx/api/permissions.py#L36-L55)).
Junior: "Bearer token."
Mid: tokens as capabilities (scoped to events and endpoints, expiring via `.active()`), per-token audit trail, revocation story; OAuth only when third parties act *on behalf of users* — overkill for operator API keys.
Senior: scope granularity design (endpoint×method here — coarse enough to reason about, fine enough to limit blast radius); token storage (hashed? — *investigate in [person/models/auth_token.py](../../../src/pretalx/person/models/auth_token.py)* — an honest "I'd check X" beats bluffing).
Drill: read auth_token.py and answer the storage question for real.

## Q12: A migration must backfill 10⁶ rows on a live system. Plan it.
Anchor: the discipline in [03/02's migration checklist](../03-architecture-and-patterns/02-data-model-and-persistence.md); dual-DB CI as a constraint.
Junior: "Write a data migration."
Mid: three-phase (additive nullable → batched backfill outside the migration or in chunked data migration → constraint); batching with sleep/throttle; `apps.get_model` only.
Senior: the self-hosted twist (unattended upgrades on unknown hardware — batching must be conservative, resumable, and loud on failure), plus rollback semantics per phase and how you *verify* completion before tightening.
Drill: write the plan for M1's dedupe as if 10⁶ schedules existed.

---
Practice protocol: two cards aloud per day, 90 seconds each, anchor cited from memory. The [cram plan](07-two-week-cram-plan.md) schedules them.
