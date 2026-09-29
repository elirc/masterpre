# Pretalx Upskill Curriculum

This curriculum uses the pretalx codebase as a laboratory for turning a junior software engineer into someone who can argue about architecture, lead code review, and design features without hand-holding. It is not a tour of the repo. It is a directed program that uses the repo's real code as worked examples while teaching transferable Python, Django, and backend engineering skills.

**Who this is for:** A developer who can write working Python and has shipped something on the web, but who hasn't worked in a serious production Django codebase, hasn't reasoned carefully about multi-tenancy or audit logging, and who says things like "it works, so it's fine."

**What's different here:** Every claim is anchored to a real file and line range in this repo. Code examples are either quoted from the source or explicitly labeled "Illustrative." The curriculum surfaces the codebase's actual fragilities rather than presenting it as a model. Architecture is treated as a set of decisions made under constraints — not a fixed truth.

**The journey:** You start with the language runtime (Python 3.13, the GIL, how imports actually work), move through the framework (Django's request/response machinery, ORM, forms), then the server layer (WSGI, Celery, DRF), then architecture (the domain/model split, transactions, signals, rules), then quality (testing strategy, debugging, security), then practice (reading katas, real tickets, builds, design exercises), then career skills. Each module builds on the previous.

## Week-by-Week Table

| Week | Module | Focus |
|------|--------|-------|
| 1 | 01 — Language Core | Python runtime, GIL, async model, import system, type system |
| 2 | 01 — Language Core | Type power tools, exercises, predict-and-run drills |
| 3 | 02 — Django Deep Dive | How Django works: request lifecycle, ORM, forms, templates |
| 4 | 02 — Django Deep Dive | Admin, signals, management commands, exercises |
| 5 | 03 — Server Mastery | WSGI/ASGI, Celery, DRF, authentication, multi-tenancy |
| 6 | 04 — Architecture | Domain/model split, validation layers, transactions, audit log |
| 7 | 05 — Quality Engineering | Test strategy, writing tests, debugging, performance, security |
| 8 | 06 — Practice Tracks | Reading katas + modify tickets |
| 9 | 06 — Practice Tracks | Build projects + senior katas |
| 10 | 07 — Career Skills | Code review, PRs, interview prep |

The pace assumes 15–20 hours per week of focused work. Weeks 8–10 are execution-heavy; scale them to however many practice tracks you can complete.

## Module Index

| Module | Hook |
|--------|------|
| [01 — Language and Runtime Core](01-language-and-runtime-core/README.md) | The Python mental model a senior uses to predict behavior without running code |
| [02 — Django Deep Dive](02-django-deep-dive/README.md) | From URL routing to template rendering — the full Django request lifecycle as pretalx lives it |
| [03 — Server Mastery](03-server-mastery/README.md) | WSGI, Celery, DRF, and how pretalx handles auth and multi-tenancy |
| [04 — Architecture and Patterns](04-architecture-and-patterns/README.md) | The domain/model/interface split, validation layering, transactions, signals |
| [05 — Quality Engineering](05-quality-engineering/README.md) | Test strategy, debugging method, performance thinking, security checklist |
| [06 — Practice Tracks](06-practice-tracks/README.md) | Reading katas, modify tickets, build projects, senior design exercises |
| [07 — Career Skills](07-career-skills/README.md) | Code review mindset, PR and RFC writing, interview preparation |
| [CRITIQUE](CRITIQUE.md) | Honest assessment of this curriculum's strengths and gaps |

## Conventions

**File references** use Markdown link syntax pointing to real files and line ranges:
```
[path/to/file.py:24-99](path/to/file.py#L24-L99)
```
If you are reading this in a compatible IDE, the link is clickable. The line range is always included; narrow ranges (5–30 lines) are preferred over wide ones.

**Code blocks** are labeled at the top comment:
- No label or a `# from path/to/file.py` comment: quoted directly from the repo.
- `# Illustrative — not from the repo`: hand-written to demonstrate a pattern more cleanly than production code allows. Never confuse these two.

**Senior aside** callouts mark observations a senior engineer would make that a junior wouldn't notice:

> **Senior aside:** *Italicized. 1–2 sentences. A pattern name, a tradeoff, or a failure mode being avoided.*

These appear 1–3 times per file. More than that and they lose weight.

**Pitfall checklist** appears at the end of every concept file: 8–12 specific bug patterns concrete enough to spot in code review.

**Drills** appear at the end of every concept file: 3–7 things you can do in this codebase to test your understanding, each completable in 5–30 minutes.

## The Senior Mindset

A junior asks "does this work?" A senior asks "under what conditions does this break, and how will I know when it does?" The shift is from correctness-seeking to robustness-seeking. This curriculum is designed to build the habit of asking the second question, using pretalx's real invariants (multi-tenant isolation, audit trail completeness, transaction atomicity) as the concrete examples that make the habit stick.
