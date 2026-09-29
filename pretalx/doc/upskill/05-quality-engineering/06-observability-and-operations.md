# Observability and Operations

## What helps operators here

- deploy and config checks tested in `src/tests/common/test_checks.py:83-228`
- task failure admin email in `src/pretalx/celery_app.py:22-49`
- strict CI and style workflows in `.github/workflows/tests.yml:1-111` and `.github/workflows/style.yml:1-67`

## How would I know this broke?

- CFP submit flow: integration tests fail or users cannot reach `/submit/`.
- Schedule release: domain tests or public agenda version behavior fails.
- Mail delivery: queued mail errors or worker failure notifications.
- Review dashboard: wrong sorting, missing counts, or slow query behavior.

