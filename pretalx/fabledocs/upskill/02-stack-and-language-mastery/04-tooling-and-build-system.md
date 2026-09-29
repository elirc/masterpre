# Tooling and Build System

How code becomes a running, shippable thing here — and the transferable model of a healthy toolchain: *one entry point (just), one lock (uv), one formatter (ruff), CI runs what humans run.*

## 1. Dependency management: uv

[pyproject.toml](../../../pyproject.toml) is the single source: runtime deps (pinned with `~=` compatible-release ranges), extras (`dev`, `devdocs`, `postgres`, `redis`), build backend. `just install-all` = `uv lock --upgrade && uv sync --all-extras` + `npm ci` ([justfile L25-L29](../../../justfile#L25-L29)). Notice the *dependency hygiene tooling built into the justfile*: `deps-outdated` and `deps-bump` are small Python scripts inside just recipes ([justfile L74-L100](../../../justfile#L74-L100)) — the repo treats dependency drift as routine maintenance with tooling, not an annual crisis. Transferable: compatible-release pins + lockfile = reproducible installs with controlled drift.

Sharp edge: optional extras mean **import errors are config errors** — `redis` missing isn't a bug if the extra wasn't installed. Check extras before debugging imports.

## 2. Task runner: just

The [justfile](../../../justfile) is the operational README. Patterns worth stealing: `[working-directory(…)]` attributes instead of `cd &&` chains; `[group(…)]` for discoverable `just --list`; recipes-as-scripts (`[script('python3')]`); a `ci` target that runs *the same gates CI runs* ([L211-L212](../../../justfile#L211-L212)) so "works on my machine" and "works in CI" are one command apart; and `test` restoring locale files after pytest touches them ([L244-L245](../../../justfile#L244-L245) — a `git checkout -- src/pretalx/locale` tail, which tells you compiled translations get dirtied by test runs; note it assumes a git checkout, which this working copy currently isn't).

## 3. Quality gates: ruff + custom lints

`just fmt` = ruff format + ruff check --fix + djhtml (Django template indenter) + **noqa-reasons-check** ([tools/check_plc0415_reasons.py](../../../tools/check_plc0415_reasons.py)): every `# noqa: PLC0415` (deferred import) must carry an allowed reason string. That is governance-as-code — exceptions to lint rules are themselves linted. Other custom gates: `blocktranslate-check` (i18n hygiene), `reuse` (SPDX license headers on every file — you saw them atop each source file). When you add a file, run `just fmt-check` mentally: header, format, template indent, stated noqa reasons.

## 4. Frontend build: Vite + Vue islands

[frontend/](../../../src/pretalx/frontend/) holds two apps (schedule widget, schedule editor) + shared styles, built by Vite ([vite.config.js](../../../src/pretalx/frontend/vite.config.js)), output consumed as Django static assets; `just npm <script>` proxies in ([justfile L57-L58](../../../justfile#L57-L58)). The widget ships as an embeddable bundle for third-party sites (checksum handling in [agenda/views/widget.py](../../../src/pretalx/agenda/views/widget.py); tests stub it — [conftest.py L86-L98](../../../src/tests/conftest.py#L86-L98)). Model to carry: **islands architecture** — server-rendered pages with mounted JS apps where interactivity pays, not SPA-everything.

## 5. Packaging and release

`pretalx` ships to PyPI (built via `_build.py` + `release-check-package` in the ci recipe). Self-hosted deployments `pip install pretalx` — which is *why* public contracts (plugin signals, template blocks, config keys) are versioned carefully, and why the Celery task-name compatibility shim exists for rolling deploys ([mail/tasks.py L89-L108](../../../src/pretalx/mail/tasks.py#L89-L108)).

## 6. CI: what actually runs

[.github/workflows/](../../../.github/workflows/): `tests.yml` (pytest matrix: py3.13/3.14 × sqlite/postgres16, coverage on latest), `style.yml` (format/lint gates), `docs.yml`, `strings.yml` (translations), `build.yml`. The matrix is the reason for dual-database discipline in code ([SQLite fallback in release.py L99-L103](../../../src/pretalx/schedule/domain/release.py#L99-L103)).

## Interview angle

1. "Walk me through your ideal CI pipeline" — describe this one: same-commands-locally (`just ci`), matrixed environments, style gates including custom governance lints, coverage as a report not a religion.
2. "How do you manage dependency updates?" — compatible-release pins + lockfile + `deps-outdated` routine; contrast with `==`-pin-everything (stale) and unpinned (roulette).
3. "Monorepo tooling?" — this is the small-scale version: two toolchains (uv/npm) coordinated by one runner; know when that stops scaling.
4. "How would you enforce a team convention mechanically?" — the noqa-reasons-check story is a superb concrete answer.

Drill: without opening the justfile, write the commands to (a) run CI-equivalent checks locally, (b) build the API schema docs, (c) run one test file with coverage. Verify. Basic: 2 of 3. Solid: 3 of 3. Strong: you also know which of them mutate the working tree (test → locale files; fmt → code).
