# 08 — Interview Prep

Target: **mid-level fullstack/backend Python roles**. The premise of this module: you answer with *evidence from a real codebase you've studied*, not definitions. Over 60% of the ~48 question cards here anchor to pretalx code — practice citing it ("in a conference-management system I've worked through, the mail pipeline…").

## How mid-level loops are typically structured

1. **Screen** (30-45m): language/framework questions + a small coding exercise → [01-python-django-deep-dive.md](01-python-django-deep-dive.md).
2. **Technical deep-dive** (60m): your past work probed for depth → your STAR stories carry this: [06-behavioral-star-stories.md](06-behavioral-star-stories.md).
3. **Practical coding** (60-90m): build/extend/debug something real → the debugging simulations: [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md).
4. **System design** (45-60m): [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) — the full walkthrough.
5. **API/data/frontend specialization rounds**: [02-frontend-framework-questions.md](02-frontend-framework-questions.md), [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md).
6. **Behavioral**: [06-behavioral-star-stories.md](06-behavioral-star-stories.md).

Two weeks out? Follow [07-two-week-cram-plan.md](07-two-week-cram-plan.md) day by day.

## The golden rule

Every answer = **concrete example + tradeoff + failure mode**. Definition-only answers score junior. "Django signals decouple senders from receivers" is a junior answer; "pretalx uses signals only at plugin boundaries with send_robust and an exception-type veto contract — internal code calls functions, because signals hide control flow" is a mid answer with senior edges. The cards train exactly that transformation.

## Using this repo as your portfolio

You didn't build pretalx — say so plainly, then leverage it: "I studied a production Django codebase in depth; here's how *it* solves X and what I'd change." Interviewers treat well-articulated study of real systems as strong signal (it's what senior engineers do on the job). Your contribution tickets ([06-contribution-practice](../06-contribution-practice/README.md)) convert study into first-person stories the moment you ship one.
