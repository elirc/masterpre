# Interview Prep from This Repo

This file turns real pretalx code into interview prep for mid-level software engineering roles, with extra emphasis on Python and JavaScript.

## Python questions

### Question: Why does this repo use domain modules instead of putting all logic in Django models?

Repo anchors:
- `doc/developer/architecture/structure.rst:72-141`
- `src/pretalx/schedule/domain/release.py:36-89`

Junior answer:
- “The codebase splits logic into layers to stay organized.”

Mid-level answer:
- “It keeps request and persistence concerns separate from multi-step business workflows. `freeze_schedule` is a good example because it coordinates validation, transactions, slot copying, and optional side effects without turning a model method into a giant god function.”

Senior answer:
- “It preserves ownership boundaries. Models still enforce local invariants, but workflow-level behavior sits where it can be reused by organizer views, API actions, or background work. That lowers coupling and makes migration and testing strategies clearer.”

### Question: Explain a real transactional invariant from this repo.

Repo anchors:
- `src/pretalx/schedule/domain/release.py:52-89`
- `src/tests/schedule/domain/test_release.py:51-220`

Mid-level target:
- Explain why new WIP creation happens before publishing and what partial failure would look like.

### Question: How would you discuss authorization depth in Python/Django?

Repo anchors:
- `src/pretalx/submission/rules.py:37-162`
- `src/pretalx/api/permissions.py:18-72`

Mid-level target:
- Distinguish authentication, event scope, endpoint permission, and object permission.

## JavaScript questions

### Question: What is the role of JavaScript in this repo?

Repo anchors:
- `src/pretalx/frontend/package.json:1-39`
- `src/pretalx/frontend/schedule-editor/src/main.js:1-15`
- `src/pretalx/orga/views/schedule.py:312-429`

Junior answer:
- “It powers schedule-related UI.”

Mid-level answer:
- “It provides bounded enhancements. The schedule editor mounts a Vue app and talks to focused Django JSON endpoints, but server-side Python still owns permissions and persistence invariants.”

Senior answer:
- “That split is architectural, not just implementation detail. It keeps the blast radius of frontend changes smaller and prevents a hidden second source of truth for security-sensitive behavior.”

### Question: Give an example of a stale-contract bug you would watch for in JS.

Mid-level target:
- Mention DOM boot data like `data-gettext`, JSON payload expectations, or schedule-editor endpoint shapes.

## Debugging questions

- “A reviewer can suddenly see speaker names through the API. Where do you look first?”
  - Strong answer anchors: `src/pretalx/api/auth.py:10-25`, `src/pretalx/api/permissions.py:29-47`
- “Mail says it sent but users received nothing. How do you narrow it?”
  - Strong answer anchors: `src/pretalx/mail/domain/compose.py:22-50`, `src/pretalx/mail/tasks.py:21-220`

## System design prompts

- Design a safer publish workflow for schedule changes without blocking organizer edits.
  - Use `src/pretalx/event/models/event.py:575-612` and `src/pretalx/schedule/domain/release.py:36-89`.
- Design an audit/logging improvement for organizer schedule editor mutations.
  - Use `src/pretalx/orga/views/schedule.py:346-429`.

## Code review prompts

- What concerns would you raise about removing the transaction in `freeze_schedule`?
- What concerns would you raise about broadening reviewer API expansions?

## “Tell me about a time” prompts using this repo

- Tell me about a time you protected a privacy boundary.
  - Use the reviewer expansion restriction in `src/pretalx/api/permissions.py:41-47`.
- Tell me about a time you reduced blast radius in a release workflow.
  - Use `freeze_schedule` and its tests.
- Tell me about a time you debugged an async production issue.
  - Use mail retry and task failure visibility.

## Practice drill

Pick one Python example and one JavaScript example from this file. Answer them out loud in three passes:
- 30 seconds
- 2 minutes
- 5 minutes with tradeoffs and tests

Self-grade:
- Weak: describes only framework surface behavior.
- Solid: names the boundary, invariant, and a relevant test.
- Strong: adds tradeoffs, failure modes, and why maintainers made that choice.

