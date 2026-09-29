# Module 04 — Architecture and Patterns

This module examines how pretalx is structured as a system and why. The goal is not to memorize the structure but to understand the reasoning behind it — so you can make the same kinds of decisions when writing new code or modifying existing code.

After this module, you can explain: why the codebase has a domain layer, how validation is enforced at every boundary, how auditing is guaranteed without each developer remembering to call it, and which design patterns recur throughout the codebase.

## Files in This Module

| File | Topic |
|------|-------|
| [01-layering.md](01-layering.md) | Four-layer architecture: models, domain, interfaces, views |
| [02-validation-and-boundaries.md](02-validation-and-boundaries.md) | Where validation happens and why it must happen at every boundary |
| [03-transactions-and-audit.md](03-transactions-and-audit.md) | Atomic operations, audit logging, and the `on_commit` pattern |
| [04-derived-data-and-caching.md](04-derived-data-and-caching.md) | `cached_property`, annotations, signals for derived state |
| [05-patterns-catalog.md](05-patterns-catalog.md) | Recurring patterns: factory methods, mixins, query objects, managers |
| [exercises.md](exercises.md) | Design and code-reading exercises |

## Estimated Time

1 week (week 6 in the overall plan).

## Entry Assumption

You have completed Modules 01–03. You understand the ORM, DRF, and the authentication system.
