# Module 04 Exercises — Architecture and Patterns

These exercises require reading code and writing design analyses. Not all of them require running code.

---

## Exercise 1: Layer Violation Detection

**Goal:** Identify where the architecture is violated and explain why it matters.

Read each of the following hypothetical code snippets and identify the layer violation:

```python
# Snippet A — inside a view
def form_valid(self, form):
    submission = form.instance
    submission.state = "accepted"
    submission.save()
    send_acceptance_email(submission)
    return redirect(...)
```

```python
# Snippet B — inside a model method
class Submission(PretalxModel):
    def accept(self, user):
        self.state = "accepted"
        self.save()
        self.log_action(".state.accepted", person=user)
        task_send_acceptance_mail.delay(self.pk)
```

```python
# Snippet C — inside a serializer
class SubmissionSerializer(ModelSerializer):
    def validate_state(self, value):
        if self.instance and self.instance.state == "rejected":
            raise serializers.ValidationError("Cannot un-reject a submission.")
        return value
```

For each snippet: (1) identify the violation, (2) explain the risk or problem, (3) describe where the code should actually live.

**Rubric:**
- Snippet A: business logic (email, state change) in view
- Snippet B: side effects (Celery, audit log) in model method — model should be passive
- Snippet C: state machine business rule in serializer field validator — this is debatable; it's domain logic running in the wrong layer. The validation belongs in the domain function or a dedicated validator

---

## Exercise 2: Trace a Write End to End

**Goal:** Trace every function call for a specific action.

Pick this action: a speaker updates their submission title via the API (`PATCH /api/events/{event}/submissions/{code}/`).

Without running the code, trace:
1. Which ViewSet handles the request?
2. Which permission checks run (and in what order)?
3. Which serializer validates the input?
4. Which domain function is called?
5. What SQL queries are executed?
6. What is written to the ActivityLog?

Write out the full trace as a numbered list. Then verify by adding `print()` statements or logging and running the actual request.

**Rubric:**
- All 4 permission layers in `ApiPermission` identified
- `perform_update` in `PretalxViewSetMixin` identified as the audit log entry point
- `old_data` / `new_data` diffing understood
- At minimum: `SELECT` for the object, `UPDATE` for the change, `INSERT` for the log

---

## Exercise 3: Design a New Domain Function

**Goal:** Apply the layering and pattern conventions to new code.

Design a domain function `withdraw_submission(submission, *, user)` that:
1. Validates that the submission can be withdrawn (state must be SUBMITTED or ACCEPTED)
2. Changes the state to WITHDRAWN
3. Fires the `before_submission_state_change` signal (with veto check)
4. Sends a withdrawal confirmation email to the speaker
5. Writes an audit log entry
6. Returns the updated submission

Write out:
- The function signature
- The transaction boundary (what's in `atomic()`, what uses `on_commit`)
- Which existing domain functions it calls
- What it does NOT do (that the caller is responsible for)

You do not need to implement it fully — a well-structured pseudocode or annotated skeleton is sufficient.

**Rubric:**
- Signal dispatch uses `send_robust` and checks for `SubmissionError`
- Email send is via `on_commit` (not inside `atomic()`)
- Audit log is inside `atomic()` (so it rolls back if the state change fails)
- State validation happens before any DB write

---

## Exercise 4: Factory Function Anatomy

**Goal:** Understand what factory functions guarantee.

Read `create_submission` in [src/pretalx/submission/domain/submission.py:36-103](src/pretalx/submission/domain/submission.py#L36-L103).

Answer:
1. What happens if the submission has state DRAFT? (Look at which signal calls are skipped.)
2. What is `apply_invite_addresses`'s behavior for DRAFT vs non-DRAFT submissions?
3. If `submission.image` is set, what happens? (Trace to `process_image`.)
4. At what point does the access code get redeemed? Why is it deferred for drafts?

**Rubric:**
- DRAFT skips signal and log (silenced until `submit_draft` fires them)
- DRAFT parks invitations; non-DRAFT dispatches them immediately
- `process_image` schedules background image processing
- Access code deferred because drafts can be abandoned; `submit_draft` redeems it

---

## Exercise 5: Pattern Identification

**Goal:** Identify patterns from the catalog in real code.

For each pattern below, find one concrete example in the codebase and cite the file and line:

1. Manager + QuerySet pair (a manager method that returns a filtered queryset)
2. `update_fields` on a partial save
3. `nonmember` in an enum (or the pattern where class-level data is stored alongside enum values)
4. `on_commit` for a Celery task enqueue
5. A signal used as a plugin extension point (not for internal notification)

**Rubric:**
- Each example correctly matches the pattern
- File and line number cited
- Brief explanation of why this instance uses the pattern

---

## Exercise 6: Audit Log Self-Assessment

**Goal:** Verify that a code path produces the expected audit trail.

In the Django shell or a test, do the following:
1. Create an event and a submission.
2. Change the submission state via `set_submission_state`.
3. Call `submission.logged_actions()` and print the results.

Answer:
- How many log entries were created?
- What are the `action_type` values?
- What is in the `data` field of each entry?
- Is there a log entry for the state change itself?

Then change the submission's title directly (`submission.title = "new"; submission.save()`) — without going through a domain function or view. Check `logged_actions()` again. Is there a log entry for this change?

**Rubric:**
- State change via domain function produces a log entry with the correct action type
- Direct `.save()` does NOT produce a log entry (because `log_action` is not called)
- Understand why direct saves can produce silent, unaudited changes
