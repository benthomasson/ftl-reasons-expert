---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Repo Overview

# ftl-reasons — Repository Overview

## 1. Purpose

`ftl-reasons` is a non-monotonic **Truth Maintenance System** (TMS), following Doyle (1979). It maintains a dependency graph of **beliefs** (nodes) whose truth values (`IN` / `OUT`) are determined by **justifications** rather than a linear order. Retracting one premise automatically cascades through every dependent justification until the affected subgraph is `OUT`; re-asserting it restores the subgraph **without rederivation** because the validity of each justification is recomputed from first principles against the current state.

Beyond the basic cascade, it implements:

- **SL and CP justifications** — SL: "believed when all antecedents are IN"; CP: conditional-proof-style consistency.
- **Outlists (non-monotonicity)** — "believe X *unless* Y"; a justification is valid when its inlist nodes are IN and its outlist nodes are OUT.
- **Nogoods + dependency-directed backtracking** (`reasons nogood A B`) — on contradiction, the engine traces the justification graph backward to retract the *minimal, responsible premise*, not an arbitrary node.
- **Dialectical argumentation** (`challenge` / `defend`) — beliefs can be formally challenged and then defended.
- **Provenance** — source file + line pins + hashes (`hash-sources`, `pin-lines`, `check-stale`, `check-quotes`), so beliefs can be audited against external files.
- **Interfaces** — a CLI, an MCP server (`reasons-mcp`), and an optional LangChain-backed API surface.

The problem it solves is *belief bookkeeping* in an agent or research setting: you have many interdependent claims with citations, and retracting one requires knowing exactly which downstream conclusions must also fall.

## 2. Architecture

```
           ┌───────────────────────────────────────────────────────┐
 surfaces  │  cli.py     mcp_server.py     api.py     mind_service │
           └───────────────────────────────────────────────────────┘
                                   │
           ┌───────────────────────┴───────────────────────────────┐
 services  │  ask.py  compact.py  build_wiki.py  review*.py         │
           │  import_beliefs.py  export_markdown.py  repair*.py    │
           │  check_stale.py  check_quotes.py  propose_update.py   │
           └───────────────────────────────────────────────────────┘
                                   │
 core      │  network.py  derive.py  contradictions.py  verify.py  │
           │  metadata.py  merkle.py                               │
                                   │
 storage   │  storage.py            pg.py (optional)               │
           └───────────────────────────────────────────────────────┘
```

Three architectural decisions are worth calling out:

**A. Zero-dependency core.** `[project] dependencies = []`. The engine relies entirely on the Python standard library (`sqlite3`, `hashlib`, `json`). Everything that touches a network — LLM providers, MCP SDK, Postgres, sentence-transformers — is an **optional extra** (`pg`, `mcp`, `cluster`, `llm`, `api`, `openai`, `vertex`, `langfuse`). This is deliberate: the belief engine must be installable and runnable in air-gapped environments and cannot fail because an LLM SDK is missing.

**B. Two parallel packages, `reasons/` and `reasons_lib/`.** Both are declared in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, and entry points target `reasons.cli:main` / `reasons.mcp_server:main`. The trees are nearly identical in filename, with `reasons/` having two files that `reasons_lib/` does not: `check_quotes.py` and `merkle.py`. The most plausible reading is a **rename migration in progress** — `reasons` is canonical (per entry points and the `pip install ftl-reasons` docs), and `reasons_lib` is a legacy mirror kept importable for one release cycle. New work should land in `reasons/`. (See "Topics to Explore" — worth verifying whether `reasons_lib/` re-exports `reasons/*` or is a full duplicate.)

**C. Storage is swappable at one point.** `storage.py` handles SQLite (the default, produced by `reasons init`); `pg.py` is a Postgres backend for multi-user deployments. Higher layers treat both through one interface. Note the README's caveat that **embeddings are SQLite-only**, which is an explicit boundary keeping vector search out of `pg.py`.

The dominant design pattern is a **write-ahead audit log + derived state**: every retract/assert/nogood operation writes to a propagation log (`reasons log`) and then re-derives truth values from justifications, so the log is ground truth and the `IN`/`OUT` column is a cache. This is what makes `reasons explain ID` able to reconstruct *why* a node is in its current state (`network.py` walks justifications; `derive.py` runs the backward search for nogoods).

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | The TMS engine: nodes, justifications, truth evaluation, retraction cascade, restoration. Everything else is a surface over this. |
| `reasons/storage.py` | SQLite persistence: node rows, justification rows, nogood rows, propagation log, embedding vectors, pin hashes. |
| `reasons/pg.py` | Optional Postgres replacement for `storage.py`. |
| `reasons/derive.py` | Dependency-directed backtracking. Given a nogood and a target, walks the justification graph backward to pick the premise to retract. Also the entry for `reasons trace`. |
| `reasons/contradictions.py` | Nogood detection/registration, invoked by `reasons nogood`. |
| `reasons/verify.py` | Invariant checks over the stored graph (dangling dependents, integrity between justifications and nodes). |
| `reasons/metadata.py` | Per-node metadata: source paths, line pins, access tags, `--unless` outlists, `--visible-to`. |
| `reasons/merkle.py` | Hash tree of node state; underlies tamper-evident provenance and content-addressed source pinning. (Present only in `reasons/`, not `reasons_lib/`.) |
| `reasons/check_stale.py` | Walks `IN` nodes, hashes their pinned source ranges (or whole file when unpinned), reports `STALE` / `MOVED`. `--git` and `--upgrade-hashes` handle historically pinned nodes. |
| `reasons/check_quotes.py` | Verifies `«…»`, `”…”`, `”…”` quotations in belief text appear in the pinned source. (Present only in `reasons/`.) |
| `reasons/hf.py` | Bootstrap a database from a HuggingFace-hosted beliefs corpus. |
| `reasons/import_beliefs.py` | Parses `beliefs.md` (+ auto-detected `nogoods.md`) into nodes/justifications. |
| `reasons/import_agent.py` | Import from agent-produced belief dumps (see `test_sync_agent.py`, `test_import_agent.py`). |
| `reasons/export_markdown.py`, `export_card.py` | Emit `beliefs.md`-compatible markdown or single-node cards. |
| `reasons/compact.py` | Token-budgeted summary (used for context injection into an LLM). |
| `reasons/build_wiki.py` | Render the network as a wiki-style document. |
| `reasons/embeddings.py` | Stores vectors from any OpenAI-compatible `/v1/embeddings` endpoint, one text per request by default to guard against batched-vector drift (documented in README). |
| `reasons/cluster.py` | Optional sentence-transformers clustering of similar nodes. |
| `reasons/llm.py`, `reasons/ask.py` | LLM client abstraction (via LangChain: Anthropic, Vertex, Langfuse) and a grounded Q&A layer over the network. |
| `reasons/api.py` | LangChain-tool-friendly surface (`langchain-anthropic` extra). |
| `reasons/mind_service.py` | High-level façade combining storage + network + LLM for hosted use. |
| `reasons/mcp_server.py`, `mcp_client.py` | MCP server exposing the network to other agents; client for consuming remote networks. |
| `reasons/pubsub.py` | Event fan-out over mutating operations. |
| `reasons/repair.py`, `repair_premises.py`, `review*.py`, `propose_update.py`, `report_*.py` | Higher-order workflows: propose a change, review justifications/premises, repair a broken premise, produce a report. These read the network but do not own propagation logic. |
| `reasons/cli.py` | Argparse dispatch for every `reasons <command>` entry listed in the README. |

## 4. Data Flow

Take `reasons retract source-uses-langgraph` as the canonical path:

1. **Parse** — `cli.py` maps the subcommand to a call (`network.retract(node_id)`).
2. **Load** — `network.py` reads the node and its justification graph from `storage.py` (SQLite or `pg.py`).
3. **Mutate** — set `IN → OUT`. Every justification whose inlist contains this node becomes invalid.
4. **Cascade** — for each dependent, evaluate whether *any* of its justifications still holds; if none, flip it `OUT` and recurse. `network.py` is the only module that does this.
5. **Log** — `storage.py` appends a propagation record; the log is what `reasons log` reads.
6. **Commit** — the `IN`/`OUT` column updates are the *derived* state; if the log and derived state ever disagree, the log is authoritative.

Other paths:

- **`reasons nogood A B`** — `contradictions.py` registers the nogood, then `derive.py` runs backward from `A`/`B` over justification edges to find the minimal premise whose retraction resolves it, and issues that retraction via `network.py`.
- **`reasons check-stale`** — iterates `IN` nodes, resolves each node's source path (from `metadata.py`), reads the file, hashes the pinned byte range (or whole file), compares. Reports and optionally upgrades hashes; **does not mutate the network by default**.
- **`reasons check-quotes`** — parses belief text for sentinel-quoted substrings, resolves each node's source file **once**, then scans for those substrings. Emits `--format json` for CI.
- **`reasons embed` / `similar`** — sends node text to `REASONS_EMBED_URL` (OpenAI-compatible), L2-normalizes, stores per-model in `storage.py`. `similar` reports missing/stale vectors rather than silently mixing models.
- **`reasons import-beliefs beliefs.md`** — parses frontmatter, claims, and each claim's justifications, then feeds them into `network.py`; `nogoods.md` is auto-detected in the same directory.
- **MCP request** — `mcp_server.py` receives an MCP tool call, dispatches to the same `network.py`/`storage.py` operations the CLI uses, returns JSON. There is no separate reasoning path — the CLI and MCP server are equivalent surfaces.

## 5. Dependencies

**Core**: none. All engine functionality uses stdlib (`sqlite3`, `hashlib`, `json`, `argparse`).

**Optional extras** (installed on demand):

| Extra | Pulls in | Used by |
|---|---|---|
| `pg` | `psycopg[binary]>=3.1` | `pg.py` |
| `cluster` | `sentence-transformers`, `scikit-learn` | `cluster.py` |
| `mcp` | `mcp>=1.0` | `mcp_server.py`, `mcp_client.py` |
| `api` | `langchain-anthropic>=0.3` | `api.py` |
| `vertex` | `langchain-google-vertexai>=2.0` | `api.py`/`llm.py` (Vertex backend) |
| `langfuse` | `langfuse>=2.0` | observability wrappers in `llm.py` |
| `openai` | `openai>=1.0` | alternative embedding endpoint |
| `llm` | the union of `api`, `vertex`, `langfuse` | `ask.py`, `mind_service.py` |

The deliberate dependency-minimalism plus opt-in extras is what allows the package to be installed as a CLI tool (`uvx ftl-reasons`) without pulling a ML stack.

Note the subtle asymmetry: **embeddings don't need the `openai` SDK** — `embeddings.py` talks plain HTTP to any OpenAI-compatible endpoint via `urllib`. That's why the README says "No extra dependency is needed."

## 6. Entry Points

Declared in `pyproject.toml [project.scripts]`:

- **`reasons = "reasons.cli:main"`** — primary CLI. Commands (`init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `embed`, `similar`, `lookup`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `pin-lines`, `compact`) all route through `reasons/cli.py`.
- **`reasons-mcp = "reasons.mcp_server:main"`** — Model Context Protocol server. Second class surface: identical semantics to the CLI, exposed to other agents.

`reasons_lib/` has duplicate `cli.py` and `mcp_server.py` but is *not* referenced by any entry point — reinforcing the "canonical tree vs. legacy mirror" reading.

## 7. Configuration

Configuration is intentionally file-/env-based rather than a config file, so that `reasons` runs from any cwd:

- **Database** — relative `reasons.db` in cwd by default; created by `reasons init`. `pg.py` activates a Postgres backend (connection settings via `psycopg` env conventions).
- **Embedding endpoint** — `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` (README emplate). `--query-prefix` for models that require an instruction prefix (`"query: "`). `--batch-size` disabled by default because some llama.cpp servers alter vectors in batched requests — a documented correctness-over-throughput trade-off.
- **Access tags** — `--visible-to TAG,TAG` on `embed`, `check-quotes`, and other read-heavy commands restricts which nodes are traversed.
- **LLM providers** — selected by which `*`-extra is installed (`langchain-anthropic` vs. `langchain-google-vertexai`) and configured through the respective provider's env vars.
- **Per-node** — sources, line pins, and outlists (`--unless`) are stored as per-node metadata in `metadata.py`, not configuration.
- **CI** — `.github/workflows/tests.yml` runs pytest; `check-quotes --format json` and `check-stale` exit non-zero on failure, so they are intended to run in CI as well.

## 8. Module Boundaries

These boundaries are inferred from the tree, but they're consistent across the codebase:

- **`storage.py` is a leaf.** It knows about schema and rows, not about `retract`/`assert` semantics or CLI commands. `pg.py` mirrors its interface. Nothing in storage imports `network.py`.
- **`network.py` depends only on `storage.py` and `metadata.py`.** It's the only module allowed to mutate node truth values; every higher layer calls *into* it, never re-implements cascade logic.
- **`derive.py`, `contradictions.py`, `verify.py` depend on `network.py`.** They orchestrate backtracking / consistency by reading justification graphs; they don't own the graph directly.
- **Surfaces (`cli.py`, `mcp_server.py`, `api.py`, `mind_service.py`) are thin.** They map requests to `network.py` calls and format output. This is why the CLI and MCP server are guaranteed-equivalent: there is one propagation engine behind both.
- **Optional-dependency modules must be importable only when the extra is installed.** `ask.py`, `cluster.py`, `llm.py`, `api.py`, `embeddings.py` (partly), `pg.py`, `mcp_server.py`, `mcp_client.py` all park their heavy imports inside the entry function or behind `try/except ImportError`, which is what makes `reasons init` work on a bare Python.
- **`reasons_lib/` must not be edited except to keep it in sync with `reasons/`,** unless it is actually a re-export shim (see Topics).

The one place this gets fuzzy: `check_stale.py` reads source files and touches `metadata.py`, so it sits between "service" and "core." Keep it not importing `network.py` — its only job is to compute staleness; the caller decides what to retract.

## 9. Extension Points

- **New CLI command** — add a subparser in `reasons/cli.py`, implement the operation in a new `reasons/<name>.py` module, call `network.py`/`storage.py` from it. Mirror in `reasons_lib/` until that tree is dropped.
- **New justification type** — extend the type discriminator in `reasons/network.py` (and the entailed validity rules) and the persistence shape in `reasons/storage.py`. `metadata.py` may need to carry the type-specific payload.
- **New storage backend** — copy `pg.py`'s shape: implement the same methods as `storage.py`, keep everything downstream untouched. Adding vector search to a non-SQLite backend is explicitly out of scope per the README's "SQLite only" caveat.
- **New MCP tool** — add a handler in `reasons/mcp_server.py`; because it dispatches into `network.py`/`storage.py`, no new engine logic is needed.
- **New import format** — a sibling of `reasons/import_beliefs.py` and `reasons/import_agent.py`, feeding parsed claims into `network.py`.
- **New source-verification rule** — `reasons/check_stale.py` and `reasons/check_quotes.py` are the patterns; both read `metadata.py` and filesystem, both exit non-zero on failure so `tests.yml` can gate on them.
- **New embedding provider** — `reasons/embeddings.py` already abstracts the endpoint; the extension point is the wire format (`POST {url}/v1/embeddings`, OpenAI-compatible JSON).
- **New LLM tool** — `reasons/api.py` exposes the network as LangChain tools; `reasons/mind_service.py` is the hosted façade to extend.

## 10. Known Constraints

- **Python 3.10+** (`requires-python = ">=3.10"`).
- **SQLite for embeddings.** Vectors live only in the SQLite backend; `pg.py` doesn't support semantic search. This is a docs-admitted boundary, not a bug.
- **File-system dependency for provenance.** `check-stale`, `check-quotes`, `pin-lines`, `hash-sources` all read source files. For file content hashing, binary or non-UTF-8 files are checked whole (README), and line pins require UTF-8 text.
- **Batched embeddings are unsafe by default.** `embed` sends one text per request unless `--batch-size` is set *and* the batch-vs-single consistency check passes; that's a correctness constraint, not a tuning knob.
- **Model identity is checked.** A model whose vectors change dimension under the same name is treated as an error (both `embed` and `similar`); the operator must re-embed under a different `--model` name. This prevents silent cross-version similarity.
- **Cascade is deterministic over the stored graph.** There is no scheduler, no concurrency primitive in the core, no background propagation worker — the mutation and the cascade happen inside a single command invocation. `pubsub.py` provides event fan-out but does not make the core concurrent; `mind_service.py` is the only place where requests may overlap and where storage-level locking becomes relevant.
- **Postgres is optional.** The core guarantees only SQLite semantics; `pg.py` is opt-in, and feature parity with SQLite depends on the backend.
- **`reasons_lib/` is a compatibility burden.** Shipping two copies of the engine roughly doubles the surface to keep in sync, and `reasons_lib/` is already behind on `check_quotes.py` and `merkle.py`. That's a real constraint on where changes must be duplicated until the old tree is removed.

---

## Topics to Explore

- [file] `reasons/network.py` — The single module that owns truth evaluation and cascade semantics; every other surface is a façade. Reading it first is the fastest path to understanding the whole system.
- [file] `reasons/derive.py` — Where depth-first backward search through the justification graph turns a nogood into a specific premise to retract; the most algorithmically interesting file in the tree.
- [file] `reasons/mcp_server.py` — The second primary interface; comparing it against `reasons/cli.py` reveals how much reasoning lives in the surfaces vs. the engine.
- [file] `reasons_lib/cli.py` — Diff against `reasons/cli.py` to determine whether `reasons_lib/` is a re-export shim or a full duplicate; that decision drives every future change.
- [general] `justification-outlist-semantics` — How non-monotonic "believe X unless Y" is encoded in storage, evaluated in `network.py`, and surfaced by `--unless` and `reasons status`.

## Beliefs

- `reasons-and-reasons-lib-are-parallel-package-trees` — `pyproject.toml` declares both `reasons` and `reasons_lib` as installed packages; `reasons/` contains additional modules `check_quotes.py` and `merkle.py` that `reasons_lib/` lacks.
- `reasons-requires-no-core-runtime-dependencies` — `[project] dependencies = []`; the engine relies on stdlib (`sqlite3`, `hashlib`, `json`, `argparse`) and all external integrations are opt-in extras.
- `reasons-defaults-to-sqlite-storage` — `reasons init` creates `reasons.db` in cwd, and `pg.py` is only activated when the optional `psycopg` extra is installed.
- `reasons-embeddings-are-sqlite-only` — The README explicitly states that embedding vectors are stored "SQLite only," so `pg.py` does not support `reasons similar`.
- `reasons-exposes-two-entry-points` — `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`; both dispatch into the same core `network.py`/`storage.py` operations.
