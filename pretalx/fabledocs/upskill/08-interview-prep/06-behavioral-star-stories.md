# Behavioral STAR Story Worksheets

Nine worksheets. Sources are honest: some come from *completing* tickets/projects in [06-contribution-practice](../06-contribution-practice/README.md) (do the work, then the story is yours in first person); others are legitimately framed as "deep study of a production codebase" — a real, tellable activity. Never claim shipped work you didn't ship; interviewers probe details and the collapse is unrecoverable.

Rehearsal check applies to every story: **under 2 minutes? concrete numbers/names? ends with impact + what you'd do differently?**

---

## S1: Learning a complex codebase fast
Prompts: "Tell me about ramping up on unfamiliar code" / "How do you approach a legacy system?"
Source: this curriculum itself.
S: Needed production-grade Django depth beyond CRUD apps. T: Build working expertise in pretalx (~670 source files, multi-tenant, plugin ecosystem) without a team to ask. A: Systematic method — entry points → middleware → one aggregate's full lifecycle → write paths → test conventions; traced six flows end-to-end with annotated tables; kept a verification log separating evidence from inference. R: Could locate the enforcement layer for any invariant (tenancy, state machine, outbox) and identified two real concurrency risks with code evidence.
Evidence to cite: the custody-chain and invariant-table techniques; specific flows by name.
Senior-signal details: "I read the self-healing code as evidence of a historical race" — reading code as *forensics*.
Resume bullet: Reverse-engineered a 670-file production Django codebase; documented six core flows and two latent concurrency defects with remediation plans.

## S2: Finding a race condition (technical depth)
Prompts: "Hardest bug" / "A time you found something others missed."
Source: [ticket J14](../06-contribution-practice/01-good-first-tickets.md) / [M2] — *complete at least the analysis before telling this*.
S: Mail outbox double-send guard was read-then-write. T: Determine exploitability and fix shape. A: Reconstructed the interleaving (two requests both observe DRAFT), verified the claim window in code, designed a conditional-UPDATE claim preserving a plugin pre-send contract. R: Race documented/eliminated; pattern audit found the same shape in schedule release.
Senior-signal: the *pattern generalization* step (one bug → class of bugs → audit).
Resume bullet: Identified and fixed a check-then-act race in a transactional outbox, preserving plugin API contracts.

## S3: Choosing boring technology (judgment)
Prompts: "A time you argued against complexity" / "Tech-choice tradeoff."
Source: [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md) R2's restraint argument; system-design step 6.
Shape: recommended *not* adding enforcement machinery (DB triggers/state-machine framework) because convention + review had held for years and the machinery would tax the plugin ecosystem; instead shipped the cheap assertion. Impact framing: engineering time redirected to a constraint that *was* worth it (M1).
Senior-signal: cost-of-defense proportional to risk; "do less" with reasons.

## S4: Cross-layer feature end to end
Prompts: "Walk me through something you shipped" / "A feature spanning frontend and backend."
Source: complete [M5 or M6](../06-contribution-practice/02-mid-level-feature-tickets.md) (or P1) first.
Worksheet: S — organisers needed X; T — design across settings/domain/UI/API with an unforgiving exposure matrix; A — design note first, flag default-off, tests on both surfaces, i18n; R — merged/working + the interaction you caught in design (pending-state × auto-send) rather than production.
Senior-signal: the caught-in-design interaction is the story's crown — lead with it.

## S5: Debugging under ambiguity
Prompts: "Production issue with unclear symptoms."
Source: [D2 mails-stuck round](05-debugging-and-code-review-rounds.md) — after you've run it twice.
Shape: custody-chain narrative; twist — "the bug was a product decision" (outbox by design); resolution — operator documentation + an opt-in automation flag rather than a code 'fix.'
Senior-signal: distinguishing defect from design, and shipping the *cheapest correct* remedy.

## S6: Disagreeing with a senior/maintainer
Prompts: "A time you disagreed with authority" / "Pushed back on a decision."
Source: review rounds R1/R3; the [escalation ladder](../07-career-and-collaboration/03-maintainer-communication.md).
Shape: restated their case stronger than they made it → evidence (corruption scenario / missing threat model) → reversible-path offer. Result: decision changed *or* documented risk with a trigger to revisit — both are wins; say which and why.
Rehearsal trap: keep the counterpart sympathetic; villain stories fail.

## S7: A mistake and its correction
Prompts: "Tell me about a failure."
Source: genuinely yours — but this repo supplies the *category* if needed: a fix that patched a symptom (wrapped code in scopes_disabled to silence an error) before understanding fail-closed design; caught in review; internalized enforcement-layer thinking ([D4](05-debugging-and-code-review-rounds.md)).
Structure requirement: your error → detection → repair → the *system* you changed so it can't recur (checklist item, test, habit). No system change = incomplete answer.

## S8: Improving team process
Prompts: "Something you improved beyond code."
Source: the governance patterns you studied — pitch adopting them: warnings-as-errors with dated ignores; lint-exception reasons that are themselves linted; PR five-field template.
Shape: observed recurring review friction → proposed mechanized convention → adoption + measurable drop in nit-round-trips. (If you haven't done this at work yet — do it next sprint; the story requires ~3 weeks of lead time. Plan now.)

## S9: Scope-cutting under deadline
Prompts: "Delivering with constraints" / "Prioritization."
Source: any senior project's rollout section — e.g. P3's greedy-over-ILP decision, P2's dry-run-first shipping.
Shape: full solution vs. deadline → named the 20% delivering 80% (explainable greedy; read-only sweep) → shipped with the upgrade path documented. Senior-signal: the cut was *architectural* (abortable, additive), not just "fewer features."

---

## Mapping table (fill in your final picks)

| Prompt class | Primary | Backup |
| --- | --- | --- |
| Ramp-up / learning | S1 | S5 |
| Hardest technical | S2 | D3-based variant |
| Conflict / pushback | S6 | S3 |
| Failure | S7 | — |
| Shipped feature | S4 | S9 |
| Beyond-code impact | S8 | S1 |

Rehearse the six primaries to under two minutes each; record; cut filler ruthlessly. One story per prompt class is enough — depth beats inventory.
