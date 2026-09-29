# Runtime and Tooling Map

## Tooling

| Tool | Role | Evidence |
| --- | --- | --- |
| `uv` | Python environment and dependency management | `justfile:18-29` |
| `just` | primary command runner | `justfile:7-150` |
| `pytest` | tests | `pyproject.toml:137-156` |
| `coverage` | coverage gate | `pyproject.toml:161-190` |
| `npm` + `vite` | frontend build/dev | `src/pretalx/frontend/package.json:1-39` |
| `ruff`, `djlint`, `djhtml`, `stylelint`, `eslint`, `reuse` | code/style/license checks | `justfile:102-150`, `.github/workflows/style.yml:1-67` |

## Runtime boundaries

- Django server: most HTML and all domain mutations.
- DRF API: token/session-authenticated programmatic surface.
- Celery worker: async mail and task failure reporting.
- Vue/Vite frontend: public schedule UI and schedule editor UI.

## Environment and secrets

High-level secret-bearing areas:
- SMTP/mail settings (`src/pretalx/mail/domain/send.py:147-170`)
- API tokens (`src/pretalx/person/models/auth_token.py:26-152`)
- Django settings and deploy checks (`src/tests/common/test_checks.py:83-228`)

Do not put secrets in docs. Use setup docs and `.env`-style mechanisms described by maintainers.

## Runtime constraints worth remembering

- `request.event` is established through middleware, so many views assume event context already exists (`src/pretalx/common/middleware/domains.py:30-150`).
- Session auth and token auth coexist on some API endpoints because schedule widgets rely on logged-in browser sessions (`src/pretalx/api/views/submission.py:435-482`).
- Frontend code is a supporting layer, not the source of truth for validation or permissions.

