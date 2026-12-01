# Symbol Grounding Framework

**Structure for text and data — things you can query and govern afterwards.**

Three projects, one problem stated three ways: the world's knowledge arrives as prose, as exports, and as dictionaries. None of it is addressable. Each project below turns one of those forms into something with identity, provenance and a query surface — and none of them guesses when it cannot ground a claim.

---

## The projects

| | What it does |
|---|---|
| **[prose-to-sql](https://github.com/SymbolGroundingFramework/prose-to-sql)** | A compiler from free prose into normalised SQL data. One clause becomes one claim, with its source span attached, so a correction names a row rather than a paragraph. |
| **[ledbetter-workbench](https://github.com/SymbolGroundingFramework/ledbetter-workbench)** | An ontology workbench. Files in, model out — find the ontology already present in your data, then govern it. Local-first; never connects, never holds credentials. |
| **[synapedia](https://github.com/SymbolGroundingFramework/synapedia)** | A public dictionary. Seven million senses bootstrapped from WordNet, Wiktionary and Wikipedia, each with a canonical address and a disambiguating microgloss. |
| **[knowledge-graph-design-patterns](https://github.com/SymbolGroundingFramework/knowledge-graph-design-patterns)** | Thirty patterns for building knowledge graphs that can defend their answers — claim structure, identity and grounding, evidence and authority, time and lifecycle, projection and explanation, operation and proof. |

## The architecture behind them

**SGF — the Symbol Grounding Framework** — is the theory the projects serve: a claim is a *predication*, stored as one predicate at the hub, its participants on spokes, dimensions on the rim, and the source span beneath. One claim in one place, so a correction has something to name.

The book is **[THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf)** — 246 pages arguing that the *predication* is the atomic unit of meaning: a verb with its participants, its qualifications and its source. Prose and database rows both compile into one ledger of claims in third normal form — a court reporter, not a verdict.

Two documents:

- **[THE SYNAPSE (PDF)](https://github.com/SymbolGroundingFramework/sgf/blob/main/books/SYNAPSE.pdf)** — the book, 246 pages
- **[This Architecture Is Yours](https://github.com/SymbolGroundingFramework/sgf/blob/main/THIS_ARCHITECTURE_IS_YOURS.md)** — what is public domain, what is licensed, and why

## Licensing

The architecture is dedicated to the public domain. Reference code is Apache 2.0 or MIT per repository. The books and prose remain the author's.

---

*James Lee Stäkelum*
