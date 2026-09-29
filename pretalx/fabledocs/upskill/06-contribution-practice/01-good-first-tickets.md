# Good First Tickets

Sixteen junior-scope tickets spread across the repo. Each is small-blast-radius, follows an existing pattern, and is realistic — the kind a maintainer might accept. Some train muscles even if never merged (marked *training-only*). Do design notes before code for anything touching behavior.

Template fields are abbreviated where obvious; every ticket keeps: story, why it's good, anchors, plan, risks, review questions, and **interview story potential** (cross-link: [08-interview-prep/06-behavioral-star-stories.md](../08-interview-prep/06-behavioral-star-stories.md)).

> Reality check before you start: this working copy has **no git history/remote configured** — treat upstream `github.com/pretalx/pretalx` as the contribution target and read its CONTRIBUTING first. Verify each "gap" still exists upstream before writing code.

---

## Ticket J1: Add missing test for `guess_schedule_version` edge cases
Difficulty: Easy — 1-2h. Skills: pytest, reading domain code.
Story: As a maintainer, I want the version-guessing rules pinned by tests so refactors don't silently change organiser-facing suggestions.
Why good: pure function ([release.py L19-L33](../../../src/pretalx/schedule/domain/release.py#L19-L33)), zero blast radius, tests-only.
Acceptance: cases for `"0.1"` start, `"1.9"→"1.10"`, separators `,`/`.`/`-`/`_`, non-numeric tail → `""`.
Anchors: [release.py L19-L33](../../../src/pretalx/schedule/domain/release.py#L19-L33); existing tests in `src/tests/schedule/domain/`.
Plan: table-driven `pytest.mark.parametrize`; mark `@pytest.mark.unit` (scopes disabled — see [conftest.py L53-L60](../../../src/tests/conftest.py#L53-L60)).
Could go wrong: needing an Event fixture — you don't; fake `event.current_schedule` with a factory or a stub.
Review questions: did you test the `prefix + separator` reassembly precisely?
Interview story potential: "I contributed characterization tests to an OSS project before touching its logic."

## Ticket J2: Reject reserved schedule names case-insensitively
Difficulty: Easy-Medium — 2-4h. Skills: domain guards, tests, upstream etiquette.
Story: As an organiser, naming a release `"WIP"` or `"Latest"` should fail like `"wip"`/`"latest"` do, so URL routing that special-cases those names can't collide.
Why good: one-line guard change ([release.py L39-L40](../../../src/pretalx/schedule/domain/release.py#L39-L40): `if name in ("wip", "latest")`) + tests; follows existing ValueError pattern. **Verify first** (*investigate*): check how agenda URLs resolve version names — if lookup is case-sensitive, `"WIP"` may be harmless; write the failing test before the fix and report what you find.
Anchors: [release.py L36-L46](../../../src/pretalx/schedule/domain/release.py#L36-L46); version lookup in [agenda views/schedule](../../../src/pretalx/agenda/views/).
Plan: test proving current behavior → `name.lower() in (…)` → changelog entry per upstream convention.
Could go wrong: legitimate existing schedules named "WIP" in the wild — mention in PR; maintainers may prefer form-level validation instead.
Review questions: is the domain layer or the form the right home for this guard? (Answer with the existing precedent: guards for *invariants* live in the domain, UX validation in forms.)
Interview story potential: "I found an edge case, proved it with a test, and discussed enforcement layers with maintainers."

## Ticket J3: Add `__str__` to `SubmissionFavourite`
Difficulty: Easy — <1h. Skills: model conventions.
Story: As a developer debugging, I want favourites to print usefully in shells/logs like `SpeakerRole` does ([models/submission.py L85-L86](../../../src/pretalx/submission/models/submission.py#L85-L86)).
Anchors: [SubmissionFavourite L633-L643](../../../src/pretalx/submission/models/submission.py#L633-L643) — currently no `__str__`.
Plan: mirror the neighboring style; include user + submission code; tiny test.
Interview story potential: weak alone; batch with J1 as "first-day PR hygiene."

## Ticket J4: Document the mail send-path decision tree
Difficulty: Easy — 2h, docs-only. Skills: technical writing, reading domain code.
Story: As a plugin author, I need to know when to use `send_draft` vs `send_transient` vs `send_system_mail`.
Why good: the rules exist only in docstrings ([send.py L102-L181](../../../src/pretalx/mail/domain/send.py#L102-L181)); a short doc page (or expanded module docstring) following [doc/](../../../doc/) conventions is pure win.
Plan: 3-row table: persisted? logged? event SMTP or global? then one example each from real call sites ([domain/submission.py L432-L444](../../../src/pretalx/submission/domain/submission.py#L432-L444) uses two paths in one function — perfect example).
Review questions: did you *verify* each claimed property against the code rather than paraphrasing docstrings?
Interview story potential: "I turned implicit conventions into contributor docs."

## Ticket J5: Test that failed mail returns to DRAFT with error data
Difficulty: Easy-Medium — 2-3h. Skills: Celery testing, mocking SMTP.
Story: As a maintainer, the "failure is user-visible" invariant (mark_failed → DRAFT + error_data, [queued_mail.py L186-L190](../../../src/pretalx/mail/models/queued_mail.py#L186-L190)) deserves an explicit regression test if not already covered.
Anchors: [tasks.py L58-L86](../../../src/pretalx/mail/tasks.py#L58-L86); existing patterns in `src/tests/mail/test_tasks.py`.
Plan: mock `smtp.deliver_persisted` to raise a non-retryable `SMTPResponseException(550, …)`; assert state, error_data, error_timestamp. Check coverage first — may already exist; then pick the *reaper* ([queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175)) instead.
Interview story potential: "I tested failure paths, not just happy paths."

## Ticket J6: Surface `slot_count` in the submission `__str__` when > 1
*(training-only unless upstream agrees)* Difficulty: Easy. Skills: reading before changing.
Story: Multi-slot sessions confuse organisers in logs.
Anchors: [__str__, models/submission.py L601-L604](../../../src/pretalx/submission/models/submission.py#L601-L604).
Plan + risk: `__str__` feeds log lines only — verify nothing parses it; keep short.
Review questions: who consumes `__str__`? (grep before you claim "only logs")
Interview story potential: none alone — treat as a reading drill.

## Ticket J7: Add a `--dry-run` flag summary line to a management command
Difficulty: Medium — 3-5h. Skills: management commands, argparse, output UX.
Story: As an admin, running destructive maintenance commands should preview counts.
Anchors: explore [common/management/commands/](../../../src/pretalx/common/management/commands/) and [agenda/management/](../../../src/pretalx/agenda/management/); pick a command that mutates rows and lacks dry-run.
Plan: read 2-3 existing commands for the established style first; use `rolledback_transaction` ([transaction.py L9-L32](../../../src/pretalx/common/models/transaction.py#L9-L32)) **only** if the command is DB-only — recall its Celery-leak caveat.
Review questions: does your dry-run share 100% of the real code path?
Interview story potential: "I added safe previews to operational tooling" — a genuinely good story.

## Ticket J8: Typo/consistency pass on one orga template
Difficulty: Easy — 1h. Skills: Django templates, i18n discipline.
Story: As a translator, consistent `{% translate %}` usage and trimmed blocktranslate tags keep the PO files clean (CI checks this: justfile `blocktranslate-check`).
Anchors: [orga/templates/orga/](../../../src/pretalx/orga/templates/orga/); run `just blocktranslate-check` first (**inferred**).
Interview story potential: none; warm-up only.

## Ticket J9: Add test for `available_tracks_for_submitter` with access codes
Difficulty: Medium — 3h. Skills: factories, domain queries.
Story: The track-selection rules ([domain/submission.py L619-L632](../../../src/pretalx/submission/domain/submission.py#L619-L632)) encode three branches (code-with-tracks, open tracks, preserved current selection); each deserves a test.
Plan: `TrackFactory(requires_access_code=True)`, `SubmitterAccessCode` with/without tracks; assert querysets; especially the "instance keeps its now-restricted track" branch.
Interview story potential: "I tested authorization-adjacent logic — who may pick what."

## Ticket J10: Improve the `expire_stale_queued_mails` timeout to a named constant
*(training-only unless upstream agrees)* Difficulty: Easy. Skills: refactor discipline.
Story: The 1-hour literal ([queue.py L166](../../../src/pretalx/mail/domain/queue.py#L166)) pairs with the SENDING lifecycle; naming it (`STALE_SENDING_TIMEOUT`) documents intent and lets tests reference it.
Risk: pure-rename PRs are often rejected as churn — bundle with J5's test to make it pay rent.
Review questions: module-level constant or settings? (It's operational tuning → *investigate* whether pretalx has a convention for such knobs.)

## Ticket J11: Verify and document the CORS-exempt endpoint list
Difficulty: Medium, docs+test — 3h. Skills: middleware, security reasoning.
Story: [middleware/event.py L111-L115, L140-L141](../../../src/pretalx/common/middleware/event.py#L111-L115) grants `Access-Control-Allow-Origin: *` to schedule exports, widget messages, and all `/api/`. As a security-conscious maintainer I want a test enumerating exactly which URL names get the wildcard.
Plan: parametrized test asserting the header on those routes and its absence on an orga route.
Why good: converts an implicit security posture into an executable contract.
Interview story potential: strong — "I wrote a test that pins a CORS security boundary."

## Ticket J12: Factory example in test docs for new contributors
Difficulty: Easy — 2h. Skills: factory_boy, docs.
Story: As a new contributor, I want a "how to write a test here" crib: which factory for which model, the `unit` vs integration scope rules ([conftest.py L38-L60](../../../src/tests/conftest.py#L38-L60)), `locmem_cache` when caching matters ([conftest.py L101-L118](../../../src/tests/conftest.py#L101-L118)).
Plan: one doc page with a worked example per layer; verify each snippet actually runs (`just test <your-file>`).
Interview story potential: "I lowered onboarding friction and my doc got merged."

## Ticket J13: Add `ordering` assertion test for `SpeakerRole` positions
Difficulty: Medium — 3h. Skills: M2M through-models.
Story: Speaker order is user-meaningful; `add_speaker` computes `max_position + 1` ([domain/submission.py L481-L512](../../../src/pretalx/submission/domain/submission.py#L481-L512)) and `reorder_speakers` bulk-updates ([L515-L539](../../../src/pretalx/submission/domain/submission.py#L515-L539)). Test: add three speakers, reorder, assert `sorted_speakers` order and the audit log old/new payload; also the `ValueError` on unknown role id.
Interview story potential: "ordered M2M through-model" is a classic interview topic — you'll have tested one.

## Ticket J14: Reproduce-and-report drill — concurrent `send_draft` double-click
Difficulty: Medium, report-only — 3-4h. Skills: race analysis, issue writing.
Story: The double-send guard ([send.py L61-L64](../../../src/pretalx/mail/domain/send.py#L61-L64)) is read-then-write. Two simultaneous requests can both observe DRAFT. Write the *issue*: minimal reproduction strategy (two threads + barrier, or two transactions in shells), observed vs expected, suggested fix (`select_for_update` or a conditional UPDATE … WHERE state='draft' returning rowcount).
Why good: teaches the most valuable junior→mid skill — reporting a race credibly *without* being asked to fix it. Label honestly: **possible risk**; SQLite behavior differs from Postgres.
Interview story potential: excellent — a real concurrency-analysis story with evidence.

## Ticket J15: Add missing `related_name` audit note or test for one PROTECT FK
Difficulty: Medium — 3h. Skills: deletion semantics.
Story: `Submission.event` is `on_delete=PROTECT` ([models/submission.py L105-L107](../../../src/pretalx/submission/models/submission.py#L105-L107)) — deleting an event with submissions must raise `ProtectedError`, and [delete_submission](../../../src/pretalx/submission/domain/submission.py#L106-L135) documents the manual cleanup order. Write the test that deleting an event with a submission fails, and that `delete_submission` then allows it.
Interview story potential: "I can explain CASCADE vs PROTECT with a real cleanup-ordering example."

## Ticket J16: Windows-friendly dev docs note
Difficulty: Easy — 1-2h, docs-only. Skills: empathy for the next dev.
Story: The justfile assumes bash (`set shell := ["bash", …]`, [justfile L4](../../../justfile#L4)). As a Windows contributor I want a doc note (WSL recommended; Git Bash caveats) verified by actually attempting `just install` on Windows and recording what happens.
Why good: docs PRs from real pain are welcome; zero code risk.
Interview story potential: "I improved onboarding for an underserved platform."

---

## How to work any of these

1. Read the anchor files *and* the nearest test file completely before typing.
2. Write the design note (5 lines: intent, files, pattern followed, risk, test).
3. Test first where feasible. Run the narrow suite: `just test src/tests/<area> -k <name>` (**inferred**).
4. Match the house style: SPDX headers on new files, i18n for user-facing strings, `# noqa` only with a reason.
5. PR description per [07-career-and-collaboration/02-writing-prs-and-rfcs.md](../07-career-and-collaboration/02-writing-prs-and-rfcs.md).

What would make a maintainer reject you (generic to all 16): drive-by reformatting, changing behavior without a linked issue, tests that mock the thing under test, English-only strings in user-facing text, and PRs that bundle unrelated fixes.
