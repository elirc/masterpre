# 01 — Codebase Cartography

Before you can judge code you have to know where you are. This module builds the map: the repo's shape, what to read in which order, what the domain words mean, how the tooling fits, and — the core asset — six end-to-end flows every later module reuses.

| File | What you get | Time |
| --- | --- | --- |
| [01-system-map.md](01-system-map.md) | Monolith layout, ownership map, public vs. private surfaces | 45 min |
| [02-file-reading-order.md](02-file-reading-order.md) | 28 files in dependency-respecting order, junior/mid/senior paths | reference |
| [03-domain-glossary.md](03-domain-glossary.md) | Product nouns → code locations; near-synonym traps | 30 min |
| [04-runtime-and-tooling-map.md](04-runtime-and-tooling-map.md) | uv/just/pytest/Celery/Vite; runtime boundaries | 30 min |
| [05-key-flows.md](05-key-flows.md) | The six flows with trace tables and drills | 3-4 h |

Interview relevance: "walk me through how you learn a new codebase" is a real interview question at every level. Your answer after this module: *entry points → routing → one model's lifecycle → the write paths → the test suite's shape* — with pretalx as your worked example.
