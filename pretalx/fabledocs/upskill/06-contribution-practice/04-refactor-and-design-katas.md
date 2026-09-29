# Refactor and Design Katas

Eight katas. Unlike tickets, these are *practice* — do them on a branch, grade yourself, throw them away (or keep the write-up as a portfolio artifact). Each has self-grading criteria; several feed timed interview rounds in [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md).

## K1: Fix a boundary leak (2-3h)
Take the flow-config dependency in mail building ([_collect_content_fields reaching into event.cfp_flow](../../../src/pretalx/submission/domain/submission.py#L588-L590); analyzed in [03/01](../03-architecture-and-patterns/01-boundaries-and-layers.md)). Design (don't necessarily implement) the inversion: who should own field labels?
Self-grade — Basic: names the leak's direction. Solid: proposes a concrete owner (CfP model exposing `field_labels(step)`) with call-site diffs sketched. Strong: also weighs "leave it" honestly (single call site, stable config shape) and states the trigger that would justify the refactor (a second consumer).

## K2: Design an outbox for a *new* side effect (2h, paper only)
pretalx gains webhooks ("POST to organiser's URL on schedule release"). Design delivery with the mail outbox as your template ([Flow 4](../01-codebase-cartography/05-key-flows.md)): row model, states, retry classification (which HTTP statuses?), reaper, UI surface, SSRF defenses ([security checklist row](../05-quality-engineering/05-security-checklist.md)).
Self-grade — Basic: row+worker+retries. Solid: state machine mirrors QueuedMail with error visibility; SSRF allowlist/no-redirect/private-IP rules. Strong: signature scheme (HMAC + timestamp), idempotency key for receivers, and the *product* decision (per-event secret rotation UI) — plus what you'd deliberately ship without (dead-letter UI v1).

## K3: Split a module (3-4h)
[submission/domain/submission.py](../../../src/pretalx/submission/domain/submission.py) is 671 lines mixing lifecycle, speakers, mail-content building, and option queries. Propose the split (e.g. `lifecycle.py`, `speakers.py`, existing `queries/`), define what each may import, and write the *mechanical* migration plan (grep-driven, one commit per move, shims for public names).
Self-grade — Basic: coherent grouping. Solid: import-direction rules stated; no cycles introduced (check mail/schedule imports!). Strong: identifies which names are public API for plugins (grep pretalx-plugin templates for imports — honestly answer "unknown" and state how you'd find out).

## K4: Remove duplication without creating coupling (2h)
`bulk_create_drafts` ([queue.py L49-L114](../../../src/pretalx/mail/domain/queue.py#L49-L114)) and `send_state_mail` ([domain/submission.py L354-L373](../../../src/pretalx/submission/domain/submission.py#L354-L373)) both do render-template-then-save-draft per recipient with locale resolution. Extract or don't?
Self-grade — Basic: sees the similarity. Solid: names the *differences* that resist extraction (dedup grouping, progress, failure counting vs. simple loop). Strong: concludes with the rule "duplication is cheaper than the wrong abstraction," specifies the minimal shared helper that IS safe (`locale_for(user, submission)`), and stops there.

## K5: Improve type safety where it pays (2-3h)
Add annotations + a TypedDict to exactly one boundary: the recipient dicts flowing into [task_create_mails_for_template](../../../src/pretalx/mail/tasks.py#L167-L198) → [bulk_create_drafts](../../../src/pretalx/mail/domain/queue.py#L49-L57). Run a one-off mypy pass on just those files.
Self-grade — Basic: TypedDict with total=False for optional keys. Solid: annotations survive mypy `--strict` on the touched functions; Celery-serialization note (TypedDict is erased at runtime — the contract is documentation + checker, not enforcement). Strong: a 5-line PR-description arguing scope ("boundaries only, no model annotations") matching [02/03's ROI analysis](../02-stack-and-language-mastery/03-type-system-and-contracts.md).

## K6: Design a migration with a failure story (2h, paper)
Plan M1's constraints ([mid ticket M1](02-mid-level-feature-tickets.md)) as if for 5,000 self-hosted instances upgrading from up to 2 years back: dedupe rules, constraint order, what happens when the migration fails halfway on someone's SQLite file from 2024.
Self-grade — Basic: additive-first ordering. Solid: idempotent dedupe (re-runnable), per-DB-vendor notes. Strong: the support-load analysis — what error message the failed instance shows and the docs paragraph you'd ship alongside; migrations are UX for operators.

## K7: Reduce a hidden N+1 (2-3h, requires running env — else paper)
Audit the agenda talk page or the orga review list for per-row property queries (`median_score`-style — [models/submission.py L548-L560](../../../src/pretalx/submission/models/submission.py#L548-L560)). Measure, fix with prefetch/annotation, pin with a query-count test.
Self-grade — Basic: found one, fixed it. Solid: pinned count test; explains prefetch-vs-annotate choice. Strong: the fix lives in a reusable queryset method (house pattern: [with_sorted_speakers](../../../src/pretalx/submission/models/submission.py#L46-L52)), not inline in the view.

## K8: Write the RFC (2h)
Choose M5 (auto-send decision mails) and write the RFC per [07/02's template](../07-career-and-collaboration/02-writing-prs-and-rfcs.md): problem, non-goals, design, alternatives (incl. "don't"), risks, rollout, open questions — max 1.5 pages.
Self-grade — Basic: all sections filled. Solid: alternatives get real arguments, not strawmen; pending-state interaction addressed. Strong: a maintainer could say yes/no from your doc alone without reading code; open questions are *decidable* questions, not hedges.

---

Meta-kata (do after any three): write a 10-line retrospective — which kata changed how you'd write production code this week, and what will you do differently in review? If the answer is "nothing," redo the kata you rushed.
