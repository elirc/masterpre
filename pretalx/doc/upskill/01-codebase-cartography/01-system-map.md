# System Map

## Repo shape

pretalx is a single Python application repository with multiple Django apps and a colocated frontend workspace. It is not a monorepo in the "many deployables" sense, but it does have multiple runtime surfaces.

Evidence:
- `src/pretalx/urls.py:15-35`
- `doc/developer/architecture/structure.rst:26-71`
- `src/pretalx/frontend/package.json:1-39`

```text
pretalx/
|- src/pretalx/
|  |- common/      shared infrastructure, middleware, helpers
|  |- event/       event and organiser models
|  |- submission/  proposals, reviews, speakers, resources
|  |- cfp/         public submission flow
|  |- agenda/      public schedule and exports
|  |- orga/        organizer UI
|  |- api/         DRF API
|  |- mail/        queued and transient email
|  |- schedule/    schedule release and scheduling domain logic
|  |- frontend/    Vite/Vue bundles for schedule surfaces
|- src/tests/      pytest suite
|- doc/            Sphinx docs
|- .github/        CI, templates, contribution metadata
```

## Ownership map

| Area | Primary files | What it owns | What it should not own |
| --- | --- | --- | --- |
| Routing and app composition | `src/pretalx/urls.py:15-35`, `src/pretalx/*/urls.py` | URL entry points and plugin composition | Business rules |
| Shared runtime concerns | `src/pretalx/settings.py:476-625`, `src/pretalx/common/middleware/domains.py:30-150` | Middleware, domain routing, auth wiring, CSP | Event-specific product decisions |
| CFP flow | `src/pretalx/cfp/views/wizard.py:46-123`, `src/pretalx/cfp/flow/steps.py:196-439` | Proposal intake and submitter journey | Public schedule rendering |
| Submission domain | `src/pretalx/submission/*`, `src/pretalx/submission/rules.py:37-162` | Proposal state, review visibility, speaker relations | Low-level request parsing |
| Organizer UI | `src/pretalx/orga/views/*.py` | Backoffice screens and mutations | Public anonymous flows |
| Public agenda | `src/pretalx/agenda/urls.py:37-112`, `src/pretalx/agenda/views/schedule.py:46-133` | Public schedule views and exports | Reviewer workflows |
| API | `src/pretalx/api/urls.py:40-105`, `src/pretalx/api/permissions.py:18-72` | External contracts, authz, serialization | HTML rendering |
| Async/mail | `src/pretalx/mail/tasks.py:21-220`, `src/pretalx/celery_app.py:22-49` | Retries, queue processing, task failure handling | Request/response UI |
| Frontend bundles | `src/pretalx/frontend/schedule/src/main.js`, `src/pretalx/frontend/schedule-editor/src/main.js:1-15` | Schedule widget/editor interactivity | Core domain rules |
| Tests | `src/tests/conftest.py:38-119`, `doc/developer/architecture/testing.rst:8-170` | Regressions, invariants, N+1 protection | Product runtime |

## Public interfaces vs internals

Public interfaces:
- HTTP routes under `cfp`, `agenda`, `orga`, and `api`
- API serializers and viewsets (`src/pretalx/api/views/submission.py:171-570`)
- schedule exports (`src/pretalx/agenda/views/schedule.py:86-100`)
- plugin URLs loaded at startup (`src/pretalx/urls.py:15-29`)

Private internals:
- domain helpers under `submission/domain`, `schedule/domain`, `mail/domain`
- middleware shaping `request.event`
- test utilities and factories

## Runtime surfaces

- Browser-rendered organizer and CFP pages: Django templates.
- Public schedule widget and schedule editor: Vue/Vite bundles.
- API consumers: DRF token or session auth.
- Background worker: Celery tasks for mail and other async work.

## Senior noticing

- `common/` is both useful and dangerous. The architecture doc itself calls out that it can become a junk drawer (`doc/developer/architecture/structure.rst:46-48`).
- Multi-domain routing is a first-class boundary, so event lookup is not just "which event ID is in the URL" (`src/pretalx/common/middleware/domains.py:30-150`).
- Plugin URL loading means startup behavior depends on installed apps, so “grep all routes” is necessary but not sufficient (`src/pretalx/urls.py:15-29`).

## Verification Notes

- Files inspected: `src/pretalx/urls.py`, `src/pretalx/settings.py`, `doc/developer/architecture/structure.rst`, `src/pretalx/frontend/package.json`
- Commands: `rg --files`, `Get-ChildItem src/pretalx -Directory`

