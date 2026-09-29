# Performance Thinking

Measure first.

## Likely performance domains

- DB/query shaping in review dashboards: `src/pretalx/orga/views/review.py:108-134`
- Public agenda query counts: `src/tests/agenda/views/integration/test_schedule.py:231-287`
- Mail throughput and retries: `src/pretalx/mail/tasks.py:21-220`
- Frontend bundle size/build behavior: `src/pretalx/frontend/package.json:9-12`

## What to look for

- N+1 queries: already explicitly taught by project docs and tests.
- Serial async work: especially in tasks or loops over mails/submissions.
- Oversized or duplicated frontend bundles: use `npm run analyze` if working there.
- Unbounded queries or weak sorting in organizer dashboards.

