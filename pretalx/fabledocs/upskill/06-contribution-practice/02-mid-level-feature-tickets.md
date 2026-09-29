# Mid-Level Feature Tickets

Ten cross-layer tickets. Each demands a **design note before implementation** (5-10 lines: intent, layers touched, pattern followed, risks, test plan, rollback). Estimates assume you've done modules 01-03. Every ticket: risk + rollback sections are mandatory in your PR text.

---

## M1: Enforce singleton WIP + unique version at the DB
Difficulty: Medium-Hard — 1-2 days. Skills: migrations, constraints, race reasoning.
Story: As a maintainer, I want the invariants "one WIP per event" and "version unique per event" DB-enforced so the self-heal ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) becomes dead code.
Read first: [release.py L36-L89](../../../src/pretalx/schedule/domain/release.py#L36-L89), [02-data-model migration checklist](../03-architecture-and-patterns/02-data-model-and-persistence.md).
Plan: data migration deduping WIPs (reuse self-heal's keep-rule) → `UniqueConstraint(fields=["event","version"])` + `UniqueConstraint(fields=["event"], condition=Q(version__isnull=True))` → translate IntegrityError in `freeze_schedule` to the existing ValueError contract → tests (sequential double-freeze; both DBs).
Risk: SQLite partial-index support; existing dirty data on real instances (migration must not crash mid-upgrade). Rollback: constraints drop cleanly; dedupe is destructive — log what it deletes.
Interview story potential: "I replaced self-healing code with a database constraint" — a top-tier reliability story.

## M2: Conditional-claim fix for `send_draft` double-send
Difficulty: Medium — 1 day. Skills: concurrency, QuerySet.update semantics.
Story: two clicks race the read-then-write guard ([send.py L61-L81](../../../src/pretalx/mail/domain/send.py#L61-L81)).
Plan: replace state flip with `QueuedMail.objects.filter(pk=…, state=DRAFT).update(state=SENDING, …)` and branch on rowcount; keep signals/log semantics; document the pre_send-handler interaction (it may mark sent inside the transaction — preserve that path!).
Risk: the `queuedmail_pre_send` plugin contract — a handler that sends and sets `mail.sent` must still short-circuit; write a plugin-simulation test. Rollback: revert commit; no schema.
Interview story potential: read-then-write → conditional write, with a plugin-contract wrinkle. Excellent depth signal.

## M3: `Event.invalidate_schedule_caches()`
Difficulty: Medium — 0.5-1 day. Skills: refactoring hidden coupling.
Story: manual `del event.wip_schedule` sites ([release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83), [L117-L118](../../../src/pretalx/schedule/domain/release.py#L117-L118)) scatter Event's cache knowledge.
Plan: method on Event next to the cached properties; replace call sites (grep for `del ` + these attrs); test: freeze then read both properties fresh in-scope.
Risk: none material — behavior-preserving; the danger is *missing* a call site (grep evidence in PR). Rollback: trivial.
Interview story potential: "I moved an invalidation obligation next to its source of truth" — small, articulate refactor story.

## M4: Release-notification completion marker
Difficulty: Medium — 1 day. Skills: observability, failure-window reasoning.
Story: crash between freeze-commit and notification generation leaves no marker ([release.py L76-L78](../../../src/pretalx/schedule/domain/release.py#L76-L78); gap documented in [05/06](../05-quality-engineering/06-observability-and-operations.md)).
Plan: log line + (design decision for your note:) either a `notifications_generated` timestamp on Schedule or an ActivityLog action; a management command to re-generate for a version.
Risk: double-notification if re-run — make generation idempotent per (schedule, speaker) or document. Rollback: additive column, reversible.
Interview story potential: "I closed an unobservable failure window" — pairs with the custody-chain debugging story.

## M5: Event setting — auto-send decision mails
Difficulty: Medium-Hard — 2 days. Skills: product-flag plumbing across all layers.
Story: kata 3's request done right: opt-in event setting; when on, accept/reject drafts are sent immediately.
Plan: feature flag or mail_settings key (study [default_mail_settings](../../../src/pretalx/event/models/event.py#L102)-area conventions) → orga settings form + template → `send_state_mail` branches to `send_draft` after `save_draft` → API parity (setting exposed?) → tests both modes + i18n strings.
Risk: bulk accepts blasting mails — respect pending-state flows (staged decisions must *not* auto-send until applied); interaction test mandatory. Rollback: flag default-off; revert safe.
Interview story potential: full-stack feature with a product-safety twist — your best "walk me through a feature you shipped" candidate.

## M6: Reviewer CSV export of their assigned queue
Difficulty: Medium — 1-2 days. Skills: exporter pattern, permission-aware querysets.
Story: reviewers want their queue offline; must respect track limits, phase visibility, and anonymisation.
Read first: [common/exporter.py](../../../src/pretalx/common/exporter.py), an existing CSV exporter under [agenda/](../../../src/pretalx/agenda/) or orga, `defusedcsv` usage (the repo ships it — CSV injection defense; use it, that's why it's there).
Plan: exporter subclass reusing `submissions_for_user`-style narrowing; anonymised field projection when phase demands; tests: track-limited reviewer sees only their rows; formula-injection cell (`=cmd()`) neutralized.
Risk: data leak by projection mistake — the security checklist's item 3 applies verbatim. Rollback: new endpoint, remove cleanly.
Interview story potential: "export with authorization semantics" — better than it sounds; exports are where leaks live.

## M7: Outbox bulk actions hardening
Difficulty: Medium — 1 day. Skills: batch UX + partial failure.
Story: `send_outbox_mails` swallows per-mail exceptions to a log ([queue.py L136-L155](../../../src/pretalx/mail/domain/queue.py#L136-L155)); organisers see "sent" even when some failed.
Plan: return per-mail outcomes; surface "N sent, M failed (see rows)" in the UI/task result; rows already carry error_data — link to a filtered outbox view.
Risk: task-result shape is consumed by progress UI — check consumers. Rollback: message-only change.
Interview story potential: partial-failure UX — an underrated mid-level competency.

## M8: Per-signal plugin timing log
Difficulty: Medium — 1-2 days. Skills: instrumentation, plugin ecosystem empathy.
Story: R4 mitigation from the [critique](../03-architecture-and-patterns/06-architecture-critique.md): operators can't attribute slow requests to plugins.
Plan: a thin timing wrapper where signals with plugin receivers fire in hot paths (wizard steps assembly, veto signals) logging `signal, receiver module, ms` above a threshold; config knob for the threshold.
Risk: overhead in the hot path (time.perf_counter only, no I/O); log noise (threshold default generous). Rollback: config-off.
Interview story potential: "observability before enforcement" as a policy story.

## M9: Draft expiry sweep
Difficulty: Medium-Hard — 2 days. Skills: lifecycle policy, deletion orchestration, comms.
Story: DRAFT submissions live forever (managers hide them; nothing reaps them — *verify: grep for draft cleanup first*). Organisers want abandoned drafts (e.g. untouched 90 days past CfP close) purged, GDPR-friendly.
Plan: management command + optional periodic task; must route deletion through [delete_submission](../../../src/pretalx/submission/domain/submission.py#L106-L135) (file cleanup!); dry-run default; per-event opt-in setting; consider speaker notification mail before deletion (product question — flag it, don't decide it).
Risk: deleting user content — dry-run + logging + opt-in are non-negotiable; drafts with access codes redeemed? (they aren't — creation defers redemption; verify). Rollback: none after deletion — which is *why* the design note matters.
Interview story potential: destructive-operation design — dry-run/opt-in/audit narrative interviews love.

## M10: API — expose `pending_state` to orga tokens only
Difficulty: Medium — 1 day. Skills: serializer families, API versioning discipline.
Story: orga API consumers can't see staged decisions; adding the field publicly would leak decisions to speakers.
Plan: add to the *orga* serializer family only ([api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py)); schema regen (`just api-docs`); tests per family proving absence in public/reviewer shapes; changelog note (additive, no version bump — argue why in the PR).
Risk: the three-family exposure matrix — checklist item 3. Rollback: field removal is breaking once shipped: get the exposure right *now* (that's the lesson).
Interview story potential: "adding a field to an API is a security decision" — concise, memorable.

---

Grading any completed ticket: design note existed before code? tests cover the risk you named? PR text states blast radius + rollback? pattern citation correct? If all four — you're operating at mid level, provably.
