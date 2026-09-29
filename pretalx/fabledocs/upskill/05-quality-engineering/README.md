# 05 — Quality Engineering

How this codebase stays correct, fast, secure, and operable — and how you practice each discipline on it.

| File | Discipline |
| --- | --- |
| [01-testing-strategy.md](01-testing-strategy.md) | The suite's layers, what belongs where, flake prevention |
| [02-writing-tests-here.md](02-writing-tests-here.md) | Six concrete test recipes with this repo's fixtures/factories |
| [03-systematic-debugging.md](03-systematic-debugging.md) | The method + five repo-specific scenarios |
| [04-performance-thinking.md](04-performance-thinking.md) | Measure-first; the actual hotspot classes here |
| [05-security-checklist.md](05-security-checklist.md) | Threat-by-threat map to real code + pre-merge checklist |
| [06-observability-and-operations.md](06-observability-and-operations.md) | "How would I know this broke?" per flow |

Thread running through all six: quality is *mechanized judgment* — every convention that matters here is enforced by a fixture, a lint, a constraint, or a visible failure state, not by hoping.
