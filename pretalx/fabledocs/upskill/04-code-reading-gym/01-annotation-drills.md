# Annotation Drills

Eight drills. For each excerpt (open the real file — excerpts here are truncated on purpose), annotate on paper: **inputs, outputs, dependencies, invariants, side effects, failure modes**. Then grade against the reference annotation. Don't peek first; the gap between your annotation and the reference is the lesson.

Self-grading rubric (applies to all drills):
- **Basic (1pt each)**: correct inputs/outputs; names the DB writes.
- **Solid (2pts each)**: identifies at least one invariant and one non-obvious dependency (signal, cache, scope).
- **Strong (3pts each)**: identifies a failure mode not stated in comments, and what test would catch it.
Track your total; 16+/24 across a session means you're reading at mid level.

---

## Drill 1 — `set_submission_state`
File: [submission/domain/submission.py L193-L261](../../../src/pretalx/submission/domain/submission.py#L193-L261).

Reference annotation (read only after writing yours):
- Inputs: submission, target state, optional actor, orga flag, from_pending flag.
- Outputs: None (mutation); raises `SubmissionError` if a plugin vetoes.
- Dependencies: veto + notification signals; `update_talk_slots`; mail templates by role; the states enum's `log_actions` map.
- Invariants: same-state transition only clears `pending_state`; `pending_state` always cleared on any real transition; rejected/canceled/withdrawn ⇒ `is_featured=False`.
- Side effects: 2-3-column UPDATE; WIP slot reconciliation; ActivityLog row; decision mail drafted (accept/reject, except un-confirm); two signals.
- Failure modes: **no transaction wrapper here** — callers own atomicity (the orga view wraps in atomic; a raw shell call does not): partial state (state saved, slots failed) is possible when called unwrapped. A veto *after* nothing vs. *before* everything — check ordering yourself.

## Drill 2 — `freeze_schedule`
File: [schedule/domain/release.py L36-L89](../../../src/pretalx/schedule/domain/release.py#L36-L89).

Reference: Inputs: unversioned schedule, name, user, notify flag, comment. Invariants: reserved names refused; a schedule freezes at most once; WIP-create ordering ("dodge race conditions"); visibility ⇔ CONFIRMED-or-break with a start. Side effects: version/published stamped, log entry, visibility flips, bulk slot copy, blocker deletion, notifications (post-transaction), 2 cache `del`s, plugin signal, unreleased-changes recompute. Failure modes: crash after commit before notifications ⇒ released-but-silent; `bulk_create` bypasses per-object save logic (acceptable: slots carry no such logic — verify that claim yourself); notify uses a *re-fetched* schedule — why? (cached relations went stale).

## Drill 3 — `retryable_smtp` + `task_send_draft`
File: [mail/tasks.py L27-L86](../../../src/pretalx/mail/tasks.py#L27-L86).

Reference: the subtlest control flow in the repo. `task.retry()` *raises* `Retry`; it must escape both the `suppress` (it does — only `MaxRetriesExceededError` is suppressed) and the caller's except-clauses (explicit `except Retry: raise`). Invariant: every terminal outcome lands the row in exactly one of {SENT, DRAFT+error}. Failure modes: an exception *inside* `mark_failed` itself; `scopes_disabled` is required (worker has no request scope) — note it wraps the *whole* body, so any query in this task can cross events: correct here, dangerous as a copied template.

## Drill 4 — `EventPermissionMiddleware.__call__`
File: [common/middleware/event.py L53-L142](../../../src/pretalx/common/middleware/event.py#L53-L142).

Reference: Dependencies most people miss: `resolve()` runs URL routing *before* Django's dispatcher does (double resolution per request — perf tradeoff for early event context); the annotation subqueries; plugin visibility 404s. Invariants: everything after L134 runs in `scope(event=event)`; orga URLs require auth except an allowlist; custom-domain events redirect public traffic. Failure modes: an URL kwarg named `event` that isn't an event slug would 404 (fail-closed); the allowlist (`UNAUTHENTICATED_ORGA_URLS`) is a security-sensitive list maintained by hand.

## Drill 5 — `GenerateCode.save`
File: [common/models/mixins.py L323-L354](../../../src/pretalx/common/models/mixins.py#L323-L354).

Reference: Invariants: an object with a code never regenerates; up to 3 attempts on IntegrityError; each attempt wraps downstream `save()` in its own atomic block (so the retry doesn't run inside a broken transaction). Dependencies: `scopes_disabled` in the pre-check (codes are globally unique across events — the DB constraint, not the pre-check, is the guarantee). Failure modes: an IntegrityError from a *different* constraint (not the code) also burns retry attempts and finally re-raises — misattributed errors; `update_fields` mutation adds the code field so narrow saves still persist it.

## Drill 6 — `bulk_create_drafts`
File: [mail/domain/queue.py L49-L114](../../../src/pretalx/mail/domain/queue.py#L49-L114).

Reference: Inputs: template + list of `{user_id, submission_id?, slot_id?}` dicts. Invariants: dedup key is `(user, subject, text)` — same user, same rendered content ⇒ one mail with submissions merged; missing users skipped silently; render failures counted, not raised. Side effects: one transaction for all saves (all-or-nothing *persistence*, but rendering already happened). Failure modes: dedup uses the User *object* as dict key (hash = pk — fine, but only because users were fetched once); locale depends on submission presence — the same user can still get two mails if subjects render differently per locale. Progress callback granularity is per-render, not per-save.

## Drill 7 — `Submission.editable`
File: [submission/models/submission.py L304-L345](../../../src/pretalx/submission/models/submission.py#L304-L345).

Reference: a business-rule thicket as a cached_property. Inputs: implicit — state, deadlines (type-level overrides event-level), access codes, feature flag, review phase. Invariants: drafts editable iff still submittable (with the redemption-count exemption for already-redeemed codes); post-submission editing requires the feature flag. Failure modes: `cached_property` — computed once per instance: check `editable`, change the deadline in the same request/test, and it lies. Note the unsaved-instance escape hatch (always editable) for form previews.

## Drill 8 — `ApiPermission._has_permission`
File: [api/permissions.py L28-L72](../../../src/pretalx/api/permissions.py#L28-L72).

Reference: four ANDed gates: token active/event-scoped → reviewer-anonymisation guard → endpoint+method permission → object-level rules. Invariants: the early `return True` when `view.detail and not obj` is *not* a bypass — DRF calls again with the object (their comment says so; verify by reading DRF's `check_object_permissions` call order). Failure modes: a view forgetting to set `endpoint` silently skips gate 3; `permission_map` overrides the model-derived permission — a typo'd key falls back to model perms without warning. This file is where an IDOR audit starts.

---

Follow-up: convert any two drills into interview narration — 90 seconds each, structure: what it does → the invariant → the failure mode → the test you'd add. That narration *is* the code-review interview round ([08-interview-prep/05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md)).
