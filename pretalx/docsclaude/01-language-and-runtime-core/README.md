# Module 01 — Language and Runtime Core

This module covers the Python knowledge you need to reason about pretalx's code without running it. It is not a Python tutorial. If you need to look up what a `for` loop does, start with the official Python docs. This module assumes you can write Python and asks you to understand *why* it behaves the way it does.

**Why this module first:** Shaky language fundamentals are the most common reason junior developers stay junior. They write code that works in the happy path and fails mysteriously under load, concurrency, or edge conditions. The fixes in those situations require a mental model of Python's runtime — not more practice writing functions.

## Files in This Module

| File | Topic |
|------|-------|
| [01-mental-model.md](01-mental-model.md) | Value vs reference, mutability, scoping, closures, equality |
| [02-concurrency-and-io.md](02-concurrency-and-io.md) | The GIL, synchronous vs async, Celery, thread safety in pretalx |
| [03-modules-and-tooling.md](03-modules-and-tooling.md) | Import system, pyproject.toml, the banned-module-level-imports rule |
| [04-type-system-essentials.md](04-type-system-essentials.md) | Python without type annotations: how pretalx handles contracts |
| [05-type-system-power-tools.md](05-type-system-power-tools.md) | Enums, dataclasses, generics, Protocol, and pretalx's TextChoices patterns |
| [exercises.md](exercises.md) | Predict-and-run drills, self-graded |

## Estimated Time

2 weeks, 15–20 hours per week.

## Entry Assumption

You can write Python 3.x code and have used at least one web framework. You have not necessarily read CPython internals or studied the GIL in detail.
