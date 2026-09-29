# Refactor and Design Katas

1. Identify one boundary leak touching `common/` and propose a safer home.
2. Design an outbox-style improvement for one async mail or schedule side effect.
3. Split a large view concern in `src/pretalx/orga/views/review.py` into clearer layers on paper.
4. Propose a migration plan for removing one compatibility shim.
5. Reduce a hypothetical N+1 in the review dashboard and design the test that would catch regression.
6. Write a mini RFC for tightening schedule-editor endpoint protections.

Self-grade:
- Weak: proposes a rewrite without migration/testing.
- Solid: keeps boundaries, rollout, and regression tests explicit.
- Strong: names blast radius, fallback plan, and maintainer concerns.

