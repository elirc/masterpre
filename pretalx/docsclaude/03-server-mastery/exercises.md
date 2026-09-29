# Module 03 Exercises — Server Mastery

These exercises require running a local pretalx instance with a database. Each exercise has a target: understand the behavior, not just complete the steps.

---

## Exercise 1: Runtime Identification

**Goal:** Identify which runtime is executing your code.

Write a Django management command that prints:
- The process PID
- Whether `CELERY_TASK_ALWAYS_EAGER` is set
- Whether `DEBUG` is True

Then invoke the same logic as a Celery task. Run both. Compare the output.

**What to notice:** The management command and the Celery worker are different processes. They share the same codebase but not memory, module state, or database connections.

**Rubric:**
- Management command runs successfully
- Celery task runs (either eagerly in tests or via a running Celery worker)
- You can articulate why module-level globals are dangerous in gunicorn but safe in a management command

---

## Exercise 2: Authenticate and Inspect

**Goal:** Understand the full auth chain for a token API request.

1. Create a `UserApiToken` with read-only access to one event.
2. Make `curl` requests:
   - No `Authorization` header → what status code? What response body?
   - `Authorization: Token badtoken` → what status code?
   - Valid token for the correct event → 200
   - Valid token but for a different event → 403

3. Read [src/pretalx/api/permissions.py:28-72](src/pretalx/api/permissions.py#L28-L72). Match each curl result to a specific line in `_has_permission`.

**Rubric:**
- All four curl results explained with line-level citations
- Distinguishes 401 (unauthenticated) from 403 (authenticated but unauthorized)
- Explains what `request.auth` is at each stage

---

## Exercise 3: The Scope Boundary

**Goal:** Observe `django-scopes` in action.

In the Django shell:
1. Call `Submission.objects.count()` with no scope active. Observe whether it works or raises.
2. Call it inside `scope(event=some_event)`. Observe the count.
3. Call `Submission.all_objects.count()`. Compare to step 2.

Then find a place in the codebase that uses `scopes_disabled()`. Explain why that specific code needs it and why the same pattern would be wrong in a view.

**Rubric:**
- Correct behavior observed for all three cases
- Can explain the difference between `objects` and `all_objects`
- Explains the middleware's use of `scopes_disabled()` without treating it as a pattern to copy

---

## Exercise 4: Query Counting Under Load

**Goal:** Detect N+1 queries.

Enable Django's query logging in the shell:

```python
import logging
logging.getLogger('django.db.backends').setLevel(logging.DEBUG)
```

Then request the submission list for an event with 10+ submissions, both:
- Without `?expand=speakers`
- With `?expand=speakers`

Count the queries. Identify any N+1 patterns. Trace the N+1 through the code to find where `prefetch_related` would need to be added.

**Rubric:**
- Query counts recorded for both cases
- N+1 pattern identified if present
- Code location for the fix identified, even if not implemented

---

## Exercise 5: Transaction Semantics

**Goal:** Understand when `transaction.on_commit` fires vs when it doesn't.

Read [src/pretalx/schedule/domain/release.py](src/pretalx/schedule/domain/release.py). Find any `transaction.on_commit()` calls (there may be none directly — look for Celery task enqueues after the atomic block).

Then answer:
1. If `bulk_create` raises an `IntegrityError` inside the `transaction.atomic()` block, does any Celery task get enqueued? Why?
2. If the `transaction.atomic()` succeeds but a Celery task fails during execution, is the schedule release rolled back?

These questions have different answers. Be precise about the boundary between transaction and task.

**Rubric:**
- Correct answer to both questions with explanation
- Understands that `on_commit` = after DB commit, not after task execution
- Can identify what can and cannot be rolled back

---

## Exercise 6: Permission Predicate Composition

**Goal:** Read and extend the `rules` predicate system.

1. Find `orga_can_view_submissions` in [src/pretalx/submission/rules.py:47](src/pretalx/submission/rules.py#L47). Write it out in English: exactly which users can view submissions?

2. Write a new predicate `reviewer_has_voted` that is true if the user has already submitted a review for the given submission. (Do not add it to the codebase; write it as a code sketch and explain what ORM query it would run.)

3. Combine `reviewer_has_voted` with `can_view_reviews` using `|` and describe the resulting access policy in English.

**Rubric:**
- `orga_can_view_submissions` explained correctly without reading it as code
- New predicate is correct and uses the right ORM query (`.exists()` not `.count()`)
- Combined predicate described accurately in English

---

## Exercise 7: IDOR Attempt

**Goal:** Attempt cross-event data access and trace where it's blocked.

Setup: two events (A and B) with submissions. Create an API token scoped to event A only.

Attempt to access event B's submissions via:
1. The API: `GET /api/events/event-b/submissions/`
2. The Django shell (bypassing auth): `Submission.objects.get(pk=<a B submission pk>)` inside `scope(event=event_a)`
3. The Django shell (bypassing scope): `Submission.all_objects.get(pk=<a B submission pk>)`

For each attempt, explain what happens and which defense stops it (or doesn't).

**Rubric:**
- API attempt returns 403; line in `ApiPermission` cited
- Scoped shell attempt raises `DoesNotExist`; explains why
- `all_objects` shell attempt succeeds; explains what this means for code that uses `all_objects`

---

## Exercise 8: Serializer Validation Failure

**Goal:** Observe what happens when serializer validation fails in the API.

Make a `POST /api/events/{event}/submissions/` request with a valid token but missing required fields (e.g., omit `title`).

1. What HTTP status code is returned?
2. What is the structure of the JSON error response?
3. Which DRF exception is raised internally?
4. Read [src/pretalx/api/views/mixins.py](src/pretalx/api/views/mixins.py). Is `perform_create` called? Is `log_action` called?

**Rubric:**
- Status 400 observed with field-level errors
- DRF `ValidationError` identified as the exception
- Confirms audit log is NOT written for failed creates (because `perform_create` only runs after validation)
