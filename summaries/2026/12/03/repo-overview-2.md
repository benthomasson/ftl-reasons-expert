---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Repo Overview

# Repository Overview: `ftl-reasons` (v0.59.0)

## 1. Purpose

This repository implements **Doyle's (1979) Truth Maintenance System (TMS)** as a CLI tool and library. It models a body of beliefs as a directed graph of **nodes** (each either IN / believed or OUT / retracted), linked by **justifications** — reasons that explain why a node should be believed.

The core problem it solves: **automatic, incremental belief revision**. When a foundation (a premise) changes, the system propagates the consequence through the graph — retracting dependents when their support fails, restoring them when support returns — without re-deriving everything from scratch. It also handles **non-monotonic reasoning** (believe X *unless* Y) and **contradiction handling** via nogoods + dependency-directed backtracking (DDB).

Real-world use case (from README): tracking the arguments of an LLM-agent codebase or research notebook, then asking "what assumptions does this conclusion rest on?" and "which premise do I need to retract to resolve a contradiction with minimal disruption?"

## 2. Architecture

The project is a **layered monolith** with a local-first, single-process execution model:

```
┌─────────────────────────────┐
│  CLI (cli.py)               │
│  MCP server (mcp_server.py) │   ← two entry surfaces
└──────────┬──────────────────┘
           │
┌──────────▼───────────────────────────────┐
│  Reasoning / feature modules             │
│  derive, contradictions, check_stale,    │
│  ask, compact, repair, review, propose_  │
│  update, report_belief, verify, …        │
└──────────┬───────────────────────────────┘
           │
┌──────────▼───────────────────────────────┐
│  Core network + API (network.py, api.py) │
│  Nodes, SL/CP justifications, outlist,   │
│  nogoods, propagation & backtracking     │
└──────────┬───────────────────────────────┘
           │
┌──────────▼───────────────────────────────┐
│  Persistence (storage.py / pg.py)        │
└──────────┬───────────────────────────────┘
           │
┌──────────▼───────────────────────────────┐
│  Optional integrations (hf, cluster,     │
│  llm, pubsub, merkle, mcp_client)        │
└──────────────────────────────────────────┘
```

Notable design choices:

- **Zero required runtime dependencies.** `pyproject.toml` declares `dependencies = []`; everything heavier (Postgres, MCP, LangChain, sentence-transformers) is an optional extra. This keeps the TMS core portable and easy to embed.
- **Dual package layout.** Two packages, `reasons` and `reasons_lib`, are shipped side-by-side with nearly identical module inventories (`api.py`, `network.py`, `storage.py`, `contradictions.py`, …). Both are installed (`packages = ["reasons", "reasons_lib"]`). This is the most surprising structural decision in the repo — either a vendored/refactor path or a compatibility fork; worth investigating directly.
- **Optional integration pattern.** Heavy imports (`sentence_transformers`, `psycopg`, `mcp`, `langchain_*`) live in modules that are only imported when the corresponding extra is installed.

## 3. Key Components

| Area | Module(s) | Responsibility |
|---|---|---|
| **Graph engine** | `network.py`, `api.py`, `derive.py` | Node/justification model, IN/OUT propagation, cascade retraction & restoration. |
| **Contradictions** | `contradictions.py`, `repair.py`, `repair_premises.py` | Nogoods, dependency-directed backtracking, targeted repair. |
| **Persistence** | `storage.py` (SQLite default, `reasons.db`), `pg.py` (Postgres optional) | Round-trip storage of nodes, justifications, nogoods, logs. |
| **CLI** | `cli.py` | `argparse`-style dispatcher for ~25 subcommands (see README table). |
| **MCP** | `mcp_server.py`, `mcp_client.py` | Expose the belief network to LLM agents as MCP tools. |
| **LLM reasoning** | `llm.py`, `api.py`, `ask.py`, `derive.py` | Wrap Anthropic/Vertex/OpenAI via LangChain; auto-derive and answer queries over beliefs. |
| **Interop** | `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py` | `beliefs.md` format round-trip, JSON export, wiki generation. |
| **Freshness** | `check_stale.py`, `merkle.py` | Source-file content hashing + Merkle-based freshness checks. |
| **Meta reasoning** | `review.py`, `review_justifications.py`, `review_premises.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `verify.py` | Structured review of beliefs, justification-level critique, change proposals, guarded reporting. |
| **Aggregation** | `compact.py`, `contradictions.py`, `cluster.py` | Token-budgeted summaries, embedding-based clustering. |
| **Extensions** | `hf.py`, `pubsub.py`, `mind_service.py`, `metadata.py` | HuggingFace Hub sync, pub/sub hooks, service façade, metadata. |

## 4. Data Flow

A typical invocation (`reasons nogood A B`):

1. **Parse** — `cli.py` dispatches to a handler implemented in a feature module (`contradictions.py` for `nogood`).
2. **Load** — `storage.py` (or `pg.py`) opens `reasons.db` and hydrates the node/justification graph into in-memory objects.
3. **Mutate** — The feature module constructs the new nogood or node and calls into `network.py`.
4. **Propagate** — `network.py` runs the TMS algorithm: for each affected node, evaluate justifications; if the outlist clause fails or antecedents go OUT, mark OUT and recurse; when conditions flip back, restore without re-derivation.
5. **Backtrack** — If a nogood is asserted, `contradictions.py` walks the justification graph backward to find the responsible premise and retracts it with minimal disruption (DDB), producing a retraction cascade.
6. **Persist** — New state is written back; a propagation log entry is appended (`reasons log` reads this).
7. **Report** — Results are rendered as human text (or JSON for `export`) or returned as MCP tool responses.

Other flows:

- **Import** — `import_beliefs.py` parses a `beliefs.md` registry (+ auto-detected `nogoods.md`), instantiates nodes, and lands them via the storage layer. Markdown export (`export_markdown.py`) is the reverse.
- **Staleness** — `check_stale.py` re-hashes source files referenced by IN nodes and compares against the stored hashes; `reasons hash-sources` backfills missing hashes.
- **LLM-assisted flows** — `ask.py` (`reasons ask`), `derive.py --llm`, and `propose_update.py` build prompts from the current graph (often through `compact.py` for token budgeting) and write results back as nodes or justified updates.

## 5. Dependencies

**Required:** none. Uses Python ≥ 3.10 stdlib only (SQLite via `sqlite3`, `argparse`, `json`, `hashlib`).

**Optional extras** (each gated by an extra in `pyproject.toml`):

| Extra | Packages | Used by |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite |
| `pg` / `test-pg` | `psycopg[binary]` | `pg.py` |
| `cluster` | `sentence-transformers`, `scikit-learn` | `cluster.py` |
| `mcp` | `mcp` | `mcp_server.py`, `mcp_client.py` |
| `api`, `vertex`, `openai`, `llm` | `langchain-anthropic`, `langchain-google-vertexai`, `openai`, `langfuse` | `llm.py`, `api.py`, `ask.py` |

The philosophy: **the TMS engine must remain installable and testable with zero 3rd-party installs**; anything touching an external service or heavy ML lives behind an extra.

## 6. Entry Points

Two console scripts (declared in `[project.scripts]`):

- `reasons` → `reasons.cli:main` — the main CLI. Subcommands are enumerated in the README table.
- `reasons-mcp` → `reasons.mcp_server:main` — Model Context Protocol server, allowing an LLM agent (Claude Desktop, Cursor, etc.) to issue `add`, `retract`, `assert`, `nogood`, `explain`, `trace`, etc. as tool calls.

Invocation examples:
- Installed: `reasons status`
- Ephemeral: `uvx ftl-reasons <command>`

There is **no daemon** — every CLI call opens the DB, runs, and exits.

## 7. Configuration

- **Storage location:** Default `reasons.db` in the working directory (created by `reasons init`). Postgres is available via the `pg` extra, presumably configured with a connection string (see `test_pg.py` / `test_pg_dispatch.py` for shape).
- **Package metadata:** `pyproject.toml` — version `0.59.0`, MIT license, Python ≥ 3.10, `[tool.setuptools] packages = ["reasons", "reasons_lib"]`.
- **LLM configuration:** Environment variables supplied by the LangChain wrappers (Anthropic/Vertex/OpenAI keys) — not declared in `pyproject.toml`.
- **Runtime flags:** Every subcommand has its own flags (e.g., `compact --budget 500`, `--no-truncate`, `hash-sources --force`, `import-beliefs --nogoods FILE`, `list --status OUT`). These are parsed in `cli.py`.
- **CI:** `.github/workflows/tests.yml` — tests run on push/PR via `pytest` against `tests/`.
- **Agent config:** `.claude/skills/reasons/SKILL.md` and `CLAUDE.md` provide instructions to a Claude agent for using this repo — evidence the project targets LLM-agent workflows directly.

## 8. Module Boundaries

While the actual import graph is not enumerated in `pyproject.toml`, the layout strongly suggests these rules:

- **`cli.py` is the outermost layer.** It may import anything; feature modules should never import `cli.py`.
- **Feature modules (e.g., `check_stale.py`, `compact.py`, `trace`)** depend on `network.py`/`api.py` and `storage.py`, but not on each other where avoidable. Self-contained helpers (like `merkle.py`) are leaves.
- **`storage.py` and `pg.py` sit behind an abstract-ish interface.** The `test_pg_dispatch.py` test name suggests a dispatch layer that chooses a backend without feature modules knowing which.
- **Optional integrations (`hf.py`, `cluster.py`, `llm.py`, `mcp_*`) must not be imported at package import time.** Standard pattern: `try: import <heavy>` inside the function that needs it, with a clear error if the extra wasn't installed. Otherwise the "zero-dependency core" claim breaks.
- **`reasons` vs `reasons_lib`** — need to be treated as two parallel backends of the same feature contract. Tests dispatch against `reasons.*` (the CLI entry uses `reasons.cli:main`), so `reasons` is the operative surface. Investigate whether `reasons_lib` is a fresh namespace being migrated toward, or a vendored legacy copy.

## 9. Extension Points

| Want to add… | Touch these |
|---|---|
| A new CLI subcommand | Register a parser in `cli.py`; implement in a new top-level module (mirror `compact.py`'s shape). |
| A new persistence backend | Create a module parallel to `storage.py` / `pg.py` implementing the same methods; wire into the backend-dispatch layer (see `test_pg_dispatch.py`). |
| A new LLM provider | Extend `llm.py` / `api.py`; add an extra in `pyproject.toml`. |
| A new MCP tool | `mcp_server.py` — tool definitions live here. |
| A new import/export format | Create `import_<fmt>.py` / `export_<fmt>.py` parallel to `import_beliefs.py` / `export_markdown.py`. |
| A new reasoning rule (e.g., a different justification type) | `network.py` for evaluation, `storage.py` for persistence schema, `contradictions.py` for interaction with backtracking. |
| A new "review" workflow | A new `review_*.py` module that reads via `api.py` and proposes via `propose_update.py`. |

## 10. Known Constraints

- **Single-process, no daemon.** Each CLI call is a full open → mutate → propagate → persist cycle. Concurrency is limited to whatever SQLite provides (file lock).
- **Default backend is SQLite.** Postgres is optional and only exercised when the `pg` extra is installed; not the default.
- **Non-monotonic reasoning is first-class** via the outlist. Justifications are not simply "all antecedents IN" — they also require outlist nodes to be OUT. Code touching propagation must respect both.
- **DDB is premise-minimal, not node-minimal.** `nogood` retracts the responsible premise; dependents may cascade. This is intentional (Doyle's design) but means a single nogood can invalidate a large subtree.
- **Optional extras must be installed out-of-band.** Users who want `reasons-mcp` or `reasons ask` need `pip install "ftl-reasons[mcp]"` or `[llm]`.
- **Python ≥ 3.10** is required. No precedent for 3.9 or earlier.
- **Freshness checking requires source hashes.** `check-stale` will only work for nodes whose `source` fields have been hashed (`reasons hash-sources` backfills them; `--force` re-hashes).
- **Two shipped packages.** Anything that `pip install ftl-reasons` pulls in includes both `reasons` and `reasons_lib` — a consumer that audited only one is missing half the install footprint.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation heart: how IN/OUT recomputation, cascade retraction, and restoration are actually scheduled.
- [function] `reasons/cli.py:main` — Where ~25 subcommands are dispatched; reveals the full command surface and per-command option wiring.
- [file] `reasons/contradictions.py` — Nogood representation and the dependency-directed backtracking search that picks the premise to retract.
- [file] `reasons/storage.py` — SQLite schema, migration story, and how justifications, outlists, and nogoods are serialized.
- [general] `reasons-vs-reasons-lib-package-split` — Why two parallel packages ship together; determine whether `reasons_lib` is a vendored copy, an in-progress refactor target, or a compatibility shim.

## Beliefs

- `ftl-reasons-has-zero-required-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; every third-party library (psycopg, mcp, sentence-transformers, langchain-*, openai) is gated behind an optional extra.
- `reasons-ships-two-parallel-packages` — `[tool.setuptools] packages` lists both `reasons` and `reasons_lib`, and each contains parallel modules such as `cli.py`, `network.py`, `storage.py`, and `contradictions.py`.
- `reasons-cli-and-mcp-server-are-separate-entry-points` — `pyproject.toml` exposes `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, so the belief network is reachable both as a human CLI and as an MCP tool server.
- `storage-defaults-to-sqlite-with-postgres-optional` — README examples persist to `reasons.db` via `storage.py`, while `pg.py` provides an alternate backend activated through the `pg` extra.
- `check-stale-requires-source-hashes` — `check_stale.py`/`hash-sources` compares re-computed source-file hashes against stored hashes; the README example shows `hash-sources` backfilling 26 nodes and `check-stale` reporting `5 fresh, 14 STALE`.
- `nogood-invokes-dependency-directed-backtracking` — The README demonstrates that `reasons nogood topology-is-static graph-is-dynamic` retracts `graph-is-dynamic`, confirming that nogood insertion triggers DDB rather than simple log-only recording.
- `outlist-enables-non-monotonic-justifications` — `--unless` in the `add` command (README: `default-approx --unless strong-field`) auto-retracts the dependent when the outlist node becomes IN, and restores it when the outlist node returns OUT.
