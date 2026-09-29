# Maintainer Communication

pretalx context: a small-maintainer project (effectively one primary maintainer — see [pyproject.toml authors](../../../pyproject.toml)) with a plugin ecosystem and self-hosted operators. Every interaction pattern below is calibrated to that reality: maintainer attention is the scarcest resource in the system.

## Asking for help without outsourcing your thinking

The format that gets answers (and respect):

> I'm trying to **X** (goal, not step). I expected **Y** because [anchor/doc]; instead **Z** happens (exact error, trimmed). I've tried: (1)…, (2)… — ruled out A because…. My current best theory is **T**. Am I missing something about [specific mechanism]?

The theory sentence is the difference between "help me" and "collaborate with me." If you can't form a theory, that's the signal to read for another hour first — with one exception: *product-intent* questions ("is the outbox supposed to require manual flushing?") should be asked **early**, because no amount of code reading reveals intent (see [kata 3's lesson](../04-code-reading-gym/04-review-katas.md)).

## Bug reports

Minimal repro or it didn't happen: exact versions (pretalx, Python, DB vendor — dual-DB support means vendor *always* matters here), config deltas from default, steps, expected/actual, logs trimmed to the relevant lines, and — the credibility multiplier — the code anchor you suspect ("the guard at send.py L61-64 is read-then-write; two tabs both passed it"). Label uncertainty honestly: "reproducible 3/3 on postgres, 0/3 on sqlite" beats "sometimes breaks."

## Proposing features

Lead with the *problem and who has it*, not your solution. Offer the smallest version. Accept "no" as information: maintainers of self-hosted software carry every accepted feature forever (support, docs, migrations, translations — note pretalx ships full i18n, so every UI string you add is a *translation burden across ~20 locales* — mention you know this). If the answer is "plugin territory," that's a real answer: the signal API exists precisely to keep the core small.

## Responding to review

Every thread gets a response (fix / evidence-based pushback / explicit deferral with issue link). Batch your pushes. When you disagree: restate their concern first, in your words, *stronger than they put it* — then your evidence. If it stays unresolved after two rounds, offer the reversible path ("ship yours; I'll open an issue with my benchmark") — disagreement over reversible decisions is never worth a stalemate.

## Respectful disagreement — the escalation ladder

1. Clarify intent ("is the current behavior deliberate?") — half of disagreements dissolve here.
2. Evidence (benchmark, failing test, incident anecdote with anchors).
3. Cost framing (who pays, when — "every plugin author will hit this at upgrade").
4. Reversibility framing (try the cheap-to-undo option first).
5. Defer with a paper trail (issue documenting the risk; revisit when it triggers).
Never: velocity framing ("this is blocking me"), authority framing ("at my company we…"), or relitigating settled decisions without new information.

## Templates

**Question**: goal / expected-vs-actual / tried / theory / specific question — as above.
**Feature**: problem + who has it / smallest version / offer to implement / "plugin instead?" pre-empted.
**Bug**: versions / vendor / config delta / steps / expected-actual / logs / suspected anchor / repro reliability.
**Review response**: "Fixed in <sha>" · "Kept as-is because <evidence> — happy to change if you disagree" · "Deferred to #NNN with your concern quoted."

Drill: write the actual issue text for ticket J14 (the send_draft race) using the bug template, and the feature-proposal text for M4 (notification marker). Read each aloud; cut 30% of the words; that version is the one you'd post.

Interview angle: "tell me about working with a difficult stakeholder / disagreeing with a senior" — the escalation ladder *is* your framework answer, and a J14-style writeup is your evidence. Cross-link: [08/06 stories S6-S8](../08-interview-prep/06-behavioral-star-stories.md).
