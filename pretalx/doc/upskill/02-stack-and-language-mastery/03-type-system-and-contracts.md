# Type System and Contracts

pretalx is primarily Python, so many important contracts are social and test-enforced rather than compiler-enforced.

## Contract examples

- API token permissions must include at least one endpoint permission: `src/pretalx/person/models/auth_token.py:87-99`.
- Review score categories cannot remove the last non-independent category: `src/pretalx/submission/models/review.py:31-71`.
- Schedule release cannot use reserved version names: `src/pretalx/schedule/domain/release.py:36-50`.

## What a mid-level engineer should learn here

- The type system will not save you from authorization bugs.
- Strong tests and narrow helper APIs are how this repo protects contracts.
- Backward compatibility is visible in legacy serializers and route redirects, so contract changes have real migration cost.

Drill:
Find one place where a string value acts like a soft enum and explain how the repo constrains it.

