# System Map

## Shape: a modular Django monolith

Single installable Python package (`pretalx`, built from [pyproject.toml](../../../pyproject.toml)), one Django project ([src/pretalx/settings.py](../../../src/pretalx/settings.py), [urls.py](../../../src/pretalx/urls.py), [wsgi.py](../../../src/pretalx/wsgi.py)), one Celery app ([celery_app.py](../../../src/pretalx/celery_app.py)). Not a workspace/monorepo — the only second toolchain is the npm-managed Vue frontend in [src/pretalx/frontend/](../../../src/pretalx/frontend/).

```
                    ┌────────────────────── presentation apps ──────────────────────┐
   speakers ──────► cfp/      (public submission wizard, speaker account pages)
   attendees ─────► agenda/   (public schedule, talk pages, feeds, widget, HTML export)
   organisers ────► orga/     (backoffice: dashboards, review, scheduling, mail, settings)
   machines ──────► api/      (DRF viewsets, token auth, OpenAPI schema, versioning)
                    └──────────────── all call downward into ──────────────────────┘
                    ┌─────────────────── domain apps ───────────────────────────────┐
                    event/      submission/     schedule/     mail/      person/
                    models/     models/         models/       models/    models/
                    domain/     domain/         domain/       domain/    domain/
                    interfaces/ interfaces/     interfaces/   interfaces/ …
                    rules.py    rules.py        (rules in     rules.py   rules.py
                    tasks.py    tasks.py         models)      tasks.py
                    └──────────────── shared kernel ───────────────────────────────┘
                    common/   (middleware, base models, log, forms machinery,
                               tasks, text/i18n utils, plugins, views helpers)
```

Within each domain app the split is consistent and worth internalizing (it is the repo's signature architecture):

- `models/` — persistence + cheap derived properties + `Meta.rules_permissions` (e.g. [submission/models/submission.py](../../../src/pretalx/submission/models/submission.py)).
- `domain/` — the write paths and multi-step operations (e.g. [submission/domain/submission.py](../../../src/pretalx/submission/domain/submission.py)); `domain/queries/` — read-side query builders.
- `interfaces/` — presentation-adjacent artifacts owned by the domain: forms, exporters, cards (e.g. [submission/interfaces/](../../../src/pretalx/submission/interfaces/)).
- `rules.py` — authorization predicates; `receivers.py`/`signals.py` — plugin/event wiring; `tasks.py` — Celery entry points.

## Ownership map

| Concern | Owner | Anchor |
| --- | --- | --- |
| URL dispatch | [src/pretalx/urls.py](../../../src/pretalx/urls.py) → per-app `urls.py` | 48 lines, read it whole |
| Tenancy boundary | [common/middleware/event.py](../../../src/pretalx/common/middleware/event.py#L134-L138) | `scope(event=…)` |
| HTML shells | per-app `templates/` (cfp, orga, agenda, mail, common) | Django templates |
| Interactive schedule UI | [frontend/schedule](../../../src/pretalx/frontend/schedule/), [frontend/schedule-editor](../../../src/pretalx/frontend/schedule-editor/) (Vue + Vite) | built to static assets |
| Background work | `*/tasks.py` + [celery_app.py](../../../src/pretalx/celery_app.py) | Celery |
| Audit trail | [common/models/log.py](../../../src/pretalx/common/models/log.py) | generic-FK ActivityLog |
| Plugins | [common/plugins.py](../../../src/pretalx/common/plugins.py) + signals everywhere | in-process extension |
| CLI/ops | `*/management/commands/` (common, agenda, orga) | manage.py |
| Docs | [doc/](../../../doc/) (Sphinx, deployed to docs.pretalx.org) | not `docsclaude/` (unrelated pre-existing notes) |
| Tests | [src/tests/](../../../src/tests/) mirroring app layout + `factories/` | pytest |

## Public interfaces vs. private internals

**Public (changing these = breaking someone):**
- REST API shapes: [api/serializers/](../../../src/pretalx/api/serializers/) + generated schema ([doc/api/schema.yml](../../../doc/api/schema.yml) via `just api-docs`) — including [legacy.py](../../../src/pretalx/api/serializers/legacy.py) for the frozen old version.
- Plugin signal contracts: e.g. [cfp/signals.py](../../../src/pretalx/cfp/signals.py), [submission/signals.py](../../../src/pretalx/submission/signals.py), [mail/signals.py](../../../src/pretalx/mail/signals.py) — third-party plugins depend on names *and* kwargs.
- Public URLs (talk pages, schedule versions, iCal feeds — attendees bookmark them; [Submission.urls](../../../src/pretalx/submission/models/submission.py#L260-L276)).
- Mail template placeholders (organisers write templates using them — [mail/domain/placeholders.py](../../../src/pretalx/mail/domain/placeholders.py)).
- Exporter formats (frab XML etc. under [agenda/](../../../src/pretalx/agenda/) and [common/exporter.py](../../../src/pretalx/common/exporter.py) — external tools consume these).

**Private (refactor freely if tests pass):** domain function signatures, template block structure, orga view internals, test helpers.

The senior habit: before touching any function ask "is anything outside this repo coupled to it?" In pretalx the answer is "yes" surprisingly often because of plugins — the **blast radius** of "internal" changes includes an ecosystem you can't see. Grep [pretalx plugins on GitHub] before renaming a signal.

## Drill

Without looking, redraw the diagram from memory, then answer: (1) which layer may import which? (2) where would a new "sponsors" feature's model, write logic, permissions, orga UI, and API live? Check your answer against how `submission/` is laid out. Basic: right directories. Solid: names the rules/tasks/receivers files too. Strong: also says what would be *public* about it (API serializer, signals) from day one.
