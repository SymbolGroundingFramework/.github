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

## Also here, but not part of the framework

**[code-factory](https://github.com/SymbolGroundingFramework/code-factory)** — a local, specification-driven software factory, adjacent to SGF rather than a layer of it.

You give it a folder of **intent** documents. It reconstructs the requirements, derives the normative obligations and the architecture, plans a dependency-ordered tranche sequence, generates tests and code, runs them, repairs failures within a bounded number of attempts, and reports **what was actually verified** — as evidence to inspect, not as a guarantee.

It belongs on this page for one reason: it holds itself to the same discipline. Its own README says generated tests are frequently wrong and that an independent acceptance suite you author yourself is the only honest gate. Refusing to overclaim what a build proved is SGF's problem at one level down — there it is a claim, here it is an artefact.

**[agent-handoff-laboratory](https://github.com/SymbolGroundingFramework/agent-handoff-laboratory)** — a research design for discovering what agents actually need to say to each other.

An agent boundary carries instructions, observations, state, evidence, commitments — and the receiver may need a complete account, a small sufficient summary, a verified handle, or nothing at all. The design asks which of those it actually needs, and whether an **independently invented** representation beats an equally optimised conventional handoff. The laboratory is the deliverable; a superior language is a possible result, not an acceptance condition.

It is here for the same reason as the factory: it is built to survive its own negative results. Two tracks keep a cost finding from suppressing the invention research, and keep a promising language from being mistaken for a saving. It states plainly that SGF and Synapse stay independent of it — neither a prerequisite nor an evaluation authority.

**[open-customer-resolution-platform](https://github.com/SymbolGroundingFramework/open-customer-resolution-platform)** — a local-first, safety-gated customer resolution reference architecture.

An AI agent and voice or chat channels **propose**; a deterministic Action Gateway is the only path to a business effect. Money requires a fresh step-up and an on-screen, payload-bound consent. An unknown outcome keeps its liability rather than expiring it. Imported content from a partner chatbot is recorded as *reported*, never as instruction. The model holds no business credentials and cannot write.

It is published with its evidence rather than its claims: 183 tests, an independent evaluator oracle that never imports the application, and a release record that states what is *not* verified as plainly as what is. Synthetic data only — no real payments, identities or carrier networks.
## The book

**[THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf/blob/main/books/SYNAPSE.pdf)** — 246 pages, 26 chapters in six parts, foreword by Sowmya Kandregula. Free PDF.

It argues three claims separately, with three evidential standards — a philosophical conjecture, an **architectural thesis** (which is what the book actually argues), and an empirical thesis — and every chapter ends with a **refutation**: the condition under which that chapter would be wrong. Where the support is thin, it says so.

**[This Architecture Is Yours](https://github.com/SymbolGroundingFramework/sgf/blob/main/THIS_ARCHITECTURE_IS_YOURS.md)** — what is public domain, what is licensed, and why.

## Licensing

The architecture is dedicated to the public domain. Reference code is Apache 2.0 or MIT per repository. The books and prose remain the author's.

---

*James Lee Stäkelum*
