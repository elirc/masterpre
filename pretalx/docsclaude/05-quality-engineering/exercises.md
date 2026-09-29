# Module 05 Exercises — Quality Engineering

---

## Exercise 1: Write Tests for `set_submission_state`

**Goal:** Write a complete test suite for `set_submission_state`.

The function is in [src/pretalx/submission/domain/submission.py](src/pretalx/submission/domain/submission.py). Write tests that cover:

1. A valid transition (SUBMITTED → ACCEPTED) succeeds
2. An invalid transition produces the correct error behavior (check what the function actually does — does it raise, or return None?)
3. The signal `submission_state_change` fires after a successful transition
4. The audit log has an entry after a successful transition
5. State does not change if a plugin vetos via `before_submission_state_change`

For test 5, you'll need to temporarily connect a receiver to `before_submission_state_change` that raises `SubmissionError`.

**Rubric:**
- All 5 test cases written and passing
- Uses `SubmissionFactory`, not raw `Submission(**kwargs).save()`
- Each test has one `assert` (or a small number of closely related asserts)
- No test repeats setup from another test

---

## Exercise 2: Reproduce and Fix a Bug

**Goal:** Practice the four-step debugging method.

Set up this scenario:
1. Create an event with two submission types
2. Create a submission with type A
3. Change the submission's type to type B via the API
4. Verify the audit log records the type change

Run this and observe the actual behavior. If the audit log doesn't record the field change, diagnose why:
- Is `log_action` called?
- Is `get_instance_data()` including `submission_type`?
- Is `compute_log_changes` producing a diff?

Write up your diagnosis: what you expected, what happened, and why.

**Rubric:**
- Correct four-step process followed (even if the result is "works as expected")
- Evidence-based reasoning (specific lines cited)
- If a bug is found, a fix is proposed with explanation

---

## Exercise 3: Count Queries for a List Endpoint

**Goal:** Measure and document the query profile of a list endpoint.

Using `CaptureQueriesContext`:
```python
from django.test.utils import CaptureQueriesContext
from django.db import connection
```

Write a test that:
1. Creates 10 submissions with speakers
2. Makes an authenticated GET to `/api/events/{event}/submissions/`
3. Captures the query count
4. Makes the same request with `?expand=speakers`
5. Captures the query count again

Compare the two counts. If the `?expand=speakers` count is 1 + N (N=number of submissions), there's an N+1. Identify where in the codebase the prefetch would need to be added.

**Rubric:**
- Query counts recorded for both cases
- N+1 identified or ruled out with evidence
- Code location for the fix identified

---

## Exercise 4: Security Review

**Goal:** Practice the security checklist on a real endpoint.

Pick any ViewSet from [src/pretalx/api/views/](src/pretalx/api/views/). Apply the PR security checklist from [05-security-checklist.md](05-security-checklist.md):

- Does it have `permission_classes`?
- Does the serializer use `fields` (not just model defaults)?
- Are any fields that should be read-only actually marked `read_only=True`?
- Does it use `get_object_or_404` with event filtering?
- Does it call `log_action` on writes?

Write up your findings: what's correct, what's potentially concerning, and what you'd raise in a PR review.

**Rubric:**
- All checklist items addressed
- Distinguishes "definitely wrong" from "worth asking about"
- Proposes specific improvements, not vague concerns

---

## Exercise 5: Write a Regression Test

**Goal:** Write a test that prevents a specific class of regression.

Write a test that verifies the API returns 403 (not 200) when a token for event A is used to request data for event B.

The test should:
1. Create two events (A and B)
2. Create a token scoped to event A only
3. Request submissions for event B with that token
4. Assert 403

This is a security regression test. If anyone changes `ApiPermission` in a way that breaks event scoping, this test will catch it.

**Rubric:**
- Test passes in the current codebase
- Test would fail if the event scope check in `ApiPermission` were removed
- The test is isolated (does not depend on test order or other fixtures)

---

## Exercise 6: Profile a Slow View

**Goal:** Use query counting to find performance opportunities.

Enable Django debug logging and load the submission list view in the orga interface (not the API). With 20+ submissions:

1. Count the SQL queries
2. Identify any that are repeated (N+1 indicators)
3. Check if `select_related` or `prefetch_related` is already used in the view's `get_queryset()`
4. If N+1 exists, write pseudocode for the fix

**Rubric:**
- Query count recorded
- Repeated queries identified if present
- Fix described at the correct layer (view's `get_queryset`, not the template)
