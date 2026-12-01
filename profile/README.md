# Symbol Grounding Framework

**Structure for text and data — things you can query and govern afterwards.**

A knowledge graph is only as good as what it can defend. These four projects and one book take that seriously: they treat the **claim**, not the sentence and not the triple, as the unit of meaning — and keep every claim attached to the source that produced it.

## The stack

Five layers, from argument to artifact. None of them requires the others, but they are designed to fit.

| Layer | Project | What it contributes |
|---|---|---|
| **The argument** | [THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf) *(book)* | Why the predication, not the sentence, is the unit of meaning — and what follows from making it one |
| **The discipline** | [knowledge-graph-design-patterns](https://github.com/SymbolGroundingFramework/knowledge-graph-design-patterns) | Thirty distinctions a graph must preserve to stand behind its answers |
| **The vocabulary** | [synapedia](https://github.com/SymbolGroundingFramework/synapedia) | 7.6 million senses, each with an address that disambiguates it from its lemma-mates |
| **The compiler** | [prose-to-sql](https://github.com/SymbolGroundingFramework/prose-to-sql) | Documents in, claims out — compiled into the UMS, a ledger in third normal form |
| **The ontology** | [ledbetter-workbench](https://github.com/SymbolGroundingFramework/ledbetter-workbench) | The ontology a company already has, recovered from its own files |

## How they fit

**The compiler needs addresses.** When `prose-to-sql` reconciles a term it does not invent an identifier — it retrieves candidates from **Synapedia**, whose canonical IDs put the sense inside the address (`bank.water_land_edge.noun`, `bank.financial_business.noun`, `bank.aeronautic_maneuver.verb`). What the compiler produces is the **UMS**: a ledger of claims in third normal form, canonical for interpretation records rather than for facts.

**The ledger needs a vocabulary with authority.** `ledbetter-workbench` reads DDL, application code, stored procedures, documentation, tickets and email, and reconstructs the ontology the organisation already has — evidence-backed candidates, each citing the file, line and quote it came from. It hands over a UMS descriptor, so the model a graph is governed by and the claims it holds come from the same place.

**Every step needs a test.** `knowledge-graph-design-patterns` sets out what must survive: source basis, identity, evidence, authority, conflict, time, correction, projection, proof — with the query that uses each and the guard that proves the guard can fire.

**And all of it needs a reason.** *THE SYNAPSE* is the argument the engineering serves.

## The book

**[THE SYNAPSE](https://github.com/SymbolGroundingFramework/sgf/blob/main/books/SYNAPSE.pdf)** — 246 pages, 26 chapters in six parts, foreword by Sowmya Kandregula. Free PDF.

Its thesis: the predication — a verb with its participants, its qualifications and its source — is the atomic unit of meaning. Prose and database rows both compile into one ledger of claims in third normal form. The ledger is a court reporter, not a verdict.

**[This Architecture Is Yours](https://github.com/SymbolGroundingFramework/sgf/blob/main/THIS_ARCHITECTURE_IS_YOURS.md)** — what is public domain, what is licensed, and why.

## Licensing

The architecture is dedicated to the public domain. Reference code is Apache 2.0 or MIT per repository. The books and prose remain the author's.

---

*James Lee Stäkelum*
