# Fast Track: Orient in a Weekend

This is the compressed version for someone who needs working familiarity with pretalx before Monday. You will not finish the full curriculum. You will finish with a coherent mental model of what the codebase does, how the layers talk to each other, and where to find things. That's enough to start contributing.

Budget: 8–10 hours across two days. Do each block in order.

---

## Block 1 — Install and Run (1–1.5 hours)

**Goal:** A running dev instance. You should be able to submit a talk and see it in the organiser dashboard.

Steps:
1. Read `README.rst` in the root for install instructions.
2. Run `python -m pretalx init` to create a dev instance. Follow the prompts.
3. Use `python -m pretalx devserver` to start.
4. Navigate to `/orga/` and create a test event via the wizard.
5. Enable the CfP, then submit a talk via `/{event_slug}/submit/`.
6. In the organiser dashboard, find the submission. Accept it.
7. Note where the state change logged in the activity log.

What you should observe: the submission wizard is a multi-step form. Each step is a separate POST. The organiser dashboard is a separate URL namespace. The activity log entry appeared automatically — you did not write code to create it.

---

## Block 2 — Read the Domain Layer (1.5–2 hours)

**Goal:** Understand how a submission changes state, and why all the state logic lives outside the model.

Read these files in order:

1. [src/pretalx/submission/enums.py](src/pretalx/submission/enums.py) — `SubmissionStates`. Note the `accepted_states`, `log_actions` non-members. These are class-level constants on the enum, a Django 6 `nonmember` pattern.

2. [src/pretalx/submission/models/submission.py:89-200](src/pretalx/submission/models/submission.py#L89-L200) — The `Submission` model. Count how many fields it has. Note the two managers: `SubmissionManager` (excludes DRAFT) and `AllSubmissionManager`. Ask yourself: why exclude drafts from the default manager?

3. [src/pretalx/submission/domain/submission.py:36-103](src/pretalx/submission/domain/submission.py#L36-L103) — `create_submission`. Read the docstring. Identify: (a) the signal call, (b) the log call, (c) the Celery task dispatch via `on_commit`.

4. [src/pretalx/submission/domain/submission.py:193-261](src/pretalx/submission/domain/submission.py#L193-L261) — `set_submission_state`. This is the state machine. Identify the veto point (signal), the data update, and the post-state notification.

5. [src/pretalx/common/models/mixins.py:36-89](src/pretalx/common/models/mixins.py#L36-L89) — `LogMixin.log_action`. This is where every audit log entry is written. Note the sensitive key redaction (line 76–79).

Questions to answer before moving on:
- Why does `set_submission_state` skip the `before_submission_state_change` signal for the initial SUBMITTED transition?
- What is `pending_state`, and when does it differ from `state`?
- Why does `queue_initial_mails` use `transaction.on_commit` instead of calling the task directly?

---

## Block 3 — Trace One Feature End-to-End (2–2.5 hours)

**Goal:** Follow a talk submission from HTTP request to database to email. Build a complete mental model of the stack.

The primary feature thread is: **speaker submits a talk**.

Walk through these files in order, reading the docstrings and the function bodies:

**Step 1 — URL routing:**
[src/pretalx/cfp/urls.py](src/pretalx/cfp/urls.py) — find the URL pattern for the submission wizard.

**Step 2 — CfP flow (wizard):**
[src/pretalx/cfp/flow/flow.py:22-80](src/pretalx/cfp/flow/flow.py#L22-L80) — `CfPFlow.__init__`. How are steps assembled? What is `cfp_steps.send_robust` doing?

**Step 3 — Domain entry point:**
[src/pretalx/submission/domain/submission.py:36-103](src/pretalx/submission/domain/submission.py#L36-L103) — `create_submission`. Identify every side effect: slots, tags, speakers, log, image processing, access code redemption, mail queuing.

**Step 4 — Mail path:**
[src/pretalx/mail/domain/send.py:53-99](src/pretalx/mail/domain/send.py#L53-L99) — `send_draft`. Read how the SENDING state is set before the Celery task is dispatched. Ask: what happens if the broker is down at that moment?

**Step 5 — Public read:**
[src/pretalx/agenda/views/talk.py](src/pretalx/agenda/views/talk.py) — How does the public talk page view check permissions? Does it use the `rules` library or Django's built-in permission system?

After this block, draw a box diagram on paper or a whiteboard: URL → View → Domain function → Model → Celery task → Mail. Add signals at the right points. This diagram is your map for the rest of the curriculum.

---

## Block 4 — Understand Multi-Tenancy (1 hour)

**Goal:** Understand how pretalx prevents one event's data from leaking into another.

Read:

1. [src/pretalx/common/middleware/event.py:28-142](src/pretalx/common/middleware/event.py#L28-L142) — `EventPermissionMiddleware.__call__`. Find the line where `scope(event=event)` is set. Everything inside that `with` block runs with a scoped queryset.

2. [src/pretalx/common/models/mixins.py:240-256](src/pretalx/common/models/mixins.py#L240-L256) — `PretalxModel`. Note `objects = ScopedManager(event="event")`. This is what makes every `Model.objects.all()` automatically filter by the current scope.

3. [src/pretalx/submission/models/submission.py:55-62](src/pretalx/submission/models/submission.py#L55-L62) — The two managers. `SubmissionManager` inherits the scoped queryset restriction. `AllSubmissionManager` does not use `ScopedManager` — it returns all rows regardless of scope.

4. In your running dev instance: create two events. Submit a talk to each. In the Django shell (`python -m pretalx shell`), run:
   ```python
   from django_scopes import scope, scopes_disabled
   from pretalx.submission.models import Submission
   from pretalx.event.models import Event

   e1 = Event.objects.first()
   with scope(event=e1):
       print(Submission.objects.count())  # Only e1's submissions
   with scopes_disabled():
       print(Submission.objects.count())  # All submissions
   ```

Question: What stops a view handler from accidentally querying `Submission.all_objects` when it should use the scoped `Submission.objects`? (Hint: convention and code review, not enforcement. This is a real fragility.)

---

## Block 5 — Make One Real Change (1.5–2 hours)

**Goal:** Touch real code in a meaningful way. The easiest entry ticket from Module 06 is the best target.

Find [06-practice-tracks/02-modify-tickets.md](06-practice-tracks/02-modify-tickets.md) and do ticket #1 (Easy). It is small enough to complete in an hour and will force you through the forms → domain → model → test path.

If you get stuck, look at:
- How similar forms are structured in [src/pretalx/cfp/](src/pretalx/cfp/)
- How domain functions are tested in [src/tests/submission/](src/tests/submission/)
- The `make_request` and `make_orga_user` helpers in [src/tests/utils.py](src/tests/utils.py)

Write a test for your change before you ship it. Even if you don't add the test to the repo, the act of writing it will tell you whether you understood what you changed.

---

## Block 6 — Read Critically (30–45 minutes)

**Goal:** Develop the senior habit of reading code for gaps, not just for understanding.

Read [CRITIQUE.md](CRITIQUE.md). It lists honest weaknesses in both the codebase and this curriculum.

Then ask yourself: what did I notice during the fast-track that felt fragile or surprising? Write it down. Compare it to the critique. A senior engineer finishing a fast-track would already have opinions about the code — not just knowledge about what it does.

---

## What You've Skipped

This fast-track omits: the full Python runtime model, Django's ORM internals, DRF serializers and versioning, Celery configuration and failure modes, the security checklist, performance measurement, the review workflow, the schedule release algorithm, and the career skills module.

Those are covered in the full 10-week curriculum. Return to Module 01 when you have time to go deeper.
