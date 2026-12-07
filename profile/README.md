<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="syderial-lockup-light.png">
    <img src="syderial-lockup-ink.png" alt="Syderial" width="213">
  </picture>
</p>

# Grounding AI where errors are expensive

Syderial is an independent research company working on one problem: how to ground AI systems that act on records where an error costs money, safety or legal standing.

Retrieval isn't grounding. The usual failure isn't a hallucination. It's a confident merge: one word with two real referents gets joined across a boundary, and nothing in the context points to the evidence that would refuse the join. A better model doesn't fix that, because it's a bookkeeping failure.

We think grounding takes three conditions, all of them, before an output counts:

1. **Every claim keeps its source and two times:** when it applied, according to its source, and when the record learned it. A correction is a new entry that cites the one it corrects, so the record can say what it knew on the day a decision was made.
2. **Every read is bounded by the reader's clearance before the model sees anything.** Filtering happens before retrieval ranks anything, not as a redaction pass over the answer.
3. **Every action passes two checks before it runs.** The policy of record has to allow it, and the evidence the model was provided has to support it. Either way the outcome is a signed receipt that verifies offline, without asking us.

## What we've found

- **The right line reaches the model.** Asked in other words than it was stated, the fact's line was in the answer's packet on 150 of 150 fact questions.
- **Compiled lines stay faithful to what was said.** Judged against their sources: 94% of lines from people's own words, 99.5% from assistant replies and 96% from filed documents.
- **Asked about something nobody said, the record says it doesn't know.**
- **While a history fits in a model's context, reading all of it is hard to beat.** At those sizes the record's advantage is what a notes file can't keep: when each fact applied, who may see it, and a receipt for what the model was provided.
- **Checking an action against evidence takes reasoning, not similarity.**

Each finding, with where it stops, is at [syderial.ai/evidence](https://syderial.ai/evidence). The questions we think are still open are at [syderial.ai/questions](https://syderial.ai/questions).

## Research

- [What grounding has to keep](https://syderial.ai/research/what-grounding-has-to-keep)
- [Why a record needs two clocks](https://syderial.ai/research/bitemporal-claims)
- [Boundary-first information governance](https://syderial.ai/research/boundary-first-governance)
- [What the next model inherits](https://syderial.ai/research/what-the-next-model-inherits)

## What's open

Anyone handed a receipt should be able to check it without trusting us. [receipt-verifier](https://github.com/Syderial/receipt-verifier) checks a signed action receipt or audit-chain event offline, in a browser or Node, with no dependencies, under Apache-2.0. Run its tests, verify the bundled example receipt, then change one byte and watch it fail. The signing keys are published at [api.syderial.ai/.well-known/syderial-signing-keys.json](https://api.syderial.ai/.well-known/syderial-signing-keys.json).

## Research correspondence

If you think one of our questions is framed wrong, or already solved, we'd like to hear why.

- **Mail:** [hello@syderial.ai](mailto:hello@syderial.ai)
- **Site:** [syderial.ai](https://syderial.ai)
- **X:** [@SyderialAI](https://x.com/SyderialAI)
- **LinkedIn:** [Syderial](https://www.linkedin.com/company/124154001/)
