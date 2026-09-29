# Modules, Imports, and Tooling

**Reference:** [Python import system](https://docs.python.org/3/reference/import.html), [pyproject.toml spec](https://packaging.python.org/en/latest/specifications/pyproject-toml/)

---

## How Python Imports Work

When Python encounters `import pretalx.submission.models`, it:
1. Looks up `pretalx` in `sys.modules` (already imported? return cached module).
2. If not, finds `pretalx/__init__.py`, executes it top-to-bottom, stores result in `sys.modules["pretalx"]`.
3. Repeats for each sub-package (`submission/__init__.py`, then `models/__init__.py`).
4. Returns the module object.

Module-level code runs exactly once, on first import. This is why mutable module-level globals are dangerous: they persist for the lifetime of the process. It is also why slow imports are expensive: they run at import time, not at call time.

**`sys.modules`** is a plain dict. If a module is in it, subsequent imports skip re-execution. Mutating `sys.modules` directly is possible but dangerous and rare.

---

## Pretalx's Import Constraint: Banned Module-Level Imports

Pretalx enforces a strict rule in [pyproject.toml:254-268](pyproject.toml#L254-L268):

```toml
[tool.ruff.lint.flake8-tidy-imports]
banned-module-level-imports = [
  "PIL",
  "bleach",
  "bs4",
  "cssutils",
  "defusedxml",
  "django.test",
  "markdown",
  "qrcode",
  "qrcode.image.svg",
  "reportlab",
  "vobject",
  "pretalx.agenda.html_export",
  "pretalx.submission.interfaces.cards",
]
```

These modules are slow to import — they involve loading C extensions, building parsers, or reading large datasets. If they are imported at module level, they run when Django starts up and when the first test is collected, adding seconds to startup and test collection.

Instead, they are imported inside the functions that use them:

```python
# from src/pretalx/mail/tasks.py:68
from pretalx.mail.domain import smtp  # noqa: PLC0415 -- leaf
```

The `# noqa: PLC0415` suppresses ruff's warning about imports not being at the top level. The `-- leaf` comment explains this is a "leaf import" (inside a function) to avoid the cost at startup.

> **Senior aside:** *Deferred imports are a performance technique, not a style preference. The rule is: import at the call site when the module is slow or only needed on a specific code path. The `# noqa: PLC0415 -- leaf` comment pattern tells future readers this is intentional, not sloppy. Without the comment, a reviewer might "clean up" the import by moving it to the top — breaking startup performance.*

---

## `pyproject.toml`: Reading It Like a Senior

[pyproject.toml](pyproject.toml) contains the project's dependency graph, tool configuration, and build system declaration. Key sections:

**Runtime dependencies** (`[project].dependencies`): These are pinned with `~=` (compatible release) constraints. `Django[argon2]~=6.0.0` means any 6.0.x that is ≥ 6.0.0 but < 6.1.0. The `[argon2]` extra installs `argon2-cffi`, which is Django's preferred password hasher.

**Dev dependencies** (`[project.optional-dependencies].dev`): `pytest-xdist` enables parallel test execution (`pytest -n auto`). `factory_boy` provides declarative test fixtures. `freezegun` patches `datetime.now()` for deterministic time-sensitive tests.

**Build backend** (`[build-system]`): Uses a custom backend at `_build/backend.py` wrapping setuptools. This is for generating JavaScript assets at package build time. It is unusual; most Python projects use `setuptools` directly.

**Test configuration** (`[tool.pytest.ini_options]`):
```toml
DJANGO_SETTINGS_MODULE = "pretalx.common.settings.test_settings"
testpaths = "src/tests"
pythonpath = "src"
```

`pythonpath = "src"` makes `src/` a root for imports, which is why tests can `from pretalx.submission.models import Submission` without a `src.` prefix.

**Coverage** (`[tool.coverage.report]`): `fail_under = 100`. The team requires 100% coverage. The `exclude_also` block exempts `__repr__`, `__str__`, and `NotImplementedError` from this requirement.

**Ruff lint** (`[tool.ruff.lint]`): `select = ["ALL"]` — enable every rule — with explicit exceptions. The disabled categories tell you about the team's style preferences. Notable disables:
- `ANN` — no type annotations enforced (the team does not use type hints)
- `D` — no docstring style enforcement
- `C901` — no cyclomatic complexity limit enforced

---

## The Package Structure: `src/` Layout

Pretalx uses the `src/` layout: all Python source lives under `src/`, not at the repo root. This is deliberately chosen over the flat layout:

```
src/
  pretalx/          ← importable package
    agenda/
    api/
    ...
tests/
  ...
```

**Why `src/` layout:** It prevents the development version from shadowing installed packages. If `src/` is not on `sys.path`, you cannot accidentally `import pretalx` from the repo root without installing. This catches subtle bugs where you think you are testing the installed package but are actually importing the dev version.

The `[tool.setuptools.packages.find]` section tells setuptools to find packages under `src/`:

```toml
[tool.setuptools.packages.find]
where = ["src"]
include = ["pretalx*"]
exclude = ["pretalx.frontend.node_modules*"]
```

---

## Django App Structure Within the Package

Each Django app in pretalx follows a consistent structure:

```
pretalx/{app}/
  __init__.py
  apps.py           ← AppConfig
  models/           ← Data model definitions
    __init__.py
    {model}.py
  domain/           ← Business logic
    __init__.py
    {concept}.py
    queries/        ← Complex queryset logic
  interfaces/       ← Forms, exporters, presentation
    forms/
    exporters.py
  views/            ← HTTP handlers (in some apps)
  validators/       ← Validation functions
  rules.py          ← Authorization predicates
  signals.py        ← Signal definitions
  receivers.py      ← Signal receivers
  tasks.py          ← Celery tasks
  urls.py           ← URL patterns
```

Not every app has every directory. The pattern is consistent enough to be machine-predictable: if you need to find "where submission state transitions happen," you look in `submission/domain/submission.py`. If you need "validation for a submission field," you look in `submission/validators/`.

> **Senior aside:** *This directory layout is a form of "screaming architecture" — the structure communicates intent before you read a line of code. The alternative (all logic in models, all validation in views) is common in early Django projects and becomes unmaintainable as the codebase grows. pretalx's explicit `domain/` layer is an earned design decision, not cargo cult.*

---

## `__init__.py` and Public APIs

Each `models/` directory has an `__init__.py` that re-exports the public interface:

```python
# from src/pretalx/submission/models/__init__.py (typical pattern)
from pretalx.submission.models.submission import Submission, SpeakerRole
from pretalx.submission.models.review import Review
# ... etc.
```

This means consumers can write `from pretalx.submission.models import Submission` without knowing which file inside `models/` contains `Submission`. The `__init__.py` is the public API boundary.

When you add a new model, you add it to its file AND add an import to `__init__.py`. Forgetting the `__init__.py` import is a common mistake — the model exists and works, but other apps can't import it the standard way.

---

## Configuration System

Pretalx reads configuration from a `.cfg` file (INI format) and environment variables. The config mapping lives in [src/pretalx/common/settings/config.py](src/pretalx/common/settings/config.py):

```python
# from src/pretalx/common/settings/config.py:9-21
CONFIG = {
    "filesystem": {
        "base": {"default": Path(__file__).parent.parent.parent.parent},
        "logs": {"default": None, "env": os.getenv("PRETALX_FILESYSTEM_LOGS")},
        ...
    },
    "database": {
        "backend": {"default": "sqlite3", "env": os.getenv("PRETALX_DB_TYPE")},
        ...
    },
```

Each setting has a `default` (used if neither env nor config file sets it) and an `env` (the environment variable). The settings module reads this config at startup and translates it to Django's `settings` dict.

**Why env vars over config file:** Twelve-factor app principle — config in the environment is easier to manage in containers than config files. The `.cfg` file is the legacy/development path; production deployments typically use env vars.

---

## Pitfall Checklist

- Importing a slow module at module level (PIL, Markdown, bleach). Use deferred imports inside functions and add `# noqa: PLC0415 -- leaf`.
- Adding a model to a `models/` directory without exporting it in `__init__.py`. The model exists but is invisible to importers using the package API.
- Circular imports: App A imports from App B which imports from App A. Django apps are particularly susceptible. The `# noqa: PLC0415` deferred imports sometimes exist specifically to break circular import cycles.
- Relying on import order for side effects. `app.autodiscover_tasks()` finds tasks by convention, not import order.
- Using `from module import *` — hides where names come from and makes `__all__` mandatory for safety.
- Confusing the package name (`pretalx`) with the repo directory. The installable package is `pretalx`; the repo has a `src/pretalx/` path.
- Adding a test file without making it discoverable (missing `__init__.py` in test directories).
- Mutating `sys.path` at module level in tests. Use pytest's `pythonpath` config instead.
- Not pinning transitive dependencies. `pyproject.toml` pins direct deps; the lockfile pins transitives. Without a lockfile-aware install, CI and prod can diverge.
- Assuming `from __future__ import annotations` is active. Pretalx does not enable PEP 563 annotations; string annotations would not be automatically evaluated.

---

## Drills

1. Open [pyproject.toml:253-268](pyproject.toml#L253-L268). For each banned module-level import, find one place in the codebase where it is imported inside a function. Confirm the `# noqa: PLC0415` comment is present.

2. Grep for `from pretalx.submission.models import` across the codebase. Does any import a class that is not exported in `src/pretalx/submission/models/__init__.py`? If so, is that intentional or an oversight?

3. Read [src/pretalx/celery_app.py:18](src/pretalx/celery_app.py#L18). What does `app.autodiscover_tasks()` actually do? Trace how it finds `src/pretalx/mail/tasks.py`.

4. Find the `DJANGO_SETTINGS_MODULE` in [pyproject.toml:143](pyproject.toml#L143). Read [src/pretalx/common/settings/test_settings.py](src/pretalx/common/settings/test_settings.py). What does it override compared to the production settings? Does it use SQLite?

5. Add a print statement at the module level of `src/pretalx/mail/tasks.py` (temporarily). Run `python -m pretalx shell`. Does the print fire immediately, or only when you use the tasks module? Remove the print before committing.
