---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Repo Overview

# Repository Overview: `ftl-reasons`

## Purpose

`ftl-reasons` is a **Truth Maintenance System (TMS)** implementation based on Doyle's 1979 paper. It tracks a network of beliefs where:

- Each **node** carries a truth value of `IN` (believed) or `OUT` (retracted).
- Nodes are either **premises** (believed by default) or **derived** (believed via justifications).
- Justifications come in two flavors: `SL` (support list — all antecedents IN) and `CP` (conditional proof — assumptions consistent), plus an optional **outlist** for non-monotonic defaults ("believe X unless Y").
- When a premise is retracted, dependents whose justifications break cascade to `OUT`. When restored, they come back **without rederivation**.
- **Nogoods** record contradictions and trigger **dependency-directed backtracking** to retract the *minimal* responsible premise.

The project is aimed at **augmenting LLM/agent reasoning** with an auditable, dependency-tracking belief store — the LLM integration (`api.py`, `ask.py`, `mcp_server.py`), markdown import/export, and source-hash staleness checking all push toward that use case.

## Architecture

Three concentric layers with everything optional around a zero-dependency core:

```
┌─────────────────────────────────────────────────────────┐
│ Surfaces: CLI (cli.py), MCP (mcp_server.py), API (api.py)│
├─────────────────────────────────────────────────────────┤
│ Domain: network, derive, verify, contradictions, repair │
│         (propagation, retraction, backtracking)         │
├─────────────────────────────────────────────────────────┤
│ Adapters: storage (SQLite), pg (Postgres), embeddings,  │
│           llm, hf, pubsub, mcp_client                   │
└─────────────────────────────────────────────────────────┘
```

Key design decisions visible in the tree:

- **Zero core dependencies.** `requires-python = ">=3.10"`, `dependencies = []`. Every external capability (Postgres, MCP, embeddings, LLM providers, Langfuse) is an **optional extra** in `pyproject.toml`. The CLI, TMS core, SQLite storage, markdown export, and JSON round-trip work out of the box.
- **Dual package layout.** Two parallel directories: `reasons/` and `reasons_lib/`. Both are declared in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. `reasons/` is the one referenced by entry points and contains two modules `reasons_lib/` lacks (`check_quotes.py`, `merkle.py`), so `reasons/` is the active tree. `reasons_lib/` mirrors the same module list — likely a legacy/alias package (worth confirming in git history). **Imports should target `reasons.*`.**
- **Persistence-first design.** `reasons.db` is checked into the repo, and every CLI action is a mutation to this SQLite store. `storage.py` is the domain persistence adapter; `pg.py` provides a parallel Postgres path behind the `pg` extra.
- **Service split for LLM tooling.** `mind_service.py` + `mcp_server.py` + `ask.py` let an LLM agent query and update the belief network through MCP tools, with `report_belief.py` / `propose_update.py` / `review*.py` acting as governance (propose → review → apply).

## Key Components

**Domain core**
- `network.py` — in-memory belief graph: nodes, justifications, dependents, validity propagation.
- `derive.py` — derived-node recomputation and budget-aware inference (`test_derive_budget.py`).
- `verify.py` — validation of network invariants.
- `contradictions.py` — nogood detection and **dependency-directed backtracking** (`test_classify_defeaters.py`, `test_defeat_justification.py`).
- `merkle.py` (only in `reasons/`) — content hashing for node sets, used by `check_quotes.py`/source-pin invalidation.

**Storage / adapter layer**
- `storage.py` — SQLite persistence; SQL schema lives here.
- `pg.py` — Postgres variant (`psycopg[binary]` extra) with dispatch logic (`test_pg_dispatch.py`).
- `pubsub.py` — change notifications (used by long-running MCP service).
- `embeddings.py` — OpenAI-compatible embedding client; writes vectors into SQLite.

**Reasoning integrations**
- `llm.py`, `api.py`, `hf.py` — LangChain Anthropic / Vertex / OpenAI wrappers.
- `ask.py` — natural-language query layer.
- `mcp_server.py`, `mcp_client.py` — Model Context Protocol server exposing the network as tools; `reasons-mcp` entry point.
- `mind_service.py` — long-running service combining MCP + pubsub + storage.

**Analysis & export**
- `cluster.py` — embedding-based clustering (needs `sentence-transformers`).
- `compact.py` — token-budgeted summary for context injection.
- `export_markdown.py` / `export_card.py` — beliefs.md-compatible output.
- `build_wiki.py` — wiki-style rendering of the network.
- `import_beliefs.py` / `import_agent.py` — ingest beliefs.md registries and agent-produced updates.

**Source-fidelity checks**
- `check_stale.py` — detects when a source file hash has changed; honors line pins (`pin-lines` CLI, `test_check_stale_pinned_lines.py`).
- `check_quotes.py` — verifies quotation marks in belief text survive into sources.
- `metadata.py` — node metadata (sources, tags, access tags via `test_access_tags.py`).

**CLI**
- `cli.py` — the primary surface. `main()` is registered as `reasons = "reasons.cli:main"`.

## Data Flow

```
User / Agent / LLM
       │
       ▼
  Surface layer (cli.py | mcp_server.py | api.py)
       │
       ▼
  Domain ops (network.retract / network.assert / contradictions.backtrack …)
       │
       ├── mutation intent
       ▼
  storage.py (SQLite)  ──  pg.py (Postgres, optional)
       │
       ▼
  propagation across justifications
       │
       ├── audit entry → log table
       ├── pubsub broadcast (if subscribed)
       └── periodic: embeddings.update, merkle.invalidate
```

Two flow quirks worth knowing:

- **Propagation is DB-backed, not in-memory only.** Every `retract`/`assert` writes a new state and computes cascades against the persisted graph — the CLI process is stateless between invocations, so all state lives in `reasons.db`.
- **`check-stale` uses content hashes.** A premise pinned to source lines is stale only if *those lines* changed; otherwise it's reported `MOVED`. This is why `merkle.py` exists and why `hash-sources`/`--upgrade-hashes` are separate commands.

## Dependencies

Core has none. Optional extras, deliberately split by capability:

| Extra | Pulls in | Why |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test harness. |
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | Postgres backend. |
| `cluster` | `sentence-transformers`, `scikit-learn` | Local embedding clustering. |
| `mcp` | `mcp>=1.0` | Model Context Protocol server. |
| `api` | `langchain-anthropic>=0.3` | Anthropic LLM usage. |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex AI. |
| `openai` | `openai>=1.0` | OpenAI-compatible LLM/embeddings. |
| `langfuse` | `langfuse>=2.0` | Observability. |
| `llm` | Anthropic + Vertex + Langfuse | Meta-extra for full LLM stack. |

Semantic search (`reasons embed`, `reasons similar`) needs **no extra** — it speaks the OpenAI `/v1/embeddings` protocol over stdlib HTTP so any llama.cpp / OpenAI-compatible endpoint works.

## Entry Points

Two console scripts (`[project.scripts]`):

- `reasons = "reasons.cli:main"` — the CLI, covering all commands in the README table.
- `reasons-mcp = "reasons.mcp_server:main"` — launches the MCP server exposing the belief network as tools.

Common invocation patterns from the README:

```bash
pip install ftl-reasons             # standard
uv tool install ftl-reasons         # uv-managed
uvx ftl-reasons <command>           # ephemeral

reasons init                        # bootstrap reasons.db
reasons status                      # inspect
reasons-mcp                          # MCP server
```

## Configuration

- **Database location.** Default `./reasons.db`; overridable presumably via env var (not documented in README but referenced in `storage.py`).
- **Embeddings.** `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` env vars, plus CLI flags `--url`, `--model`, `--batch-size`, `--query-prefix`, `--visible-to`.
- **LLM providers.** Selected by which extra is installed and by the `--provider` / route in `llm.py` (Anthropic, Vertex, OpenAI are all represented in extras). `REASONS_LLM_*` style envs are the likely convention — worth confirming in `llm.py`.
- **Access tags.** `--visible-to TAG,TAG` filters embedding and search to hide nodes by access tag (see `test_access_tags.py`).
- **Test config.** `[tool.pytest.ini_options]` sets `testpaths = ["tests"]`.

## Module Boundaries

Observable rules:

- **`reasons/` is authoritative, `reasons_lib/` is a mirror.** Entry points resolve to `reasons.*`; `reasons/` contains strictly more modules. New code should not add to `reasons_lib/`.
- **Adapters depend on domain, not vice-versa.** `storage.py`, `pg.py`, `embeddings.py`, `llm.py`, `hf.py`, `pubsub.py`, `mcp_server.py`, `mcp_client.py` are all leaves — `network.py`/`derive.py`/`contradictions.py` never import them. Domain-only deps keep the TMS core installable with zero extras.
- **`cli.py` and `mcp_server.py` are thin front-ends.** Both should compose the same operations out of `network`, `storage`, `verify`, `contradictions`, `derive`. New user-facing functionality belongs in domain modules and is then exposed in both surfaces.
- **`api.py` is the LLM-facing façade** — the module to reuse if a caller wants programmatic access without going through the CLI. `reasons_lib/api.py` mirrors it.
- **Tests live in `tests/` only.** Each `test_*.py` targets one module (for example `test_propose_update.py` ↔ `propose_update.py`), so module names are effectively part of the package's test contract.

## Extension Points

- **New justification type** — extend the `Justification` model in `network.py`, propagate it through `derive.py`, and add a `test_<type>.py` mirroring `test_outlist.py` / `test_defeat_justification.py`.
- **New storage backend** — mirror `pg.py`: implement the same interface as `storage.py` and register the dispatch (see `test_pg_dispatch.py`).
- **New LLM provider** — add a wrapper in `llm.py`, gate it under a new extra in `pyproject.toml`, and extend `api.py`.
- **New export/import format** — model on `export_markdown.py` or `import_beliefs.py`; the `Card` export (`export_card.py`) is the simpler template.
- **New MCP tool** — register in `mcp_server.py`; the schema-shaped tool list is the extension surface for agent callers.
- **New CLI command** — add a `subparser` in `cli.py`; the README command table is the de facto public contract.
- **New staleness/quote check** — model after `check_stale.py` / `check_quotes.py`; both follow a well-defined pattern of "walk IN nodes, verify against source, report per-node."

## Known Constraints

- **Binary truth values only.** `IN`/`OUT` is hard-coded; there is no probabilistic or multi-valued truth. Confidence and evidence are expressed through justification structure, not truth values.
- **SQLite is the primary store, and `reasons.db` is committed.** Concurrency is limited to SQLite's write locking for the default backend; true concurrent multi-writer use requires the `pg` extra. `pubsub.py` mitigates this for read-mostly workloads but is not a distributed lock.
- **Platform-agnostic Python 3.10+.** No platform-specific paths or native build steps in the core.
- **Optional features degrade silently if extras are missing** — e.g., `reasons cluster` requires `sentence-transformers`; `reasons embed` requires an endpoint. The README documents these surfaces as separate commands rather than auto-detecting.
- **Semantic similarity is explicitly not authoritative.** The README states similarity is "a hint for a reader … no ground to merge, retract or justify a belief." Design intent: readers (or the network's own justifications/nogoods) make the decision — not the embedding score.
- **The `reasons_lib/` mirror is a maintenance hazard.** Any change to `reasons/` that also needs to be in `reasons_lib/` must be replicated by hand until the legacy package is retired (see Topics to Explore).

## Topics to Explore

- [file] `reasons/storage.py` — The SQLite schema and persistence contract; every state transition flows through this module.
- [function] `reasons/contradictions.py:backtrack` — The dependency-directed backtracking algorithm that picks the minimal premise to retract on a nogood.
- [file] `reasons_lib/__init__.py` (and the whole `reasons_lib/` tree) — Confirm whether this package is legacy or an intentional alias, and how it is kept in sync with `reasons/`.
- [function] `reasons/mcp_server.py:main` — How the belief network is exposed as MCP tools and where the tool schema lives.
- [general] `non-monotonic-reasoning-outlist` — How the outlist mechanism is implemented and how it interacts with dependency-directed backtracking.

## Beliefs

- `dependencies-empty-by-default` — `pyproject.toml` declares `dependencies = []`; every external capability (Postgres, MCP, LLM providers, embeddings) is an optional extra.
- `reasons-package-is-authoritative` — `[project.scripts]` resolves both entry points to `reasons.*`, and `reasons/` contains `check_quotes.py` and `merkle.py` that `reasons_lib/` lacks.
- `sqlite-is-default-storage` — `reasons.db` is shipped in the tree and `storage.py` is the SQLite adapter; Postgres requires the `pg` extra and `pg.py`.
- `truth-values-are-binary` — README states nodes hold `IN` or `OUT`; there is no probabilistic or multi-valued truth model.
- `embedding-endpoint-is-openai-compatible` — `reasons embed` and `reasons similar` speak `POST {url}/v1/embeddings` over stdlib HTTP and require no extra beyond `REASONS_EMBED_URL`/`REASONS_EMBED_MODEL`.
