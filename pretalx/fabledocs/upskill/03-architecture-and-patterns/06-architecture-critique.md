# Architecture Critique

An owner's assessment: what's strong, what's risky, what I'd change with three months of ownership — every claim labeled **confirmed** (code-verified) or **hypothesis** (needs measurement/reproduction). This file doubles as system-design interview material ([08/04](../08-interview-prep/04-system-design-from-this-repo.md) draws on it directly).

## Strongest design choices (steal these)

1. **Fail-closed tenancy** (confirmed): scope activation in middleware + ScopedManager everywhere + auditable `scopes_disabled()` escape hatches. The best available answer to "one filter away from a breach" in app-level multi-tenancy. ([Flow 5](../01-codebase-cartography/05-key-flows.md).)
2. **One write path per operation, shared by UI and API** (confirmed): domain functions; permission tables on models feeding both surfaces. This is why the API could be rebuilt (legacy serializers exist) without touching business logic.
3. **Immutable schedule versions** (confirmed): converts the hardest cache/consistency problems into copies; enables the static HTML export and permalinks. ([Flow 3](../01-codebase-cartography/05-key-flows.md).)
4. **Human-visible failure for the highest-stakes side effect** (confirmed): mail failures return to an editable outbox row with error details ([queued_mail.py L186-L190](../../../src/pretalx/mail/models/queued_mail.py#L186-L190)). Observability for operators, not just engineers.
5. **Governed exceptions** (confirmed): lint-exception reasons are themselves linted ([tools/check_plc0415_reasons.py](../../../tools/check_plc0415_reasons.py)); deploy-compat task shims ([mail/tasks.py L89-L108](../../../src/pretalx/mail/tasks.py#L89-L108)); the audit-log honesty docstring. A culture of *stated* tradeoffs.
6. **Extension without forking** (confirmed): signal-based plugin API with veto/contribution/notification tiers, `send_robust` isolation.

## Risks and tradeoffs (prioritized)

### R1 — Read-then-write races on singleton invariants (hypothesis, strong evidence)
Concurrent `freeze_schedule` / duplicate WIP schedules: the guard is app-level ([release.py L41-L44](../../../src/pretalx/schedule/domain/release.py#L41-L44)), the self-heal in [event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601) documents real occurrences ("No idea how this happens"). Same shape in `send_draft`'s double-send guard ([send.py L61-L64](../../../src/pretalx/mail/domain/send.py#L61-L64)).
**Fix**: partial unique index `(event) WHERE version IS NULL`; unique `(event, version)`; `select_for_update` in freeze; conditional-UPDATE claim in send_draft (`UPDATE … SET state='sending' WHERE state='draft'`, check rowcount). **Migration path**: dedupe data first (reuse the self-heal's keep-rule), add constraints, keep self-heal for one release as a canary, then delete it. **Test strategy**: transaction-level tests (two connections) on Postgres only; unit tests for the claim helper. **Blast radius**: small — the constraint can only reject writes that were already corrupting an invariant.

### R2 — Convention-enforced state machine (confirmed as design, hypothesis as risk)
Nothing prevents `submission.state = X; submission.save()`. Every current caller behaves ([set_submission_state](../../../src/pretalx/submission/domain/submission.py#L193-L261)); the risk is the *next* contributor or plugin.
**Fix options** (escalating cost): a custom `save()` assertion when `state` changes without a flag set by the domain function (cheap, catches accidents); DB CheckConstraint on legal values (already implicit via choices — make it explicit); a transition-matrix check in `clean()`. I'd ship the first only — the convention plus review has held for years; heavy machinery would tax plugins. *Being able to argue "do less" with reasons is the senior move here.*

### R3 — cached_property invalidation debt (confirmed pattern, hypothesis on impact)
Manual `del` sites must track every cached property whose inputs a domain function changes ([release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83)). Miss one → stale reads for the rest of the request (or the object's life in a worker).
**Fix**: an `Event.invalidate_schedule_caches()` method co-located with the properties, called by domain code — moves the obligation next to its source of truth. Test: freeze then read both properties in one scope. Small, safe, high-leverage refactor — a perfect mid-level PR (see [06/02 ticket M3](../06-contribution-practice/02-mid-level-feature-tickets.md)).

### R4 — Plugin code in hot/critical paths (confirmed design cost)
Wizard steps and veto listeners run third-party code inside request transactions ([flow.py L50-L55](../../../src/pretalx/cfp/flow/flow.py#L50-L55); [set_submission_state L219-L225](../../../src/pretalx/submission/domain/submission.py#L219-L225)). A slow plugin = held locks; a buggy veto = blocked submissions.
**Mitigation, not fix** (extension is the product's soul): document latency budgets for plugin authors; add per-signal timing logs so operators can *attribute* slowness (observability before enforcement).

### R5 — Silent failure classes for non-mail side effects (confirmed)
Image processing / file cleanup fail into logs only; no reconciliation sweeps exist for orphaned files (contrast: mail has its reaper). **Fix**: a weekly cleanup command comparing storage to FileFields (dry-run first — [ticket J7](../06-contribution-practice/01-good-first-tickets.md)); accept meanwhile.

### R6 — Hand-maintained security allowlists (confirmed shape)
`UNAUTHENTICATED_ORGA_URLS` ([middleware L29-L38](../../../src/pretalx/common/middleware/event.py#L29-L38)) and the CORS-exempt set ([L111-L115](../../../src/pretalx/common/middleware/event.py#L111-L115)) are correct today; they drift by nature. **Fix**: pin with tests that enumerate them ([ticket J11](../06-contribution-practice/01-good-first-tickets.md)) — cheap executable contracts.

## What I'd change owning this for 3 months

Month 1 — *make invariants mechanical*: R1 constraints + tests; R6 pin tests; query-count tests on the three hottest views. Month 2 — *reduce hidden coupling*: R3 invalidation method; signal-timing logs (R4); publish the side-effect table ([04-side-effects](04-side-effects-async-and-reliability.md)) into contributor docs. Month 3 — *pay the biggest product-debt with leverage*: an orphaned-file sweep (R5) and finish the models→domain migration for the one app where shims still dominate (measure first: count call sites of model shims vs direct domain calls). Notably **not** on the list: microservices, async Django, rewriting the plugin system — the architecture's boring choices are load-bearing.

## Confirmed issues vs. hypotheses — summary

| # | Status | One-line |
| --- | --- | --- |
| R1 | hypothesis w/ code evidence | singleton races lack DB constraints |
| R2 | design fact; risk hypothetical | state machine by convention |
| R3 | pattern confirmed | cache invalidation is manual and scattered |
| R4 | design cost, confirmed | plugins share transactions |
| R5 | confirmed | non-mail side effects fail silently |
| R6 | confirmed shape | security allowlists unpinned by tests |

Full register with likelihood/impact scoring: [09-reference/risk-register.md](../09-reference/risk-register.md).

Interview use: pick R1 or R3 and rehearse it as a two-minute "tell me about a design risk you identified" story — evidence, fix, migration, test, blast radius, and the *restraint* paragraph from R2. That last part is what separates "critic" from "owner."
