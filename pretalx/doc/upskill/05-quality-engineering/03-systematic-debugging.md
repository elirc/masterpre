# Systematic Debugging

General method:
1. Reproduce.
2. Narrow the failing layer.
3. Form the cheapest plausible hypothesis.
4. Probe with logs, focused tests, or query inspection.
5. Fix the root cause.
6. Add regression coverage.

## Scenario: “Submit” redirects away from the wizard immediately
**Reproduction:** Start a CFP submission and land somewhere other than `/info/`.
**First question:** Is the bug in route wiring or CFP-open/access-code gating?
**Narrowing path:**
1. Check `src/pretalx/cfp/views/wizard.py:20-34`.
2. If redirect is created, inspect `dispatch` gating in `src/pretalx/cfp/views/wizard.py:61-70`.
3. Compare with tests in `src/tests/cfp/views/integration/test_wizard.py:52-87`.
**Useful probes:**
- log the event CFP open/deadline fields
- inspect access code validity
**Likely root causes:**
- CFP is closed
- access code expired
- query params not preserved correctly
**Regression test to add:**
- start flow with the exact failing access-code or timing setup
**Senior lesson:** Bugs at entry points are often policy bugs, not redirect bugs.

## Scenario: Released schedule looks wrong in public agenda
**Reproduction:** Organizer releases a schedule, but public pages show missing or stale entries.
**First question:** Is the bug in publish logic or read-path version selection?
**Narrowing path:**
1. Inspect `src/pretalx/schedule/domain/release.py:52-89`.
2. Inspect schedule lookup in `src/pretalx/agenda/views/schedule.py:46-83`.
3. Compare with tests `src/tests/schedule/domain/test_release.py:51-220`.
**Useful probes:**
- log version names and current/WIP IDs
- inspect whether submissions were confirmed
**Likely root causes:**
- slot visibility rule mismatch
- version-selection bug
- incomplete release transaction side effect
**Regression test to add:**
- exact visibility/setup case from the bug report
**Senior lesson:** “Wrong data after publish” often means an invariant was underspecified.

## Scenario: Reviewer sees data they should not
**Reproduction:** Reviewer token can expand or read speaker-sensitive fields.
**First question:** Is the bug in token scope, API permission class, or serializer expansion?
**Narrowing path:**
1. Check `src/pretalx/api/auth.py:10-25`.
2. Check `src/pretalx/api/permissions.py:29-47`.
3. Check the endpoint’s serializer/expand behavior in `src/pretalx/api/views/submission.py`.
**Useful probes:**
- token permissions
- request query params
- actor role
**Likely root causes:**
- endpoint permission too broad
- anti-leak expansion rule bypassed
**Regression test to add:**
- reviewer token + forbidden expand param
**Senior lesson:** Privacy bugs often look like convenience features.

## Scenario: Mail send “worked” in UI but nobody received it
**Reproduction:** Organizer action succeeds, but recipients do not get mail.
**First question:** Did the request only enqueue work, or did delivery fail later?
**Narrowing path:**
1. Inspect compose path in `src/pretalx/mail/domain/compose.py:22-50`.
2. Inspect task execution/retry path in `src/pretalx/mail/tasks.py:21-220`.
3. Check worker failure notifications `src/pretalx/celery_app.py:22-49`.
**Useful probes:**
- queued mail status
- retry count/error code
- worker logs
**Likely root causes:**
- transient SMTP retries still in flight
- permanent SMTP failure
- worker unavailable
**Regression test to add:**
- task-level failure case matching the observed SMTP code
**Senior lesson:** Async success in the request is not delivery success.

## Scenario: Test passes locally but fails in integration
**Reproduction:** A submission-related unit test passes, but integration behavior differs.
**First question:** Are scopes or middleware assumptions missing in the unit test?
**Narrowing path:**
1. Read `src/tests/conftest.py:38-60`.
2. Check whether `request.event` or object scoping matters in the real path.
3. Recreate as an integration test if needed.
**Useful probes:**
- print the event attached to the request
- inspect queryset filters
**Likely root causes:**
- scopes disabled in unit context
- middleware not exercised
**Regression test to add:**
- integration-level reproduction
**Senior lesson:** Harness realism is part of correctness.

