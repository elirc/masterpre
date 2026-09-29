# Tooling and Build System

## Python/dev loop

- `just install`, `just run`, `just test`, `just ci`: `justfile:18-94`
- pytest markers and options: `pyproject.toml:137-156`
- docs build: `justfile:87-97`

## Frontend/dev loop

- `npm start`, `npm run build`, `npm run lint`: `src/pretalx/frontend/package.json:6-19`

## CI expectations

- test matrix with Python 3.13 and 3.14, sqlite and postgres: `.github/workflows/tests.yml:1-111`
- style checks: `.github/workflows/style.yml:1-67`

Senior noticing:
- `just` is the intended UX, but a contributor can still reason from `justfile` when the tool is missing locally. That is useful during incident response or constrained environments.

