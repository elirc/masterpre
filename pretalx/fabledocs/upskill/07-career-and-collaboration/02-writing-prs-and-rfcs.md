# Writing PRs and RFCs

## PR descriptions — the five-field standard

**What** (one sentence, imperative) · **Why** (the problem/issue link — not the solution restated) · **How tested** (commands run, cases covered, what you did *not* test) · **Risks** (blast radius, rollback, migration notes) · **Follow-ups** (deliberately excluded scope).

Worked example for [mid ticket M2](../06-contribution-practice/02-mid-level-feature-tickets.md):

> **What**: Replace send_draft's read-then-write state guard with a conditional UPDATE claim.
> **Why**: Two concurrent sends can both observe DRAFT and double-dispatch (window at mail/domain/send.py L61-81; reproducible with two shells — steps in #NNN).
> **How tested**: new unit test for the claim helper; plugin-contract test proving a pre_send handler that self-sends still short-circuits; full mail suite (`just test src/tests/mail`), sqlite+postgres locally. Not tested: true parallel HTTP (covered by the conditional-UPDATE semantics themselves).
> **Risks**: none to schema; behavior change only in the race window. Rollback: revert commit.
> **Follow-ups**: same pattern audit for freeze_schedule (tracked in #NNN).

House specifics: user-visible strings i18n'd; changelog entry if organiser-visible; schema regenerated for API changes (`just api-docs`); SPDX headers on new files; small PRs — pretalx-sized reviews (one maintainer!) mean a 200-line PR gets a week's faster review than an 800-line one. That last constraint is *the* invisible fact juniors miss about open source: **review capacity, not code, is the bottleneck** — everything about PR craft is optimizing the reviewer's hour.

## Commit messages

Imperative subject ≤72 chars; body = why + notable non-obvious choices; one logical change per commit (move ≠ modify: K3's rule — a rename commit and a behavior commit never mix, or the diff is unreviewable). If your branch history is exploration noise, squash before review.

## When to RFC (design doc) instead of PR

Trigger any of: touches a public contract (API/signals/placeholders/URLs) · schema migration beyond additive · product-behavior change (M5's auto-send!) · new dependency or infrastructure · you'd be sad to throw the code away if maintainers say no. The RFC's job is to make "no" cheap.

## RFC template (fitted to this repo)

```markdown
# RFC: <title>            Status: draft | discussed | accepted | rejected
## Problem
What hurts, for whom, evidence (issue links, code anchors).
## Non-goals
What this deliberately does not solve.
## Proposal
Design at the layer level (which app, domain fn, models, flags).
Contracts touched: API fields? signals? placeholders? migrations?
## Alternatives
Including "do nothing" — each with a real cost, not a strawman.
## Risks & rollout
Blast radius, migration/rollback plan, feature-flag default,
what self-hosted operators on 2-year-old versions experience.
## Open questions
Decidable questions with options, not hedges.
```

The pretalx-specific sections that earn trust: *self-hosted operator impact* (upgrades cross many versions) and *plugin ecosystem impact* (signals are public API). An RFC that addresses both unprompted reads as "this person has maintained software."

## Drill

Write the full five-field PR description for ticket J14's race *report* (yes, reports deserve the same rigor) and the RFC for M5 (kata K8). Grade: could a maintainer act on each without opening your code? Cross-links: katas [K8](../06-contribution-practice/04-refactor-and-design-katas.md); behavioral story mining [08/06](../08-interview-prep/06-behavioral-star-stories.md).

Interview angle: bring a *written artifact* mindset — "at my last project I wrote an RFC before the migration; here's how I structured the alternatives section" is a differentiated answer to "how do you handle technical disagreement."
