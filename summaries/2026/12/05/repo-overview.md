---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Repo Overview

# ftl-reasons — Repository Overview

## Purpose

`ftl-reasons` is a Python implementation of Doyle's (1979) **Truth Maintenance System (TMS)**. It maintains a network of *beliefs* (nodes) whose truth values (`IN` / `OUT`) are derived from *justifications* rather than recomputed from scratch. The central guarantee is **non-monotonic consistency**: when a premise is retracted, every dependent follows automatically (retraction cascade); when it is restored, dependents come back without rederivation. Contradictions are recorded as **nogoods** and resolved via **dependency-directed backtracking**, which retracts the *responsible premise* rather than an arbitrary node.

Beyond the textbook TMS, the package layers on:
- Non-monotonic justifications (outlists / "believe X unless Y") enabling default reasoning and **dialectical argumentation** (`challenge` / `defend`).
- Source-file staleness detection via hashed sources (`check-stale`, `hash-sources`).
- Bidirectional interchange with a `beliefs.md` registry format (import/export), plus markdown, JSON, and cards.
- Optional LLM-assisted workflows (review, repair, propose-update, derive) and a semantic clustering path.
- Multiple interfaces: CLI, MCP server, programmatic API, and a "mind service".

## Architecture

The system is layered as a thin CLI/API shell around a pure dependency-propagation engine over a persistence layer.

```
Interfaces        cli.py · mcp_server.py · mcp_client.py · mind_service.py · api.py
                       │
Orchestration      ask · derive · review* · repair* · propose_update · contradictions
                       │
Propagation        network.py  (IN/OUT recomputation, cascade, restore)
Model / integrity  metadata.py · merkle.py · verify.py · check_stale.py · compact.py
                       │
Persistence        storage.py (SQLite default)  ·  pg.py (optional Postgres)
```

Two design choices stand out:

1. **Zero runtime dependencies by default.** `[project.dependencies] = []`. Every capability beyond SQLite (LLM backends, embeddings, Postgres, MCP, HF) is an opt-in extra in `pyproject.toml`. The TMS core must remain importable in a bare Python 3.10 environment — that is the load-bearing invariant of the package.

2. **Two near-duplicate packages.** `reasons/` and `reasons_lib/` both ship with identical module sets (the only obvious difference in the tree is `reasons/merkle.py`, absent from `reasons_lib/`). Both are declared in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. The scripts point only at `reasons.*`. Treat `reasons/` as the canonical implementation and `reasons_lib/` as a compatibility/legacy sibling — a reasonable next step is to confirm whether one is a vendored copy or namespace shim (see Topics to Explore).

## Key Components

### Core propagation and persistence
- **`reasons/storage.py`** — the persistence boundary. SQLite-backed node, justification, nogood, and audit-log tables. All mutating commands go through here.
- **`reasons/network.py`** — the pure graph engine. Recomputes truth values after each mutation, propagates the cascade, restores dependents when a justification becomes valid again, and runs dependency-directed backtracking when a nogood fires.
- **`reasons/metadata.py`** — source hashes and node metadata used for staleness detection.
- **`reasons/merkle.py`** — Merkle hashing over the belief graph (only in `reasons/`, not `reasons_lib/`); used for integrity/verification.
- **`reasons/verify.py`**, **`reasons/check_stale.py`** — post-hoc integrity checks: verify invariants, report which IN nodes have stale source hashes.
- **`reasons/pg.py`** — alternative Postgres backend (behind the `pg` extra).

### Interfaces
- **`reasons/cli.py`** — `main()` for the `reasons` console script; argparse-style dispatch to all commands listed in the README command table.
- **`reasons/api.py`** — Python-callable facade over storage/network, used by MCP, mind-service, and possibly LLM workflows.
- **`reasons/mcp_server.py`** / **`reasons/mcp_client.py`** — Model Context Protocol server (`reasons-mcp` entry point) and client, gated on the `mcp` extra.
- **`reasons/mind_service.py`** — service-level wrapper (tested by `test_mind_service.py`), likely the external-facing process.
- **`reasons/pubsub.py`** — event/subscription channel (used by mind-service or MCP for change notifications; tested by `test_pubsub.py`).

### Analysis and retrieval
- **`reasons/ask.py`** — question-answering over the belief graph (tested by `test_ask.py`, `test_ask_mcp.py`).
- **`reasons/derive.py`** — forward derivation of new nodes (tested with budget bounding in `test_derive_budget.py`).
- **`reasons/contradictions.py`** — scans for candidates that should be added as nogoods.
- **`reasons/cluster.py`** — semantic clustering via `sentence-transformers` + `scikit-learn` (behind the `cluster` extra).
- **`reasons/compact.py`** — token-budgeted textual summary for injecting a belief graph into an LLM context window.
- **`reasons/build_wiki.py`** — exports the graph as a wiki-like artifact.

### LLM-assisted maintenance
- **`reasons/llm.py`** — abstraction over Anthropic/Vertex/OpenAI/Langfuse backends (`api`, `vertex`, `openai`, `langfuse`, `llm` extras).
- **`reasons/review.py`**, **`review_justifications.py`**, **`review_premises.py`** — LLM review of existing structure at three granularities.
- **`reasons/repair.py`**, **`repair_premises.py`** — LLM-driven fixes for broken justifications/premises.
- **`reasons/propose_update.py`** — LLM proposes new nodes/justifications.
- **`reasons/report_belief.py`**, **`report_gated.py`** — belief reporting, with a gated variant that presumably refuses to report unsupported beliefs.

### Import / export
- **`reasons/import_beliefs.py`** — parses a `beliefs.md` registry and an auto-detected `nogoods.md` sibling → network.
- **`reasons/import_agent.py`** — imports an agent's output/beliefs.
- **`reasons/hf.py`** — Hugging Face Hub integration (note `test_hf_default_org.py` suggests a configurable default org).
- **`reasons/export_markdown.py`**, **`reasons/export_card.py`** — export formats; `export` (JSON) is handled by CLI.

## Data Flow

The canonical mutation loop, executed by every state-changing command:

```
CLI arg parse (cli.py)
   → storage mutation (storage.py): write node / justification / nogood
   → network.propagate()  (network.py)
        - recompute IN/OUT of the changed node from its justifications
        - walk dependents, cascading OUT across the justification graph
        - if state restored, recompute dependents bottom-up
        - if a nogood is violated, run dependency-directed backtracking
          to find the minimal-disruption premise to retract
   → append propagation entry to audit log (reasons log)
   → return list of changed nodes (printed by CLI)
```

Query-side flows are read-only over `storage.py`:
- `status`, `show`, `list`, `search`, `explain`, `trace` → SQLite reads → CLI formatting.
- `compact --budget N` → graph read → token-bounded summary.
- `export`, `export-markdown`, `build-wiki` → graph read → serializer.

LLM-assisted flows are two-stage:
```
Input (query/file/agent output)
   → LLM backend (llm.py)
   → structured proposal (nodes, justifications, contradictions)
   → storage + network propagation (identical to manual add)
```
i.e., the LLM never mutates state directly; it produces proposals that pass through the same propagation engine, preserving the TMS invariants.

Import follows the same path: parser → list of nodes justifications/nogoods → storage → propagation (so the imported graph is fully cascade-capable, as demonstrated in the README by retracting an imported node).

## Dependencies

| Extra | Packages | Rationale |
|---|---|---|
| *(none)* | — | Core TMS remains installable with zero third-party deps. |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite; `pyyaml` supports fixture/frontmatter parsing. |
| `pg` | `psycopg[binary]>=3.1` | Server-grade persistent backend (`pg.py`). |
| `cluster` | `sentence-transformers`, `scikit-learn` | Embedding + clustering (`cluster.py`). |
| `mcp` | `mcp>=1.0` | Model Context Protocol server/client. |
| `api` / `vertex` / `openai` | `langchain-anthropic`, `langchain-google-vertexai`, `openai` | LLM provider adapters in `llm.py`. |
| `langfuse` | `langfuse>=2.0` | LLM tracing/observability. |
| `llm` | `langchain-anthropic` + `langchain-google-vertexai` + `langfuse` | Meta-extra bundling common LLM stacks. |

Standard library only for the base install: `sqlite3`, `argparse`, `hashlib`, `json`, `re`/`datetime`, etc.

## Entry Points

Two console scripts, declared in `[project.scripts]`:

- **`reasons`** → `reasons.cli:main` — the primary user-facing CLI. All commands in the README table (`init`, `add`, `retract`, `assert`, `nogood`, `explain`, `challenge`, `defend`, `trace`, `propagate`, `log`, `search`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `compact`, `hash-sources`) dispatch here.
- **`reasons-mcp`** → `reasons.mcp_server:main` — MCP server for agentic clients. Requires the `mcp` extra.

Programmatic invocation is via `reasons.api`; `reasons.mind_service` appears to be an in-process service encapsulation used by higher-level integrations.

## Configuration

- **`pyproject.toml`** — the single source of build and packaging configuration: `setuptools>=68`, `packages = ["reasons", "reasons_lib"]`, `requires-python = ">=3.10"`, optional extras as above, `[tool.pytest.ini_options] testpaths = ["tests"]`.
- **Environment / runtime** — beyond packaging, behavior is configured through:
  - CLI flags (`--budget`, `--status`, `--sl`, `--cp`, `--unless`, `-o FILE`, `--force`, `--no-truncate`, `--nogoods FILE`).
  - Environment variables consumed by `llm.py` and `hf.py` (provider API keys, HF org, Langfuse keys). `test_hf_default_org.py` signals the HF default org is overridable.
  - The `.claude/skills/reasons/SKILL.md` file is a *skill descriptor* for Claude — not runtime config, but part of how the repo advertises its Claude integration.
- **CI** — `.github/workflows/tests.yml` (single workflow, likely running pytest across Python versions and possibly across the base and optional-extra configurations). `test-pg` extra exists specifically for CI to exercise `pg.py` without requiring all other extras.

## Module Boundaries

The layering implies the following import rules, which the module set is designed to permit:

1. **`storage.py` / `pg.py` are the only modules that touch the database.** Nothing else opens a connection directly; everything goes through a storage port. `pg.py` and `storage.py` are interchangeable backends (`test_pg_dispatch.py` exercises the dispatch).
2. **`network.py` is a pure engine over a graph passed to it.** It does not import `cli.py`, `mcp_server.py`, or any LLM module. This is what makes the propagation layer testable in isolation across the large `test_*` surface.
3. **The interfaces (`cli.py`, `api.py`, `mcp_server.py`, `mind_service.py`) are leaf consumers** — they import storage/network and formatting utilities, and are not imported *by* core logic. This prevents CLI concerns from leaking into the engine.
4. **LLM modules (`ask`, `derive`, `review*`, `repair*`, `propose_update`, `llm`, `cluster`) live outside the core** and are gated behind extras. Core TMS must never import `langchain-*`, `openai`, `sentence_transformers`, `psycopg`, or `mcp` at module import time.
5. **`metadata.py` / `check_stale.py` / `merkle.py`** are integrity utilities used by storage/network but not vice versa.
6. **`reasons_lib/` should not be imported by `reasons/`.** If it is, the two packages are not independent — verify before refactoring.

Note: the presence of `merkle.py` only in `reasons/` implies `reasons_lib/` is a stale mirror. Any change to `reasons/merkle.py`'s public surface should trigger a check of whether `reasons_lib/` needs to be updated or removed.

## Extension Points

- **New CLI command** — add a parser branch and handler in `reasons/cli.py`; delegate to a new module under `reasons/` and a corresponding `storage` operation.
- **New storage backend** — mirror the shape of `storage.py` (or `pg.py`) and register the dispatch in `network.py` / `api.py`; ensure the same propagation invariants hold.
- **New LLM provider** — extend `reasons/llm.py` behind a new extra in `pyproject.toml`. Follow the pattern of `api` / `vertex` / `openai`.
- **New import/export format** — add modules modeled on `import_beliefs.py` / `export_markdown.py`; parsers should emit a flat representation and let `network.py` perform propagation.
- **New MCP tool** — add it in `mcp_server.py` and route through `api.py` so CLI and MCP stay in sync.
- **New justifications semantics** — this is the deepest extension. Adding a new justification type (beyond SL/CP/outlist) requires coordinated changes in `storage.py` (schema / encoded fields), `network.py` (validity check + cascade), and `verify.py` (invariants). Treat as an engine change, not a feature.
- **Reasoning/inference layers** — `derive.py`, `contradictions.py`, `ask.py` are the natural home for new reasoning modes; they already sit on top of `network.py` and consume/emit through storage.

## Known Constraints

- **Python ≥ 3.10** enforced via `requires-python`.
- **Default persistence is SQLite** (`reasons.db`, created by `reasons init`). Concurrent writers are therefore limited by SQLite's locking semantics; the Postgres path (`pg.py`) exists specifically for multi-process / server deployment.
- **Zero-dependency base install** is a hard constraint. Importing optional modules unconditionally will break the base install; every LLM/cluster/MCP/Postgres import must be guarded or isolated to the module that owns that extra.
- **Deterministic propagation ordering matters.** Audit-log replay (`reasons log`), restoration, and dependency-directed backtracking all assume a stable traversal order over dependents. New code that mutates the graph must go through `network.propagate()` rather than writing IN/OUT values directly.
- **Merkle/hash-based staleness** (`check-stale`, `hash-sources`) assumes the filesystem paths recorded in node metadata remain stable; `--force` exists for cases where hashes must be recomputed after path moves.
- **The two-package layout (`reasons` + `reasons_lib`)** doubles maintenance of any engine change until the duplication is resolved.
- **MCP** requires the `mcp` extra *and* the client speaking MCP ≥ 1.0.

---

## Topics to Explore

- [general] `reasons-lib-duplication` — Determine why `reasons/` and `reasons_lib/` both exist, which is canonical, and whether `reasons_lib/merkle.py` absence is intentional or drift. This is the highest-leverage ambiguity in the repo.
- [file] `reasons/network.py` — The propagation engine; where cascading, restoration, and dependency-directed backtracking actually live. Read alongside `test_backtracking.py` and `test_defeat_with_scope.py`.
- [file] `reasons/cli.py` — The dispatch table binding every README command to a handler; the best single reference for what the system can do.
- [file] `reasons/mcp_server.py` — How the belief graph is exposed to agentic clients; pairs with `test_ask_mcp.py` and `test_mcp_server.py`.
- [general] `optional-extra-import-guarding` — Audit whether core modules accidentally import optional packages at module load, breaking the zero-dependency base install. Run a clean-venv import of `reasons.cli` to verify.

## Beliefs

- `core-has-zero-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; every third-party package lives under an optional extra.
- `two-entry-points-are-exposed` — The package installs exactly two console scripts: `reasons → reasons.cli:main` and `reasons-mcp → reasons.mcp_server:main`.
- `reasons-and-reasons-lib-are-near-duplicate-packages` — Both are declared in `[tool.setuptools] packages`, and differ only by `reasons/merkle.py` present exclusively in `reasons/`.
- `sqlite-is-default-storage-with-postgres-optional` — `storage.py` is the base backend behind the `reasons init` command (`reasons.db`); `pg.py` is only available via the `pg` extra.
- `llm-workflows-route-through-propagation` — LLM-assist modules (`propose_update`, `review_*`, `repair_*`, `derive`) produce proposals that pass through `storage.py` → `network.py`, preserving TMS invariants rather than mutating IN/OUT directly.
