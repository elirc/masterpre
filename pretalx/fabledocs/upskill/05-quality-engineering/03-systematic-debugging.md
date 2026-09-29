# Systematic Debugging

The method: **reproduce → narrow → hypothesize → test cheaply → fix the root cause → add regression coverage.** Guessing is allowed only as hypothesis generation; every hypothesis must be killed or confirmed by a cheap probe before you touch code.

Repo-specific toolbox:
- `just run shell` → `django-extensions`-style poking isn't installed by default; plain `shell` works. Wrap queries in `from django_scopes import scope; with scope(event=e): …` or they raise (**that error itself is diagnostic** — it means you're outside request context).
- Query logging: `python manage.py shell` + `django.db.connection.queries` after `settings.DEBUG=True`, or add `assertNumQueries`-style checks in a test (this suite pins query counts — see the fixture rationale in [conftest.py L63-L68](../../../src/tests/conftest.py#L63-L68)).
- Celery: run the worker in the foreground (`just worker`, **inferred**) and read structured logs; task state transitions are visible in the outbox UI for mail.
- The audit log is a debugging instrument: `ActivityLog` rows tell you who changed what when ([common/models/log.py L15-L55](../../../src/pretalx/common/models/log.py#L15-L55)).
- Targeted tests: `just test src/tests/<path> -k <expr>` (**inferred**, justfile `test`).

Each scenario below follows the template: symptom → first fork question → narrowing path → probes → likely root causes → regression test → senior lesson → how to narrate it in an interview.

---

## Scenario 1: "A speaker says their accepted talk vanished from the public schedule"

Reproduction: on the demo event, accept a talk, schedule it, release; talk visible. Then reproduce the complaint state.
First question: is the bug in *data* (slot/visibility rows) or in *rendering* (agenda queries)?
Narrowing path:
1. Check the released schedule's slot directly: does a `TalkSlot` for that submission exist on `event.current_schedule` with `is_visible=True`?
2. If `is_visible=False` → data. Recall the release invariant: visibility is granted only to **CONFIRMED** talks and breaks ([release.py L59-L65](../../../src/pretalx/schedule/domain/release.py#L59-L65)). Probe the submission state: ACCEPTED-but-not-confirmed talks silently drop off releases.
3. If the slot is visible → rendering: is the *current* schedule the one you think? `event.current_schedule` returns the newest `published` ([event.py L603-L612](../../../src/pretalx/event/models/event.py#L603-L612)) — did someone release a newer, emptier version?
4. Still stuck → agenda visibility rules ([agenda/rules.py](../../../src/pretalx/agenda/rules.py)): is the agenda itself public yet?
Useful probes: shell queries under scope; the ActivityLog for `pretalx.schedule.release` and state-change entries.
Likely root causes: talk was ACCEPTED, never CONFIRMED (the #1 real-world answer); or re-release from a WIP where the slot was unscheduled.
Regression test: freeze with an accepted-not-confirmed talk; assert its slot is not visible; confirm; re-freeze; assert visible.
Senior lesson: "vanished data" is usually a *correctly enforced invariant* the reporter didn't know. Find the invariant before assuming a bug.
Interview version: narrate the fork (data vs. rendering) explicitly, then the invariant discovery — interviewers score the *structure*, not the answer speed.

## Scenario 2: "Acceptance emails never arrive"

Reproduction: accept a submission; watch the outbox.
First question: did the mail fail to be *created*, to be *sent*, or to be *delivered*?
Narrowing path:
1. Created? Accepting drafts a decision mail into the outbox ([send_state_mail, domain/submission.py L354-L373](../../../src/pretalx/submission/domain/submission.py#L354-L373)) — it does **not** send it. Check the outbox UI/`QueuedMail` rows. If the row sits in DRAFT: working as designed; the organiser must flush the outbox. (This "bug" is a product-semantics misunderstanding — extremely common.)
2. Sent? If rows show SENDING for >1h, the reaper will reset them with a timeout error ([queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175)); check `error_data` on the row ([mark_failed → DRAFT+error](../../../src/pretalx/mail/models/queued_mail.py#L186-L190)). Is a worker running at all? Is the broker up (broker outage at dispatch marks the row failed immediately — [send.py L86-L90](../../../src/pretalx/mail/domain/send.py#L86-L90))?
3. Delivered? SMTP accepted but recipient never saw it → check retry history in worker logs (`retryable_smtp` codes, [tasks.py L21-L24](../../../src/pretalx/mail/tasks.py#L21-L24)), then the event's SMTP settings vs. global backend.
Useful probes: `QueuedMail.objects.filter(state=…)` counts per state; worker foreground logs; `error_timestamp`.
Likely root causes: no worker; outbox never flushed; event SMTP misconfigured (and note which paths pin to the global backend precisely to survive that — [send_system_mail, send.py L147-L181](../../../src/pretalx/mail/domain/send.py#L147-L181)).
Regression test: for code (not config) causes only — e.g. assert accept creates exactly N outbox rows for N speakers.
Senior lesson: reliability questions decompose into stage-by-stage custody: created → queued → sent → delivered. Name the custody chain first, then bisect it.
Interview version: this is the "debug a distributed pipeline" round; the custody-chain framing is the answer.

## Scenario 3: "ScopeError: A scope on dimension event needs to be active"

Reproduction: call almost any model query from a management command, Celery task, or plain shell without a scope.
First question: is this call site *supposed* to be inside a request (bug: missing context) or legitimately cross-event (fix: explicit scope handling)?
Narrowing path:
1. Read the traceback's entry point: worker task? It must open its own scope after fetching the event with `scopes_disabled()` — the pattern is everywhere ([mail/tasks.py L180-L186](../../../src/pretalx/mail/tasks.py#L180-L186): fetch template scopes-disabled, then `with scope(event=template.event):`).
2. Test code? Unit tests run scopes-disabled by marker; integration tests must do assertions inside `scopes_disabled()` or a scope ([conftest.py L38-L60](../../../src/tests/conftest.py#L38-L60)).
3. New view code? Then the middleware should have scoped you — check the URL actually carries an event slug and resolves through [EventPermissionMiddleware](../../../src/pretalx/common/middleware/event.py#L134-L138).
Likely root causes: copying request-context code into a task; forgetting the fetch-then-scope dance.
Regression test: the crash *is* the enforcement; add a test exercising the task standalone.
Senior lesson: fail-closed systems convert silent data leaks into loud errors — treat the error as the security system working, and preserve that property when "fixing" it. The lazy fix (`scopes_disabled()` around everything) is exactly the hole the library exists to prevent.
Interview version: perfect story for "tell me about an error that was actually good design."

## Scenario 4: "The orga submission list got slow after we imported 3,000 proposals"

Reproduction: seed thousands of submissions (factories in [src/tests/factories/submission.py](../../../src/tests/factories/submission.py)); time the orga list view.
First question: query count (N+1) or single expensive query (missing index / big sort)?
Narrowing path:
1. Count queries for the view (debug toolbar or a test with `assertNumQueries`-style capture). If count scales with rows → N+1.
2. Compare against the mitigations already present: `select_related` chains and `with_sorted_speakers()` prefetch ([orga/views/submission.py L165-L178](../../../src/pretalx/orga/views/submission.py#L165-L178), [models/submission.py L46-L52](../../../src/pretalx/submission/models/submission.py#L46-L52)). A template change accessing an un-prefetched relation (e.g. `submission.answers`) reintroduces N+1 silently.
3. If count is flat but time is high → EXPLAIN the big query; check ordering columns and the reviewer-annotation subqueries (`annotate_assigned_reviews`).
4. Property traps: per-row `cached_property` access like `median_score` ([models/submission.py L548-L553](../../../src/pretalx/submission/models/submission.py#L548-L553)) iterates `reviews.all()` — prefetched or N+1?
Regression test: a query-count assertion on the list view with a fixed fixture size — this suite already values that style.
Senior lesson: performance regressions come from the *distance* between templates and querysets; the fix is a pinned query count, not a one-off prefetch.
Interview version: the N+1 round. Bonus points for "the template is part of the query plan."

## Scenario 5: "Two organisers released a schedule at the same time; now the schedule editor 500s"

Reproduction: hard — race. Simulate: create a second unversioned Schedule row manually, then load anything touching `event.wip_schedule`.
First question: which invariant broke — "exactly one WIP" or "versions unique"?
Narrowing path:
1. `Schedule.objects.filter(version__isnull=True, event=e).count()` → 2 means the WIP invariant broke. The code *anticipates* this: `wip_schedule` self-heals duplicates by deleting extras ([event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601)) — read its comment ("No idea how this happens – a race condition due to transaction weirdness?").
2. So why the 500? Self-heal runs only on that accessor; other paths (`get(version__isnull=True)` anywhere?) crash first. Grep for direct WIP lookups.
3. Reconstruct the race: two `freeze_schedule` calls — both stamp the same schedule? The guard `if schedule.version: raise` ([release.py L41-L44](../../../src/pretalx/schedule/domain/release.py#L41-L44)) is read-then-write; two transactions can pass it concurrently, each creating a WIP (→ two WIPs, possibly two identical versions).
Useful probes: `Schedule.objects.values("version").annotate(Count("id"))`; ActivityLog release entries with timestamps.
Likely root cause: unguarded concurrent release (**possible risk**, consistent with the self-heal comment; not reproduced during authoring).
Fix direction (root cause, not symptom): DB constraints — partial unique index on `(event) WHERE version IS NULL`, unique `(event, version)`; take a `select_for_update` on the schedule row in `freeze_schedule`.
Regression test: two sequential freezes of the same schedule object must raise cleanly on the second.
Senior lesson: self-healing code is a *confession*. When you find one, file the constraint that makes the healing unnecessary.
Interview version: your concurrency story — race, evidence, constraint-based fix, and why app-level checks can't close read-then-write windows.

---

## The habit to build

After every fix, write the one-sentence root cause in the form "X was allowed to happen because invariant Y was enforced only at layer Z." If you can't, you fixed a symptom. Then add the regression test *at the layer that failed*, not the layer where the symptom appeared.
