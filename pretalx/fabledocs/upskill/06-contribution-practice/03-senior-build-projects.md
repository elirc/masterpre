# Senior Build Projects

Six projects, 2 days-4 weeks, each realistic enough that upstream *might* accept it (several match pretalx's actual product direction — check open issues before building). Full plan template per project: problem, value, design checklist, decisions, likely files, migration/test/security/performance plans, rollout, open questions, stretch.

---

## P1: Speaker availability self-service with schedule-conflict warnings (1-2 weeks)
Problem: organisers collect availability at CfP time ([schedule/models/availability.py](../../../src/pretalx/schedule/models/availability.py)); speakers can't update it later, and scheduling against stale availability produces conflicts discovered by email.
Value: fewer reschedules; the #1 organiser pain in multi-speaker events.
Design decisions: where the speaker UI lives (cfp user pages); whether edits after release trigger warnings on affected WIP slots (yes — reuse [schedule/domain/warnings.py](../../../src/pretalx/schedule/domain/warnings.py)); notification to organisers (outbox draft, not auto-send).
Likely files: cfp views/templates, availability forms ([schedule domain availability](../../../src/pretalx/schedule/domain/availability.py)), warnings recompute task, orga dashboard hook.
Migration: none (model exists) — a rare cross-layer feature with zero schema risk; say so in the design note.
Tests: availability intersection math ([Submission.availabilities](../../../src/pretalx/submission/models/submission.py#L610-L620)); permission (speaker edits only their own, only while allowed); warning generation.
Security: authz on the edit view (is_speaker predicate exists); no cross-speaker visibility.
Performance: warnings recompute is per-event Celery ([task_update_unreleased_schedule_changes](../../../src/pretalx/schedule/tasks.py)) — piggyback, don't add a second pipeline.
Rollout/rollback: feature-flag per event; flag off = old behavior exactly.
Open questions: post-release edits — warn or lock? (product call; ship locked + flag).
Stretch: iCal import of speaker busy-times.
Interview story potential: cross-layer feature reusing three existing subsystems — the "I extend systems, not bolt onto them" story.

## P2: Orphaned-media reconciliation sweep (3-5 days)
Problem: file cleanup is best-effort Celery ([FileCleanupMixin](../../../src/pretalx/common/models/mixins.py#L160-L237)); crash windows orphan files forever; no inverse check exists (R5 in the [critique](../03-architecture-and-patterns/06-architecture-critique.md)).
Value: disk hygiene + GDPR posture (deleted content must actually delete).
Design: management command walking MEDIA_ROOT vs. all FileField references (build the reference set per model via `_file_fields` introspection — reuse the mixin's own machinery); age-gated (>7 days old) to dodge in-flight uploads; dry-run default; report artifact.
Migration: none. Tests: fake storage tree + factories; the age gate; the "referenced file never deleted" property test.
Security: path handling (never follow symlinks out of MEDIA_ROOT); log paths, not contents.
Performance: streaming walk, batched queries — must run on 100GB media dirs; measure with a synthetic tree.
Rollout: docs + cron example; rollback trivial (read-only until `--delete`).
Open questions: per-event media accounting as a by-product?
Interview story potential: reconciliation-loop design — the systems-thinking complement to the outbox story.

## P3: Review assignment auto-balancing (2-3 weeks)
Problem: assigned-review mode ([assigned_reviewers M2M](../../../src/pretalx/submission/models/submission.py#L202-L207)) is manual; organisers hand-balance hundreds of proposals across reviewers with track limits and conflicts of interest.
Value: the single most labor-intensive orga task in big CfPs.
Design decisions: constraint model (max per reviewer, track eligibility via [get_reviewer_tracks](../../../src/pretalx/person/models/user.py#L352-L365), COI = own submissions / same-affiliation?); algorithm (greedy round-robin first — resist the ILP temptation, state why: explainability + good-enough); preview-before-apply (the [rolledback_transaction](../../../src/pretalx/common/models/transaction.py#L9-L32) pattern or an in-memory plan — choose in-memory, side-effect-free); idempotent re-balance that respects manual pins.
Likely files: new `submission/domain/assignment.py`, orga view+template, ActivityLog actions, tests.
Migration: possibly a `pinned` flag on the assignment M2M (through-model upgrade — nontrivial! plan it).
Tests: property-based balance bounds; COI never violated; re-run stability.
Security: reviewer identity exposure in previews (respect can_view_reviewer_names).
Performance: O(proposals × reviewers) fine to 10⁴×10²; state the envelope.
Rollout: beta flag; keep manual mode untouched.
Open questions: cross-track load fairness weights.
Interview story potential: algorithmic feature with product constraints — your system-design-adjacent build story.

## P4: Schedule version diff UI + speaker-facing changelog (1-2 weeks)
Problem: [changes.py](../../../src/pretalx/schedule/domain/changes.py) computes diffs for notifications, but organisers can't *see* a diff before releasing, and attendees can't see what changed between v1.1 and v1.2.
Value: release confidence + public transparency (conference attendees genuinely track this).
Design: reuse `changes` data structure; orga preview view (WIP vs current) gated on `has_unreleased_schedule_changes` ([event.py L574-L581](../../../src/pretalx/event/models/event.py#L574-L581)); public per-version changelog page from [changelog.py](../../../src/pretalx/schedule/domain/changelog.py) (read it first — partial support exists; your design note must say what's already there, which is the real exercise).
Tests: diff categories (new/moved/canceled/multi-slot); public page respects visibility rules (only CONFIRMED-visible slots appear in public diffs — think this through, it's the security seam).
Rollout: additive pages; rollback = unlink.
Interview story potential: "I built UI on an existing domain computation without duplicating it."

## P5: First-class health + readiness endpoint (2-4 days)
Problem: deployments probe arbitrary URLs; no endpoint asserts DB/cache/broker/worker liveness (posture gap named in [05/06](../05-quality-engineering/06-observability-and-operations.md); *verify absence upstream first*).
Design: `/healthz` (process up) + `/readyz` (DB SELECT 1, cache round-trip, broker ping optional-flagged, last-heartbeat from a periodic worker task); unauthenticated but information-minimal (no versions, no hostnames); exempt from event middleware (study how `/api/` paths are special-cased — [middleware L111-L115](../../../src/pretalx/common/middleware/event.py#L111-L115)).
Tests: each dependency failure → distinct status; timing budget (<100ms without broker check).
Security: endpoint enumeration hygiene; rate-limit note.
Rollout: docs for reverse-proxy probes; rollback trivial.
Interview story potential: small scope, disproportionate operational literacy signal.

## P6: Finish the fat-model → domain migration for one subsystem (2-4 weeks, the honest refactor)
Problem: the split is mid-flight; pick the app where model shims and stragglers are thickest (measure first: count business-logic methods left on models per app — `editable` and friends on Submission are candidates ([models/submission.py L304-L345](../../../src/pretalx/submission/models/submission.py#L304-L345))).
Value: consistency compounds — every future contributor learns one rule, not "it depends".
Design: inventory → classify (derived state stays on model; *policy* moves); one PR per function family, each behavior-preserving with tests-first characterization; keep shims (house pattern) with deprecation docstrings.
Migration: none (code motion). Tests: characterization before motion — if coverage is thin on a function, write its tests *before* moving it (that's most of the real work; say so).
Security: none new. Performance: none — assert with the pinned-query tests.
Rollout: mergeable slice by slice; abort-friendly (each PR stands alone). This "abortable refactor" property is the senior design feature — name it in your plan.
Open questions: upstream appetite — this is exactly the kind of PR series to *discuss before building* ([07/03 maintainer communication](../07-career-and-collaboration/03-maintainer-communication.md)).
Interview story potential: "how do you refactor a live codebase without a freeze" — the highest-frequency senior interview question there is.

---

Choosing: P2 or P5 first if you want shipped-and-small; P1 or P4 for full-stack storytelling; P3 for algorithm+product; P6 if you're targeting senior roles and can invest. For each, the design note is half the deliverable — write it as if a maintainer will read only it.
