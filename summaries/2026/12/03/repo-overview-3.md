---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Repo Overview

# Repository Overview: `ftl-reasons`

A Python implementation of **Doyle's (1979) Truth Maintenance System (TMS)** — a dependency-directed belief revision engine that tracks a network of beliefs, retracts them in cascades when premises fall, restores them automatically when premises return, and performs dependency-directed backtracking when contradictions (nogoods) are recorded.

---

## 1. Purpose

The project solves the problem of **maintaining consistency in a knowledge base across revisions**. When you retract a premise, every belief whose justification depended on it must be invalidated — but only those whose justifications completely break. When the premise returns, dependents are restored **without being rederived**. When a contradiction is detected, the system traces backward through justifications to retract the *specific premise* responsible, minimizing collateral damage.

It is exposed as both a **CLI** (`reasons`) for interactive use and as an **MCP server** (`reasons-mcp`) so LLM agents can use it as persistent, verifiable memory. The README positions it as a durable belief registry that can be imported from and exported to a markdown "beliefs registry" format.

---

## 2. Architecture

The design is a **layered TMS core wrapped in feature modules**:

```
┌────────────────────────────────────────────────────────┐
│ CLI (cli.py)  │  MCP (mcp_server.py)  │  API (api.py)  │
├────────────────────────────────────────────────────────┤
│ Feature modules: ask, build_wiki, compact, cluster,    │
│ import_beliefs, export_markdown, check_stale, review*, │
│ contradictions, propose_update, repair*, verify, ...   │
├────────────────────────────────────────────────────────┤
│ TMS core: storage, derive, network, contradictions     │
├────────────────────────────────────────────────────────┤
│ Persistence: SQLite (default) or Postgres (pg.py)      │
└────────────────────────────────────────────────────────┘
```

Three design decisions stand out:

1. **Zero mandatory dependencies.** `dependencies = []` in `pyproject.toml`. Everything heavy (Postgres, MCP, LLM providers, sentence-transformers, scikit-learn) lives behind optional extras — `pg`, `mcp`, `llm`, `cluster`, `api`, `vertex`, `openai`, `langfuse`. This is deliberate: the core TMS is portable and can be dropped into any Python 3.10+ environment without pulling in AI tooling.

2. **Dual-package layout (`reasons/` and `reasons_lib/`).** Both packages contain the identical set of file names and both are listed under `[tool.setuptools] packages`. This is almost certainly an **alias/secondary import path** for environments where the name `reasons` collides, or a backwards-compat shim after a rename. Both import paths are shipped.

3. **Persistence is a first-class boundary.** Postgres is behind `pg.py`, SQLite is the default. `storage.py` is the seam — feature modules should go through it rather than hit the database directly.

---

## 3. Key Components

### Core TMS engine
- **`reasons/storage.py`** — the primary persistence and node-management layer (SQLite by default; `reasons.db` file in cwd, created by `reasons init`). Handles nodes, justifications, nogoods, and propagation audit log.
- **`reasons/derive.py`** — justification evaluation, SL/CP semantics, non-monotonic outlist handling, retraction cascade and restoration.
- **`reasons/network.py`** — graph-level operations (dependents, predecessors, diamond nodes, dependency tracking for `reasons list --has-dependents`, `reasons trace`).
- **`reasons/contradictions.py`** — nogood detection and **dependency-directed backtracking** — the algorithm that traces a contradiction back to the premise to retract.
- **`reasons/pg.py`** — optional Postgres backend, gated on `psycopg[binary]`; see `test_pg.py` and `test_pg_dispatch.py`.

### CLI and introspection
- **`reasons/cli.py`** — the `main()` entry point wired to the `reasons` console script. Dispatches to feature modules.
- **`reasons/api.py`** — programmatic access layer used by tests and likely by the MCP server.
- **`reasons/ask.py`** — natural-language question answering over the belief network (optional LLM-backed).
- **`reasons/explain` (in `cli.py`)** — trace path from a node to its premises.
- **`reasons/verify.py`** — integrity checks on the belief graph (see `test_verify.py`, `test_dependents_integrity.py`).

### Import / export
- **`reasons/import_beliefs.py`** — imports the "beliefs.md" registry format, auto-detecting a sibling `nogoods.md`.
- **`reasons/import_agent.py`** — syncs agent state into the belief graph.
- **`reasons/hf.py`** — HuggingFace dataset import (`test_import_hf.py`, `test_hf_default_org.py`).
- **`reasons/export_markdown.py`** / **`reasons/export_card.py`** — output formats; `export_card.py` produces a "belief card" view.
- **`reasons/compact.py`** — token-budgeted summary for injecting the belief graph into an LLM context window (`--budget N`).

### Dialectical / review workflows
- **`reasons/review.py`, `review_justifications.py`, `review_premises.py`** — structured review flows (likely LLM-assisted) for auditing claims.
- **`reasons/propose_update.py`** — suggests graph edits.
- **`reasons/repair.py`, `repair_premises.py`** — automatic repair when justifications go stale or invalid.
- **`reasons/report_belief.py`, `report_gated.py`** — belief reporting, including a "gated" mode where reports are conditioned on challenge status.
- **`reasons/check_stale.py`** — compares source-file hashes against snapshotted hashes to detect when a belief's evidence has changed on disk (`reasons check-stale`, `reasons hash-sources`).

### Integration surfaces
- **`reasons/mcp_server.py`** — exposes the TMS as MCP tools so Claude / other agents can query and mutate the graph. Entry point `reasons-mcp`.
- **`reasons/mcp_client.py`** — client side for calling out to another MCP server (`test_ask_mcp.py`).
- **`reasons/llm.py`** — LLM abstraction used by `ask`, `review*`, `cluster`, etc.
- **`reasons/pubsub.py`** — event hook system (`test_pubsub.py`) — probably emits events on propagate/retract so external listeners can react.
- **`reasons/mind_service.py`** — likely a long-running service wrapping the TMS (see `test_mind_service.py`).
- **`reasons/merkle.py`** — Merkle-hash of the graph state, probably for cache-invalidation or reasoning about whether two graphs are equivalent (`test_merkle.py`).
- **`reasons/metadata.py`** — node/tag metadata (see `test_access_tags.py`, `test_source_type.py`).

### Helpers
- **`reasons/import_agent.py`, `import_beliefs.py`** — both ingest external belief sources.
- **`reasons/cluster.py`** — embeddings-based clustering of related beliefs; depends on `sentence-transformers` + `scikit-learn`.
- **`reasons/propose_update.py`, `propose_update` CLI** — suggested edits.

### Tooling
- **`.claude/skills/reasons/SKILL.md`** — a Claude skill definition teaching agents how to drive the CLI.
- **`.github/workflows/tests.yml`** — CI running pytest.
- **`CLAUDE.md`, `README.md`, `CHANGELOG.md`** — project docs.

---

## 4. Data Flow

A high-level map of what happens during a typical `reasons retract X`:

```
CLI parse (cli.py)
    │
    ▼
Load DB (storage.py)  ── default: reasons.db (SQLite)
    │                     optional: Postgres via pg.py
    ▼
Derive module: mark X OUT
    │
    ▼
Cascade: for each dependent, re-evaluate justifications
    │   - SL justification valid ⟺ all antecedents IN
    │   - CP justification valid ⟺ assumptions consistent
    │   - outlist: valid ⟺ all outlist nodes OUT
    │
    ▼
If any nogood becomes violated → contradictions.py
    │   dependency-directed backtrack
    │   choose a premise to retract (min disruption)
    ▼
Persist new state + audit log entry (storage.py)
    │
    ▼
Print status / changed set
```

For **nogood** input (`reasons nogood A B`), the flow is: record nogood → check reachability from A and B to their premises → pick a premise consistent with minimizing retracted nodes → retract → cascade → log "Retracted: ..." set.

For **import**, `import_beliefs.py` parses markdown → builds nodes and justifications → runs propagate once → optionally loads `nogoods.md` → records nogoods and backtracks.

---

## 5. Dependencies

| Extra | Purpose | Files |
|---|---|---|
| *(none)* | Core TMS + SQLite | `storage.py`, `derive.py`, `network.py`, `contradictions.py`, `cli.py` |
| `pg` → `psycopg[binary]>=3.1` | Postgres backend | `pg.py` |
| `mcp>=1.0` | Model Context Protocol server/client | `mcp_server.py`, `mcp_client.py` |
| `cluster` → `sentence-transformers`, `scikit-learn` | Semantic clustering of beliefs | `cluster.py` |
| `api` → `langchain-anthropic` | Claude-backed Q&A | `ask.py`, `llm.py` |
| `vertex` → `langchain-google-vertexai` | Vertex AI models | `llm.py` |
| `openai` → `openai` | OpenAI models | `llm.py` |
| `langfuse` | LLM observability | `llm.py` |
| `test` → `pytest`, `pytest-cov`, `pyyaml` | Test + YAML fixtures | `tests/` |

The empty `dependencies = []` is the most architecturally significant line in `pyproject.toml`.

---

## 6. Entry Points

Two console scripts (from `pyproject.toml`):

- **`reasons = "reasons.cli:main"`** — the CLI used throughout the README. Every documented subcommand (`init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `compact`) dispatches from `cli.main`.
- **`reasons-mcp = "reasons.mcp_server:main"`** — MCP server exposing the TMS over stdio/HTTP to agent clients.

Neither entry point requires any optional dependency to run — the extras are strictly additive.

---

## 7. Configuration

The project does **not** use a config file or env-var schema in `pyproject.toml`. Configuration is entirely:

1. **Per-command CLI flags.** `--budget` on `compact`, `--no-truncate` on `compact`, `--force` on `hash-sources`, `--premises` / `--has-dependents` / `--status` / `--challenged` on `list`, `-o` on `export-markdown`.
2. **Implicit DB location.** `reasons init` creates `reasons.db` in the working directory; the CLI reads/writes that file. No env var is documented — the Postgres backend (via `pg.py`) presumably reads a DSN from a module-level constant or env var, but that's not surfaced in `pyproject.toml`.
3. **Optional extras chosen at install time.** Whether `mcp`, `pg`, `cluster`, and model-provider integrations are available is decided by the install extra, not runtime config.

Simplest viable config: `pip install ftl-reasons` and `reasons init`.

---

## 8. Module Boundaries

Layering rules worth enforcing:

- **`storage.py` is the only module that talks to a database.** Feature modules and the CLI should call `storage` (and `derive`/`network`/`contradictions`) rather than open SQLite/Postgres directly.
- **Core TMS (`storage`, `derive`, `network`, `contradictions`) imports from stdlib only.** This is what keeps `dependencies = []` viable. `pg.py` is the exception and is optional.
- **Feature modules may import core freely; core must not import feature modules** — otherwise `import reasons.cli` would drag in every LLM SDK.
- **`llm.py` is the single seam for model calls.** Anything that invokes a model (`ask`, `review*`, `propose_update`, `cluster`, `import_agent`) should go through it, so adding a new provider is a one-file change.
- **`export_*.py` and `import_*.py` are format adapters.** They can depend on core and on `check_stale` (for source hashing) but should not depend on each other symmetrically — a markdown export should not import the HF importer.
- **`reasons_lib` mirrors `reasons`** — treat it as an alias; if you add a module to one, add it to the other, or consolidate.

---

## 9. Extension Points

Where a developer would add functionality, roughly in order of frequency:

1. **New CLI subcommand** → `reasons/cli.py:main` (add parser + dispatch) + a new module in `reasons/`.
2. **New justification type** (beyond SL and CP) → `reasons/derive.py` (evaluation logic) and `reasons/storage.py` (schema/serialization).
3. **New storage backend** → new sibling of `reasons/pg.py`, mirroring its interface; wire dispatch in `storage.py` (`test_pg_dispatch.py` shows the pattern).
4. **New import/export format** → new module `reasons/export_<format>.py` or `reasons/import_<source>.py`; wire into `cli.py`.
5. **New MCP tool** → `reasons/mcp_server.py`; the corresponding client helper in `reasons/mcp_client.py`.
6. **New LLM provider** → `reasons/llm.py` (add a branch behind a new optional extra in `pyproject.toml`).
7. **New graph operation** (e.g., "retract everything that depends on X") → `reasons/network.py` + a CLI command.
8. **New analysis pass** (audit, repair, review) → new module in `reasons/`; roughly model on `repair.py` / `review*.py`.

Tests live in `tests/test_<module>.py`; the convention is one test file (or more) per module, so a new module wants a matching test.

---

## 10. Known Constraints

- **Python ≥ 3.10.** Uses match-statement-era features.
- **Single-user, single-process SQLite by default.** The README doesn't advertise a concurrency story; SQLite's single-writer semantics mean concurrent `reasons` invocations that mutate the graph can contend. Postgres is the escape hatch (`extra: pg`), but there's no built-in coordination protocol mentioned.
- **Belief graph is mutable in place.** Propagation mutates the same `reasons.db` file; there's no explicit versioning. `merkle.py` suggests some change-detection exists, but the TMS is not content-addressed or MVCC.
- **LLM features are optional and provider-coupled.** `ask`, `review*`, `propose_update`, and `cluster` require extras; in their absence those CLI commands will fail to import (or fail at call time — worth checking whether the CLI guards them). The `cluster` extra alone pulls a large model stack.
- **MCP server is a long-running process.** `reasons-mcp` is separate from the CLI; it must be launched and kept alive by the agent host.
- **Filesystem assumptions.** `check-stale` / `hash-sources` assume source paths recorded on nodes are resolvable from the current working directory.
- **Tests are the spec.** `tests/` has ~70 files and 211 tests covering propagation, retraction, restoration, diamond dependencies, non-monotonic justifications, dialectical argumentation, round-trips, and each integration. Anything changing core semantics will need those tests to move with it.

---

## Topics to Explore

- [file] `reasons/storage.py` — The persistence and node-management seam; understand its schema before changing any feature module.
- [function] `reasons/cli.py:main` — The single dispatch point for every `reasons` subcommand; the fastest way to see the full feature surface.
- [file] `reasons/derive.py` — Where SL/CP/outlist justification semantics and the retraction cascade actually live.
- [file] `reasons/contradictions.py` — Dependency-directed backtracking algorithm that picks the responsible premise to retract.
- [general] `reasons-vs-reasons_lib` — Determine whether `reasons_lib/` is a shipped alias or legacy; decide whether to keep both in `pyproject.toml` packages.

## Beliefs

- `core-package-has-no-required-dependencies` — `pyproject.toml` declares `dependencies = []`; every third-party import is gated behind an optional extra.
- `project-ships-two-dual-import-packages` — Both `reasons` and `reasons_lib` are listed in `[tool.setuptools] packages` and contain the same module filenames.
- `two-console-entry-points` — `reasons` maps to `reasons.cli:main` and `reasons-mcp` maps to `reasons.mcp_server:main`.
- `supports-sqlite-and-postgres-backends` — SQLite is the default; Postgres is enabled by the `pg` extra and implemented in `reasons/pg.py`.
- `supports-sl-cp-and-outlist-justifications` — The README and `derive.py` document SL (support-list), CP (conditional-proof), and non-monotonic outlist justifications.
- `python-310-minimum` — `requires-python = ">=3.10"` in `pyproject.toml`.
- `tests-cover-core-tms-semantics` — `tests/` contains ~70 files exercising propagation, cascades, restoration, nogoods, backtracking, outlist reasoning, and dialectical challenge/defend.
