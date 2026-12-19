# The Ontology Trilogy

*Author: [gogoymh](https://github.com/gogoymh)*

![The Ontology Trilogy](assets/ontology-trilogy.jpg)

Three open-source projects that convert raw organizational files into formally verified, source-grounded knowledge an AI assistant can query and cite. Each project works standalone and reads what the others emit, forming a closed loop.

## The Three Projects

| Stage | Project | License | What It Does | Passes On | URL |
| :---: | --- | --- | --- | --- | --- |
| **I · EXTRACT** | **Ontology Anything** | Apache-2.0 | Turns raw files (text, PDF, Office, HWP, images, audio, video) into a schema-grounded ontology with source provenance for every fact (stateless Rust CLI, HTTP & gRPC engine) | `property_graph` to II; `records, concepts and passages` to III | [github.com/gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| **II · VERIFY** | **Meta Ontology Lean** | MIT | Reads 14 schema formats in pure Lean 4 (no Mathlib) and formally checks proposed ontology mappings across groups against rules and data | `checked mappings` to III | [github.com/gogoymh/meta-ontology-lean](https://github.com/gogoymh/meta-ontology-lean) |
| **III · SERVE** | **Auto Ontology MCP** | Apache-2.0 | Stores ontologies and facts as an MCP server (built on NVIDIA Auto Ontology's semantic layer) so AI assistants can query with checked SQL and search, with no LLM API key needed | `schemas and known keys` back to I | [github.com/gogoymh/auto-ontology-mcp](https://github.com/gogoymh/auto-ontology-mcp) |

## End-to-End Loop

1. **Extract (I -> II & III):** `ontology-anything` ingests arbitrary files and emits a `property_graph` to Stage II plus `records, concepts and passages` directly to Stage III.
2. **Verify (II -> III):** `meta-ontology-lean` checks mappings between ontologies and outputs `checked mappings` to Stage III.
3. **Serve & Feedback (III -> I):** `auto-ontology-mcp` exposes the verified knowledge base to AI assistants via checked SQL and search, while `schemas and known keys` flow back to Stage I to ground future extractions.

## Deep Dive: How `meta-ontology-lean` Checks Mappings

`meta-ontology-lean` runs a deterministic 4-stage verification pipeline in pure Lean 4 (zero Mathlib, no external reasoner):

### 1. READ (One Rule Model)
Parses 14 schema formats directly in core Lean without external converters:
- **RDF/OWL:** N-Triples, Turtle, RDF/XML, JSON-LD, OWL/XML, OWL 2 Functional Syntax, Manchester OWL Syntax, SHACL shapes
- **Schema & Graph formats:** SQL DDL, JSON Schema, GraphQL SDL, LinkML, Neo4j OGS, `schema.org` style, `property_graph` (from Stage I), and shared layers above them
- Any rules it cannot parse are explicitly listed under `unread` rather than silently dropped.

### 2. PROPOSE (Candidate Mappings)
Collects candidate mappings from agents, humans, or data:
- Declared by one or both sides
- Shared key values in the data
- AI proposals
- Matching names
- `iri` values (from Stage I)

### 3. CHECK (In a Fixed Order)
Evaluates candidates sequentially so trusted results feed the next stage:
1. `decisions` (human-decided cases or mappings)
2. `declared by both`
3. `backed by the data`
4. `everything else`

Every passing mapping is also re-tested against **wrong targets** (parents, children, siblings, and a fixed random sample); a pass that catches none is not marked verified. Constraints (SHACL shapes, `required`, `NOT NULL`, cardinalities) are kept separate from inference rules and checked in closed world so missing or invalid values are reported rather than inferred away.

### 4. DECIDE (One Status Each)
Each candidate receives one verdict:
- `match`
- `difference` (weakens mappings that silently introduce new rules on one side)
- `conflict` (**exits with code 1** for CI/CD gating)
- `unconfirmed`
- `residual`

### Lean Kernel Guarantees
- Every proved item becomes a Lean theorem in `out/proofs/Proofs.lean`, checked by the Lean kernel via `decide +kernel` (never `native_decide`).
- All meta-theorems about the judge (247 source-written theorems) are proved with zero `sorry`.
- Every input file is fingerprinted with SHA-256 in the report and certificate for tamper-evident provenance.

## Quick Start (`meta-ontology-lean`)

```sh
lake build                            # build library, CLI, and all theorems
lake exe meta-ontology check demo     # check schema.org, FOAF, and DCMI Terms
lake test                             # run acceptance tests
```
