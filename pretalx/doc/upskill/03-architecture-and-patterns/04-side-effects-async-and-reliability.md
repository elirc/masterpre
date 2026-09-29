# Side Effects, Async, and Reliability

## Side effects in this repo

- Mail sending: `src/pretalx/mail/tasks.py:21-220`
- Schedule publication notifications: `src/pretalx/schedule/domain/release.py:83-84`
- Derived schedule-unreleased-change updates: `src/pretalx/orga/views/schedule.py:369-384`, `420-429`

## Concepts to learn here

- Idempotency: repeated publishes or task retries should not corrupt state.
- Retries: only retry classified transient failures (`src/pretalx/mail/tasks.py:21-55`).
- Failure visibility: worker failures notify admins when configured (`src/pretalx/celery_app.py:22-49`).
- Compensation: when a side effect fails after a DB write, the system needs explicit recovery or visible failure state.

## Possible risky places

- `Investigate`: organizer schedule JSON endpoints are `csrf_exempt` (`src/pretalx/orga/views/schedule.py:343-345`, `417-419`).
- Additional speaker mail failure during CFP is intentionally non-fatal (`src/tests/cfp/views/integration/test_wizard.py:129-138`); make sure user-facing expectations stay clear if that area changes.

