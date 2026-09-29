# Testing Strategy

## Observed layers

| Layer | Evidence | Use it for |
| --- | --- | --- |
| Unit | `pyproject.toml:151-156`, `doc/developer/architecture/testing.rst:93-115` | pure logic and local invariants |
| Integration | `doc/developer/architecture/testing.rst:121-170` | request/database/domain interactions |
| E2E | `pyproject.toml:151-156` | full-stack confidence where needed |
| Query-count/performance guard tests | `doc/developer/architecture/testing.rst:231-248`, `src/tests/agenda/views/integration/test_schedule.py:231-287` | N+1 prevention |

## What not to test

- Framework behavior already guaranteed by Django/DRF.
- Private implementation details when the contract can be tested one layer higher.

## Fixtures and isolation

- scope handling: `src/tests/conftest.py:38-60`
- cache fixture: `src/tests/conftest.py:101-119`
- signal handler helpers: `src/tests/conftest.py:169-204`

