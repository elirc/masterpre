# Side Effects, Async Work, and Reliability

A **side effect** is anything a function does beyond returning a value and writing the rows it owns: mail, files, tasks, signals, caches. Reliability engineering is deciding, per side effect: *when does it run relative to the transaction, what happens if it fails, who notices, and is retrying safe?*

## Inventory: every side-effect class in pretalx

| Class | Mechanism | Anchor | Failure visibility |
| --- | --- | --- | --- |
| Event email | outbox rows + Celery (Flow 4) | [mail/domain/send.py](../../../src/pretalx/mail/domain/send.py) | **excellent** — row returns to DRAFT with error_data in the orga UI |
| System email (resets, invites) | transient Celery, global SMTP pin | [send_system_mail L147-L181](../../../src/pretalx/mail/domain/send.py#L147-L181) | poor by design — logs only, no row |
| File cleanup | Celery after commit, countdown=10 | [FileCleanupMixin L173-L226](../../../src/pretalx/common/models/mixins.py#L173-L226) | silent; orphaned files possible (crash window) |
| Image processing | Celery, countdown=10 | [process_image L228-L237](../../../src/pretalx/common/models/mixins.py#L228-L237) | silent until a missing thumbnail |
| Audit logging | synchronous row insert | [LogMixin.log_action](../../../src/pretalx/common/models/mixins.py#L40-L89) | in-transaction — consistent with the change |
| Plugin hooks | signals, send_robust | [set_submission_state L219-L261](../../../src/pretalx/submission/domain/submission.py#L219-L261) | veto propagates; listener crashes logged only |
| Schedule-change recompute | Celery task per edit | [set_wip_slot → task_update_unreleased_schedule_changes L349-L351](../../../src/pretalx/submission/domain/submission.py#L349-L351) | stale "unreleased changes" badge |
| Cache invalidation | manual `del` of cached_property | [release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83) | stale reads within a request |

Reading this table is the transferable skill: for any codebase, build it, then ask the four reliability questions per row.

## Idempotency — where it exists, where it's assumed

**Idempotent** (safe to repeat): the stale-mail reaper's conditional UPDATE ([queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175)); `update_talk_slots` (reconciles to target state, doesn't append — [domain/submission.py L264-L297](../../../src/pretalx/submission/domain/submission.py#L264-L297)); `apply_invite_addresses` (documented "Idempotent on the parked list" — [L171-L190](../../../src/pretalx/submission/domain/submission.py#L171-L190)); `remove_speaker` (explicit no-op if absent — [L542-L547](../../../src/pretalx/submission/domain/submission.py#L542-L547)). Notice the *shape* of idempotent design: reconcile-to-state and guarded writes, not "do X".

**Not idempotent** (at-least-once ⇒ duplicates possible): `task_send_draft` — SMTP-accept then crash before `mark_sent` means a reaper-reset row can be resent (accepted tradeoff for email); `task_send_transient` — a Celery redelivery re-sends outright. Neither carries a dedup key. That's a *decision*, and the interview-grade summary is: "they chose at-least-once with human-visible duplicates over exactly-once complexity, which is right for email volume this size."

## Timing relative to the transaction — the master decision

Four positions, all used deliberately here:
1. **Inside** — audit log, slot updates: must be atomic with the change.
2. **on_commit** — mail enqueue ([queue_initial_mails](../../../src/pretalx/submission/domain/submission.py#L159-L168)), file cleanup: needs the committed row; loss on crash acceptable *because* a durable artifact (outbox row / periodic sweep opportunity) exists or the effect is cosmetic.
3. **After the atomic block, state-first** — `send_draft`'s SENDING claim then dispatch ([send.py L68-L90](../../../src/pretalx/mail/domain/send.py#L68-L90)): the row is the source of truth; the reaper closes the crash window. This is the outbox pattern's essence.
4. **Post-transaction, unprotected** — freeze notifications ([release.py L76-L78](../../../src/pretalx/schedule/domain/release.py#L76-L78)): a crash leaves released-but-unnotified; recovery is manual. *Possible risk*, tolerable because release is a supervised human action.

When you write new code, literally point at which of the four you're choosing and why. That sentence in a PR description is a mid-level→senior tell.

## Backpressure, timeouts, and missing pieces

- Retry budget + backoff exists for SMTP ([tasks.py L27-L55](../../../src/pretalx/mail/tasks.py#L27-L55)); **no jitter** (thundering-herd on shared SMTP after outage — minor at this scale).
- Bulk sends process serially with progress callbacks ([task_create_mails_for_template](../../../src/pretalx/mail/tasks.py#L167-L198)) — natural backpressure, no fan-out explosion.
- *Investigate*: broker-level rate limits / task time limits (grep celery_app.py and config) — a hung SMTP connection's timeout posture is worth verifying before you'd run this in production.
- No dead-letter queue — terminal failures land in user-visible rows (mail) or logs (everything else). For mail that's arguably *better* than a DLQ; for image processing it means silent loss — a fair improvement ticket.

## Flag it in review: side effects in risky places

Patterns to challenge when you see them (each has a tame example here):
- Side effects in `save()` overrides (FileCleanupMixin queries the DB pre-save and schedules tasks — powerful, but every bulk path silently skips it; the repo *knows*: see delete_submission's one-by-one loop).
- Plugin/third-party code inside transactions (wizard steps, veto signals) — latency and lock time you don't control.
- Fire-and-forget with in-memory state flips (`send_transient` sets `mail.sent` optimistically — [send.py L140-L144](../../../src/pretalx/mail/domain/send.py#L140-L144)).

## Interview angle

- "How do you run background jobs reliably?" → the four timing positions + outbox + reaper, with anchors. ([08/01 Q1/Q7](../08-interview-prep/01-python-django-deep-dive.md), [08/04 Step 4](../08-interview-prep/04-system-design-from-this-repo.md).)
- "What is idempotency, really?" → reconcile-to-state examples above; contrast with a dedup-key approach.
- "Exactly-once?" → doesn't exist end-to-end; show where this repo consciously accepts at-least-once.

Drill: pick `task_process_image`. Write its full reliability profile (timing position, idempotency, retry policy, failure visibility, crash windows) by reading [common/tasks.py](../../../src/pretalx/common/tasks.py). Self-grade — Basic: timing + visibility right. Solid: all five dimensions with anchors. Strong: you propose the one cheapest improvement and its blast radius.
