# Review Katas

Eight fake PRs to review. Each: author intent, diff summary (fake code, labeled), the real files it resembles, then expected findings graded **Blocking / Important / Optional** and one example of well-phrased review language. Review the diff *before* reading findings. Findings are worth nothing unphrased — write your comments out.

---

## Kata 1: "Add speaker count to orga submission list"

Author intent: show `N speakers` per row.
Fake diff summary (labeled illustrative):
```python
# Illustrative fake code: not from this repo
# orga/views/submission.py (template context unchanged elsewhere)
# template: {{ submission.speakers.count }} speakers
```
Files this resembles: [orga/views/submission.py L165-L178](../../../src/pretalx/orga/views/submission.py#L165-L178).
Expected findings — Blocking: none (it works). Important: `.count()` per row = N+1; the queryset already prefetches speakers ([with_sorted_speakers](../../../src/pretalx/submission/models/submission.py#L46-L52)) so `{{ submission.speakers.all|length }}` or an `annotate(Count("speakers"))` is free; pick one and be consistent with house style. Optional: pluralization/i18n of "speakers".
Good comment: > "This works, but adds one query per row (the list view is our hottest orga page). The queryset already prefetches speakers — `|length` on the prefetched relation, or a `Count` annotation, keeps us at constant queries. Happy to pair if useful."

## Kata 2: "Speed up wizard by removing the transaction"

Author intent: `@transaction.atomic` on wizard dispatch "makes requests slow"; PR removes it ([wizard.py L47](../../../src/pretalx/cfp/views/wizard.py#L47)).
Expected findings — Blocking: `done()` performs multi-step persistence (user step + each step's `done()` — [L105-L124](../../../src/pretalx/cfp/views/wizard.py#L105-L124)); without atomicity a failure mid-way creates a user account with a half-created submission. The claim is also unmeasured. Important: if latency is real, the fix is narrowing the atomic block to `done()`, not deleting it. Optional: add a comment in code explaining *why* the transaction exists (this PR proves it's non-obvious).
Good comment: > "Blocking: `done()` writes across several models; dropping atomic means a crash between the user step and the submission step leaves partial state we have no cleanup for. Could we scope the transaction to `done()` instead, and attach the profiling that motivated this?"

## Kata 3: "Send acceptance mails immediately"

Author intent: organisers forget the outbox; change [send_state_mail](../../../src/pretalx/submission/domain/submission.py#L354-L373) to call `send_draft(mail)` right after `save_draft`.
Expected findings — Blocking: this changes a *product* decision (human review before decision mails) unilaterally — needs the maintainers/product, not just code review; bulk accept during a review meeting would blast speakers instantly, including mistakes (the pending-state feature exists precisely to stage decisions — [L376-L401](../../../src/pretalx/submission/domain/submission.py#L376-L401)). Important: if auto-send is wanted, it should be an event setting default-off. Optional: outbox-reminder UI as the root-cause fix.
Good comment: > "The code is right but the behavior is a policy change: today the outbox is a deliberate safety valve (staged decisions + editable drafts). Suggest we split this into an opt-in event setting and get an ack from maintainers on the default."

## Kata 4: "Fix flaky test by disabling scopes"

Author intent: a failing integration test now wraps its whole body in `scopes_disabled()`.
Files this resembles: [conftest scope policy L38-L60](../../../src/tests/conftest.py#L38-L60).
Expected findings — Blocking: the test now can't catch cross-event leaks — the exact bug class scopes exist for; the "flake" was probably an assertion outside a scope (legitimate) or ordering leakage that [_reset_translation_state](../../../src/tests/conftest.py#L71-L83)-style isolation should fix. Important: house policy is explicit — unit tests scopes-off via marker, integration tests scoped with `scopes_disabled()` only around *assertions*. Optional: rename the test to state what it integrates.
Good comment: > "Wrapping the body in scopes_disabled trades the flake for a blind spot. Can we keep the request path scoped and move only the ORM assertions into `with scopes_disabled():`? That's the pattern conftest documents (L38-44)."

## Kata 5: "Add `related_name='+'` cleanup and drop unused ActivityLog rows on submission delete"

Author intent: "orphaned logs are clutter" — cascade-delete logs when a submission is deleted.
Files this resembles: [delete_submission](../../../src/pretalx/submission/domain/submission.py#L106-L135), [LogMixin.delete](../../../src/pretalx/common/models/mixins.py#L146-L157).
Expected findings — Blocking: deletion history is the log's *purpose* — the code deliberately logs deletions on the `log_parent` (event) so the trail survives; deleting logs reverses an explicit design. Important: generic-FK "cascade" would have to be hand-rolled and would race the delete-log write. Optional: if clutter is real, filter the *display*, not the data.
Good comment: > "The audit trail is designed to outlive the object (see LogMixin.delete → parent logging). If the motivation is UI clutter, let's filter the timeline view instead of destroying history — happy to review that version."

## Kata 6: "Refactor: move set_submission_state onto the model"

Author intent: "cleaner OO" — make it a `Submission.set_state()` method.
Expected findings — Important (not blocking — it's defensible, that's the point): the domain split is an in-progress architectural direction (2026-dated domain files; model shims kept thin with docstrings pointing inward — [models/submission.py L89-L95](../../../src/pretalx/submission/models/submission.py#L89-L95)); reversing it needs an argument addressing *why* the split exists (mail/schedule/signal imports would drag into models — the import-cycle noqa story). Optional: if ergonomics is the itch, the shims already provide `submission.accept()`.
Good comment: > "This moves against the models→domain direction the codebase is mid-migration on (see the shim docstrings + the PLC0415 policy for why domain imports can't live in models). What ergonomic gap are the existing shims not covering?"

## Kata 7: "Harden invite tokens"

Author intent: security PR — invitation token comparison switched to `secrets.compare_digest`, token length doubled, tokens hashed at rest.
Files this resembles: [SubmissionInvitation](../../../src/pretalx/submission/models/submission.py#L646-L667), token lookup in cfp views.
Expected findings — Important: hashing-at-rest breaks the URL-reconstruction property (`urls.base` interpolates the raw token — [L665-L667](../../../src/pretalx/submission/models/submission.py#L665-L667)) and every outstanding invitation email — needs a migration + dual-read window; timing-safe compare is moot if lookup is `get(token=…)` (DB index comparison, standard practice — state the actual threat model). Blocking: none of the three changes carries a stated attack it prevents. Optional: token *expiry* is the highest-value missing control — suggest as the follow-up.
Good comment: > "Before we take the migration cost: which attack does each change stop? DB-lookup tokens aren't meaningfully timing-attackable, and hashing breaks all in-flight invite links unless we dual-read. Expiry would buy more safety for less breakage — want to scope that instead?"

## Kata 8: "Bulk import: create 500 submissions fast"

Author intent: a management command looping `Submission.objects.create(...)` then `submission.speakers.add(...)`, no logs, no slots, `bulk_create` "optimization" commented out.
Files this resembles: [create_submission](../../../src/pretalx/submission/domain/submission.py#L36-L103), [GenerateCode.generate_unique_codes](../../../src/pretalx/common/models/mixins.py#L283-L321).
Expected findings — Blocking: bypasses `create_submission` — no audit logs, no slot reconciliation, no code-collision safety at volume (that's what `generate_unique_codes` exists for), speakers added without positions. Important: per-row create in a loop is fine at 500 (don't over-optimize into `bulk_create`, which would *also* skip GenerateCode.save!) — correctness first; wrap in one transaction; scope handling for a command (no request!). Optional: `--dry-run`.
Good comment: > "Imports must route through `create_submission` or we lose logs/slots/invariants — the speed win isn't worth divergent write paths. One transaction around the loop + the bulk code generator gets us both safety and speed."

---

Scoring per kata: Blocking found = 2, each Important = 1, phrased kindly and specifically = +1. 24+/32 across all eight ≈ ready for review rounds. Language rules: name the *consequence*, cite the *anchor*, offer a *path* ("could we…"), never "why didn't you just". More in [07/01-code-review-mindset.md](../07-career-and-collaboration/01-code-review-mindset.md).
