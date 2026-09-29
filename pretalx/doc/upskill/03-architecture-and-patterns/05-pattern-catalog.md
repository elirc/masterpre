# Pattern Catalog

## Pattern: Layered app structure
**Problem it solves:** prevents every app from collapsing into giant model or view files.
**General shape:** split app code into `models`, `domain`, `interfaces`, and outer entry points.
**Real example:** `doc/developer/architecture/structure.rst:72-141`
**Second example:** `src/pretalx/api/views/submission.py:54-59`
**Why this implementation works:** the architecture is documented and repeated in feature code.
**Failure modes:**
- teams ignore the structure under delivery pressure
- `common/` becomes a dumping ground
**Use it when:**
- the app has multiple workflows and contracts
**Avoid it when:**
- you only have one tiny model and one tiny view
**Drill:** find one place where code correctly delegates from a view to domain logic.

## Pattern: Request context via middleware
**Problem it solves:** every view needs consistent event/domain context.
**General shape:** derive shared context early, then let downstream code assume it.
**Real example:** `src/pretalx/common/middleware/domains.py:30-150`
**Second example:** `src/pretalx/common/middleware/security.py:8-37`
**Why this implementation works:** the request is normalized once.
**Failure modes:**
- hidden coupling to middleware order
- tests that accidentally bypass middleware assumptions
**Use it when:**
- many routes share contextual lookup
**Avoid it when:**
- only one endpoint needs the logic
**Drill:** identify which later layers assume `request.event` already exists.

## Pattern: Explicit transaction around publish
**Problem it solves:** keeps public and editable schedule state consistent.
**General shape:** validate inputs, perform multi-row changes atomically, emit side effects after key state is coherent.
**Real example:** `src/pretalx/schedule/domain/release.py:52-89`
**Second example:** `src/pretalx/cfp/views/wizard.py:46-48`
**Why this implementation works:** related schedule changes succeed or fail together.
**Failure modes:**
- partial schedule copies
- duplicate visible slots
**Use it when:**
- multiple rows must represent one user-visible fact
**Avoid it when:**
- the action is a trivial single-row update
**Drill:** list the rows that are coupled by schedule release.

## Pattern: Derived state recomputation helper
**Problem it solves:** centralizes how a cached/derived value is updated.
**General shape:** compute from current related rows, persist result, expose helper callers must use.
**Real example:** `src/pretalx/submission/domain/review.py:11-33`
**Second example:** `src/pretalx/event/models/event.py:575-612`
**Why this implementation works:** consumers do not duplicate math.
**Failure modes:**
- stale score values
- callers forget to trigger recompute
**Use it when:**
- reads need precomputed values often enough to justify persistence
**Avoid it when:**
- on-demand computation is cheap and simpler
**Drill:** find another derived flag or property in the event/schedule area.

## Pattern: Access-code exception path
**Problem it solves:** allows controlled bypass of normal CFP timing gates.
**General shape:** enforce normal policy, then allow a narrow explicit override path.
**Real example:** `src/pretalx/cfp/views/wizard.py:61-70`
**Second example:** `src/tests/cfp/views/integration/test_wizard.py:70-87`
**Why this implementation works:** the exception is visible and tested.
**Failure modes:**
- override becomes broader than intended
- expired codes still pass
**Use it when:**
- policy needs rare, auditable exceptions
**Avoid it when:**
- you are papering over unclear main rules
**Drill:** describe how you would test expiry and scope.

## Pattern: Two-step authz in API
**Problem it solves:** prevents coarse token checks from leaking object data.
**General shape:** check event/token scope first, then endpoint permission, then object permission.
**Real example:** `src/pretalx/api/permissions.py:18-72`
**Second example:** `src/pretalx/person/models/auth_token.py:87-99`
**Why this implementation works:** each boundary answers a different question.
**Failure modes:**
- event mismatch leaks
- expand parameters reveal hidden data
**Use it when:**
- APIs expose cross-cutting resources with different audience roles
**Avoid it when:**
- all access is uniform and object-free
**Drill:** explain why reviewer expansions are specially restricted.

## Pattern: View delegates to domain mutation
**Problem it solves:** keeps transport and workflow logic separated.
**General shape:** parse request, call domain helper, serialize response.
**Real example:** `src/pretalx/api/views/submission.py:337-432`
**Second example:** `src/pretalx/cfp/flow/steps.py:218-254`
**Why this implementation works:** business rules stay reusable.
**Failure modes:**
- view duplicates logic
- helper API becomes too broad
**Use it when:**
- multiple surfaces need the same mutation
**Avoid it when:**
- the change is pure presentation
**Drill:** find one API action that still contains more than transport logic.

## Pattern: Compatibility shim instead of breaking rename
**Problem it solves:** supports existing integrations during transition.
**General shape:** old entry point forwards to new behavior with narrow compatibility code.
**Real example:** `src/pretalx/mail/tasks.py:89-109`
**Second example:** `src/pretalx/api/urls.py:26-37`
**Why this implementation works:** change can ship without instant ecosystem breakage.
**Failure modes:**
- shim lives forever
- old and new behavior diverge
**Use it when:**
- public contract changes are unavoidable
**Avoid it when:**
- no external callers exist
**Drill:** identify one deprecation removal criterion.

## Pattern: Retry only retryable failures
**Problem it solves:** avoids noisy repeated failure on permanent errors.
**General shape:** classify exceptions/codes, retry with backoff only when likely transient.
**Real example:** `src/pretalx/mail/tasks.py:21-55`
**Second example:** `src/tests/mail/test_tasks.py:93-235`
**Why this implementation works:** async reliability stays intentional.
**Failure modes:**
- permanent failures loop
- transient failures get dropped too early
**Use it when:**
- external systems fail intermittently
**Avoid it when:**
- operation is not safe to repeat
**Drill:** name a mail failure that should not be retried.

## Pattern: Permission rule helpers
**Problem it solves:** keeps auth logic reusable and testable.
**General shape:** small predicates express actor/resource conditions.
**Real example:** `src/pretalx/submission/rules.py:37-162`
**Second example:** `src/pretalx/submission/models/review.py:100-150`
**Why this implementation works:** callers ask clear questions.
**Failure modes:**
- combinatorial growth without tests
- subtle actor distinctions hidden in names
**Use it when:**
- multiple surfaces enforce the same permission idea
**Avoid it when:**
- the rule is purely local and one-line
**Drill:** compare speaker edit rules to reviewer visibility rules.

## Pattern: Scope-aware test harness
**Problem it solves:** keeps tests explicit about event isolation assumptions.
**General shape:** disable scopes broadly where needed, leave them active where integration realism matters.
**Real example:** `src/tests/conftest.py:38-60`
**Second example:** `src/tests/cfp/views/integration/test_wizard.py:110-118`
**Why this implementation works:** unit tests stay ergonomic and integration tests stay realistic.
**Failure modes:**
- tests pass only because scopes are disabled
- contributors forget which test level they are in
**Use it when:**
- global query filters exist
**Avoid it when:**
- no scope system is present
**Drill:** explain why scope disabling is dangerous in auth tests.

## Pattern: Query annotation for dashboard shaping
**Problem it solves:** computes sorting and aggregate display values at queryset time.
**General shape:** annotate counts and scores, then sort once in DB.
**Real example:** `src/pretalx/orga/views/review.py:108-134`
**Second example:** `doc/developer/architecture/testing.rst:231-248`
**Why this implementation works:** avoids Python-side loops and supports richer ordering.
**Failure modes:**
- N+1 on related data
- unreadable view logic
**Use it when:**
- list views need derived columns
**Avoid it when:**
- the list is tiny and complexity hurts more than it helps
**Drill:** inspect which annotations the review dashboard uses.

## Pattern: Public vs WIP version split
**Problem it solves:** separates organizer iteration from public truth.
**General shape:** maintain editable working version and released public version.
**Real example:** `src/pretalx/event/models/event.py:575-612`
**Second example:** `src/pretalx/agenda/views/schedule.py:46-83`
**Why this implementation works:** organizers can keep editing after release.
**Failure modes:**
- wrong version served
- organizer edits leak publicly
**Use it when:**
- publishing is distinct from drafting
**Avoid it when:**
- edits should always be instantly live
**Drill:** explain how `latest`, `wip`, and current release differ.

## Pattern: Early garbage-input rejection
**Problem it solves:** blocks known-bad scanner traffic before deeper layers explode noisily.
**General shape:** detect malformed input centrally and return `400`.
**Real example:** `src/pretalx/common/middleware/security.py:8-37`
**Second example:** `src/tests/common/middleware/test_security.py:34-80`
**Why this implementation works:** log noise and error clutter go down.
**Failure modes:**
- overly broad rejection breaks legitimate traffic
- blind spot for other request types
**Use it when:**
- abuse pattern is known and cheap to detect
**Avoid it when:**
- validation needs rich domain context
**Drill:** why does the middleware skip multipart payload inspection?

## Pattern: Frontend as bounded enhancement
**Problem it solves:** adds rich interaction without moving all ownership client-side.
**General shape:** mount a small app into a server-owned page and call focused JSON endpoints.
**Real example:** `src/pretalx/frontend/schedule-editor/src/main.js:1-15`
**Second example:** `src/pretalx/orga/views/schedule.py:312-429`
**Why this implementation works:** server remains source of truth.
**Failure modes:**
- duplicated validation logic
- contract drift between JS and Python
**Use it when:**
- one feature benefits from richer UI
**Avoid it when:**
- backend contracts are still unstable
**Drill:** trace one editor action to its Django endpoint.

