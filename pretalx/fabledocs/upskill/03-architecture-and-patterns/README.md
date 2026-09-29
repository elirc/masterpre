# 03 — Architecture and Patterns

The judgment module. You've mapped the repo (01) and can read its language fluently (02); now learn to evaluate its structure: where the boundaries are, how data and side effects are governed, which patterns to recognize anywhere, and — the capstone — how to critique it like an owner.

| File | What it teaches |
| --- | --- |
| [01-boundaries-and-layers.md](01-boundaries-and-layers.md) | The presentation/domain/model split; good boundaries and real leaks |
| [02-data-model-and-persistence.md](02-data-model-and-persistence.md) | Entities, relationships, deletion semantics, migrations, transactions |
| [03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md) | The four validation layers and four isolation layers |
| [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md) | Every side-effect class, idempotency, retries, failure visibility |
| [05-pattern-catalog.md](05-pattern-catalog.md) | 16 pattern cards with anchors and failure modes |
| [06-architecture-critique.md](06-architecture-critique.md) | Strengths, risks, prioritized improvements — doubles as system-design prep |

Interview relevance: mid-level loops probe exactly this ("why is this the right pattern?"); the critique file feeds [08-interview-prep/04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md) directly.
