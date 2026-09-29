# Systematic Debugging

Debugging is a skill, not luck. A systematic approach finds bugs faster than random changes.

---

## The Four-Step Method

1. **Reproduce** — get the failure to happen reliably in a controlled environment
2. **Isolate** — narrow down where the failure originates
3. **Hypothesize** — form a specific, falsifiable explanation
4. **Verify** — test the hypothesis; update if wrong

Most wasted debugging time comes from skipping step 3 — making changes without a hypothesis, hoping one fixes it. This is "poking at code" rather than debugging.

---

## Step 1: Reproduce

A bug you can't reproduce reliably can't be debugged. Before investigating further, make the bug reproducible.

**Write a failing test first.** If the bug is in a domain function, write a test that calls it with the inputs that cause the failure. This gives you a fast feedback loop — no need to drive through the UI repeatedly.

```python
@pytest.mark.django_db
def test_reproduces_bug_1234(event):
    # Exact conditions from the bug report
    submission = SubmissionFactory(event=event, state="submitted")
    ...
    # This should fail, demonstrating the bug
    assert result == expected_value
```

Once the test is written, fix the bug, and verify the test passes. The test becomes a regression test.

**Common reproduction barriers:**
- Timing-dependent bugs: use `freeze_time` to lock the clock
- Random data bugs: use a fixed factory seed or hard-coded values
- Production-only bugs: check if `DEBUG=False` changes behavior

---

## Step 2: Isolate

**Binary search the call stack.** Add a `print()` or `breakpoint()` at the midpoint of the code path. If it prints, the bug is in the second half. If not, it's in the first. Repeat.

**Django's query logger:**
```python
import logging
logging.getLogger('django.db.backends').setLevel(logging.DEBUG)
```

Enables SQL logging. Every query is printed to stderr. Use this to verify that the ORM is generating the SQL you expect.

**The Django shell:**
```python
python -m pretalx shell
from django_scopes import scope
from tests.factories import EventFactory, SubmissionFactory
event = EventFactory()
with scope(event=event):
    submission = SubmissionFactory(event=event, state="submitted")
    # Reproduce the bug here interactively
```

The shell gives you a live Python REPL with full Django context. Faster than repeatedly running tests when exploring.

**`breakpoint()`:** Python 3.7+ built-in that drops into `pdb`. No imports needed. Works in tests (pytest can handle `breakpoint()` in test code with `-s`).

---

## Step 3: Hypothesize

A hypothesis is specific: "The bug occurs because `set_submission_state` does not fire the `submission_state_change` signal when transitioning from DRAFT." Not: "There might be something wrong with signals."

**Form your hypothesis from evidence:**
- What is the actual vs. expected value?
- At what point in the execution did they diverge?
- What code runs between that point and the failure?

**Common hypothesis types:**
- "Variable X has wrong value because Y didn't update it"
- "Query returns N results but should return M because the filter is wrong"
- "Function is not called because condition Z is never True"
- "State is stale because refresh_from_db() was not called"

---

## Step 4: Verify

Test your hypothesis without fixing it first. If your hypothesis is "the filter is wrong," add a print statement to confirm what the filter produces before changing anything.

If verification shows your hypothesis is wrong: update, don't abandon. The evidence from the failed hypothesis narrows the search space.

---

## Pretalx-Specific Debug Patterns

**"Why isn't my signal receiver firing?"**

1. Is the receiver connected? Check `Signal.receivers` attribute or add a print to the receiver.
2. Is `send_robust` being used? Check the return value — did the receiver raise an exception that was swallowed?
3. Is the signal being sent at all? Add a print before `send_robust`.
4. Is the receiver registered in `AppConfig.ready()`? Receivers registered outside `ready()` may fire only once or not at all.

**"Why is the queryset empty?"**

1. Is scope active? `Submission.objects.filter(...)` inside the wrong scope returns nothing.
2. Did you call `refresh_from_db()`? The in-memory object may not reflect the DB state.
3. Is the filter correct? Check the generated SQL: `str(queryset.query)`.
4. Is the related object saved? Unsaved objects have `pk=None` and foreign key lookups fail silently.

**"Why is my Celery task not running?"**

1. Is `CELERY_TASK_ALWAYS_EAGER` True in test settings? Tasks run synchronously.
2. Is the task enqueued inside `transaction.on_commit`? It won't run until the transaction commits.
3. Is Redis running? `apply_async` raises `OperationalError` if the broker is unavailable.

**"Why is the permission check failing?"**

1. Add `print(request.user.has_perm(perm, obj))` before the permission check.
2. Check `request.auth` — is the token scoped to this event?
3. Check `user.get_permissions_for_event(event)` — does it include the required permission string?
4. Check if the rules predicate is even being called: add a print inside the predicate.

---

## Reading Stack Traces

Django stack traces include the middleware chain and the view dispatch. The key is finding the frame where your code is.

**Filter for your code:** Look for frames in `src/pretalx/` — skip Django and DRF internals unless you suspect a framework bug.

**"Error in template rendering":** Template errors show the template file and line number. Find the template tag or filter that raised. The error is usually a `None` attribute access (`None.attr`) or a division by zero.

**"Object of type X is not JSON serializable":** A view is returning a Python object that can't be converted to JSON. Find the `Response(data)` call and inspect `data`.

---

## Using Django's Debug Toolbar (Development)

If Django Debug Toolbar is installed, every browser page shows:
- SQL queries (count, time, duplicates)
- Template rendering hierarchy
- Signal calls
- Cache hits/misses

This is the fastest way to spot N+1 queries in browser-driven testing.

---

## Pitfall Checklist

- Changing code without a hypothesis. If a change fixes it but you don't know why, you haven't debugged — you've gotten lucky.
- Debugging production code directly. Reproduce locally first. Production debugging is dangerous and slow.
- Not using `pytest -x` (stop on first failure) and `-s` (show print output). Running the full suite while debugging is noisy and slow.
- Forgetting that `print()` in Celery task bodies goes to the Celery worker log, not the Django server log.
- Modifying a factory without realizing it affects all tests that use that factory. Factory changes have wide scope.
- Using `pdb.set_trace()` instead of `breakpoint()`. They're equivalent, but `breakpoint()` is the modern form and can be disabled with `PYTHONBREAKPOINT=0`.
