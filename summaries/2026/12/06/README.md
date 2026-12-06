---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: README.md

# `README.md` — Project Front Door & Behavioral Contract

## Purpose

`README.md` is the public-facing documentation and the conceptual contract for the `ftl-reasons` Python package. It does three jobs at once:

1. **Narrative/introduction** — pitches the project as an implementation of Doyle's (1979) Truth Maintenance System, defining vocabulary a new user must internalize (`Node`, `IN`/`OUT`, `SL`/`CP` justification, `nogood`, cascade, restoration, `outlist`/`inlist`, dependency-directed backtracking, dialectical challenge/defend).
2. **Specification** — the *Usage* + *Commands* sections enumerate the CLI surface with expected stdout. Every example output line (`# Retracted: source-uses-langgraph, topology-is-static, no-runtime-modification`, `# 4/4 IN`, `# 1/4 IN`, `# 5 fresh, 14 STALE (of 19 checked)`) is effectively an acceptance test for `reasons/cli.py` and its delegates.
3. **Operational handbook** — install paths, one-liner examples for `import-beliefs`, `compact`, `check-stale`, `check-quotes`, `export-markdown`, and the pytest command.

The README does not import anything itself; its "dependencies" are the modules it *documents* that must exist and behave as shown.

---

## Key Components

This file is markdown, so "components" are the sections and the concepts/contracts they define.

### Sections

- **`# Reasons`** — one-sentence thesis: *"An implementation of Doyle's (1979) Truth Maintenance System. Tracks beliefs as nodes in a dependency network with automatic retraction cascades and restoration."*
- **`## Core Ideas`** — the semantic model. Defines:
  - **Node**: belief with truth value `IN` or `OUT`; either `premise` (believed by default) or `derived` (believed via justifications).
  - **Justification, type SL (Support List)**: node is `IN` when *all* antecedents are `IN`. Multiple justifications ⇒ OR semantics.
  - **Retraction cascade**: invalidating dependents when a node goes `OUT`.
  - **Restoration**: automatic recompute when a node comes back `IN` — "rederivation" is not required.
  - **Nogood**: set of nodes that cannot all be `IN`; detection triggers *dependency-directed backtracking* that retracts the "responsible premise" with minimal disruption.
  - **Outlist**: non-monotonic "believe X unless Y" — a justification is valid iff all *inlist* nodes are `IN` **and** all *outlist* nodes are `OUT`.
- **`## Install`** — three equivalent install routes: `pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons <command>`. The distribution is `ftl-reasons`; the console script is `reasons`.
- **`## Usage`** — ~20 annotated CLI transcripts. Each is a behavioral fixture.
- **`## Commands`** — a 24-row markdown table specifying every flag:
  - `add ID "text"` → premise
  - `--sl a,b` → support-list justification
  - `--sl a --unless y` → non-monotonic justification (inlist + outlist)
  - `--cp a,b` → **Conditional Proof** justification *(only mentioned in the table — the "Core Ideas" narrative never mentions CP; a subtle documentation gap worth noticing)*
  - `retract`/`assert`, `status`, `show`, `explain`, `challenge`/`defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `list` (filters `--status`, `--premises`, `--has-dependents`, `--challenged`), `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `compact`.
- **`## Tests`** — `uv run --extra test pytest tests/ -v`; claims **2,149 tests** covering propagation, cascades, restoration, multiple justifications, diamond dependencies, nogoods, backtracking, outlist, dialectical argumentation, explain traces, SQLite round-trips, beliefs.md import/export, check-stale, check-quotes, hash-sources, compact, search, list.
- **`## References`** — Doyle, J. (1979). *A Truth Maintenance System. Artificial Intelligence, 12(3), 231–272.*

---

## Patterns

1. **CLI-as-spec / documentation-driven interface.** Each `reasons <subcommand>` in *Usage* documents the exact stdout; developers can treat those transcripts as a golden-output fixture set for `reasons/cli.py`.
2. **Declarative truth maintenance.** Nodes carry no imperative "set IN/OUT" instruction — they are *evaluated* from justification graphs. This is the central architectural pattern: state (`IN`/`OUT`) is derived, not stored authoritatively (well — it's persisted, but recomputed via `reasons propagate`).
3. **Redundant justification (OR fallback).** A node is `IN` if *any* justification validates; that's how multiple support paths keep a node alive when one premise falls.
4. **Cascade / fan-out propagation.** Retraction walks dependents transitively; restoration walks them back. This is the same graph traversal from opposite directions.
5. **Dialectical argumentation layered on TMS primitives.** `challenge` and `defend` in the *Usage* are thin wrappers over node creation:
   - `challenge <target> "<reason>"` creates a *challenge node* whose justification effectively makes the target go `OUT`.
   - `defend <target> <challenge> "<reason>"` creates a *defense node* against the challenge, restoring the target.
   These are conveniences for *dialectical* patterns rather than new TMS math.
6. **Convention over configuration.** Default DB is `reasons.db`; `import-beliefs` auto-detects `nogoods.md` next to `beliefs.md`; `export-markdown -o` is optional (writes to stdout otherwise).
7. **Progressive disclosure.** The *Core Ideas* section is terminology; the *Usage* section is a walkthrough; the *Commands* table is the reference. A reader can read top-to-bottom or jump.

---

## Dependencies

The README has no `import` statements, but it documents — and thus requires the existence of — this slice of the codebase:

### Direct (surface documented by README)

| README reference | Implied module |
|---|---|
| `reasons init`, `add`, `retract`, `assert`, `status`, `show`, `list`, `search`, `log`, `propagate`, `hash-sources`, `trace`, `explain` | `reasons/cli.py`, `reasons/api.py`, `reasons/storage.py`, `reasons/derive.py`, `reasons/network.py`, `reasons/metadata.py` |
| `reasons nogood` | `reasons/contradictions.py` |
| `reasons challenge` / `defend` | `reasons/review.py` / `reasons/propose_update.py` / `reasons/repair.py` |
| `reasons import-beliefs` | `reasons/import_beliefs.py` |
| `reasons export` / `export-markdown` | `reasons/export_card.py` / `reasons/export_markdown.py` |
| `reasons check-stale` | `reasons/check_stale.py` |
| `reasons check-quotes` | `reasons/check_quotes.py` |
| `reasons compact` | `reasons/compact.py` |
| `reasons init` (default `reasons.db`) | `reasons/storage.py` (likely SQLite backend) |
| `reasons mcp`-adjacent features (not documented in README but present as files) | `reasons/mcp_server.py`, `reasons/mcp_client.py` |

### Structural

- **Distribution**: `pyproject.toml` (PEP 621) — `pip install ftl-reasons` / console script `reasons`.
- **Runtime**: SQLite (`reasons.db`) — evidenced by `status`, `export`, `import-beliefs`.
- **Test harness**: `uv run --extra test pytest tests/ -v` — implies `[project.optional-dependencies]` group named `test`.

### Imported-by (who consumes this file)

- `pyproject.toml` — typical `readme = "README.md"` so the PyPI description renders.
- GitHub / PyPI landing page.
- Onboarding developer (the "explanation" audience).
- Possibly `CHANGELOG.md` cross-references.

### Repository observation

The repo carries a **duplicated module tree** (`reasons/` and `reasons_lib/` with near-identical files). The README refers only to `reasons`, so `reasons_lib/` is presumably a compatibility shim, vendored copy, or a rename-migration artifact — a maintainer should confirm which one is the canonical source. This is not covered by the README but is directly relevant to anyone auditing "does the documented behavior still hold?".

---

## Flow

### Example from *Usage* end-to-end

```
reasons init
  └─ creates reasons.db (SQLite)
reasons add source-uses-langgraph "..." --source "..."
  └─ node = premise, IN, records source
reasons add graph-has-cycles "..."
  └─ node = premise, IN
reasons add topology-is-static "..." --sl source-uses-langgraph --label "observed from source"
  └─ node = derived, justification(SL: [source-uses-langgraph]), IN
reasons add no-runtime-modification "..." --sl topology-is-static
  └─ derived, justification(SL: [topology-is-static]), IN
reasons status
  └─ prints every node with `[+]` for IN, `[-]` for OUT; summary "4/4 IN"
reasons retract source-uses-langgraph
  └─ premise → OUT
     cascade: topology-is-static → OUT   (its only SL justification is invalid)
              no-runtime-modification → OUT (depends on topology-is-static)
     output: "Retracted: source-uses-langgraph, topology-is-static, no-runtime-modification"
     new summary: "1/4 IN"
reasons assert source-uses-langgraph
  └─ premise → IN
     restoration: topology-is-static → IN, no-runtime-modification → IN
     output: "Asserted: source-uses-langgraph, topology-is-static, no-runtime-modification"
```

### Contradiction flow

```
reasons add graph-is-dynamic "..."
reasons nogood topology-is-static graph-is-dynamic
  └─ nogood records {topology-is-static, graph-is-dynamic}
     backtrack: both cannot be IN; the system picks the "responsible premise"
     output: "Recorded nogood-001: topology-is-static, graph-is-dynamic"
             "Retracted: graph-is-dynamic"
```

Because `topology-is-static` is *derived* (supported by `source-uses-langgraph`), the backtracking algorithm must **walk the justification graph backward** and choose `graph-is-dynamic` (a leaf premise) rather than arbitrarily retracting a derived node. That is what "dependency-directed" buys you.

### Non-monotonic flow

```
reasons add default-approx "Newtonian approximation holds" --unless strong-field
reasons assert strong-field     # default-approx goes OUT automatically
                                 # because its outlist node is now IN
reasons retract strong-field    # default-approx restored
```

Data transformation is symmetrical: `inlist` must be *all IN* and `outlist` must be *all OUT* for a justification to hold; flip either and the justification, and hence the node, follows.

### Explain flow

`reasons explain no-runtime-modification` recursively prints the justification chain until premises are reached — a depth-first render of the subgraph restricted to *currently valid* justifications.

### Import flow

```
reasons import-beliefs ~/git/physics-pi-meta/beliefs.md
  ├─ auto-detects nogoods.md next to beliefs.md
  └─ imports 39 claims (2 retracted) + 8 nogoods
```

`--nogoods` overrides auto-detection; `--source` on `add` is a first-class field used by `hash-sources` and `check-stale`.

---

## Invariants

1. **Node truth is derived.** A node is `IN` iff at least one of its justifications is *valid*; `OUT` otherwise. Premises are `IN` by default (subject to being retracted) and have no justifications.
2. **SL justification validity.** Valid iff **every** node in the inlist is `IN`. Empty inlist ⇒ valid trivially (premise-like support chain).
3. **Non-monotonic justification validity.** Valid iff every inlist node is `IN` **and** every outlist node is `OUT`. This is the whole `--unless` contract.
4. **Cascade closure.** Retracting `X` retracts every transitively dependent node whose justifications all become invalid — i.e., the retraction set is the *least fixpoint* of "my justifications are now all invalid." Restoration is the mirror image.
5. **Nogood soundness.** `nogood A B ...` asserts "not all of A, B, … may be `IN`." The response must be a *premise retraction* (not a derived-node retraction), chosen to minimize dependent disruption — this is the definition of dependency-directed backtracking.
6. **`check-quotes` exits 1 on any missing quotation** across the three recognized styles: `«…»`, `“…”`, `"…"`. With `--strict` presumably stricter matching; `--format json` yields machine-readable output; `--visible-to` filters.
7. **`check-stale` is non-fatal** — it reports `N fresh, M STALE (of K checked)`, not an error exit.
8. **Default DB is `reasons.db`** unless overridden; `import-beliefs` auto-detects `nogoods.md` adjacent to the given `beliefs.md`.
9. **`compact --budget N`** returns a summary within `N` tokens; `--no-truncate` disables text truncation.
10. **Labels/sources are metadata**: `--label "..."` annotates a justification; `--source "..."` attaches a provenance pointer used by `hash-sources` and `check-stale`.

---

## Error Handling

The README exposes a mixed style, which tells you what to expect from `reasons/cli.py`:

- **Hard exit 1 on validation failure** — only `check-quotes` is explicitly documented to do this ("exits 1 on a missing one").
- **Informational, non-fatal reporting** — `check-stale` returns a count-based summary and does *not* signal failure; callers are expected to parse or eyeball the summary.
- **Constructive resolution rather than erroring** — `nogood` doesn't refuse to record a contradiction; it records the nogood and *automatically backtracks* to retract the responsible premise. Same for `retract` — it doesn't fail for having dependents; it cascades.
- **Defend precondition** — the *Usage* transcript shows `defend TARGET CHALLENGE "reason"` where `CHALLENGE` is a previously-created challenge node. If `CHALLENGE` doesn't exist, the CLI presumably errors — the README doesn't spell this out, so testing `defend` with a bogus challenge ID is a good probe for the CLI's argument validation.
- **Import auto-detection fallback** — `import-beliefs` silently auto-discovers `nogoods.md`; `--nogoods` overrides. If the auto-detected file is absent, the import proceeds without nogoods (inferred from "auto-detected next to beliefs.md, or specify explicitly").
- **`--force`** on `hash-sources` explicitly opts out of the "only unhashed nodes" safety default — a deliberate guard against silently rewriting source hashes.

No stack traces, no exception types, and no JSON error schema are documented in the README. If you need those (for scripting), inspect `reasons/cli.py` and `reasons/api.py` directly — the README is not the error surface.

---

## Topics to Explore

- [file] `reasons/contradictions.py` — Where `nogood` records are stored and the dependency-directed backtracking algorithm (choosing the responsible premise) is implemented.
- [file] `reasons/derive.py` — The justification-validity evaluation that turns SL/CP/non-monotonic clauses into `IN`/`OUT` and drives cascade/restoration.
- [function] `reasons/check_quotes.py:check_quotes` — Implements the `«…»` / `“…”` / `"…"` matching and the exit-1 contract described in the README.
- [file] `reasons/review.py` — Likely home of `challenge` / `defend` dialectical argumentation (or delegate to `propose_update.py` / `repair.py` — worth tracing).
- [general] `reasons-vs-reasons_lib` — Why does the repo contain two near-identical module trees? Which is the canonical implementation the README documents, and how is packaging wired in `pyproject.toml`?

## Beliefs

- `readme-documents-cli-surface` — The README's *Usage* and *Commands* sections are the behavioral contract for the `reasons` console script implemented in `reasons/cli.py`.
- `reasons-distribution-named-ftl-reasons` — The PyPI distribution is `ftl-reasons`, but the importable module and console entry point are both `reasons`.
- `justification-requires-inlist-in-and-outlist-out` — Non-monotonic justifications (`--unless`) are valid only when every inlist node is `IN` and every outlist node is `OUT`.
- `nogood-requires-backtracking-to-premise` — Recording a nogood triggers dependency-directed backtracking that retracts a responsible *premise*, not an arbitrary dependent node.
- `check-quotes-has-exit-one-on-missing-quotation` — `reasons check-quotes` exits with status 1 whenever a quotation in belief text is not found in the source files.
- `readme-declares-2149-tests` — The README asserts the test suite contains 2,149 tests invoked via `uv run --extra test pytest tests/ -v`.
