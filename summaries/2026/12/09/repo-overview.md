---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Repo Overview

# ftl-reasons — Repository Overview

## 1. Purpose

`ftl-reasons` is a Python implementation of John Doyle's (1979) **Truth Maintenance System** (TMS). It models an agent's or analyst's belief set as a directed dependency graph where every node is either a **premise** (asserted by hand) or **derived** (justified by other nodes). The system answers three primitives:

- **Retraction cascade** — when a premise is retracted, every dependent belief whose justifications are no longer valid automatically goes OUT.
- **Restoration** — asserting a premise back IN recomputes dependents without re-derivation.
- **Dependency-directed backtracking** — a **nogood** (a set of mutually-inconsistent nodes) fires a diagnostic pass that walks the justification graph backwards to retract the *minimal, responsible premise* rather than an arbitrary node.

Beyond pure TMS, it supports **non-monotonic reasoning** (outlists — "believe X unless Y"), **dialectical argumentation** (`challenge` / `defend`), **source staleness and quote verification** (beliefs can be pinned to file/line ranges and checked for drift), **semantic search via embeddings**, **beliefs.md import/export**, and an **MCP server** (`reasons-mcp`) so agents can drive it over the Model Context Protocol.

The project is a working application *and* a durable substrate: it exposes a number of "review/report/propose-update" flows that let multiple agents reason over the same belief network.

## 2. Architecture

The codebase is deliberately **dependency-light** — `pyproject.toml` declares `dependencies = []`. Everything heavier (Postgres, embeddings, LLM, MCP) is an **optional extra**. The core is Python 3.10+ stdlib plus SQLite via `sqlite3`.

Conceptually the code splits into six layers:

| Layer | Modules |
|---|---|
| **Storage** | `storage.py` (SQLite), `pg.py` (Postgres optional) |
| **Graph / propagation** | `network.py`, `derive.py`, `contradictions.py`, `repair.py`, `repair_premises.py` |
| **Reasoning** | `verify.py`, `ask.py`, `propose_update.py`, `review*.py`, `report_*.py` |
| **Search & semantics** | `embeddings.py`, `cluster.py`, `hf.py`, `compact.py`, `lookup` (via `cli.py`) |
| **Source integrity** | `check_stale.py`, `check_quotes.py`, `merkle.py` |
| **I/O & integrations** | `import_beliefs.py`, `import_agent.py`, `export_card.py`, `export_markdown.py`, `build_wiki.py`, `llm.py`, `pubsub.py`, `mcp_client.py`, `mcp_server.py`, `mind_service.py` |
| **Surface** | `cli.py` (argparse-style commands), `api.py` (programmatic facade), `metadata.py` |

The **design pattern** is a domain-model layer (`network.py`) sitting on a repository layer (`storage.py`) with an imperative façade (`api.py` + `cli.py`). Propagation is implemented as graph traversal in `network.py`, not as a reactive process — every state change is a synchronous recompute pass scoped to potentially-affected nodes.

### The `reasons` vs `reasons_lib` duplication

Both packages are declared in `[tool.setuptools] packages`. They share almost every module name, but:

- `reasons/` **has** `check_quotes.py` and `merkle.py`; `reasons_lib/` does **not**.
- `reasons/` is what the entry points reference (`reasons.cli:main`, `reasons.mcp_server:main`).
- `tests/` exercises modules under the `reasons.*` namespace (e.g., `test_check_quotes.py`, `test_merkle.py`).

So `reasons` is the live package and `reasons_lib` is a parallel/frozen copy kept for compatibility or for a separate downstream distribution. Any change to shared behavior generally needs to land in both — a **known impedance mismatch** to watch for.

## 3. Key Components

### `reasons/network.py` — the graph kernel
Holds the in-memory representation of nodes and justifications. Implements the IN/OUT truth-value fixpoint, the retraction cascade, and the restoration pass. Every CLI command that mutates truth values funnels through this module (usually via `storage.py` first).

### `reasons/storage.py` — persistence and truth-value storage
SQLite schema (`reasons.db`), nodes, justifications, nogoods, propagation log, metadata, embeddings. Public API (`init`, `load`, `save`, `log_event`, etc.) is what `cli.py` calls. `pg.py` provides a Postgres-compatible backend that mirrors the same surface; `test_pg_dispatch.py` verifies the dispatch rule (likely a `REASONS_PG_URL` env var or similar gate).

### `reasons/contradictions.py` — nogood detection
Owns `nogood-001`, `nogood-002`, ... IDs. When `reasons nogood A B ...` is invoked, this module records the conflicting set and then calls into the backtracking routine to find the premise whose retraction removes the contradiction with minimal collateral damage.

### `reasons/derive.py` — derived-node materialization
Implements `--sl` (support list — all antecedents IN), `--cp` (conditional proof / assumption-consistency), and `--unless` (outlist — non-monotonic). It's the augmenter that turns *justifications* into *truth values*.

### `reasons/repair.py` / `reasons/repair_premises.py`
"Repair" flows: given a broken set of beliefs (e.g., after import of a contradicted registry or after `propose_update`), propose minimal revisions to restore consistency. These are the higher-level reasoning operations on top of the raw TMS cascade.

### `reasons/compact.py`
Token-budgeted summarization of the belief network (`reasons compact --budget 500`). Used to inject an organizational summary into an LLM context window. Truncates and prioritizes by justification depth.

### `reasons/verify.py` and `reasons/check_stale.py`
`verify.py` is the invariant checker (are all IN nodes supported by at least one valid justification? are dependents integrity-clean?). `check_stale.py` rehashes source files (SHA-256 by default, per README) and flags IN nodes whose `(source, hash)` pairs changed. `merkle.py` provides Merkle-tree hashing over the belief state — the compact hash used for cross-agent sync (`mind_service.py`) and change detection.

### `reasons/check_quotes.py`
Parses quoted spans (`«…»`, `”…”`) inside belief text and confirms each quote literally appears in the source file. This is a *fact-checking* layer on top of the belief graph.

### `reasons/mcp_server.py` and `reasons/mcp_client.py`
The MCP server exposes the reasoning primitives (add, retract, ask, trace, propose_update, etc.) as MCP tools. `mcp_client.py` is the counterpart used when this process is a *consumer* of another agent's mind. `mind_service.py` appears to be the conceptual wrapper around "an agent's mind as a Reasons instance."

### `reasons/llm.py`, `reasons/api.py`
`api.py` is the public programmatic façade; `llm.py` abstracts over Anthropic/Vertex/OpenAI (all optional extras) and Langfuse. `llm.py` is only imported when an LLM-backed feature (review, propose_update, summarize) runs.

### `reasons/import_beliefs.py`, `reasons/export_markdown.py`, `reasons/build_wiki.py`
Round-trip formats:
- `import_beliefs.py` reads a `beliefs.md` dialect (auto-detects `nogoods.md`).
- `export_markdown.py` emits the same dialect.
- `build_wiki.py` produces a documentation-site-like rendering of the belief network.

### `reasons/cluster.py` / `reasons/embeddings.py` / `reasons/hf.py`
`embeddings.py` talks to any OpenAI-compatible `/v1/embeddings` endpoint and stores per-node vectors keyed by `(model, text_hash)` in SQLite. `cluster.py` (extra `cluster`) uses sentence-transformers + scikit-learn. `hf.py` (Hugging Face) imports/exports belief networks as datasets.

### `reasons/pubsub.py`
Pub/sub hooks for network mutations (used by `mind_service` / MCP streaming).

### `reasons/metadata.py`
Node-level metadata (access tags, source type, pinned lines, visibility scopes). Backs `reasons pin-lines`, `--visible-to`, and the `--show-out` filtering you see in the CLI table.

## 4. Data Flow

```
                             ┌──────────────────────────┐
                             │  CLI (cli.py) / MCP     │
                             │  (mcp_server.py)         │
                             └────────────┬─────────────┘
                                          │
                                          ▼
                             ┌──────────────────────────┐
                             │  api.py (public façade)  │
                             └────────────┬─────────────┘
                                          │
                ┌─────────────────────────┼─────────────────────────┐
                ▼                         ▼                         ▼
       ┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
       │ mutating ops    │      │  reasoning ops  │      │  I/O ops        │
       │ network.py      │      │ verify / ask    │      │ import / export │
       │ contradictions  │      │ compact / trace │      │ build_wiki      │
       │ derive / repair │      │ propose_update  │      │ check_* / merkle│
       └────────┬────────┘      └────────┬────────┘      └────────┬────────┘
                │                         │                         │
                └─────────────────────────┼─────────────────────────┘
                                          ▼
                             ┌──────────────────────────┐
                             │  storage.py (SQLite)     │
                             │  pg.py     (Postgres)    │
                             └──────────────────────────┘
                                          │
                                          ▼
                             ┌──────────────────────────┐
                             │  reasons.db (on disk)    │
                             └──────────────────────────┘
```

Inputs:
- CLI commands (`reasons add`, `reasons retract`, …) or MCP tool calls.
- `beliefs.md` / `nogoods.md` files (`import_beliefs.py`).
- Source files referenced by `--source` on premise adds (used by `check_stale`, `check_quotes`, `pin-lines`).
- An embedding endpoint (`REASONS_EMBED_URL` / `REASONS_EMBED_MODEL`).

Transformations:
- Node + justification records → truth values (`network.py`).
- Whis is-believed set → cascaded retraction/restoration.
- Nogood → backtracking → responsible premise ↔ retraction.
- Embedding vector → cosine similarity ranking (`compact` also consumes the graph, not vectors).

Outputs:
- `reasons.db` (local persistence).
- JSON (`reasons export`), `beliefs.md` (`reasons export-markdown`), wiki tree (`build_wiki.py`).
- Audit log (`reasons log`), compact summary, trace output, explain trees.
- `.db` backups / Postgres tables for multi-agent deployments.

There is no background worker: every cascade and restoration is **synchronous, single-process**. This is a *deterministic* engine per node-network write.

## 5. Dependencies

Core: **none** — only stdlib (Python 3.10+, `sqlite3` bundled with CPython). This is an explicit design choice: the TMS should be embeddable in any environment without pulling heavy transitive dependencies.

Optional extras in `pyproject.toml`:

| Extra | Adds | Rationale |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | test harness (CI in `.github/workflows/tests.yml`) |
| `pg` | `psycopg[binary]>=3.1` | Postgres backend for multi-agent / server deployments |
| `cluster` | `sentence-transformers`, `scikit-learn` | local embedding + clustering for offline semantic search |
| `mcp` | `mcp>=1.0` | MCP server tools |
| `api` | `langchain-anthropic>=0.3` | Anthropic LLM for `review` / `propose_update` |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex LLM |
| `langfuse` | `langfuse>=2.0` | LLM tracing / observability |
| `openai` | `openai>=1.0` | OpenAI-compatible endpoints (also embed endpoint) |
| `llm` | `langchain-anthropic`, `langchain-google-vertexai`, `langfuse` | convenience meta-extra |

Semantic search via `reasons similar` deliberately does **not** require `cluster` or `openai` — it hits any OpenAI-compatible `/v1/embeddings` URL with plain `urllib`-style HTTP. `hf.py` is thin.

## 6. Entry Points

Two console scripts:

- **`reasons`** → `reasons.cli:main` — the daily driver. Every command in the README's "Commands" table lives here. `cli.py` parses argv, dispatches to `storage.py` / `network.py` / feature modules, and prints.
- **`reasons-mcp`** → `reasons.mcp_server:main` — starts an MCP server (stdio or socket, depending on the `mcp` extra's transport) exposing the same primitives as tools. Agents (Claude, etc.) use this to drive the belief network.

Both are installed via `pip install ftl-reasons` or run via `uvx ftl-reasons <command>`.

`python -m reasons.cli` also works if you run inside a checkout.

## 7. Configuration

Configuration is **environment- and file-based**, not a config file:

- `reasons.db` at cwd — the SQLite database. `reasons init` creates it.
- `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` — semantic-search endpoint.
- `--model` on `reasons embed` — per-model embeddings namespacing.
- `--url` on `reasons embed` — override endpoint.
- `--visible-to` and `--status` — access/scope filters honored by embed, character, check-quotes, etc.
- `REASONS_PG_URL` (inferred from `pg.py` and `test_pg_dispatch.py`) — switch to Postgres.
- `pyproject.toml` `[tool.pytest.ini_options] testpaths = ["tests"]` — pytest scoping.
- `.github/workflows/tests.yml` — CI invokes `uv run --extra test pytest`.

Programmatic callers use `api.py` and pass state; runtime config is largely **passed as function args** rather than read from globals. The one exception is staleness/hash state, which persists inside the DB (source string + hash bytes) so processes are stateless between invocations.

## 8. Module Boundaries

Since there's no enforced linter boundary (no import-linter config in the repo), the invariants are **convention**:

- `cli.py` may import *any* feature module but should not be imported by them (avoids circularity — CLI is a leaf).
- `network.py` is the graph kernel; it must not import integration modules (`mcp_*`, `llm.py`, `hf.py`, `cluster.py`, `embeddings.py`) — otherwise the zero-dependency guarantee breaks.
- `storage.py` must not import `network.py`. It is persistence-only; serialization knows about node shapes but not about the truth-value algorithm.
- `pg.py` mirrors `storage.py`'s API exactly and must not be imported by `storage.py` (dispatch is a wrapper at the call site, likely in `api.py` or `cli.py`).
- `import_*.py` and `export_*.py` must not depend on each other; both may import `network.py` and `storage.py` but should not require external extras.
- `mcp_server.py`, `llm.py`, `cluster.py`, `embeddings.py`, `pg.py` are all guarded by optional imports (try/except ImportError with a helpful message).
- `reasons_lib/*` mirrors `reasons/*` — new modules should be added to `reasons/` first, and duplicated into `reasons_lib/` only if the frozen variant is still supported.

The intent is: **core set of modules is free of third-party dependencies; anything with a heavy dep is a lazily-imported edge**.

## 9. Extension Points

- **A new CLI command** → add a subparser in `reasons/cli.py`, implement the body in a new module `reasons/<name>.py`, add a test in `tests/test_<name>.py`, mirror in `reasons_lib/`.
- **A new justification type** (e.g. `--pr` for probabilistic) → extend `derive.py` and the parser in `storage.py`; the slope through `network.py` (truth-value fixpoint) and `verify.py` (invariant checker) is the hard part.
- **A new storage backend** (e.g. DuckDB, MySQL) → create `reasons/duckdb.py` mirroring `pg.py`'s surface and add a dispatch point where the current backend is chosen (look for `REASONS_PG_URL` handling in `storage.py` or `api.py`).
- **A new import format** → `reasons/import_<fmt>.py` following `import_beliefs.py`'s shape; register in `cli.py`.
- **A new reasoning routine** (e.g. `contradiction-relax`) → `reasons/repair*.py` is the pattern; register in `cli.py` and `api.py`.
- **A new MCP tool** → add to `reasons/mcp_server.py`'s tool registry; the target should be a stable `api.py` function.
- **A new LLM backend** → `llm.py` is a thin shim; the extra module is only imported when the feature is used.

## 10. Known Constraints

- **Concurrency** — SQLite backend is single-writer. Concurrent invocations from two processes can race on propagation; there is no advisory lock beyond what SQLite's default does. Postgres backend fixes this for production.
- **Platform** — Python 3.10+; SQLite required (bundled with CPython, so effectively any OS); Postgres requires `psycopg[binary]` (wheels exist for macOS/Linux/Windows). Binary / non-UTF-8 source files are checked whole by `check_stale` (documented limitation).
- **Deployment** — no daemon; must be driven by a process per command unless you run the MCP server. This is intentional (each invocation is a transactional recompute).
- **State and determinism** — the truth-value fixpoint is deterministic given a node graph and a set of seed justifications, so `reasons export` is reproducible modulo log entries.
- **The `reasons_lib` clone** — because it lacks `check_quotes.py` and `merkle.py`, features are **parallel-evolvable** between the two packages. Any fix to shared logic must be applied twice; the test suite only exercises `reasons.*`, so drift may not be caught automatically.
- **Embeddings must be idempotent** — README explicitly warns that some local llama.cpp builds returned altered vectors for batched inputs. `reasons embed` defaults to one-text-per-request; `--batch-size > 1` performs a self-check and stops on mismatch. Model upgrades that change dimension under the same name are a hard error.
- **Zero-dependency core** — the minimal `install_requires` means `import reasons` on a bare Python should succeed; adding a top-level import of a heavy library will break the portable deployment story.
- **Test count** — the README advertises ~2,149 tests; the naming (e.g. `test_check_stale_issue25.py`) shows the project uses the issue tracker as an architectural-index of its own regression surface.

## Topics to Explore

- [file] `reasons/network.py` — Where the truth-value fixpoint, retraction cascade, and restoration pass live; the semantic heart of the project.
- [file] `reasons/contradictions.py` — Implements `nogood` handling and dependency-directed backtracking to find the minimal-responsible premise.
- [file] `reasons/storage.py` — The SQLite schema and the repository façade; everything the CLI touches passes through here, and it shows the split between node/justification/nogood tables.
- [function] `reasons/cli.py:main` — The single dispatch point for every subcommand; useful to see the tool surface as a table.
- [general] `reasons-vs-reasons_lib-drift` — Why two nearly-identical packages exist, how they diverge (`check_quotes.py`, `merkle.py`), and what breaks if only one is updated.

## Beliefs

- `ftl-reasons-has-zero-core-dependencies` — `pyproject.toml` declares `dependencies = []`; every non-stdlib package (LangChain, psycopg, sentence-transformers, mcp) is an optional extra.
- `sqlite-is-default-storage-postgres-is-optional` — `storage.py` targets SQLite (`reasons.db`); `pg.py` and the `pg` extra add a Postgres backend selectable at runtime.
- `reasons-package-has-merkle-and-check-quotes` — `reasons/merkle.py` and `reasons/check_quotes.py` exist only in the `reasons/` package, not in `reasons_lib/`.
- `reasons-lib-mirrors-reasons-except-merkle-and-check-quotes` — `reasons_lib/` duplicates nearly every module in `reasons/` except `merkle.py` and `check_quotes.py`, and `pyproject.toml` ships both.
- `cli-and-mcp-server-are-the-two-entry-points` — `[project.scripts]` defines `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- `truth-values-are-recomputed-synchronously` — Every `add`/`retract`/`assert`/`nogood` command completes the cascade/restoration pass in-process before returning; there is no background worker.
- `beliefs-md-is-bidirectional-transport` — `import_beliefs.py` (with auto-detected `nogoods.md`) and `export_markdown.py` implement the same `beliefs.md` dialect, making it the round-trip human-readable format.
- `merkle-hashing-enables-agent-sync` — `merkle.py` provides hash-committed state used by `mind_service.py` and `mcp_client.py` to compare/sync belief networks between processes.
- `check-quotes-exits-nonzero-on-missing-quote` — Per the README, `reasons check-quotes` exits 1 when a quoted span in belief text is not found in its source file.
- `embeddings-are-stored-per-model-and-text-hash` — `embeddings.py` persists L2-normalised vectors keyed by `(node, model, text_hash)`; a dimension change under the same model name is a hard error.
