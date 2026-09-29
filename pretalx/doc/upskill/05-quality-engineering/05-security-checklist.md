# Security Checklist

## Repo-specific risk areas

| Concern | Evidence | What to check before merge |
| --- | --- | --- |
| Authorization / IDOR | `src/pretalx/submission/rules.py:37-162`, `src/pretalx/api/permissions.py:18-72` | actor/resource pairing, event scope, object permission |
| Input validation | `src/pretalx/common/middleware/security.py:8-37`, `src/pretalx/submission/interfaces/forms/submission.py:584-638` | malformed input rejection, form constraints |
| Privacy leak via expansions | `src/pretalx/api/permissions.py:41-47` | reviewer token cannot reveal speaker names |
| CSRF/session boundary | `src/pretalx/settings.py:476-491`, `src/pretalx/orga/views/schedule.py:343-345,417-419` | understand why exemptions exist |
| Secrets and deploy settings | `src/tests/common/test_checks.py:83-228` | settings checks still pass |
| Mail/webhook-like external side effects | `src/pretalx/mail/tasks.py:21-220` | duplicate send and failure visibility |

## Pre-merge checklist

- Did I change any endpoint or UI path that reads data from another event?
- Did I add a new way to expand or serialize user-identifying data?
- Did I move or add a side effect without considering retries or duplicate execution?
- Did I weaken a test around permissions, schedule visibility, or mail delivery failure?

