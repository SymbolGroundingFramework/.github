# Symbol Grounding Framework

**SGF is one framework, not five projects.**

What holds it together is a single logical structure — **the synapse** — and a single container — **the UMS**. Everything below is a part of the framework, not a neighbouring product.

## The framework, in one paragraph

SGF organises meaning around the **predication**: a verb with its participants, the qualifications that make it a claim rather than a relation, and the span of source text that licenses it. Stored, that structure is the **synapse** — a predicate at the hub, participants on the spokes, the saying on the rim, the source span as the axle. Its container is the **UMS**, the Unified Meaning Substrate: a ledger in third normal form, canonical for *interpretation records*, not for facts.

That is the whole idea. A claim is never a value. What someone said, under what force, on what evidence, kept where a correction can land on it alone.

## One container, two intakes, many projections

```
  operational / tabular sources ──[ adapter + descriptor ]──┐
                                                            ├──▶  UMS  ──▶  projections  ──▶  consumers
  documents, essays, transcripts ──[ prose compiler ]───────┘     (3NF)         Neo4j, Stardog,
                                                                    ▲              warehouse, report
                                                        ontology ───┘        blueprints
                                                   (Ledbetter Workbench)     (30 patterns)
                                                                    ▲
                                                          addresses (Synapedia)
```

The UMS occupies the only quadrant where the predicate is **free** — a new verb costs a row, not a migration — and the commitment is **surfaced** — holder, force, time and defeat stored with the claim. It is the only place a row and a sentence take the same record type. That is what *unified* means here: not everything in one pool, but one record type for two intakes.

## The parts, and what each one is for

| Project | Its part in SGF |
|---|---|
| **[synapedia](https://github.com/SymbolGroundingFramework/synapedia)** | **The addresses.** 7.6 million senses, each with a canonical ID that puts the meaning inside the identifier — `bank.water_land_edge.noun` / `bank.financial_business.noun`. Without it, every system keys on the lemma string and riverbanks merge with financial institutions. |
| **[prose-to-sql](https://github.com/SymbolGroundingFramework/prose-to-sql)** | **The document intake.** Compiles prose into predications and lands them in the UMS. *(A second intake reads tabular sources through a descriptor; it lives inside this repository today.)* |
| **[ledbetter-workbench](https://github.com/SymbolGroundingFramework/ledbetter-workbench)** | **The ontology.** Recovers the model a company already has from its DDL, code, stored procedures, docs, tickets and email — so the graph reasons from authority rather than assumption. |
| **[knowledge-graph-design-patterns](https://github.com/SymbolGroundingFramework/knowledge-graph-design-patterns)** | **The projection blueprints.** Thirty patterns for landing a claim in Neo4j, RDF, TypeDB or SQL — each with the query that uses it and the guard that proves the guard can fire. A projection must declare what it dropped. |
| **[THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf)** | **The argument.** The book the other four serve. |

## The book

**[THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf/blob/main/books/SYNAPSE.pdf)** — 246 pages, 26 chapters in six parts, foreword by Sowmya Kandregula. Free PDF.

It argues three claims separately, with three evidential standards — a philosophical conjecture, an **architectural thesis** (which is what the book actually argues), and an empirical thesis — and every chapter ends with a **refutation**: the condition under which that chapter would be wrong. Where the support is thin, it says so.

**[This Architecture Is Yours](https://github.com/SymbolGroundingFramework/sgf/blob/main/THIS_ARCHITECTURE_IS_YOURS.md)** — what is public domain, what is licensed, and why.

## Licensing

The architecture is dedicated to the public domain. Reference code is Apache 2.0 or MIT per repository. The books and prose remain the author's.

---

*James Lee Stäkelum*
