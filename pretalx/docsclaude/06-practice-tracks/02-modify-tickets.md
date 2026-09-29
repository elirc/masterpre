# Modify Tickets

These are implementation tickets ordered from Easy to Expert. Each builds on the skills from the curriculum modules.

For each ticket: read the relevant code before writing any, write a failing test first, then implement.

---

## Ticket 1 — Easy: Add Token `last_used` Update

**Context:** `UserApiToken` has a `last_used` field (see [src/pretalx/person/models/auth_token.py:83](src/pretalx/person/models/auth_token.py#L83)) but it is never updated.

**Task:** Update `last_used` whenever a token is successfully authenticated.

**Where to make the change:** `UserTokenAuthentication.authenticate_credentials` in [src/pretalx/api/auth.py](src/pretalx/api/auth.py).

**Constraints:**
- Use `update_fields` to avoid updating other fields
- Do not update `last_used` synchronously on every request — this would add a DB write to every API call. Use a background task or `update()` on the queryset (but be careful not to break the authenticated token object reference).
- Alternatively, accept the synchronous write and document why it's a deliberate tradeoff.

**Tests to write:**
- After a valid API request, `token.last_used` is non-null and recent

---

## Ticket 2 — Easy: Add `submission_count` to Event API Response

**Context:** The event API response does not include a count of submissions.

**Task:** Add a `submission_count` field to the event serializer that returns the number of non-draft submissions for the event.

**Where to look:**
- Event serializer in `src/pretalx/api/serializers/`
- The submission queryset for the count

**Constraints:**
- Do not use `SerializerMethodField` that calls `event.submissions.count()` without an annotation — this is an N+1. Annotate the queryset in the ViewSet's `get_queryset()`.

**Tests to write:**
- API response includes `submission_count`
- Count is correct for an event with 3 submissions (2 submitted, 1 draft)

---

## Ticket 3 — Easy: Validate Token Name Uniqueness Per User

**Context:** A user can create multiple API tokens with the same name. This is confusing.

**Task:** Add validation to `UserApiToken` that prevents two tokens with the same name per user.

**Where to make the change:** `UserApiToken.clean()` and/or the token creation form.

**Constraints:**
- The uniqueness check must be per-user (two different users can have tokens with the same name)
- The check should work both via forms and via direct `full_clean()` calls

**Tests to write:**
- Creating a second token with the same name for the same user raises `ValidationError`
- Creating a token with the same name for a different user succeeds

---

## Ticket 4 — Medium: Add `speaker_count` Annotation to Submission List

**Context:** The submission list view in the orga interface shows each submission but requires a separate query per submission to get the speaker count.

**Task:** Add a `speaker_count` annotation to the submission queryset in the orga list view so the count is available without extra queries.

**Where to look:**
- The orga submission list view's `get_queryset()` method
- `django.db.models.Count`

**Constraints:**
- Use `annotate(speaker_count=Count("speakers"))` — not a `SerializerMethodField` (this is a browser view, not API)
- The annotation must handle submissions with 0 speakers (returns 0, not NULL)
- Add the count to the template context and display it

**Tests to write:**
- `get_queryset()` returns submissions with `speaker_count` annotation
- Annotation is correct for submissions with 0, 1, and 3 speakers

---

## Ticket 5 — Medium: Limit API Token Events to User-Accessible Events

**Context:** When creating an API token, a user can specify any event — including events they don't have access to. This is a logic error.

**Task:** Validate that the events added to a token are events the token's user has access to.

**Where to make the change:** Token creation form and/or the token serializer's `validate` method.

**Constraints:**
- A user can only assign events they have organizer/reviewer access to
- Administrators can assign any event
- The validation must work in both the form and API paths

**Tests to write:**
- Assigning an event to a token where the user has no access raises `ValidationError`
- Assigning an event to a token where the user is an organizer succeeds
- Administrator can assign any event

---

## Ticket 6 — Medium: Add Configurable CfP Step via Signal

**Context:** The CfP wizard supports plugin-added steps via the `cfp_steps` signal.

**Task:** Write a minimal Django app (not a full pretalx plugin) that:
1. Defines a step asking speakers for their preferred timezone
2. Connects to `cfp_steps` to inject the step
3. Saves the selected timezone to `SpeakerProfile.timezone`

**Constraints:**
- The step must be skippable (optional)
- The step must be positioned after the submission details step and before submission

**Tests to write:**
- The step appears in the wizard when the signal receiver is connected
- The step is skippable
- Completing the step saves the timezone to the speaker profile

---

## Ticket 7 — Hard: Implement Soft Delete for Submissions

**Context:** Submissions that are deleted are gone permanently. Organizers sometimes want to recover accidentally deleted submissions.

**Task:** Implement soft delete for `Submission`:
1. Add a `deleted_at` field (nullable DateTimeField)
2. Override the default manager to exclude `deleted_at__isnull=False`
3. Override `delete()` to set `deleted_at = now()` instead of deleting the row
4. Add an `all_objects` manager that includes soft-deleted submissions
5. Add a management command `restore_submission <code>` that undeletes a submission

**Constraints:**
- Do not break the existing test suite
- Soft deletion must still fire the audit log entry
- The API must not return soft-deleted submissions

**Tests to write:**
- Soft-deleted submission doesn't appear in `Submission.objects.all()`
- Soft-deleted submission appears in `Submission.all_objects.all()`
- Management command restores a submission and logs the action

---

## Ticket 8 — Hard: Add Rate Limiting to the CfP

**Context:** The CfP endpoint has no rate limiting. An attacker could submit thousands of proposals.

**Task:** Implement rate limiting on the CfP submission endpoint:
1. Limit to 5 submissions per hour per IP address
2. Limit to 20 submissions per hour per authenticated user
3. Return a clear error message when the limit is exceeded

**Constraints:**
- Use Django's cache framework for the rate limit counter
- Do not introduce a new dependency
- The rate limit must be configurable via `event.settings`
- Rate limiting applies only to the final submission step, not the draft step

**Tests to write:**
- 5th submission from the same IP succeeds, 6th fails with 429-like behavior
- Authenticated user limit is separate from IP limit
- Disabling rate limiting (setting to 0) allows unlimited submissions

---

## Ticket 9 — Expert: Add Webhook Support for State Changes

**Context:** Organizers want to integrate pretalx with external systems (Slack notifications, spreadsheets). The existing system only sends email.

**Task:** Design and implement a webhook system:
1. Event settings allow adding N webhook URLs with a shared secret
2. On `submission_state_change`, all webhooks for the event receive a POST with the submission data and the new state
3. Webhook delivery is asynchronous (Celery task)
4. Failed deliveries are retried with exponential backoff
5. The system logs delivery attempts and results

**Constraints:**
- The webhook payload must be the same as the API's submission serializer output
- The request must include an HMAC signature of the payload using the shared secret
- Delivery failure (non-2xx response) must not block the state change
- The system must not expose the shared secret in the audit log

**Tests to write:**
- Webhook is enqueued on state change
- HMAC signature is correct
- Failed delivery is retried
- Shared secret is not stored in the ActivityLog

---

## Ticket 10 — Expert: Multi-Event Submission Transfer

**Context:** A speaker submitted to the wrong event. There's no way to move a submission to a different event.

**Task:** Implement a management command `transfer_submission <code> <target-event-slug>` that:
1. Moves the submission to the target event
2. Updates all related objects: answers, reviews, slots, etc.
3. Validates compatibility (submission type must exist in target event)
4. Logs the transfer in both events' audit logs
5. Sends email notification to the speaker

**Constraints:**
- Wraps the entire transfer in `transaction.atomic()`
- Does not break referential integrity (no dangling FKs)
- Handles the case where the submission has a published slot (block until unscheduled, or unschedule it)
- Provides a dry-run mode (`--dry-run`) that shows what would change without modifying anything

**Tests to write:**
- Transfer succeeds for a simple submission (no slot, compatible type)
- Transfer fails if the submission type doesn't exist in the target event
- Transfer correctly moves related answers
- Dry-run does not modify any data
