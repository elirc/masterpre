# Code Review Mindset

Code review is a communication problem that happens to involve code. The goal is better software AND a healthier team. Reviews that produce one at the expense of the other are not good reviews.

---

## The Reviewer's Job

A reviewer's job is not to ensure the code matches what they would have written. It's to ensure:

1. The code is correct (does what the PR says it does)
2. The code doesn't introduce new bugs or regressions
3. The code is maintainable (the next person can understand it)
4. The code follows the patterns of this codebase

That's it. Personal style preferences that don't affect correctness or maintainability are not the reviewer's job.

---

## How to Write Review Comments

**Be specific.** Not "this code is confusing." Instead: "This variable name `d` is unclear to me — would `deadline` work here?"

**Explain the why.** Not "use `select_related` here." Instead: "This will generate N queries for N submissions. Adding `select_related('submission_type')` would reduce this to 1."

**Distinguish blocking from non-blocking.** Use prefixes:
- `[blocking]` or `[must fix]` — the PR cannot be merged without this change
- `[suggestion]` or `[nit]` — take it or leave it
- `[question]` — you're curious, not demanding a change

**Don't make every comment blocking.** A PR with 20 blocking comments creates a tense review cycle. Reserve "blocking" for correctness issues and architecture violations.

**Code examples help.** If you're suggesting an alternative, show the code:
> `[suggestion]` This could use `queryset.exists()` instead of `len(queryset) > 0` to avoid loading all objects:
> ```python
> if queryset.exists():
> ```

---

## The First Line Principle

The first line of a review comment sets the tone. "This is wrong" and "I think there might be an issue here" deliver the same information with very different emotional weight.

This is not about being soft. It's about making feedback actionable. Defensive authors who feel attacked don't implement feedback — they defend.

---

## Security and Performance: Always Blocking

Even if the rest of your review is non-blocking, security and performance issues are always blocking:
- SQL injection risk? Blocking.
- N+1 queries on a list endpoint? Blocking.
- Missing `permission_classes`? Blocking.
- Storing a secret in plaintext in a log? Blocking.

---

## How to Receive a Review

**Read before responding.** Read all comments before responding to any. Some comments earlier in the thread answer later ones.

**Separate ego from code.** The comment is about the code, not you. "This is wrong" means "this line of code doesn't do what we need" — not "you are incompetent."

**Ask for clarification, not justification.** If you don't understand a comment: "Can you help me understand the concern here?" Not: "I don't see why this is a problem."

**Implement what's correct, push back on what isn't.** You don't have to agree with every suggestion. "I've thought about this and I'd like to stick with the original approach because X" is a valid response. But explain it.

**Don't merge and hope.** If there's an unresolved blocking comment, resolve it before merging. "I'll fix it in a follow-up" is how technical debt accumulates.

---

## Applying This to Pretalx Code

When reviewing pretalx PRs, check in this order:

1. **Architecture:** Is the new code in the right layer? Business logic in views is a blocking concern.
2. **Security:** Missing permission checks, exposed fields, IDOR risks.
3. **Transactions:** Multi-step writes without `atomic()`, tasks enqueued without `on_commit`.
4. **Audit logging:** Writes that don't call `log_action`.
5. **Performance:** N+1 queries, missing `select_related`/`prefetch_related`.
6. **Tests:** Coverage of new behavior, including error paths.
7. **Style:** Only after all of the above — and only if it meaningfully affects readability.

---

## The 10-Minute Rule

If a review takes more than 10 minutes to understand the intent of the PR, the PR description is insufficient. Before spending more time reviewing, ask the author to explain what the PR is trying to do and why. This saves everyone time.

The author should write the description so that a reviewer with context on the codebase (but not on this specific feature) can understand the intent in 2 minutes.

---

## Calibrating Your Comments

A first-year developer reviewing a senior's code needs different calibration than a senior reviewing a junior's code.

For a junior's code: focus on blocking issues (correctness, security). Don't nitpick style extensively — it's demotivating and distracts from learning. Pick one or two stylistic patterns to teach per review.

For a senior's code: assume they know what they're doing and ask questions rather than making demands. "Did you consider X?" is often more appropriate than "you should do X."

For OSS contributions: be welcoming. The contributor is volunteering their time. Excessive nitpicking on a reasonable PR destroys the relationship.
