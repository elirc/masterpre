# Writing PRs and RFCs

A PR or RFC that doesn't get approved wastes time. A PR that gets approved but is misunderstood causes bugs. Writing clearly is the cheapest quality improvement you can make.

---

## Pull Request Description

A PR description has one job: help the reviewer understand the change efficiently.

**What to include:**

**Problem** (1-3 sentences): What was wrong or missing? If there's an issue number, link it. If not, state the problem in plain language.

**Solution** (2-5 sentences): What you changed and why this approach. Not a list of files changed — that's in the diff. The rationale: why this approach vs. alternatives.

**Testing** (bullet list): How you verified it. Manual testing steps or automated test descriptions. If you wrote tests, describe what they cover.

**Breaking changes or caveats** (if any): Will this affect existing behavior? Are there known limitations?

**Template:**

```markdown
## Problem
Submissions that are submitted via the API don't fire the `before_submission_state_change`
signal. This means plugins that veto state changes don't work for API submissions.

## Solution
Call the signal dispatch in `create_submission` for non-draft, non-submitted initial states
(line 72-80). DRAFT and SUBMITTED transitions are excluded as they always come from speakers
and don't need plugin veto checks.

## Testing
- Added test: `test_plugin_can_veto_api_submission_creation`
- Manually tested with a test plugin that raises SubmissionError — confirmed the API returns
  400 with the error message.

## Caveats
This changes behavior for anyone calling `create_submission` with a non-SUBMITTED initial state
directly. Document this in the function docstring.
```

---

## Things Not to Include in a PR Description

- "I changed X to Y." — That's in the diff.
- "This is my first contribution." — Doesn't help reviewers.
- "Please be nice." — If you have to say this, the review culture is the problem.
- Apologies for messy code. — Either fix it or leave it. Apologizing doesn't help.

---

## The Design Document (RFC / Tech Spec)

For changes that involve architectural decisions or affect multiple teams, write a design document before writing code.

**When to write one:**
- The change touches more than 3 files in different layers
- There are multiple reasonable approaches
- The change affects other people's workflows
- The change could be reverted but with significant cost

**What to include:**

**Background:** Why does this need to change? What's the current state?

**Goals:** What will be true after this change that isn't true now? Be specific and measurable.

**Non-goals:** What explicitly are you NOT trying to solve? This prevents scope creep.

**Proposed solution:** The approach you're recommending. Enough detail to evaluate it.

**Alternatives considered:** At least two. Why you rejected them. This shows you've thought it through.

**Open questions:** Things you're not sure about that stakeholders should weigh in on.

**Implementation plan:** How this gets shipped. Migrations? Backward compatibility? Staged rollout?

---

## The Two-Paragraph RFC

For smaller architectural questions, two paragraphs plus a question at the end is enough:

> We currently schedule file cleanup via `transaction.on_commit` in `FileCleanupMixin.save()`. This works, but it means file cleanup tasks are registered during model saves even in tests, which can cause false positive task-related failures.
>
> An alternative is to handle file cleanup in a periodic Celery beat task that finds and deletes orphaned files. This decouples file cleanup from the save path entirely, at the cost of files persisting for up to 24 hours after they're replaced.
>
> Is there a reason the current on-commit approach was chosen over a periodic cleanup job?

This format respects people's time and gets answers faster than a full document.

---

## Getting Approval for Architectural Changes

Architectural changes are harder to get approved because they have risk and require more reviewer context.

**Tactics that help:**
1. **Start with the problem, not the solution.** If you open with "I want to rewrite the permission system," reviewers are defensive. If you open with "permissions fail silently for anonymous users in these 3 scenarios," they engage with the problem.

2. **Show the existing evidence.** Bugs, user complaints, performance data. "The audit log currently misses writes from management commands, which has caused these incidents" is more compelling than "audit logging is inconsistent."

3. **Propose incrementally.** A large architectural change as one PR is risky and slow to review. Propose it as a series of small PRs, each independently valuable.

4. **Acknowledge the cost.** Reviewers trust you more when you demonstrate you've thought about what could go wrong. "The main risk is X; here's how I'd mitigate it."

---

## Documenting Decisions

Technical decisions that aren't obvious deserve documentation. Not in code comments (they get stale), but in:

- **The PR description:** "We chose approach X over Y because Y would require a migration that's not safe to run while submissions are open."
- **The commit message:** The same rationale, for posterity.
- **A docstring on the function:** If the non-obvious decision is local to one function.

Decisions documented in PR descriptions are findable via `git log` and `git blame`. Six months later when someone asks "why does this work this way?", the answer is `git log --oneline --grep "approach"`.
