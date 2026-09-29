# Writing Tests Here

## Recipes

1. Happy path:
   - example: CFP wizard start works `src/tests/cfp/views/integration/test_wizard.py:30-36`
2. Validation failure:
   - example: missing title stays on info step `src/tests/cfp/views/integration/test_wizard.py:98-107`
3. Permission/privacy failure:
   - example: resource leakage prevented `src/tests/cfp/views/integration/test_wizard.py:440-458`
4. Async side effect:
   - example: mail retries/failures `src/tests/mail/test_tasks.py:93-235`
5. Derived-state update:
   - example: unreleased schedule changes reset on release `src/tests/schedule/domain/test_release.py:194-220`
6. Query-count protection:
   - example: agenda schedule N+1 checks `src/tests/agenda/views/integration/test_schedule.py:231-287`

## Commands

- `inferred`: `pytest src/tests/cfp/views/integration/test_wizard.py -q`
- `inferred`: `pytest src/tests/schedule/domain/test_release.py -q`
- `inferred`: `pytest src/tests/mail/test_tasks.py -q`

