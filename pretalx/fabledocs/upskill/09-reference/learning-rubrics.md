# Learning Rubrics

Observable behaviors only — "understands X" is not gradeable; "can do X in Y minutes with Z quality" is. Self-assess honestly per row; the **Interview-ready?** column is the bar for walking into a mid-level loop.

## Codebase navigation

| Behavior | Junior | Mid | Senior | Interview-ready? |
| --- | --- | --- | --- | --- |
| Locate the code for a described behavior | greps keywords, 20+ min | goes to the right layer first, <10 min | predicts the file before searching | mid |
| Explain a flow end to end | with the docs open | from memory, 2-3 min, correct order | + names invariants and failure points unprompted | mid+ the invariants |
| Answer "who can see/do X?" | reads one view | builds the role × state table ([Trace 5](../04-code-reading-gym/02-trace-tables.md)) | + names the enforcement layer per cell | mid |

## Django / Python depth

| Behavior | Junior | Mid | Senior | Interview-ready? |
| --- | --- | --- | --- | --- |
| Query reasoning | fixes N+1 when shown | predicts query counts; writes Prefetch/annotations | pins counts in tests; knows when ORM loses | mid |
| Transactions × side effects | wraps things in atomic | chooses among the [four timing positions](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) with reasons | designs outbox/reconciliation when durability demands | mid + can *name* the positions |
| Concurrency | "add a lock?" | identifies read-then-write windows in review | chooses constraint vs lock vs redesign, with migration plan | mid |
| Python model | uses decorators/context managers | reads descriptors/MRO/metaclass code correctly | writes minimal versions from memory | mid |

## Quality engineering

| Behavior | Junior | Mid | Senior | Interview-ready? |
| --- | --- | --- | --- | --- |
| Test placement | writes tests where examples are | chooses layer by what-breaks; mocks only externals | designs suite conventions (scope hooks, warnings-as-errors) | mid |
| Debugging | changes code to see what happens | reproduce→fork→cheap probe→root cause, narrated | reads self-healing/defensive code as forensic evidence | mid, narrated aloud |
| Security review | checks auth exists | runs the [10-point checklist](../05-quality-engineering/05-security-checklist.md) unprompted | threat-models new capabilities (tokens, filters, expands) | mid |
| Performance | adds select_related reactively | measures first; fixes the class; pins regression | knows when structure (immutability/export) beats tuning | mid |

## Architecture and judgment

| Behavior | Junior | Mid | Senior | Interview-ready? |
| --- | --- | --- | --- | --- |
| Pattern recognition | names patterns after reading about them | spots 10+ of the [catalog](../03-architecture-and-patterns/05-pattern-catalog.md) in the wild | evaluates fit; argues *against* a pattern with failure modes | mid |
| Critique | lists nitpicks | separates confirmed/hypothesis; prioritizes by blast radius | adds restraint arguments and migration paths ([critique R2](../03-architecture-and-patterns/06-architecture-critique.md)) | mid + one restraint argument |
| Design docs | describes the solution | RFC with real alternatives and rollout | operator/ecosystem impact unprompted | mid |

## Collaboration

| Behavior | Junior | Mid | Senior | Interview-ready? |
| --- | --- | --- | --- | --- |
| Review comments | correctness nits | consequence + anchor + path, severity-labeled | changes author's mental model kindly | mid |
| Asking questions | "it doesn't work" | goal/tried/theory format | knows which questions are code-answerable vs intent-answerable | mid |
| PR craft | code + one-liner | five-field description, small diffs | abortable multi-PR plans for big changes | mid |

## Interview performance (meta-skills)

| Behavior | Not ready | Ready | Strong |
| --- | --- | --- | --- |
| Question cards | definitions | example + tradeoff + failure mode, 90s, anchor cited | adapts the same material to unexpected framings |
| System design | feature lists | the [08/04](../08-interview-prep/04-system-design-from-this-repo.md) walkthrough hits requirements→model→flows→scaling with invariants table | variation prompts answered by reshaping |
| Debugging round | silent fixing | narrated structure, root cause + regression test | product-vs-defect judgment (D1/D2 twists) |
| Behavioral | rambling or generic | six stories <2min, concrete, impact-ended | senior-signal details land (restraint, systems, forensics) |

## Self-assessment protocol

Every 2 weeks: pick one row per table, do the referenced drill cold, grade against the column descriptions, log the date+grade at the bottom of this file. Progress = column movement on *re-tests of the same drill*, not new material consumed. When every "Interview-ready?" bar is met on a cold re-test, schedule interviews — further study past that point has sharply diminishing returns versus real interview reps.

<!-- personal log below this line -->
