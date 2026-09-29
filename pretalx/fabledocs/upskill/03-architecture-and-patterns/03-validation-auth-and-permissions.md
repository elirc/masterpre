# Validation, Authentication, and Permissions

Three different questions, constantly confused in interviews and in code review:
- **Validation**: is this data acceptable?
- **Authentication (authn)**: who is this?
- **Authorization (authz)**: may *this* identity do *this* to *this object*?

## The validation layer map

| Layer | Owns | Example | Bypassed by |
| --- | --- | --- | --- |
| Browser/HTML | UX hints only | required attrs in templates | everything — never trust |
| Form / Serializer | per-surface shape + UX rules | wizard step forms ([cfp/flow/steps.py](../../../src/pretalx/cfp/flow/steps.py)); [SubmissionOrgaSerializer](../../../src/pretalx/api/serializers/submission.py) | shell, other surface |
| Domain guards | invariants of operations | reserved names / double-freeze ([release.py L39-L46](../../../src/pretalx/schedule/domain/release.py#L39-L46)); veto signals | raw model saves |
| Model `clean()` / field validators | cross-field normalization | content-locale fallback ([models/submission.py L380-L387](../../../src/pretalx/submission/models/submission.py#L380-L387)); `MinValueValidator(1)` on slot_count | `.save()` without `full_clean()` (the default!) |
| DB constraints | last line: uniqueness, FK, PROTECT | `code` unique; `unique_together` on SpeakerRole | nothing |

The senior question per rule: *"what happens at each lower layer if the upper one is bypassed?"* Example: slot_count `MinValueValidator` stops a form, but a serializer that forgets to run it, or a shell write, stores 0 — then [update_talk_slots](../../../src/pretalx/submission/domain/submission.py#L264-L297) would compute `diff = count - 0` and delete all slots. Rules that would corrupt state if bypassed belong at the DB (CheckConstraint) — that's the argument pattern, use it in reviews.

## Authentication surfaces

- Session auth for humans (cfp/orga/agenda); login redirect handling in the middleware ([_handle_orga_url, event.py L43-L51](../../../src/pretalx/common/middleware/event.py#L43-L51)) with an explicit allowlist of unauthenticated orga URLs ([L29-L38](../../../src/pretalx/common/middleware/event.py#L29-L38)) — hand-maintained, security-sensitive.
- Token auth for the API: `UserApiToken` with `.active()` expiry filtering ([api/auth.py L10-L25](../../../src/pretalx/api/auth.py#L10-L25)), *scoped to events and endpoints* ([has_endpoint_permission check, api/permissions.py L49-L55](../../../src/pretalx/api/permissions.py#L49-L55)) — tokens are capabilities, not identities-with-everything.
- Secondary, capability-style authn: invitation tokens ([SubmissionInvitation.token](../../../src/pretalx/submission/models/submission.py#L646-L667)), review codes, access codes — *possession of a link grants a narrow power*. Each one is an authz bypass **by design**; each deserves an entry in your threat model (expiry? single-use? logged?).

## The authorization stack (four layers, from Flow 5)

1. **Scope** — you can't even *query* another event's rows: [middleware](../../../src/pretalx/common/middleware/event.py#L134-L138) + ScopedManager.
2. **Teams** — permission sets per organiser/event ([get_permissions_for_event](../../../src/pretalx/person/models/user.py#L316-L351)).
3. **Rules predicates** — object-state-aware grants composed per action ([Meta.rules_permissions](../../../src/pretalx/submission/models/submission.py#L218-L258)); note how *product rules* (review phases, feature flags, deadlines) flow into authz: [reviewer_can_change_submissions](../../../src/pretalx/submission/rules.py#L20-L25), [is_cfp_open](../../../src/pretalx/submission/rules.py#L53-L57).
4. **Queryset narrowing** — list views additionally filter (`submissions_for_user`, reviewer track limits — [orga/views/submission.py L160-L178](../../../src/pretalx/orga/views/submission.py#L160-L178)); the API adds token-event and anonymisation gates ([api/permissions.py L36-L47](../../../src/pretalx/api/permissions.py#L36-L47)).

**IDOR** (insecure direct object reference) is what layer 4 + 3 together prevent: knowing a URL/code must not grant access. Object lookups happen *within* scope, then rules run per object. The audit method: for any detail view, find (a) the queryset it fetches from, (b) the permission it requires, (c) whether the permission's predicate actually inspects the object (not just the event). Do this for one API endpoint today.

## What a junior misses vs. what a senior checks

| Junior misses | Senior checks |
| --- | --- |
| authz on *state transitions* (can_be_withdrawn is about the object's state, not the user) | every action in `rules_permissions` maps to exactly the intended predicate pair |
| that `has_perm` on wrong object types returns silent False | predicate `getattr(obj, "submission", obj)` polymorphism — feeds correct object everywhere? |
| capability links (review codes) bypass everything | are capabilities revocable, expiring, logged? ([public_review_link_active gates on state+flag](../../../src/pretalx/submission/models/submission.py#L347-L353)) |
| speaker names as data | anonymisation as a *flow property*: the API refuses reviewers who could deanonymise via expand ([api/permissions.py L40-L47](../../../src/pretalx/api/permissions.py#L40-L47)) |
| "the form validates it" | what happens when the serializer path or a shell write skips the form |

## Interview angle

- "Explain authn vs authz" — answer with the four-layer stack, not definitions ([08/03 cards Q1-Q5](../08-interview-prep/03-api-and-data-modeling-questions.md)).
- "How would you find an IDOR?" — the three-point audit method above, verbatim.
- "Where should validation live?" — the layer map + the bypass question. Interviewers love "rules that corrupt state on bypass go to the DB."

Drill: pick `"update"` in the rules table (`can_be_edited & is_speaker | orga_can_change_submissions`). Enumerate every condition inside `editable` ([models/submission.py L304-L345](../../../src/pretalx/submission/models/submission.py#L304-L345)) and produce the full truth table for: draft owner after deadline with access code; speaker after acceptance with feature flag off; orga on a rejected proposal. Self-grade — Basic: 2/3 rows right. Solid: 3/3 with anchors. Strong: you also caught that `editable` is cached per instance and could serve a stale answer within one request after a deadline-crossing write (contrived but real — say when it matters: long-running exports).
