# Debugging and Code-Review Interview Rounds

Timed simulations converted from earlier modules. Run each with a timer and, ideally, a friend playing interviewer (their script is included). Narrating your process *is* the assessment — silence reads as flailing even when your thinking is sound.

## Format cheatsheet (say this structure out loud as you work)

Debugging: "Let me reproduce → I'll fork the problem space into A/B → cheapest probe for that fork is → root cause → here's the regression test." Review: "First pass: does it work / correctness; second: will it stay correct; third: fit and kindness. My findings by severity are…"

---

## Debugging round D1 (25 min): The vanished talk
Setup (interviewer reads): "An accepted talk isn't on the published schedule. Here's the codebase; speaker swears it was accepted. Go."
Expected path: data-vs-render fork → slot visibility on released schedule → the CONFIRMED-only invariant ([release.py L59-L65](../../../src/pretalx/schedule/domain/release.py#L59-L65)) → root cause: accepted-not-confirmed → regression test.
Interviewer follow-ups: "Organiser says confirming is the speaker's job — is this a bug at all?" (Product-vs-defect discussion — the *strong* candidate proposes a release-time warning listing accepted-unconfirmed talks, small blast radius.) "Where would you add the warning?" ([schedule/domain/warnings.py](../../../src/pretalx/schedule/domain/warnings.py) exists — finding it under time pressure is bonus signal.)
Grading: fork named ≤5min (junior-pass); invariant found via code not guessing (mid); product framing + proportionate fix (senior edge). Full walkthrough: [05/03 scenario 1](../05-quality-engineering/03-systematic-debugging.md).

## Debugging round D2 (25 min): Mails stuck
Setup: "Speakers report no acceptance emails. Prod logs and DB access available (simulated: the outbox rows are in state DRAFT)."
Expected path: custody chain (created→queued→sent→delivered) → discovers accept only *drafts* mail ([send_state_mail](../../../src/pretalx/submission/domain/submission.py#L354-L373)) → "working as designed; outbox needs flushing" → then the follow-up trap: interviewer changes rows to SENDING, ageing 2h → reaper knowledge ([queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175)) + dead-worker diagnosis.
Grading: custody-chain framing early (mid signal); resists "fix" for designed behavior (senior signal — say "this is a product decision, the fix is operator docs or M5's flag").

## Debugging round D3 (30 min): The duplicate WIP
Setup: "Schedule editor 500s. `Schedule.objects.filter(version__isnull=True).count()` returns 2 for the event."
Expected path: invariant identification → self-heal discovery ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) → race reconstruction in `freeze_schedule` (read-then-write guard) → constraint-based fix + dedupe migration.
Follow-ups: "Why didn't the self-heal fire?" (only that accessor path heals); "Write the partial unique index." ([M1](../06-contribution-practice/02-mid-level-feature-tickets.md) is the full answer.)
Grading: treating self-healing code as evidence, not mystery (senior tell); constraint > lock > app-check preference articulated.

## Debugging round D4 (20 min): ScopeError in a new task
Setup: "Your teammate's new Celery task crashes: 'A scope on dimension event needs to be active.' They ask you to just wrap it in scopes_disabled()."
Expected path: explain the fail-closed design → the correct pattern (fetch scopes-disabled, then `scope(event=…)` — [mail/tasks.py L180-L186](../../../src/pretalx/mail/tasks.py#L180-L186)) → why blanket-disable is the exact hole the library plugs.
Grading: this one is pure judgment; the pass bar is refusing the easy fix *kindly*, with the pattern in hand. ([05/03 scenario 3](../05-quality-engineering/03-systematic-debugging.md).)

---

## Review round R1 (20 min): The transaction remover
Diff: review kata 2 ([04/04](../04-code-reading-gym/04-review-katas.md)) — removing the wizard's `@transaction.atomic` for "performance".
Interviewer plays the author, pushes back: "It's been slow for users, this fixes it."
Pass: blocking finding (partial multi-model writes in `done()`) with the concrete corruption scenario; counter-offer (narrow the block, demand the profile). Senior edge: empathy + evidence ("let's get the flamegraph; if the transaction is the cost, narrowing to done() keeps correctness").

## Review round R2 (20 min): The bulk importer
Diff: kata 8 — direct `objects.create` import loop bypassing the domain layer.
Pass: names *all three* invariant bypasses (logs, slots, code-collision safety); knows `bulk_create` would also skip GenerateCode; proposes routing through `create_submission` in one transaction.
Follow-up: "It's 10x slower through the domain function." — expected answer: measure; correctness first; `generate_unique_codes` exists for the actual bottleneck.

## Review round R3 (25 min): The security PR
Diff: kata 7 — token hashing + timing-safe compare.
Pass: asks for the threat model before the diff line-by-line; identifies the URL-reconstruction break and the migration/dual-read need; redirects effort to expiry.
This round tests the rarest review skill: **rejecting good-sounding security theater without sounding dismissive of security.** Rehearse the phrasing.

---

## Self-scoring rubric across all rounds

| Signal | Junior pass | Mid pass | Senior edge |
| --- | --- | --- | --- |
| Structure narrated aloud | sometimes | consistently | structure adapts when evidence surprises |
| Anchors | greps effectively | goes *to* the right file class first | cites invariants and their enforcement layer |
| Fix quality | patches symptom | root cause + regression test | constraint/design fix + blast radius + restraint |
| Communication | answers questions | frames tradeoffs unprompted | disagrees warmly with evidence |

Record every round (audio). The delta between attempt 1 and attempt 3 of the *same* round is the fastest interview-readiness gain available — the cram plan schedules repeats deliberately.
