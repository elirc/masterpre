# Senior Build Projects

## Project 1: Security review and hardening of organizer JSON mutation endpoints

- Problem statement: some organizer schedule endpoints are `csrf_exempt`, and the threat model should be explicit.
- Product value: higher confidence in organizer mutation safety.
- Likely files: `src/pretalx/orga/views/schedule.py`, auth/middleware tests
- Migration plan: add tests first, then tighten protections incrementally
- Test plan: authz, CSRF/session, happy-path editor actions
- Rollout/rollback: feature-flag if behavior changes for existing clients

## Project 2: Review dashboard performance and query observability pass

- Problem statement: heavily annotated dashboards can degrade quietly.
- Product value: faster organizer review workflows.
- Likely files: `src/pretalx/orga/views/review.py`, related query helpers, tests

## Project 3: Compatibility surface inventory and deprecation policy draft

- Problem statement: redirects and shims exist but are scattered.
- Product value: safer future API and task migrations.
- Likely files: `src/pretalx/api/urls.py`, `src/pretalx/mail/tasks.py`, docs

## Project 4: Event-scope boundary documentation and test tightening

- Problem statement: `request.event` and `django-scopes` are powerful but easy to misunderstand.
- Product value: fewer cross-event bugs from contributors.
- Likely files: middleware docs/tests, query helper docs

## Project 5: Mail delivery operability improvements

- Problem statement: async delivery is only as good as its failure visibility.
- Product value: fewer silent organizer-facing communication failures.
- Likely files: `src/pretalx/mail/tasks.py`, `src/pretalx/celery_app.py`, docs/tests

