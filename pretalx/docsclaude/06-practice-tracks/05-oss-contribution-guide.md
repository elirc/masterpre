# OSS Contribution Guide

Contributing to pretalx upstream is one of the best ways to validate your skills. You get feedback from experienced maintainers, your code runs in production at real conferences, and you contribute to software used by the open-source community.

---

## Before You Write Code

1. **Find a real issue.** The [pretalx issue tracker](https://github.com/pretalx/pretalx/issues) has open bugs and feature requests. Look for issues labeled `good first issue` or `help wanted`.

2. **Read the issue thoroughly.** Understand the expected behavior, the actual behavior, and any constraints the maintainers have mentioned.

3. **Reproduce the bug locally.** If you can't reproduce it, you can't fix it. Set up a local instance, create the scenario, confirm the bug.

4. **Comment before starting.** For anything larger than a typo fix, comment on the issue to say you're working on it. This prevents duplicate work and opens a dialogue with maintainers who may have constraints or context you don't.

---

## Setting Up for Contribution

```bash
# Fork the repo on GitHub, then:
git clone https://github.com/YOUR_USERNAME/pretalx
cd pretalx
git remote add upstream https://github.com/pretalx/pretalx

# Create a branch for your change
git checkout -b fix/issue-1234-expired-token-error-message
```

Branch naming convention:
- `fix/issue-NNN-short-description` for bug fixes
- `feat/issue-NNN-short-description` for new features
- `docs/short-description` for documentation changes

---

## The Development Cycle

1. **Write a failing test first.** This documents the bug and becomes a regression test.
2. **Make the minimal change to pass the test.** Resist the temptation to refactor nearby code.
3. **Run the full test suite.** `pytest src/` — all tests must pass.
4. **Check linting.** `ruff check src/` — the CI will fail if lint rules are violated.
5. **Review your own diff.** Read it as a reviewer would. Would you approve this?

---

## Writing a Good PR

**Title:** One sentence. `Fix expired token returning 500 instead of 401`. Not `Fix bug` or `Update auth.py`.

**Description:**
- What was the bug? (One sentence.)
- What was the root cause? (Specific code path.)
- What changed? (What you did, not what Git diff shows — that's visible.)
- How to test? (Steps to reproduce, what to verify.)
- Are there any gotchas? (Edge cases you didn't handle, known limitations.)

**Keep PRs small.** One bug or one feature per PR. If you find a second bug while fixing the first, open a separate issue and PR.

**Tests are required.** The pretalx project requires tests for all new behavior. A PR without tests will not be merged.

---

## What Good Code Looks Like Here

The maintainers will check for:

- **Layer violations:** Business logic in views, queries in templates, model methods doing side effects.
- **Missing audit log calls:** Writes that don't call `log_action`.
- **N+1 queries:** Serializers or views that generate N+1 without `prefetch_related`.
- **Signal handling:** Using `send` instead of `send_robust` for signals that plugins might receive.
- **Transaction correctness:** Multi-step writes not wrapped in `atomic()`.
- **Type correctness:** Consistent with surrounding code (pretalx doesn't use type annotations).
- **Test coverage:** Every new branch must be covered.

---

## Common First-Contribution Mistakes

**Fixing more than the reported bug.** "While I was in there, I also refactored X." This expands review scope and often introduces regressions. Fix the bug. Open a separate PR for the refactor.

**Not reading the existing tests.** If there's already a test for similar behavior, your test should follow the same pattern. Inconsistent test styles add maintenance burden.

**Ignoring the failing CI check.** If CI fails, fix it before asking for review. Reviewers shouldn't have to triage CI failures.

**Writing a test that doesn't actually test the bug.** A test that passes even with the bug present is worse than no test — it gives false confidence.

**Large PRs.** A 2000-line PR will sit in review for weeks. A 50-line PR gets merged quickly.

---

## Interacting with Maintainers

Pretalx maintainers are volunteers. Response time varies. Don't ping after 24 hours.

If a maintainer asks for changes: make the changes in a new commit (don't squash during review, so the reviewer can see what changed). Reply to each comment with either the change made or a question.

If you disagree with feedback: explain your reasoning, ask questions, but ultimately accept the maintainer's decision. It's their codebase. If the disagreement is significant, propose a separate issue for the design discussion.

---

## Finding Things to Contribute

**Good starting points:**
- Documentation improvements (typos, unclear explanations, missing examples)
- Test coverage for edge cases (look for `# pragma: no cover` or untested error paths)
- Small UI improvements (error message improvements, missing validation messages)
- Performance improvements (N+1 fixes documented in this curriculum)

**Things to avoid as first contributions:**
- Refactoring core models without maintainer buy-in
- Large new features without prior discussion
- Changing public API response formats without versioning
- Anything requiring database migrations without understanding the migration safety requirements

---

## After Your PR Is Merged

1. Delete your branch.
2. Add the merged PR to your portfolio with a brief explanation of what you fixed and what you learned.
3. Look for the next issue to work on.

Your second contribution will be faster than your first. Your tenth will feel natural.
