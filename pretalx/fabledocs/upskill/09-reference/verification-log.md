# Verification Log

What was actually inspected, run, and verified while authoring this curriculum. Claims outside this log inherit its uncertainty labels. Authoring environment: Windows 11, Git Bash for read-only commands; **no Python environment was created and no application/test commands were executed** — all runtime behavior claims are code-derived and marked accordingly.

Date: 2026-07-11.

## Repository state at authoring time

- Working copy at `masterpre/pretalx`; `git log` reports **no commits on `main`** — this is an unversioned copy, so upstream drift cannot be measured against a commit hash. Anchors were verified against file contents on disk on 2026-07-11.
- Layout confirmed: `src/pretalx` (667 `.py` files), `src/tests` (443 `.py` files), `justfile`, `pyproject.toml` (Django ~6.0, Python ≥3.13, DRF, Celery, django-scopes, rules, uv build system), `.github/workflows/` (tests.yml matrix: Python 3.13/3.14 × sqlite/postgres 16), `doc/` (Sphinx), `docsclaude/` (a pre-existing, unrelated learning-doc tree — left untouched), Vue frontend in `src/pretalx/frontend`.

## Files read in full (line anchors written from these reads)

| File | Focus |
| --- | --- |
| src/pretalx/common/middleware/event.py | event resolution, scope activation, locale/timezone, CORS exemptions |
| src/pretalx/cfp/flow/flow.py | CfPFlow step assembly, plugin signal, config editor |
| src/pretalx/cfp/views/wizard.py | wizard dispatch, atomic request, draft path |
| src/pretalx/submission/models/submission.py | managers, rules_permissions, editable, urls, favourites, invitations |
| src/pretalx/submission/domain/submission.py | create/submit/state machine/slots/speakers/mail side effects |
| src/pretalx/submission/rules.py | all predicates |
| src/pretalx/schedule/domain/release.py | freeze/unfreeze/guess_schedule_version |
| src/pretalx/mail/domain/queue.py | save_draft, bulk_create_drafts, copy_to_draft, reaper |
| src/pretalx/mail/domain/send.py | send_draft/send_transient/send_system_mail |
| src/pretalx/mail/tasks.py | retryable_smtp, task_send_draft/transient, bulk template task |
| src/pretalx/common/models/log.py | ActivityLog |
| src/pretalx/common/models/mixins.py | LogMixin, FileCleanupMixin, PretalxModel, GenerateCode, OrderedModel |
| src/pretalx/common/models/transaction.py | rolledback_transaction |
| src/pretalx/api/permissions.py | ApiPermission, PluginPermission |
| src/pretalx/api/auth.py | UserTokenAuthentication |
| src/tests/conftest.py (first 120 lines) | scope hooks, translation reset, widget stub, locmem_cache |

## Files read in part (targeted line ranges/greps; anchors verified for the cited ranges only)

- src/pretalx/event/models/event.py — L570-L752 read; earlier grep for `default_feature_flags` (L102), `feature_flags` field (L228), `plugin_list` (L528).
- src/pretalx/person/models/user.py — L193-L240, L295-L365 read (has_perm cache, permissions, reviewer tracks).
- src/pretalx/orga/views/submission.py — L160-L240 read (queryset, SubmissionStateChange); grep hits for `apply_pending_state` (L816, L1223).
- src/pretalx/api/views/submission.py — L1-L150 read (imports/domain usage, OpenAPI decorators).
- src/pretalx/submission/enums.py — L11-L80 read.
- src/pretalx/mail/models/queued_mail.py — grep-verified: class at L49, state field L115, mark_sent L177, mark_failed L186 (sets DRAFT).
- src/pretalx/schedule/models/schedule.py — grep-verified: class L26, version L38, published L44, scheduled_talks L74, changes L118.
- justfile — full skim; targets `install*`, `dev-setup`, `run`, `worker`, `test` (L244), `test-parallel` (L250), `test-coverage` (L256), `ci` (L212), lint group, `api-docs`, `noqa-reasons-check`.
- .github/workflows/tests.yml — first 80 lines (matrix, postgres service).
- Directory inventories: every app's file list; `src/tests/*` trees; `src/tests/factories/*` names.

## Commands run (read-only)

- `ls`/`find | wc -l`/`grep -n`/`sed -n` over the trees listed above (Git Bash). No `uv`, `just`, `pytest`, `manage.py`, or Node commands were executed.

## Consequences for the reader

- All shell commands in the curriculum are marked **inferred** (from justfile/CI) — expected to work but not demonstrated on this machine (Windows note: justfile forces bash).
- Behavioral claims (e.g. "mark_failed returns mail to DRAFT") are sourced from code reading of the cited lines, not from observed runtime behavior.
- Items labeled *investigate* or *possible risk* were **not** reproduced: concurrent `send_draft` double-send, concurrent `freeze_schedule` duplicate-WIP race (supported by the self-healing code and its comment at event.py L591-L601, which implies at least one historical occurrence), uniqueness of schedule version names at the DB level, and every item so labeled in [risk-register.md](risk-register.md).
- Test-coverage statements ("tests that cover it") name test *files/directories* confirmed to exist; per-case coverage was not executed or measured.

## Areas not covered

Vue frontend internals (`src/pretalx/frontend`), agenda export pipeline details (`agenda/html_export.py` opened only for existence), orga views beyond submission.py, the CfP editor UI, plugin developer API docs (`doc/`), migrations content, locale files, `_build.py`, and Docker/deployment (none found in-repo beyond CI). Claims about these areas are shallow by design and flagged in place.

## Corrections made during authoring

- api/auth.py anchor corrected from L10-L27 to L10-L25 after re-reading.
- GenerateCode.save anchor corrected to mixins.py L335-L354 (was mislinked to submission model).
- justfile `set shell` anchor corrected L5 → L4.
