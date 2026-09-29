# Runtime and Tooling Map

## Toolchain

| Tool | Role | Anchor |
| --- | --- | --- |
| **uv** | Python dependency management + venvs; lockfile-driven | [pyproject.toml](../../../pyproject.toml); justfile requires it ([L7](../../../justfile#L7) `require("uv")`) |
| **just** | Task runner — the human interface to everything | [justfile](../../../justfile): `install-all`, `dev-setup`, `run`, `worker`, `test`, `fmt`, `ci` |
| **pytest** (+xdist, cov, django, mock, sugar) | Test runner | `just test` ([justfile L244](../../../justfile#L244)); factories via factory_boy |
| **ruff** | Lint + format (replaces black/isort/flake8) | `just fmt` / `just check`; note the custom `noqa-reasons-check` gate |
| **npm + Vite + Vue** | Public schedule widget and schedule editor | [frontend/package.json](../../../src/pretalx/frontend/package.json), `just npm build`, `just dev-schedule` |
| **Sphinx** | Official docs + generated API schema | `just docs-build`, `just api-docs` |
| **GitHub Actions** | CI: tests matrix, style, docs, strings | [.github/workflows/](../../../.github/workflows/) — tests.yml runs py3.13/3.14 × sqlite/postgres16 |

All commands **inferred** (read from justfile/CI, not executed here — see [verification log](../09-reference/verification-log.md)). The justfile forces bash ([L4](../../../justfile#L4)); on Windows use WSL.

## Configuration model

Not env-var-first: pretalx reads an **INI config file** ([pretalx.example.cfg](../../../src/pretalx.example.cfg)) via `build_config()` ([settings.py L21](../../../src/pretalx/settings.py#L21)), sections like `[site]`, `[database]`, `[celery]`, `[filesystem]`, plus `[plugin:…]` sections passed through to plugins ([settings.py L107-L109](../../../src/pretalx/settings.py#L107-L109)). Transferable point: self-hosted software often prefers config files (ops-editable, commentable) over 12-factor env vars; know both and why.

Key behavioral switch: **no Celery broker configured ⇒ `CELERY_TASK_ALWAYS_EAGER = True`** ([settings.py L187-L194](../../../src/pretalx/settings.py#L187-L194)) — tasks run synchronously in-process. Dev/test "works without a worker" *because of this*, which also means dev hides every async race the curriculum warns about. Senior habit: know which mode you're in before debugging anything async.

Database: SQLite by default (file under the data dir), Postgres via config ([settings.py L197-L199+](../../../src/pretalx/settings.py#L197-L199)); CI runs both — write code that works on both (this is why `unfreeze_schedule` has an explicit SQLite fallback, [release.py L99-L103](../../../src/pretalx/schedule/domain/release.py#L99-L103)).

## Runtime boundaries

| Boundary | Runs | Must not assume |
| --- | --- | --- |
| **Web process** (WSGI — [wsgi.py](../../../src/pretalx/wsgi.py); whitenoise serves static) | views, middleware, forms, serializers | that a request scope exists forever — pass IDs to tasks, not objects |
| **Celery worker** ([celery_app.py](../../../src/pretalx/celery_app.py), `*/tasks.py`) | mail delivery, image processing, file cleanup, schedule-change recompute | request, user, active scope — every task re-establishes scope itself ([mail/tasks.py L180-L186](../../../src/pretalx/mail/tasks.py#L180-L186)) |
| **Browser — server-rendered** | Django templates + progressive JS for cfp/orga/agenda | — |
| **Browser — Vue islands** | schedule widget + schedule editor, built by Vite to static assets, embedded (also on *third-party* sites — the widget) | same-origin: widget endpoints are CORS-open by design ([middleware L111-L115](../../../src/pretalx/common/middleware/event.py#L111-L115)) |
| **Static HTML export** | the entire public agenda baked to files ([agenda/html_export.py](../../../src/pretalx/agenda/html_export.py)) | any server at all — the ultimate read boundary |

Environment variables at a high level: standard Django ones (`DJANGO_SETTINGS_MODULE`), `PRETALX_CONFIG_FILE` for config location (*investigate exact name in [common/settings/config.py](../../../src/pretalx/common/settings/config.py)*), CI sets DB settings via config files ([src/tests/ci_postgres.cfg](../../../src/tests/ci_postgres.cfg), [ci_sqlite.cfg](../../../src/tests/ci_sqlite.cfg)). Never commit secrets; the example cfg documents shape, not values.

## Interview angle

1. "Walk me through what happens between `git clone` and a running dev server" — answer with the `dev-setup` chain (deps → static → i18n compile → migrate → superuser → seed → run) and *why each step exists*.
2. "How do you make a test suite work on two databases?" — matrix CI + writing to the ORM's common subset + explicit vendor fallbacks (cite the release.py example).
3. "Eager Celery in dev: pros/cons?" — pro: no infra to run; con: masks races, timing, retries, serialization bugs (task args must be JSON-safe — you find out only in prod).

Drill: from [justfile](../../../justfile) alone, write the exact commands for: run one test file in parallel; check formatting without changing files; regenerate the API schema. Then verify each against this doc's inferred list.
