# Good First Tickets

## Ticket 1: Add a focused test for expired access-code edge cases
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** pytest, CFP flow reading
**Story:** As a maintainer, I want CFP access-code behavior pinned down so timing changes do not reopen closed submissions.
**Why this is a good contribution:** low blast radius and aligns with existing wizard tests.
**Acceptance criteria:**
- [ ] Add or strengthen an access-code expiry test
**Read these anchors first:**
- `src/tests/cfp/views/integration/test_wizard.py:70-87` - existing behavior
**Files likely touched:**
- `src/tests/cfp/views/integration/test_wizard.py`
**Implementation plan:**
1. Find the untested branch.
2. Add one focused test.
**What could go wrong:**
- duplicating an existing case instead of covering a missing branch
**Suggested checks:**
- run that test file
**Review questions:**
- What exact contract does this test pin?

## Ticket 2: Add API privacy regression test for reviewer expand restrictions
**Difficulty:** Easy
**Estimated time:** 2-3 hours
**Skills practiced:** DRF authz, test design
**Story:** As a maintainer, I want a regression test so reviewer tokens cannot leak speaker names.
**Why this is a good contribution:** high value, small code change, anchored to a sensitive boundary.
**Read these anchors first:**
- `src/pretalx/api/permissions.py:41-47`
**Files likely touched:**
- API test file near submission/reviewer permissions

## Ticket 3: Add query-count assertion for one additional schedule read path
**Difficulty:** Medium
**Estimated time:** 2-4 hours
**Skills practiced:** performance testing
**Read these anchors first:**
- `src/tests/agenda/views/integration/test_schedule.py:231-287`

## Ticket 4: Document one missing command in developer docs
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** docs contribution workflow
**Read these anchors first:**
- `justfile:7-150`
- `doc/developer/setup.rst:8-80`

## Ticket 5: Add a small negative test for null-byte middleware
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** middleware testing
**Read these anchors first:**
- `src/pretalx/common/middleware/security.py:8-37`
- `src/tests/common/middleware/test_security.py:34-80`

## Ticket 6: Add a test around mail retry classification
**Difficulty:** Medium
**Estimated time:** 2-3 hours
**Skills practiced:** async failure reasoning
**Read these anchors first:**
- `src/pretalx/mail/tasks.py:21-55`
- `src/tests/mail/test_tasks.py:93-235`

## Ticket 7: Improve one flaky-feeling test helper with a clearer name or docstring
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** test ergonomics
**Read these anchors first:**
- `src/tests/utils.py:34-126`

## Ticket 8: Add a test for compatibility redirect from `/talks/` to `/submissions/`
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** API contract thinking
**Read these anchors first:**
- `src/pretalx/api/urls.py:26-37`

## Ticket 9: Add a review-phase overlap regression test
**Difficulty:** Medium
**Estimated time:** 2-3 hours
**Skills practiced:** invariant testing
**Read these anchors first:**
- `src/pretalx/submission/domain/review.py:36-51`
- `src/tests/submission/interfaces/forms/test_review.py:84-138`

## Ticket 10: Add a schedule-release test naming the reserved versions contract
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** domain invariant tests
**Read these anchors first:**
- `src/pretalx/schedule/domain/release.py:36-50`
- `src/tests/schedule/domain/test_release.py:51-87`

## Ticket 11: Add a docs note explaining `request.event`
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** architecture communication
**Read these anchors first:**
- `src/pretalx/common/middleware/domains.py:30-150`
- `src/pretalx/settings.py:476-491`

## Ticket 12: Add a test for resource persistence when navigating backward in the wizard
**Difficulty:** Medium
**Estimated time:** 2-4 hours
**Skills practiced:** multi-step form behavior
**Read these anchors first:**
- `src/tests/cfp/views/integration/test_wizard.py:461-486`

## Ticket 13: Add a test around `QueuedMail.has_error`
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** model behavior
**Read these anchors first:**
- `src/pretalx/mail/models/queued_mail.py:49-199`

## Ticket 14: Add a small assertion around token presets
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** model/forms interplay
**Read these anchors first:**
- `src/pretalx/person/models/auth_token.py:124-152`
- `src/pretalx/person/interfaces/forms/auth_token.py:18-77`

## Ticket 15: Add one “why this exists” comment to a tricky test helper
**Difficulty:** Easy
**Estimated time:** 30-60 minutes
**Skills practiced:** maintainability
**Read these anchors first:**
- `src/tests/conftest.py:38-60`

