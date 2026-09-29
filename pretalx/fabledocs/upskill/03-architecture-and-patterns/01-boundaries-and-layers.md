# Boundaries and Layers

A **boundary** is a line where responsibility changes hands; a healthy one has a narrow, explicit contract. This file names each layer in pretalx, what it owns, what it must not own, and where the lines blur — with real examples of both.

## The layer stack

| Layer | Owns | Must not own | Lives in |
| --- | --- | --- | --- |
| **Presentation** (HTML) | HTTP, forms, messages, redirects, permission *checks* | business rules, side-effect ordering | `cfp/views`, `orga/views`, `agenda/views` + templates |
| **Presentation** (API) | serialization, pagination, expansion, API-versioning | same | `api/` |
| **Domain** | write-path orchestration, invariants, side effects, cross-model operations | HTTP, rendering, request objects | `*/domain/` |
| **Domain queries** | reusable read-side query shaping | mutation | `*/domain/queries/` |
| **Model** | schema, cheap derived state, per-instance lifecycle (save/delete hooks), permission tables | multi-model orchestration | `*/models/` |
| **Interfaces** | domain-owned presentation artifacts: forms, exporters | view logic | `*/interfaces/` |
| **Infrastructure** | tenancy, audit, files, tasks-plumbing, i18n, base classes | product features | `common/` |
| **Extension** | plugin contracts | first-party logic | `*/signals.py`, `common/plugins.py` |

## Boundaries that pay rent (study these)

1. **View → domain, both surfaces.** `SubmissionStateChange.do()` calls `set_submission_state` ([orga/views/submission.py L209-L214](../../../src/pretalx/orga/views/submission.py#L209-L214)); the API's accept action imports the *same* function ([api/views/submission.py L54-L59](../../../src/pretalx/api/views/submission.py#L54-L59)). One write path, two protocols. The contract: views translate (form/serializer errors, messages, status codes), domain decides.

2. **Model shims preserving the boundary retroactively.** `Submission.accept()` delegates inward ([models/submission.py L410-L417](../../../src/pretalx/submission/models/submission.py#L410-L417)) with a docstring pointing at the real owner ([L89-L95](../../../src/pretalx/submission/models/submission.py#L89-L95)). This is what an in-progress fat-model → domain-layer **migration** looks like done politely: old call sites keep working, new code has an obvious home. (The `domain/` files' 2025-2026 copyright headers vs the models' 2017 headers tell the refactor's story.)

3. **Domain-owned queries.** `available_tracks_for_submitter` ([domain/submission.py L619-L632](../../../src/pretalx/submission/domain/submission.py#L619-L632)) keeps "what may a submitter pick" out of form `__init__` spaghetti — forms *consume* the queryset. The rule of thumb: if a queryset encodes a business rule, it belongs in domain/queries, not inline in a view.

4. **The plugin boundary.** Extensions get signals with documented kwargs and exception contracts, never imports into plugin internals. Note the inversion: *pretalx* calls *plugins* (`send_robust`), plugins never patch pretalx.

## Boundary leaks and blurs (also study these — judgment is learned from violations)

1. **The model knows the CfP flow.** `_collect_content_fields` needs organiser-customized field labels, so domain code reaches into `event.cfp_flow.get_field_config` ([domain/submission.py L588-L590](../../../src/pretalx/submission/domain/submission.py#L588-L590)) — mail rendering depending on a presentation-configuration object. Defensible (labels *are* organiser content), but the dependency arrow points the wrong way; a `field_labels` lookup owned by the CfP model would be cleaner. *Judgment call, not bug.*

2. **Views still hold orchestration fragments.** The wizard's draft-detection logic ([wizard.py L75-L96](../../../src/pretalx/cfp/views/wizard.py#L75-L96)) mixes HTTP concerns (`request.POST.get("action")`) with flow-control that arguably belongs in `CfPFlow`. Cost shows up as: you cannot unit-test draft semantics without a request.

3. **`Submission.editable`** ([models/submission.py L304-L345](../../../src/pretalx/submission/models/submission.py#L304-L345)) — a 40-line business-rule thicket as a model property, consumed by rules predicates ([can_be_edited](../../../src/pretalx/submission/rules.py#L88-L91)). It sits on the model because everything it reads is reachable from `self`, but it *owns policy* (deadline precedence, review-phase overrides). When it next grows a condition, it should probably move to domain. Watch for this pattern in your own code: properties that started as derived state and became policy.

4. **`cached_property` as an implicit contract across layers.** `event.wip_schedule` is cached; domain code *knows* this and manually invalidates ([release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83)). The cache is a private detail of Event that release.py must remember — hidden coupling. A `refresh()`/explicit accessor would make the contract visible.

## The transferable test for any boundary

Ask three questions of a file: (1) *Who calls me?* (2) *What do I return when things go wrong — exceptions, None, HTTP?* (3) *Could my caller be replaced (API↔UI↔CLI) without me changing?* A clean domain function answers: anyone / typed exceptions / yes. A leaky one answers: "the view" / "I call `messages.error`" / no.

## Drill

Take `invite_speaker` ([domain/submission.py L447-L478](../../../src/pretalx/submission/domain/submission.py#L447-L478)). List its callers (grep), classify every input/output against the three questions, and decide: is the mail-template selection *inside* it a boundary violation (mail concerns in submission domain) or correct ownership (inviting *implies* mail)? Write your verdict in three sentences.
Self-grade — Basic: found both callers (orga view, API). Solid: applied the three questions accurately. Strong: your verdict names the alternative design (an `invitation_created` signal with mail as a receiver) *and* why the direct call is still better here (the mail is not optional — making it an event would hide a requirement).

Interview angle: "how do you structure a Django app beyond MVC?" — describe this exact layering with the state-change example; then volunteer one leak and its cost. Naming a real violation you tolerate *and why* is the strongest architecture signal a mid-level candidate can send. Cross-link: [08/04 system design](../08-interview-prep/04-system-design-from-this-repo.md), [08/03 Q-cards](../08-interview-prep/03-api-and-data-modeling-questions.md).
