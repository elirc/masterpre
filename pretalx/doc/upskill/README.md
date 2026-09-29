# pretalx Upskill Curriculum

This curriculum turns the pretalx repository into a training lab for engineers who want to move from junior execution to mid-level ownership and eventually senior judgment. It is for contributors who want to understand this codebase deeply, but it is also written to teach transferable engineering habits: tracing boundaries, protecting contracts, debugging systematically, reviewing changes well, and choosing patterns deliberately.

pretalx is a Django application suite for conference management with a layered architecture split across apps such as `cfp`, `agenda`, `orga`, `submission`, `event`, `mail`, and `api` (`doc/developer/architecture/structure.rst:26-71`). Most product behavior is still server-rendered Python, but the repository also contains a frontend workspace under `src/pretalx/frontend` for the schedule UI and schedule editor (`src/pretalx/frontend/package.json:1-39`, `src/pretalx/frontend/schedule-editor/src/main.js:1-15`). The repo uses `uv` for Python environment management and `just` as the main command surface (`justfile:7-150`, `pyproject.toml:1-214`). The test suite is opinionated: `pytest` markers separate `unit`, `integration`, `e2e`, and `slow`, and coverage is configured to fail below 100 percent (`pyproject.toml:137-190`). The codebase also bakes in multi-event routing, permission checks, and scope-aware queries through middleware and domain patterns rather than a single giant service layer (`src/pretalx/common/middleware/domains.py:30-150`, `src/tests/conftest.py:38-60`).

**How to use this**

One weekend:
- Read [`00-fast-track.md`](./00-fast-track.md).
- Trace one CFP flow and one schedule flow.
- Run one focused test command from [`08-reference/command-cheatsheet.md`](./08-reference/command-cheatsheet.md).

Two weeks:
- Finish `01-codebase-cartography/`.
- Work through the drills in `04-code-reading-gym/`.
- Attempt 2-3 tickets from `06-contribution-practice/01-good-first-tickets.md`.

Eight weeks:
- Complete all `02-`, `03-`, and `05-` modules.
- Write design notes for one mid-level ticket.
- Practice one review kata and one debugging scenario per week.

Ongoing contribution practice:
- Keep `08-reference/risk-register.md` nearby during review.
- Revisit `07-career-and-collaboration/` before opening PRs or proposing changes.
- Use `04-interview-prep-from-this-repo.md` to turn real repo work into interview stories.

**Learning tracks**

- `01-codebase-cartography`: find your footing, map runtime surfaces, and stop getting lost.
- `02-stack-and-language-mastery`: learn Python, Django, JavaScript, Vue, async work, and tooling through real files.
- `03-architecture-and-patterns`: build engineering taste around boundaries, invariants, and change safety.
- `04-code-reading-gym`: move from passive reading to deliberate analysis.
- `05-quality-engineering`: practice testing, debugging, performance, security, and operations thinking.
- `06-contribution-practice`: convert reading into realistic work.
- `07-career-and-collaboration`: review well, write better PRs, communicate like a maintainer.

**Recommended paths**

Brand-new junior:
- `00-fast-track.md`
- `01-codebase-cartography/README.md`
- `04-code-reading-gym/01-annotation-drills.md`

Junior with basic stack familiarity:
- `01-codebase-cartography/05-key-flows.md`
- `02-stack-and-language-mastery/README.md`
- `05-quality-engineering/02-writing-tests-here.md`

Mid-level engineer new to pretalx:
- `03-architecture-and-patterns/README.md`
- `05-quality-engineering/03-systematic-debugging.md`
- `06-contribution-practice/02-mid-level-feature-tickets.md`

Senior engineer doing architecture review:
- `03-architecture-and-patterns/06-architecture-critique.md`
- `05-quality-engineering/05-security-checklist.md`
- `08-reference/risk-register.md`

**Conventions**

- File anchors: most claims cite `path:line-line`.
- Fake code: always labeled as illustrative and not from the repo.
- Drills: expect to pause, predict, annotate, and justify decisions.
- Self-grading: each major exercise says what weak, solid, and strong answers include.
- Verification notes: key docs record commands run, files inspected, and uncertainty.

**Senior mindset**

Junior asks, "How do I make it work?" Mid-level asks, "Is this the right pattern here, and can I change it safely?" Senior asks, "What does this commit us to, who pays the cost, what breaks at the boundary, and how do we reduce blast radius before we ship?"

