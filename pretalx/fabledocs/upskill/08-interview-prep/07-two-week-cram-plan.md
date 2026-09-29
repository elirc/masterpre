# Two-Week Cram Plan

For a candidate with a mid-level fullstack/backend Python interview in 14 days. Assumes ~3 focused hours/day (marked **[3h]**), more on weekends **[5h]**. Everything references files in this curriculum; nothing here is new work. If you have less time, do the **bold** items only.

## Week 1 — build the evidence base

**Day 1 [3h]** — **[00-fast-track](../00-fast-track.md) Saturday half**: run/skim install, first 10 files. Evening: read [08/README](README.md) golden rule; say one golden-rule-formatted answer aloud about anything.

**Day 2 [3h]** — **[Key flows](../01-codebase-cartography/05-key-flows.md) 1-3** (wizard, state machine, schedule release) with the trace tables on paper. 3 question cards from [01-python-django-deep-dive](01-python-django-deep-dive.md) (Q1, Q7, Q13) aloud, 90s each.

**Day 3 [3h]** — **Key flows 4-6** (mail, tenancy, API). Cards Q5, Q8, Q10. Start your [S1 story](06-behavioral-star-stories.md) draft from today's experience.

**Day 4 [3h]** — [Pattern catalog](../03-architecture-and-patterns/05-pattern-catalog.md): patterns 1-8, one drill each (pick fast). Cards Q2, Q3, Q4.

**Day 5 [3h]** — Patterns 9-16. [API cards](03-api-and-data-modeling-questions.md) Q1-Q4 aloud. 30 min: draft S2 or S5 story.

**Day 6 [5h]** — **First mock system design, timed 45 min**: [08/04](04-system-design-from-this-repo.md) steps 1-6 on a whiteboard, recorded. Review against the grading section; write your three weakest steps. Then [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md) — internalize R1 and R2 as talking points.

**Day 7 [5h] — checkpoint** — **Timed debugging round D1** (25 min, recorded). Self-assess with the [rubric](05-debugging-and-code-review-rounds.md): structure narrated? anchors? root cause? *Checkpoint questions*: Can you (a) narrate all six flows in 2 min each? (b) answer 10 cards at mid level? (c) tell S1 under 2 min? Whatever failed = Week 2's priority.

## Week 2 — convert knowledge to performance

**Day 8 [3h]** — **Debugging round D2 + D4** (timed). Remaining deep-dive cards (Q6, Q9, Q11, Q12, Q14). Behavioral: finalize S6 + S7 drafts.

**Day 9 [3h]** — **Review rounds R1 + R2** (timed, out loud — phrasing matters). [Review-mindset checklist](../07-career-and-collaboration/01-code-review-mindset.md) once against kata 8.

**Day 10 [3h]** — API cards Q5-Q12. [Frontend cards](02-frontend-framework-questions.md) Q1-Q5 (the islands-defense card is your differentiator — over-rehearse it).

**Day 11 [3h]** — **Second mock system design** (same prompt — repetition is the point) + one variation prompt ("add real-time"). Compare recordings from Day 6; the delta is your progress meter. Frontend cards Q6-Q10.

**Day 12 [3h]** — **Debugging D3** (the hardest — races) + **review R3** (security theater). Rehearse S2/S3 stories: the race and restraint narratives pair with today.

**Day 13 [3h]** — **Full behavioral pass**: all six primary stories recorded under 2 min each; fill the mapping table in [06](06-behavioral-star-stories.md). Weak-card redemption: re-do your five worst question cards from notes.

**Day 14 [2h, light] — checkpoint** — One flow narration (your best), one story (your best), one card (your best) — end on wins. *Checkpoint*: rubric self-score in [learning-rubrics](../09-reference/learning-rubrics.md) "interview-ready" column; anything red gets a note card for interview morning, not more study tonight. Sleep.

## Interview-day pocket card (write it by hand from memory on Day 14)

- Golden rule: example + tradeoff + failure mode.
- Six flows, one line each.
- Three invariants + their enforcement layer (tenancy/scope; WIP-singleton/app-level→my-fix; outbox states/reaper).
- Debugging structure sentence; review layers sentence.
- Six story titles.

## If the interview is Django-specific vs. generalist

Django-heavy: double the deep-dive cards (Days 8/10), skim frontend cards. Generalist Python: swap Day 10's frontend block for re-running D3 and the API error/versioning cards (Q4, Q10). Frontend-lean fullstack: promote frontend cards to Day 5 and do the a11y drill in a running instance.
