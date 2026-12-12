---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Scan: repo

# Reconnaissance Report — `ftl-reasons`

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `pyproject.toml` | Declares **two packages** (`reasons`, `reasons_lib`) that mirror each other, and two entry points (`reasons.cli:main`, `reasons.mcp_server:main`). The optional-dependency groups (`pg`, `cluster`, `mcp`, `llm`, `vertex`, `openai`) are the clearest statement of the intended layering: core is zero-dependency, everything else is an adapter. |
| 2 | `reasons/cli.py` | Primary entry point. With ~40 subcommands (`add`, `retract`, `assert`, `nogood`, `explain`, `trace`, `challenge`, `defend`, `embed`, `similar`, `check-stale`, `pin-lines`, `import-beliefs`, …) it is the de-facto index of every capability in the system and shows which module owns which verb. |
| 3 | `reasons/storage.py` | Almost certainly the schema + persistence layer: nodes, truth values (IN/OUT), justifications (SL/CP with inlist/outlist), nogoods, source hashes, embeddings, access tags. Everything else is downstream of the data model defined here. |
| 4 | `reasons/api.py` | The programmatic surface (add premise / add justification / retract / assert / propagate). The CLI, MCP server, and imports all funnel through it, so it is the narrow waist of the architecture. |
| 5 | `reasons/derive.py` | The **Truth Maintenance System engine** proper — justification evaluation, retraction cascade, restoration on re-assert, dependency-directed backtracking. This is the intellectual core of the project and the thing the README is describing. |
| 6 | `reasons/contradictions.py` | Nogood detection and the backtracking search that picks the responsible premise with minimal disruption. Paired with `derive.py`, these two files are the algorithm. |
| 7 | `reasons/verify.py` | Consistency/integrity checker over the network (dangling dependents, dependents integrity, migrator checks have their own tests). Excellent for confirming your mental model of the invariants after reading `storage.py`. |
| 8 | `reasons/check_stale.py` | The largest single feature by test count (`test_check_stale*`, `pin_sources`, `source_type`, `search_sources`). Encodes line-pinning, source hashing, and the fresh/STALE/MOVED trichotomy — the project's "beliefs grounded in real files" story. |
| 9 | `reasons/mcp_server.py` | Second entry point; exposes the network to agents over MCP. Read after `api.py` to see which operations are considered agent-safe vs. human-only. |
| 10 | `tests/conftest.py` | The fixture set will reveal the canonical object graph (how a node, justification, nogood, and DB handle are constructed) faster than any single source file. |
| 11 | `CLAUDE.md` | Project-local conventions for contributors/agents; often the shortest path to "which of the two packages is canonical" and "what invariants must never break". |
| 12 | `reasons_lib/__init__.py` + `reasons_lib/api.py` | The duplicate package. Note it is missing `check_quotes.py`, `check_stale.py`, and `merkle.py` relative to `reasons/` — so it is a **stale fork or a compatibility shim**, not a peer. Determining which one tests import is a prerequisite to trusting any path you read. |

## 2. Architecture Sketch

`ftl-reasons` is a SQLite-backed Truth Maintenance System with a pure-core / adapter-shell design: `storage.py` owns the relational model of nodes, justifications, and nogoods, while `derive.py` + `contradictions.py` implement the propagation algorithm (cascade retraction, automatic restoration, dependency-directed backtracking) as a transaction over that model. `api.py` is the narrow domain façade, and every other surface — `cli.py`, `mcp_server.py`, `import_beliefs.py`, `export_*.py`, `ask.py` — is a translator into or out of that façade. The optional dependency groups in `pyproject.toml` map cleanly onto three outboard rings: storage backends (`pg.py`, `metadata.py`, `merkle.py`), reasoning aids (`llm.py`, `embeddings.py`, `cluster.py`, `network.py`), and agent/integration plumbing (`mcp_client.py`, `pubsub.py`, `hf.py`, `mind_service.py`). The `reasons/` vs `reasons_lib/` duplication is the one structural anomaly and is almost certainly legacy packaging drift rather than an intentional two-package API. Everything is written so the zero-dependency install is a working TMS; the extras are strictly additive.

## 3. Module Map

**`reasons/` (canonical package)**
- **Domain core** — `storage.py`, `derive.py`, `contradictions.py`, `api.py`, `verify.py`, `repair.py`, `repair_premises.py`
- **CLI surface** — `cli.py` (sole entry point; every module below is reachable through it)
- **Persistence backends** — `pg.py` (Postgres), `metadata.py`, `merkle.py` (hash trees for source integrity), `reasons.db` (dev fixture DB)
- **Source grounding** — `check_stale.py`, `check_quotes.py`, `source_type`/pin logic, `network.py` (source fetching + cache)
- **Knowledge transfer** — `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `compact.py`
- **Semantic layer (optional deps)** — `embeddings.py`, `cluster.py`, `llm.py`, `ask.py`, `hf.py`
- **Agent / protocol** — `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `pubsub.py`, `propose_update.py`
- **Review workflows** — `review.py`, `review_justifications.py`, `review_premises.py`, `report_belief.py`, `report_gated.py`, `derive.py` budget flags
- **Dialectics** — challenge/defend backed by `derive.py` + `contradictions.py`; surface in `cli.py`

**`reasons_lib/`** — structurally identical minus `check_quotes.py`, `check_stale.py`, `merkle.py`. Treat as a suspect mirror until proven otherwise.

**`tests/`** — 70+ files, organized 1:1 against modules (`test_derive.py`, `test_contradictions.py`, `test_storage.py`) plus algorithm-focused suites (`test_backtracking.py`, `test_dialectical.py`, `test_deduplication.py`, `test_dependents_integrity.py`). `conftest.py` is the shared fixture spine.

**`.github/workflows/tests.yml`** — pins the supported extras matrix; confirms which backends are CI-gated.

## 4. Exploration Strategy

1. **Orient** — `pyproject.toml` + `README.md` + `CLAUDE.md`. Resolve the `reasons` / `reasons_lib` ambiguity *first*; everything after depends on reading the right tree.
2. **Data model** — `storage.py`, then `tests/conftest.py`. Do not read the algorithm before you know what a justification row looks like.
3. **Domain façade** — `api.py`. This is the contract every other module honors.
4. **Algorithm** — `derive.py`, then `contradictions.py`. Read `tests/test_backtracking.py` and `tests/test_dialectical.py` alongside; they encode the intended semantics more densely than the source.
5. **Invariants** — `verify.py` + `tests/test_dependents_integrity.py` to confirm what "consistent" means.
6. **Entry points** — `cli.py` (skim for the verb→module map), then `mcp_server.py`.
7. **One vertical slice** — `check_stale.py` end-to-end (it touches storage, hashing, CLI, and reporting) to see how the layers actually compose.
8. **Periphery last** — `llm.py`/`embeddings.py`/`cluster.py`, then imports/exports, then `pg.py`.

## Topics to Explore

- [file] `pyproject.toml` — Declares the dual-package layout, both entry points, and the optional-dependency rings that define the architecture's seams.
- [general] `reasons-vs-reasons_lib` — Two near-identical packages ship together but `reasons_lib` lacks `check_stale`, `check_quotes`, and `merkle`; determine which is canonical and which tests import before reading anything else.
- [file] `reasons/cli.py` — Sole CLI entry point with ~40 subcommands; the fastest map of every capability and the module that owns it.
- [function] `reasons/cli.py:main` — Argument parsing and dispatch; shows the command taxonomy and where error handling and DB initialization happen.
- [file] `reasons/storage.py` — The schema and persistence layer for nodes, justifications (inlist/outlist), nogoods, source hashes, and embeddings.
- [file] `reasons/api.py` — The narrow domain façade that CLI, MCP, and importers all funnel through; defines the real public contract.
- [file] `reasons/derive.py` — The TMS engine: justification evaluation, retraction cascade, automatic restoration, and propagation budget.
- [file] `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking that chooses the minimally-disruptive premise to retract.
- [file] `reasons/verify.py` — Encodes the network's integrity invariants (dangling dependents, dependent consistency); the best check on your mental model.
- [file] `reasons/check_stale.py` — Largest feature surface by test count; source hashing, line pinning, and the fresh/STALE/MOVED trichotomy, and a full vertical slice through the layers.
- [file] `reasons/mcp_server.py` — Second entry point; reveals which operations are exposed to agents versus humans.
- [file] `tests/conftest.py` — Canonical fixture graph; the quickest way to learn how nodes, justifications, and DB handles are constructed in practice.
- [general] `justification-model` — SL vs CP justifications, inlist/outlist semantics, and why multiple justifications per node drive the "any valid → IN" rule.
- [file] `reasons/llm.py` — The optional reasoning-aid layer (LLM-backed ask/derive); the boundary where the deterministic TMS meets non-deterministic inference.
- [file] `CLAUDE.md` — Project-local conventions and invariants; likely resolves the package-duplication question and states what must never regress.
