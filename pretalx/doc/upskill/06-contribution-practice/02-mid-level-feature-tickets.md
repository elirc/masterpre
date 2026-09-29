# Mid-Level Feature Tickets

Each ticket here crosses at least two layers. Write design notes before implementation.

## Ticket 1: Add explicit audit coverage for schedule-editor slot mutations

- Layers: organizer UI, JSON endpoint, tests
- Read first: `src/pretalx/orga/views/schedule.py:346-429`
- Design notes should cover: actor, payload, derived-state update, rollback if task enqueue fails

## Ticket 2: Add API tests for add/remove speaker mutation edge cases

- Layers: API, domain helpers, tests
- Read first: `src/pretalx/api/views/submission.py:337-363`

## Ticket 3: Improve review dashboard performance visibility

- Layers: queryset annotations, tests, docs
- Read first: `src/pretalx/orga/views/review.py:108-134`, `doc/developer/architecture/testing.rst:231-248`

## Ticket 4: Add a maintainer-facing doc on compatibility surfaces

- Layers: API, mail task shims, docs
- Read first: `src/pretalx/api/urls.py:26-37`, `src/pretalx/mail/tasks.py:89-109`

## Ticket 5: Add explicit integration test for session-auth favourites API

- Layers: API, session auth, schedule visibility
- Read first: `src/pretalx/api/views/submission.py:435-482`

## Ticket 6: Add tighter tests around review-phase activation over time boundaries

- Layers: domain logic, forms/tests
- Read first: `src/pretalx/submission/domain/review.py:54-87`

## Ticket 7: Add focused observability docs or logs around mail task failure paths

- Layers: Celery, mail tasks, operations docs
- Read first: `src/pretalx/celery_app.py:22-49`, `src/pretalx/mail/tasks.py:21-55`

## Ticket 8: Clarify and test scope assumptions in one submission query helper

- Layers: query layer, tests, docs
- Read first: `src/tests/conftest.py:38-60`

## Ticket 9: Add a small organizer-facing warning or docs around unreleased schedule changes

- Layers: organizer schedule views, domain semantics, docs/tests
- Read first: `src/pretalx/event/models/event.py:575-612`, `src/pretalx/orga/views/schedule.py:463-484`

## Ticket 10: Improve one token-permission UX or validation edge case

- Layers: model, form, API expectations
- Read first: `src/pretalx/person/models/auth_token.py:87-152`, `src/pretalx/person/interfaces/forms/auth_token.py:18-77`

