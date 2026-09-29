# Command Cheatsheet

All commands read from the [justfile](../../../justfile) and [CI workflows](../../../.github/workflows/) — **every entry is inferred** (not executed during authoring; see [verification-log.md](verification-log.md)). The justfile requires `uv` and `just`, and forces bash (Windows: use WSL). `just --list` is the authoritative menu.

## Setup

| Task | Command | Notes |
| --- | --- | --- |
| Install everything | `just install-all` | uv sync all extras + frontend `npm ci` |
| Full dev bootstrap | `just dev-setup` | deps → collectstatic → compilemessages → migrate → createsuperuser → seed test event → run |
| Install with chosen extras | `just install --extra=dev --extra=postgres` | |
| Install a plugin | `just install-plugin ../some-plugin` | editable pip install |

## Run

| Task | Command | Notes |
| --- | --- | --- |
| Dev server | `just run` | = `manage.py devserver --skip-checks` from `src/` |
| Any manage.py command | `just run <cmd>` | e.g. `just run shell`, `just run migrate`, `just run makemigrations` |
| Celery worker | `just worker` | needed for real (non-eager) mail/files; eager mode auto-enables when no broker configured ([settings.py L187-L194](../../../src/pretalx/settings.py#L187-L194)) |
| Frontend dev (widget harness) | `just dev-schedule` | Vite dev server |
| npm script passthrough | `just npm <script>` | runs in `src/pretalx/frontend` |

## Test

| Task | Command | Notes |
| --- | --- | --- |
| Whole suite | `just test` | pytest; restores `src/pretalx/locale` afterwards (assumes git!) |
| One file / node | `just test src/tests/mail/test_tasks.py -k retry` | |
| Parallel | `just test-parallel` | xdist, `n=auto` |
| Coverage | `just test-coverage` | term-missing report |
| CI-equivalent locally | `just ci` | fmt + reuse + i18n checks + docs spelling + package check + parallel tests |

Targeted-test idioms: `-k <expr>`, `-x` (stop on first fail), `--lf` (last failed) — standard pytest, unverified against local config quirks.

## Lint / format

| Task | Command |
| --- | --- |
| Format + autofix + template indent + noqa-reason check | `just fmt` |
| Check only (CI mode) | `just fmt-check` |
| Ruff alone | `just check` / `just format` |
| Template lint alone | `just djhtml-check` |
| License headers | `just reuse` |
| i18n tag hygiene | `just blocktranslate-check` |

## Migrations / DB

| Task | Command | Notes |
| --- | --- | --- |
| Make migrations | `just run makemigrations` | |
| Apply | `just run migrate` | |
| DB shell | `just run dbshell` | vendor-dependent |
| Seed demo event | `just run create_test_event` | needs `faker` (dev-setup installs it) |

## Docs / API schema / i18n

| Task | Command |
| --- | --- |
| Build docs | `just docs-build` (or `docs-serve` for live) |
| Regenerate OpenAPI schema | `just api-docs` → writes `doc/api/schema.yml` |
| Update translation catalogs | `just makemessages` |
| Compile translations | `just run compilemessages` |

## Dependency maintenance

| Task | Command |
| --- | --- |
| List outdated direct deps | `just deps-outdated` |
| Bump one dep + relock | `just deps-bump <package> <version>` |

## Docker / deployment

No Dockerfile or compose file found in this repo (**verified absent at the root**; deployment docs live in [doc/](../../../doc/) — consult upstream docs.pretalx.org for the maintained deployment story).

## Codegen

The OpenAPI schema (`just api-docs`) is the only codegen-like artifact found; frontend builds via `just npm build` variants.
