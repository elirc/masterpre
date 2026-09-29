# Module 05 — Quality Engineering

This module covers how pretalx maintains quality: testing strategies, debugging techniques, performance analysis, and security thinking. These are not separate concerns — they're all part of writing code that works correctly in production.

After this module, you can: write meaningful tests for new features, debug complex failures systematically, identify performance problems before they hit production, and recognize common security risks in the codebase you're working in.

## Files in This Module

| File | Topic |
|------|-------|
| [01-testing-strategy.md](01-testing-strategy.md) | What gets tested and why, factory_boy, pytest fixtures, scope isolation |
| [02-writing-tests-here.md](02-writing-tests-here.md) | How to write tests in this codebase: conventions, helpers, common patterns |
| [03-systematic-debugging.md](03-systematic-debugging.md) | Debugging methodology: reproduce, isolate, hypothesize, verify |
| [04-performance-thinking.md](04-performance-thinking.md) | Query counting, EXPLAIN, profiling, common bottlenecks |
| [05-security-checklist.md](05-security-checklist.md) | Injection, auth bypass, IDOR, data leaks — where to look and what to fix |
| [exercises.md](exercises.md) | Writing tests, debugging scenarios, performance analysis |

## Estimated Time

1 week (week 7 in the overall plan).

## Entry Assumption

You have completed Modules 01–04. You understand the architecture, the ORM, and the request lifecycle.
