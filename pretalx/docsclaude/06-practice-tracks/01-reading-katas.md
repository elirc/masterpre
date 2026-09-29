# Reading Katas

Reading code is a skill. These exercises build the habit of reading systematically — following imports, understanding data flow, recognizing patterns — rather than skimming.

For each kata: read the file(s), answer the questions without running the code, then verify by running.

---

## Kata 1: Trace the Scope

**File:** [src/pretalx/common/middleware/event.py](src/pretalx/common/middleware/event.py)

1. What is the first thing `__call__` does with the request?
2. Under what conditions does `scope(event=event)` activate?
3. If the event slug doesn't exist in the database, what happens? What HTTP response does the user see?
4. What is `scopes_disabled()` used for and why is it necessary here?
5. Where does `_select_locale` appear in the call sequence, and why does it happen after event loading?

---

## Kata 2: The `GenerateCode` Mixin

**File:** [src/pretalx/common/models/mixins.py](src/pretalx/common/models/mixins.py) — find `GenerateCode`

1. What algorithm does it use to generate a code?
2. How does it guarantee uniqueness?
3. What prevents an infinite loop if all possible codes are taken?
4. Which models use `GenerateCode`? (Grep for `GenerateCode` in the models directory.)
5. Why is code generation done in the mixin's `save()` rather than as a `default=` function on the field?

---

## Kata 3: The Signal Veto

**File:** [src/pretalx/submission/domain/submission.py](src/pretalx/submission/domain/submission.py) — find `create_submission`

1. Which signal is sent for the veto check?
2. Why is `send_robust` used instead of `send`?
3. How are the signal responses inspected to find errors?
4. What type of exception is used to veto? Where is it defined?
5. If two plugins both raise `SubmissionError`, which error is raised? Why?

---

## Kata 4: The Token Permission Model

**File:** [src/pretalx/person/models/auth_token.py](src/pretalx/person/models/auth_token.py)

1. What does `endpoints` store? Give a concrete example of its structure.
2. How does `has_endpoint_permission` map HTTP methods to permission strings?
3. What is `WRITE_ONLY_PERMISSIONS` vs `READ_PERMISSIONS`? When would you use each?
4. What does `permission_preset` return for a token with read access to all endpoints?
5. What happens when `clean()` is called on a token with all-empty endpoint permissions?

---

## Kata 5: Pagination Contract

**File:** [src/pretalx/api/pagination.py](src/pretalx/api/pagination.py)

1. What is the default `page_size`?
2. What is the maximum `page_size` a client can request?
3. What fields does every paginated response include?
4. Find the "TODO remove implementation details once legacy API is removed" comment. What does this reveal about the current state of the codebase?
5. How would a client request the second page of results?

---

## Kata 6: The CfP Wizard Step

**File:** [src/pretalx/cfp/flow/flow.py](src/pretalx/cfp/flow/flow.py)

1. How is the step order maintained? (Not alphabetically, not by an integer field — trace the linked-list structure.)
2. What does `is_applicable` return for a step that belongs to a disabled feature?
3. How does `get_next_step` skip non-applicable steps?
4. What signal allows plugins to inject new steps?
5. If a plugin step raises an exception during `get_form()`, what happens to the rest of the wizard?

---

## Kata 7: The `ActivityLog` Model

**File:** [src/pretalx/common/models/log.py](src/pretalx/common/models/log.py)

1. What fields does `ActivityLog` have?
2. How is the "content_object" (the object being logged) stored? (Hint: look at `content_type` and `object_id`.)
3. Why is Django's `ContentType` framework used instead of a direct FK to each model?
4. What does the `activitylog_display` signal do? Who sends it and who receives it?
5. Is `ActivityLog` itself a `PretalxModel`? What implications does that have?

---

## Kata 8: Multi-Language Field Storage

**Find:** Any model that uses `I18nCharField` or `I18nTextField`. (Grep for `I18nCharField`.)

1. What does the field store in the database?
2. If an event has `locales = ["en", "de"]` and a user submits a title only in English, what is stored for German?
3. How do templates render the value in the active language?
4. What happens if you try to use `filter(title="Conference Talk")` on an `I18nTextField`?
5. When would you use `I18nCharField` vs storing separate `title_en`, `title_de` columns?

---

## Kata 9: The Deferred Import Pattern

**File:** [src/pretalx/common/models/mixins.py](src/pretalx/common/models/mixins.py) — look for `# noqa: PLC0415` comments

1. What module is being deferred in `log_action`?
2. Why is this import deferred (inside the function) instead of at the top of the file?
3. Find one other example of this pattern in the codebase (Grep for `PLC0415`).
4. What would break if the import were moved to the top of the file?
5. The comment reads `-- thin method`. What does "thin" mean in this context?

---

## Kata 10: The Schedule Release Transaction

**File:** [src/pretalx/schedule/domain/release.py](src/pretalx/schedule/domain/release.py)

1. List every SQL operation inside the `transaction.atomic()` block.
2. Which operation is the most likely to fail? Why?
3. If the transaction rolls back, what is the state of the event? (WIP schedule, published schedule, log entry?)
4. Why is `talks.all().update(is_visible=False)` used instead of looping and calling `save()` on each talk?
5. What does the function return? What should the caller do with the return value?
