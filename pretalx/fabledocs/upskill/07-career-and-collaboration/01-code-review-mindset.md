# Code Review Mindset

Review in **layers**, in order — stop escalating once a lower layer fails (no style nits on a PR with a correctness hole):

1. **Does it work?** — happy path, error paths, the diff's own tests run and mean something.
2. **Is it correct?** — invariants held (state machine, tenancy, transactions/side-effect timing); concurrency windows; both DB vendors.
3. **Will it stay correct?** — tests pin the risky part; constraints over conventions where corruption is possible; no new unstated obligations (a new cached_property = a new invalidation duty — who carries it?).
4. **Does it fit?** — follows the house pattern (domain function? scoped manager? rules table row?) or *names why not*; public-contract impact (API fields, signals, URLs, placeholders).
5. **Is it kind to future maintainers?** — naming, docstrings where the code can't speak, i18n on user strings, SPDX header, stated noqa reasons.

## The pretalx-specific checklist

Beyond the generic layers, check every diff here for:
- [ ] New model → `ScopedManager`, `PretalxModel` base, `rules_permissions`, factory, SPDX header
- [ ] New queryset in a view → prefetch/select_related matched to the template; consider a pinned query-count test
- [ ] Write path → routed through a domain function; atomicity ownership stated; side-effect timing (the [four positions](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)) chosen on purpose
- [ ] New Celery task → pk args only, explicit name, scope re-established, retry/terminal policy, deploy-compat if renaming
- [ ] User-visible strings → `gettext`; mails → template/placeholder system, correct send path (draft/transient/system)
- [ ] Serializer/API change → exposure across all three families; schema regenerated
- [ ] New `scopes_disabled()` / `mark_safe` / capability token → security review per the [checklist](../05-quality-engineering/05-security-checklist.md)
- [ ] Deletion or file field → bulk-bypass hazard ([delete_submission lesson](../../../src/pretalx/submission/domain/submission.py#L106-L135))

## Comment phrasing that works

Formula: **consequence + anchor + path**. Severity labels help maintainers triage your review: *blocking / important / optional / question*.

> **blocking**: This enqueues inside the atomic block — the worker can read the row before commit (we hit this before; see the comment in send.py L83-L90). Moving the dispatch after the block, or into `on_commit`, keeps the claim-then-dispatch pattern.

> **question**: Is the double-send here idempotent? If two orga tabs click send, both pass the DRAFT check (L61-64). Fine to punt, but then let's note it in the docstring.

> **optional**: `speakers.count()` in the loop re-queries a prefetched relation — `len(…all())` is free here. Not worth blocking, happy either way.

Anti-patterns: "why didn't you just…" (assumes bad faith), unanchored vibes ("this feels wrong"), rewriting the PR in comments (offer to pair instead), style opinions the formatter doesn't hold (ruff is the arbiter — if ruff passes, the style is done unless there's a *reason*).

Receiving review: respond to every thread (fix, argue with evidence, or explicitly defer with a ticket); never push force-rewrites mid-review without a comment trail; thank people for catches — the reviewer who found your race saved *you* the incident.

## Drill

Review katas 1-8 ([04-code-reading-gym/04-review-katas.md](../04-code-reading-gym/04-review-katas.md)) are the practice range for this file. Additionally: pick any recent real diff you wrote elsewhere and re-review it with the five layers; write the three comments you *should* have received.

Interview angle: "walk me through how you review a PR" — the five layers verbatim, then one concrete catch (use kata 2's transaction removal or kata 8's bulk-import bypass). Behavioral: "a time you pushed back in review" → [08/06 story S6](../08-interview-prep/06-behavioral-star-stories.md).
