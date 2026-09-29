# Weekend Fast Track

This is the shortest path to a real understanding of pretalx. The goal is not mastery. The goal is to leave the weekend able to run the project, name the major layers, and trace one feature end to end.

## Install, run, test

Commands below are based on the checked-in tooling. Commands marked `verified` were run in this workspace. Commands marked `inferred` come from repo scripts because the required tools were not all installed locally.

1. Create the Python environment and install dev dependencies.
   - `inferred`: `uv sync --extra dev`
   - `inferred`: `just install --extra dev`
   - Evidence: `justfile:18-29`, `pyproject.toml:17-136`
2. Install frontend dependencies.
   - `inferred`: `cd src/pretalx/frontend && npm install`
   - `inferred`: `just install-npm`
   - Evidence: `justfile:39-47`, `src/pretalx/frontend/package.json:1-39`
3. Run setup.
   - `inferred`: `just dev-setup`
   - Evidence: `justfile:56-63`, `doc/developer/setup.rst:8-80`
4. Start the web app.
   - `inferred`: `just run`
   - Evidence: `justfile:81-86`
5. Start the worker if you want mail or async jobs.
   - `inferred`: `just worker`
   - Evidence: `justfile:98-100`, `src/pretalx/mail/tasks.py:21-220`
6. Run one test.
   - `inferred`: `pytest src/tests/cfp/views/integration/test_wizard.py -q`
   - Evidence: `pyproject.toml:137-156`

## Two flows to trace

### Flow 1: Speaker submits a proposal

Open these files first:
- `src/pretalx/cfp/urls.py:32-38` - CFP submit route shape.
- `src/pretalx/cfp/views/wizard.py:20-34` - wizard start and temp ID redirect.
- `src/pretalx/cfp/views/wizard.py:46-123` - main dispatch and final save behavior.
- `src/pretalx/cfp/flow/steps.py:196-262` - info step saves drafts and submissions.
- `src/tests/cfp/views/integration/test_wizard.py:30-87` - open/closed/access-code behavior.

What to notice:
- CFP openness is enforced before the learner sees most of the flow.
- Draft vs submitted state is a first-class branch, not an afterthought.
- Resources and speaker identity are collected across multiple steps, then persisted in a deliberate order.

### Flow 2: Organizer releases a schedule

Open these files first:
- `src/pretalx/schedule/domain/release.py:36-89` - release transaction.
- `src/pretalx/event/models/event.py:575-612` - WIP and current schedule accessors.
- `src/tests/schedule/domain/test_release.py:51-220` - confirmed behavior and race-sensitive expectations.
- `src/pretalx/agenda/views/schedule.py:46-100` - read path after publication.

What to notice:
- The code creates the next WIP schedule before publishing the current one.
- Only confirmed submissions and breaks become publicly visible.
- Side effects such as speaker notifications are optional and explicit.

## First 10 files to open

1. `README.rst` - repo identity and high-level promises.
2. `pyproject.toml:1-214` - Python version, dependencies, pytest, coverage.
3. `justfile:7-150` - command surface.
4. `doc/developer/architecture/structure.rst:26-141` - intended architecture.
5. `src/pretalx/urls.py:15-35` - root URL composition.
6. `src/pretalx/settings.py:476-625` - middleware and API runtime.
7. `src/pretalx/common/middleware/domains.py:30-150` - event and domain routing.
8. `src/pretalx/cfp/views/wizard.py:46-123` - representative user flow.
9. `src/pretalx/schedule/domain/release.py:36-89` - representative domain transaction.
10. `src/tests/conftest.py:38-119` - test environment behavior.

## One small safe change to attempt

Improve or add a small assertion in `src/tests/cfp/views/integration/test_wizard.py` around preserved query parameters or hidden reviewer-only questions (`src/tests/cfp/views/integration/test_wizard.py:38-49`, `109-126`). This teaches you how the flow is guarded without changing product behavior.

## One check to run

- `inferred`: `pytest src/tests/cfp/views/integration/test_wizard.py -q`
- If you touch schedule release behavior instead: `inferred`: `pytest src/tests/schedule/domain/test_release.py -q`

## Teach-back exercise

Explain, without looking at notes, why `freeze_schedule` creates a new WIP schedule before publishing the old WIP as the current release (`src/pretalx/schedule/domain/release.py:53-55`).

Self-grade:
- Basic: you can say it avoids overwriting current editing state.
- Solid: you can explain the race it prevents and name the transaction boundary.
- Strong: you can also explain what tests would fail if that invariant were removed.

## What this does not cover

- Review workflows and reviewer assignment.
- API token permission modeling.
- Mail queueing and retries.
- Frontend bundle structure in detail.
- Plugin loading and extension points.

## Verification Notes

- `verified`: `git status --short`
- `verified`: `rg --files`
- `verified`: inspected `README.rst`, `pyproject.toml`, `justfile`, `src/pretalx/cfp/views/wizard.py`, `src/pretalx/schedule/domain/release.py`
- `verified`: `just --list` could not run because `just` is not installed in this workspace shell

