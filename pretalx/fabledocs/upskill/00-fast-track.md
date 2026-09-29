# Fast Track: One Weekend in pretalx

Goal: by Sunday night you can run pretalx, trace two production flows end to end, explain them out loud, and have made one safe change with a passing test. That is a legitimate first week at a new job compressed into a weekend.

## Saturday morning — install and run

All commands are **inferred** from the [justfile](../../justfile) and [CI workflow](../../.github/workflows/tests.yml) (read, not executed during authoring — this machine did not run the stack). They require `uv` and `just`; Python ≥3.13.

```bash
# from the repo root
just install-all          # uv sync --all-extras + npm ci for the frontend  (justfile "install-all")
just dev-setup            # collectstatic, compilemessages, migrate, createsuperuser, create_test_event, run
# afterwards, day to day:
just run                  # manage.py devserver          (justfile "run", src/ working dir)
just worker               # celery worker — needed for emails and file cleanup (justfile "worker")
just test src/tests/submission/models/test_submission.py   # targeted pytest run (justfile "test")
```

Notes:
- `just run <anything>` proxies to `manage.py` — e.g. `just run shell`, `just run migrate`.
- Tests default to SQLite; CI also runs Postgres 16 (matrix in [tests.yml](../../.github/workflows/tests.yml#L34-L45)).
- `create_test_event` seeds a demo event so the UI isn't empty.
- Without a running Celery worker + broker, mail sending and image processing quietly queue forever in dev. `CELERY_TASK_ALWAYS_EAGER` may be set in dev config — check [src/pretalx/settings.py](../../src/pretalx/settings.py) before assuming.

## Saturday afternoon — the first 10 files, in order

Open these in order. Budget ~20 minutes each. For each: read the docstrings first, then the code, then answer the pause-question before moving on.

| # | File | Why | Pause and predict |
| --- | --- | --- | --- |
| 1 | [src/pretalx/urls.py](../../src/pretalx/urls.py) | The whole surface area in 48 lines: `orga/`, `api/`, and the catch-all cfp/agenda routes | Which URL namespace owns `/democon/schedule/`? |
| 2 | [common/middleware/event.py](../../src/pretalx/common/middleware/event.py#L53-L142) | Resolves the event from the URL, activates `scope(event=…)` — the tenancy boundary | What happens to a query for `Submission.objects.all()` inside vs. outside that scope? |
| 3 | [submission/models/submission.py](../../src/pretalx/submission/models/submission.py#L46-L61) | Central model; note the two managers and the `Meta.rules_permissions` block (L218) | Why does `objects` exclude DRAFT rows? Who is allowed to see drafts? |
| 4 | [submission/enums.py](../../src/pretalx/submission/enums.py) | The submission state machine's states and legal transitions | From ACCEPTED, which states are reachable? |
| 5 | [submission/domain/submission.py](../../src/pretalx/submission/domain/submission.py#L193-L261) | `set_submission_state` — the only legal way to change state | List every side effect of accepting a talk. (There are at least five.) |
| 6 | [schedule/models/schedule.py](../../src/pretalx/schedule/models/schedule.py) | Schedules are immutable snapshots; `version=NULL` means "work in progress" | How does the code find the current public schedule? |
| 7 | [schedule/domain/release.py](../../src/pretalx/schedule/domain/release.py#L36-L89) | `freeze_schedule` — versioning, visibility rules, the new WIP copy | Why is the new WIP created *before* the old schedule is saved? |
| 8 | [mail/domain/send.py](../../src/pretalx/mail/domain/send.py#L53-L99) | The outbox: DRAFT → SENDING → SENT/FAILED, Celery dispatch | Why is `task_send_draft.apply_async` deliberately *outside* the `transaction.atomic()` block? |
| 9 | [api/permissions.py](../../src/pretalx/api/permissions.py#L18-L72) | Four-layer API permission check ending in `rules` | Where would an IDOR bug live if this file were wrong? |
| 10 | [src/tests/conftest.py](../../src/tests/conftest.py#L38-L60) | How tests handle scopes: disabled in fixtures and unit tests, active in integration | Why would a test that forgets `scopes_disabled()` in its assertions crash? |

## Saturday evening — trace flow #1: a speaker submits a talk

Follow the data, writing each hop down (file + function + what changes in the DB):

1. `SubmitStartView` redirects into the wizard with a random `tmpid` — [cfp/views/wizard.py](../../src/pretalx/cfp/views/wizard.py#L20-L34).
2. `SubmitWizard.dispatch` — note `@transaction.atomic` on the *whole request* (L47), access-code handling (L50-56), and the linked-list walk over `cfp_flow.steps` (L62-71).
3. Steps come from `CfPFlow`, which merges built-in steps with plugin-provided ones via the `cfp_steps` signal — [cfp/flow/flow.py](../../src/pretalx/cfp/flow/flow.py#L45-L65).
4. `done()` validates *every* applicable step again, then calls each step's `done()` — [wizard.py](../../src/pretalx/cfp/views/wizard.py#L105-L124).
5. Submission persistence and side effects: `create_submission` — [submission/domain/submission.py](../../src/pretalx/submission/domain/submission.py#L36-L103) — tags, speakers, audit log, access-code redemption, invitations, and a speaker acknowledgment mail queued **60 seconds after commit** ([L159-L168](../../src/pretalx/submission/domain/submission.py#L159-L168)). Why 60 seconds? Why `transaction.on_commit`?

## Sunday morning — trace flow #2: an organiser releases a schedule

1. `freeze_schedule` stamps `version` + `published`, creates the *next* WIP first ("to dodge race conditions" — their comment), flips slot visibility so only CONFIRMED talks and breaks are public, bulk-copies every slot into the new WIP, and deletes blockers — [schedule/domain/release.py](../../src/pretalx/schedule/domain/release.py#L48-L74).
2. Speaker notifications generate after the transaction — [L76-L78](../../src/pretalx/schedule/domain/release.py#L76-L78).
3. The public agenda finds the newest published version via `event.current_schedule` — [event/models/event.py](../../src/pretalx/event/models/event.py#L603-L612) — which the middleware pre-annotates for performance ([event.py middleware](../../src/pretalx/common/middleware/event.py#L69-L78)).

## Sunday afternoon — one small safe change + one test

Do ticket J1 from [06-contribution-practice/01-good-first-tickets.md](06-contribution-practice/01-good-first-tickets.md) (a docstring/`__str__` improvement) or, if you want code: add a unit test for `guess_schedule_version` ([release.py](../../src/pretalx/schedule/domain/release.py#L19-L33)) covering a version like `"1.9"` → `"1.10"` and the non-numeric fallback `""`. Run it:

```bash
just test src/tests/schedule/ -k version
```

## Sunday evening — teach-back (interview simulation)

Explain out loud, no notes, 5 minutes each, as if an interviewer asked "walk me through a codebase you know well":

1. "How does pretalx guarantee one event's organisers can't see another event's proposals?" (middleware scope + ScopedManager + rules + team permissions — four layers; name where each lives.)
2. "How does schedule versioning work and why is it immutable?" (snapshot-on-release, WIP copy, visibility invariant: only CONFIRMED talks become public.)

Record yourself. If you said "it just filters by event" without naming the mechanism, redo the trace.

## What the fast track skips

Reviews and scoring, the CfP editor, access codes in depth, the plugin system, i18n (`LazyI18nString` is everywhere), the Vue schedule widget, API versioning/legacy serializers, feature flags, and all of quality engineering. The full modules cover them.
