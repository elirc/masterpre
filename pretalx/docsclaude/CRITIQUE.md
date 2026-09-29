# Critique: Self-Assessment and Comparison

This file reflects on `docsclaude/` itself, then briefly compares it to `doc/upskill/` after reviewing that material for the first time.

---

## Self-Assessment: What This Curriculum Does Well

- **Accurate code anchors.** Every claim cites a real file and line number, verified by reading the actual source.
- **Honest about fragility.** The race condition in `set_submission_state`, the blunt reviewer API block, the plaintext token storage — these are documented, not papered over.
- **Architecture before features.** The layering module (04-01) establishes the four-layer model before the practice tracks ask learners to extend it.
- **Security as a first-class concern.** Multi-tenancy enforcement and IDOR prevention are explained in terms of specific lines of code, not vague principles.

## Self-Assessment: What This Curriculum Misses or Does Weakly

- **No orientation module.** The existing `doc/upskill/01-codebase-cartography/` establishes "where is everything?" before anything else. My curriculum drops learners into the language runtime module without a map. New contributors need to find their footing before they can read with comprehension.
- **No reference section.** `doc/upskill/08-reference/` has a risk register, command cheatsheet, and learning rubrics — artifacts learners return to repeatedly. My curriculum has no persistent reference.
- **No dedicated code-reading gym.** `doc/upskill/04-code-reading-gym/` is a standalone module with annotation drills, trace tables, and fake-code contrasts. I folded code reading exercises into each module's `exercises.md`, but a dedicated gym builds the habit more deliberately.
- **No observability/operations file.** `doc/upskill/05-quality-engineering/06-observability-and-operations.md` covers monitoring and production operations. I mentioned monitoring in passing in the senior katas but didn't dedicate space to it.
- **Glossed over the `justfile`.** The existing docs treat `just` as the main command surface. I didn't cover it at all.
- **No verification log.** `doc/upskill/08-reference/verification-log.md` documents which claims were checked and how. This is an honest practice I should have adopted.

---

## Comparison to `doc/upskill/`

The existing curriculum leads with orientation before concepts — map first, then understanding. Mine leads with concepts before orientation. For a learner who is completely new, "where is everything?" is the more urgent question. The existing structure is probably more accessible to day-one contributors.

The existing `08-reference/risk-register.md` is the most distinctive artifact the existing docs have that mine lack. A risk register is a living document that survives module changes — it gives reviewers something concrete to check against during code review, independent of which module they've worked through.

The existing architecture critique (`03-architecture-and-patterns/06-architecture-critique.md`) explicitly tracks "hypotheses to investigate further" — things the author flagged as uncertain. My curriculum documents known fragilities but doesn't flag uncertainty about claims it makes. That's a quality gap.

Both curricula cover roughly the same material at the conceptual level: layering, transactions, audit logging, multi-tenancy, testing, debugging, performance. The differences are structural (orientation order, reference artifacts, code-reading gym).

---

## What I Would Change

If I were revising `docsclaude/` after seeing the existing docs:

1. Add a `00-orientation/` module before the language module — codebase map, where to run things, how to set up, what `just` commands do.
2. Add `08-reference/` with at minimum a risk register and a command cheatsheet.
3. Extract a `04-code-reading-gym/` from the existing exercises in each module.
4. Add a `05-quality-engineering/06-observability-and-operations.md`.
5. Track uncertainty explicitly — use "investigate" markers for claims I'm less confident about.
