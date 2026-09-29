# Command Cheatsheet

| Command | Status | Why |
| --- | --- | --- |
| `git status --short` | verified | worktree sanity |
| `rg --files` | verified | file inventory |
| `just install --extra dev` | inferred | install Python deps |
| `just install-npm` | inferred | install frontend deps |
| `just dev-setup` | inferred | local setup |
| `just run` | inferred | start server |
| `just worker` | inferred | start Celery worker |
| `just test` | inferred | run tests |
| `pytest src/tests/cfp/views/integration/test_wizard.py -q` | inferred | focused CFP test |
| `pytest src/tests/schedule/domain/test_release.py -q` | inferred | focused schedule release test |
| `just docs-build` | inferred | build docs |
| `npm run build` from `src/pretalx/frontend` | inferred | frontend build |

Note: `just --list` was attempted and failed in this workspace because `just` is not installed.

