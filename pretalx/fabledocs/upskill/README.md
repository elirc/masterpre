# pretalx Upskill Curriculum

A training lab built on the real pretalx codebase for one specific learner: a **junior fullstack engineer** (CRUD web dev — you've shipped Django/Flask/FastAPI or Node apps) who wants to reach **mid-level fast**, build **senior judgment**, and **pass interviews** for mid-level fullstack/backend Python roles.

Every page teaches two things at once, always paired:

1. **Codebase-specific knowledge** — where things live in pretalx, how its real flows work.
2. **Transferable skill** — why the pattern exists, what the alternatives are, how it fails, and how to talk about it in an interview.

## What this repo is

pretalx is a production-grade **conference management system**: it runs the Call for Participation (CfP), collects talk proposals through a configurable wizard, coordinates reviewer scoring, lets organisers accept/reject talks, builds and *versions* published schedules, and sends every kind of event email through a persistent outbox. It is a **Django 6 / Python 3.13+** monolith (`src/pretalx/`) with a DRF API (`src/pretalx/api/`), Celery background workers, a plugin system built on Django signals, per-event multi-tenancy enforced by `django-scopes`, and declarative object permissions via the `rules` library. A small Vue frontend (`src/pretalx/frontend/`) renders the public schedule widget. Tests are pytest + factory_boy (`src/tests/`), run against SQLite and Postgres in CI. Tooling is `uv` + `just` ([justfile](../../justfile)).

Three design decisions shape everything else — meet them early, they recur in every module:

- **Multi-tenancy by construction**: nearly every query is forcibly scoped to one event ([common/middleware/event.py](../../src/pretalx/common/middleware/event.py#L134-L138) activates `scope(event=event)`; models use `ScopedManager`, e.g. [submission/models/submission.py](../../src/pretalx/submission/models/submission.py#L209-L210)).
- **A domain layer between views and models**: state changes and side effects live in `*/domain/` functions, not in views or fat models ([submission/domain/submission.py](../../src/pretalx/submission/domain/submission.py#L193-L261)).
- **Declarative authorization**: permissions are composable predicates attached to model `Meta.rules_permissions` ([submission/models/submission.py](../../src/pretalx/submission/models/submission.py#L218-L258)).

## How to use this curriculum

| You have… | Do this |
| --- | --- |
| **One weekend** | [00-fast-track.md](00-fast-track.md) end to end. |
| **Two weeks + an interview coming** | [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md) — it schedules everything below. |
| **Eight weeks** | Modules 01→05 one per week-and-a-bit, drills included; then 06 (contribution practice) for two weeks; 07 and 08 threaded throughout. |
| **Ongoing contribution** | 06-contribution-practice as a ticket backlog; 09-reference as your desk material. |

### Recommended paths by profile

- **Brand-new junior**: 00 → 01 (cartography) → 02 (stack mastery) → 04 (code reading gym) → 05 → back to 03. Do every drill.
- **Junior who knows Django**: 00 → 01/05-key-flows → 03 (architecture) → 04 → 06 tickets. Skim 02, but do its drills and "Interview angle" sections.
- **Mid-level, new to this repo**: 01/01-system-map → 01/05-key-flows → 03/06-architecture-critique → 06/02-mid-level-feature-tickets.
- **Senior doing an architecture review**: 01/01-system-map → 03/06-architecture-critique → 09-reference/risk-register.md.
- **Candidate with an interview in two weeks**: [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md). Don't improvise; follow the plan.

## Module map

| Module | What it gives you |
| --- | --- |
| [00-fast-track.md](00-fast-track.md) | Weekend path: run it, trace two flows, make one safe change |
| [01-codebase-cartography/](01-codebase-cartography/README.md) | System map, reading order, glossary, tooling, the 6 key flows |
| [02-stack-and-language-mastery/](02-stack-and-language-mastery/README.md) | Python runtime, Django mental models, typing/contracts, build tooling |
| [03-architecture-and-patterns/](03-architecture-and-patterns/README.md) | Layers, persistence, authz, async reliability, 16 pattern cards, critique |
| [04-code-reading-gym/](04-code-reading-gym/README.md) | Annotation drills, trace tables, fake-code contrasts, review katas |
| [05-quality-engineering/](05-quality-engineering/README.md) | Testing strategy, test recipes, debugging method, performance, security, observability |
| [06-contribution-practice/](06-contribution-practice/README.md) | 16 junior tickets, 10 mid-level tickets, 6 senior projects, refactor katas |
| [07-career-and-collaboration/](07-career-and-collaboration/README.md) | Review mindset, PRs/RFCs, maintainer communication |
| [08-interview-prep/](08-interview-prep/README.md) | 45+ question cards (≥60% repo-anchored), system design walkthrough, STAR stories, cram plan |
| [09-reference/](09-reference/command-cheatsheet.md) | Commands, risk register, rubrics, verification log |

## Conventions used throughout

- **File anchors**: every claim about this codebase links to a file and line range, e.g. [release.py](../../src/pretalx/schedule/domain/release.py#L36-L89). Line numbers were verified against the working tree on 2026-07-11 (see [09-reference/verification-log.md](09-reference/verification-log.md)); if the repo has moved, search for the named symbol.
- **Fake code is labeled**: any snippet not from the repo starts with `# Illustrative fake code: not from this repo`. Everything else is quoted source.
- **Commands** are marked **verified** (actually run during authoring) or **inferred** (read from the justfile/CI but not executed). See [09-reference/command-cheatsheet.md](09-reference/command-cheatsheet.md).
- **Drills and self-grading**: most sections end with a task and a Basic/Solid/Strong rubric. Grade yourself honestly; "Strong" answers name invariants, risks, and test strategy — that's the mid-to-senior line.
- **Uncertainty is labeled**: suspicious code is marked *investigate* or *possible risk*, never asserted as a bug unless demonstrated. Confirmed vs. hypothesized issues are separated in [09-reference/risk-register.md](09-reference/risk-register.md).
- **Interview vocabulary** — *invariant, boundary, contract, ownership, idempotency, isolation, authorization, consistency, latency, observability, migration, rollback, blast radius* — is used where it genuinely applies and defined in context the first time each module uses it. These words are also interview currency: when you see one bolded, practice saying the surrounding sentence out loud.

## The mindset ladder

- **Junior asks**: "How do I make it work?"
- **Mid-level asks**: "Is this the right pattern? What else would work, and why did they choose this?"
- **Senior asks**: "What does this commit us to? Who pays the cost when it fails? How do we reduce the blast radius?"

Interviews for mid-level roles are testing exactly the second and third questions. A definition answers nothing; a concrete example from a real codebase — this one — with a tradeoff and a failure mode answers everything. That is what this curriculum trains.
