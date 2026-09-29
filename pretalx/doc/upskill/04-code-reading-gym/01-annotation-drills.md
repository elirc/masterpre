# Annotation Drills

For each drill, annotate:
- inputs
- outputs
- dependencies
- invariants
- side effects
- failure modes

## Drill 1
Excerpt: `src/pretalx/common/middleware/security.py:16-37`

Prompt:
Why is this middleware intentionally narrow, and what attack/noise pattern is it trying to stop?

## Drill 2
Excerpt: `src/pretalx/common/middleware/domains.py:30-150`

Prompt:
Mark the lines where routing decisions become authorization/privacy decisions.

## Drill 3
Excerpt: `src/pretalx/cfp/views/wizard.py:61-103`

Prompt:
Identify every branch that decides whether the user may continue.

## Drill 4
Excerpt: `src/pretalx/cfp/flow/steps.py:218-254`

Prompt:
What pieces of data are persisted here, and which ones are optional?

## Drill 5
Excerpt: `src/pretalx/schedule/domain/release.py:52-89`

Prompt:
Name the invariants that must be true before and after this transaction.

## Drill 6
Excerpt: `src/pretalx/api/permissions.py:18-72`

Prompt:
Separate event scoping, endpoint permission, and object permission into three boxes.

## Drill 7
Excerpt: `src/pretalx/submission/domain/review.py:11-33`

Prompt:
Why is score recalculation centralized instead of recomputed opportunistically by every caller?

## Drill 8
Excerpt: `src/pretalx/mail/tasks.py:21-55`

Prompt:
Which failures should retry, and why is retry policy part of product correctness here?

## Drill 9
Excerpt: `src/pretalx/orga/views/review.py:108-134`

Prompt:
List which parts are shaping query behavior and which parts are shaping user-visible sorting.

## Drill 10
Excerpt: `src/tests/conftest.py:38-60`

Prompt:
What false confidence could a contributor gain if they ignore the scope behavior described here?

## Self-grade rubric

- Weak: names files but not contracts.
- Solid: identifies inputs, outputs, and at least one invariant or risk.
- Strong: identifies hidden coupling, proposes a test, and distinguishes confirmed behavior from hypothesis.

