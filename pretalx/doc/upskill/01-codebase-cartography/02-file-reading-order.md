# File Reading Order

## Junior path

| File | Why it matters | What to look for | Do not get distracted by |
| --- | --- | --- | --- |
| `README.rst` | Sets product context | What pretalx does | Marketing language |
| `justfile:7-150` | Defines normal commands | install, run, test, docs | recipes you will not use on day 1 |
| `pyproject.toml:137-190` | Explains tests and coverage | pytest markers, fail-under | the full dependency list |
| `doc/developer/architecture/structure.rst:72-141` | Tells you intended layering | models/domain/interfaces | every historical note |
| `src/pretalx/urls.py:15-35` | Shows app composition | route ownership | debug-only routes |
| `src/pretalx/settings.py:476-625` | Shows runtime middleware and API defaults | `request.event`, auth, DRF | every settings constant |
| `src/pretalx/common/middleware/domains.py:30-150` | Explains event lookup | host/path to event mapping | helper branches |
| `src/pretalx/cfp/views/wizard.py:46-123` | Representative user journey | dispatch and done | messages text |
| `src/pretalx/schedule/domain/release.py:36-89` | Representative transaction | invariants | version string formatting |
| `src/tests/conftest.py:38-119` | Shows how tests differ from runtime | scopes and cache fixtures | unrelated fixtures |

## Mid-level path

Continue with:

| File | Why it matters | What to look for | Do not get distracted by |
| --- | --- | --- | --- |
| `src/pretalx/submission/rules.py:37-162` | Permission vocabulary | object-level authz | wording duplication |
| `src/pretalx/api/permissions.py:18-72` | API enforcement layer | event token scoping | DRF boilerplate |
| `src/pretalx/api/views/submission.py:171-482` | External contract + domain bridge | queryset shaping, actions | schema annotation noise |
| `src/pretalx/mail/tasks.py:21-220` | Async reliability patterns | retries, retryable codes | old compatibility shim details |
| `src/pretalx/orga/views/schedule.py:312-484` | Organizer JSON endpoints | mutations and side effects | template context elsewhere |
| `src/tests/schedule/domain/test_release.py:51-220` | Invariant-based tests | what must never regress | fixture setup detail |
| `src/tests/cfp/views/integration/test_wizard.py:30-486` | behavior coverage | access, resources, drafts | repeated setup helpers |
| `doc/developer/architecture/testing.rst:93-170` | test strategy | unit vs integration | prose repetition |

## Senior path

Finish with:

| File | Why it matters | What to look for | Do not get distracted by |
| --- | --- | --- | --- |
| `src/pretalx/common/middleware/security.py:8-37` | practical abuse reduction | where input is rejected early | “not worth it for now” as laziness instead of deliberate scope |
| `src/pretalx/celery_app.py:22-49` | failure visibility | who gets notified | Celery wiring trivia |
| `src/tests/common/test_checks.py:83-228` | operational guardrails | deploy-time checks | exact warning phrasing |
| `src/pretalx/submission/models/review.py:31-150` | review invariants and hidden coupling | score categories and permissions | model field noise |
| `src/pretalx/submission/domain/review.py:11-87` | derived score lifecycle | recomputation triggers | docstring wording |
| `src/pretalx/frontend/schedule-editor/src/main.js:1-15` | frontend boot boundary | what JS is responsible for | UI styling |
| `src/pretalx/frontend/package.json:1-39` | build/runtime split | scripts, vite, lint | package versions by themselves |

## Pause and predict prompts

- Before opening `src/pretalx/common/middleware/domains.py`, ask: where should event selection live, routing or business logic?
- Before opening `src/pretalx/api/permissions.py`, ask: which layer should stop a token from reading the wrong event?
- Before opening `src/pretalx/schedule/domain/release.py`, ask: what would make schedule publication non-idempotent or race-prone?

