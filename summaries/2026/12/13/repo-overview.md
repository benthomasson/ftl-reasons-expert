---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Repo Overview

# Repository Overview: `ftl-reasons` (Reasons)

A stdlib-first implementation of **Doyle's (1979) Truth Maintenance System**, packaged both as a CLI (`reasons`) and an MCP server (`reasons-mcp`), with optional layers for LLM-assisted reasoning, embeddings-based semantic search, source-file staleness checking, and Postgres persistence.

---

## 1. Purpose

The project solves a specific class of problem: **maintaining a consistent set of believed propositions as evidence changes**.

You register beliefs as **nodes** (`premise` if believed outright, `derived` if held because of justifications). Justifications reference other nodes. When a premise is retracted, the engine propagates the change through the dependency graph — retracting everything whose justifications become invalid, and restoring everything whose justifications become valid again — without recomputing from scratch.

On top of that core, the repo layers:

- **Nogoods** (recorded contradictions) + **dependency-directed backtracking** to retract the *minimal* responsible premise rather than an arbitrary downstream node.
- **Outlists** (`--unless Y`) for non-monotonic reasoning, and a **challenge/defend** dialectical protocol implemented via outlists.
- **Source-integrity checks** (`check-stale`, `check-quotes`, `pin-lines`) so that premises pinned to source code lines are automatically flagged when the file changes.
- **Semantic search** via an OpenAI-compatible embedding endpoint (no required dependency — plain HTTP).
- **LLM-assisted workflows** (`ask`, `import-agent`, `review*`, `propose-update`) shipped as optional extras so the core stays pure-Python.

The selling proposition is that **beliefs are argued, not asserted** — every belief carries its justifications, and every retraction is explainable via `reasons explain` / `reasons trace`.

---

## 2. Architecture

Layered, with the core engine deliberately dependency-free:

```
┌─────────────────────────────────────────────────────────────┐
│  Entry points: cli.py (reasons) · mcp_server.py (reasons-mcp)│
├─────────────────────────────────────────────────────────────┤
│  Command modules (thin, per-verb):                          │
│    import_beliefs · check_stale · check_quotes · embed ·    │
│    similar · export_markdown · compact · trace · challenge  │
├─────────────────────────────────────────────────────────────┤
│  Reasoning / analysis layer:                                │
│    derive · verify · contradictions · repair · review ·     │
│    cluster · merkle · propose_update · ask                  │
├─────────────────────────────────────────────────────────────┤
│  Persistence + graph:                                       │
│    storage (SQLite) · pg (Postgres) · network (graph) ·     │
│    metadata (per-node attributes)                           │
├─────────────────────────────────────────────────────────────┤
│  External adapters (all optional):                          │
│    llm · mcp_client · hf · embeddings · pubsub · mind_service│
└─────────────────────────────────────────────────────────────┘
```

**Design patterns in play:**

- **Single-writer persistence through one module.** Both `storage.py` and `pg.py` present the same conceptual node/justification API; the CLI never talks to SQLite directly.
- **Command-dispatched CLI.** Each `reasons <verb>` maps to a function in a same-named module (e.g., `reasons check-stale` → `reasons/check_stale.py`). This keeps the CLI tiny and each verb independently testable.
- **Progressive enhancement via extras.** `pyproject.toml` declares no required dependencies — every capability that needs `psycopg`, `sentence-transformers`, `mcp`, `langchain-*`, `langfuse`, or `openai` sits behind an optional extra. The core engine runs on the Python 3.10 stdlib alone.
- **Dual package (`reasons` + `reasons_lib`)** — both are listed in `[tool.setuptools] packages`. This appears to be a compatibility/alias strategy (older import path vs. new one); treat it as an architectural invariant to verify, not assume (see *Topics to Explore*).

---

## 3. Key Components

### Core engine / reasoning
| Module | Responsibility |
|---|---|
| `storage.py` | SQLite-backed node/justification/nogood store; source of truth for the CLI. |
| `pg.py` | Postgres backend (`pg` extra); same conceptual API, used when `psycopg` is installed. |
| `network.py` | In-memory graph operations over stored nodes (dependents, ancestors, propagation traversal). |
| `derive.py` | Recomputes truth values from justifications; handles the retraction cascade and restoration. |
| `verify.py` | Utilities to check that a belief's justification still holds. |
| `contradictions.py` | Detects contradictions beyond explicitly recorded nogoods. |
| `metadata.py` | Per-node attributes: source path, source hash, pinned lines, labels, access tags. |
| `merkle.py` | Merkle-style state hashing — likely used for sync/diffing between stores. |

### Persistence & staging
| Module | Responsibility |
|---|---|
| `storage.py` / `pg.py` | Durable storage (see above). |
| `export_markdown.py`, `export_card.py`, `build_wiki.py` | Serialisation of the belief graph as Markdown / single-belief cards / a wiki. |
| `import_beliefs.py`, `import_agent.py` | Import from a `beliefs.md`-style registry or an agent-observed state. |
| `compact.py` | Token-budgeted summary intended for context injection into an LLM prompt. |

### Reasoning extensions (post-core)
| Module | Responsibility |
|---|---|
| `repair.py` / `repair_premises.py` | Proposes fixes for stale or broken premises. |
| `review.py` / `review_justifications.py` / `review_premises.py` | LLM-assisted audits of the graph. |
| `propose_update.py` | Structured update proposals to the belief network. |
| `check_stale.py`, `check_quotes.py` | Source-integrity checks tied to `metadata.py` (pin lines, hashes, quote extraction). |
| `cluster.py` | Groups semantically related nodes (uses `sentence-transformers` for the `cluster` extra). |

### Integrations / infrastructure
| Module | Responsibility |
|---|---|
| `cli.py` | Argument parser + dispatch; subcommand registration. |
| `api.py` | Programmatic façade (string-based command execution, JSON-shaped results). |
| `ask.py` | Natural-language query interface (over `llm.py`). |
| `llm.py` | Provider abstraction (Anthropic, Vertex, OpenAI, Langfuse tracing). |
| `embeddings.py` | OpenAI-compatible embeddings client; L2-normalisation, dimension-validation, batch-vs-single consistency check. |
| `mcp_server.py` / `mcp_client.py` | MCP stdio entry point and client for the belief network. |
| `hf.py` | HuggingFace Hub integration for import/export. |
| `pubsub.py`, `mind_service.py` | Long-running service hooks / eventing. |

### Tests
`tests/` contains ~75 focused test files (`test_derive.py`, `test_contradictions.py`, `test_check_stale_pinned_lines.py`, `test_nogood_id.py`, `test_outlist.py`, `test_dialectical.py`, …), each targeting a narrow behavior. Total claimed in README: **2,149 tests**. `tests/conftest.py` provides shared fixtures (DB init, sample networks).

---

## 4. Data Flow

A canonical write path (`reasons retract source-uses-langgraph`):

```
argv ──► cli.main ──► cli._cmd_retract ──► storage.retract(id)
                                              │
                                              ▼
                                    derive.recompute(affected set)
                                       ├─ update node.N_IN_OUT
                                       ├─ walk dependents whose justifications
                                       │   became invalid → retract recursively
                                       └─ mark siblings whose justifications
                                           became valid → restore recursively
                                              │
                                              ▼
                          storage.append_log(propagation events)
                                              │
                                              ▼
                          stdout: "Retracted: a, b, c"
```

Other flows:

- **Assertion** (`assert`, `defend`, `propagate`) reuses the same `derive` walk in the forward direction (restoration cascade).
- **`nogood A B`** writes a contradicted-set row, then `contradictions.py` identifies the responsible premise and calls `storage.retract` on it (dependency-directed backtracking).
- **`check-stale`** reads `metadata.source`/`source_hash`/`pinned_lines`, re-hashes the file, compares, and reports `fresh` / `STALE` / `MOVED` without mutating the node.
- **`check-quotes`** extracts «…» / “…“ quotations from belief text, searches the source files, and exits 1 on a miss.
- **`embed`** iterates nodes with missing/stale vectors, POSTs text to `{REASONS_EMBED_URL}/v1/embeddings`, L2-normalises, and stores `(node_id, model, vector, text_hash)`.
- **`similar QUERY`** embeds the query, ranks by cosine similarity against stored vectors, and reports stale/missing nodes separately.
- **`import-beliefs FILE`** parses Markdown, builds the dependency graph, assigns IDs, and replays `nogood` records from a sibling `nogoods.md` if present.

Output channels: human-readable CLI text (most commands), JSON (`export`, `check-quotes --format json`), and Markdown (`export-markdown`, `build_wiki`).

---

## 5. Dependencies

**Required: none.** This is a first-class design constraint — the core module set (`storage`, `derive`, `verify`, `network`, `contradictions`, `merkle`, `metadata`, `cli`) is pure Python 3.10+ standard library. That's why `pyproject.toml`'s `[project] dependencies = []`.

**Optional extras** (each pulled in only by the modules that need it):

| Extra | Package(s) | Used by |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite |
| `pg` | `psycopg[binary]>=3.1` | `pg.py` |
| `cluster` | `sentence-transformers`, `scikit-learn` | `cluster.py` |
| `mcp` | `mcp>=1.0` | `mcp_server.py`, `mcp_client.py` |
| `api` | `langchain-anthropic` | `llm.py` (Anthropic backend) |
| `vertex` | `langchain-google-vertexai` | `llm.py` (Vertex backend) |
| `langfuse` | `langfuse>=2.0` | `llm.py` (tracing) |
| `openai` | `openai>=1.0` | possibly `embeddings.py` |
| `llm` | anthropic + vertex + langfuse | convenience meta-extra |

**Notable non-dependency choice:** `embeddings.py` uses plain HTTP (`urllib`) against an OpenAI-compatible endpoint rather than `openai`'s SDK, so embeddings work with **no extra installed at all** — a deliberate decoupling.

---

## 6. Entry Points

Declared in `pyproject.toml`:

```toml
[project.scripts]
reasons      = "reasons.cli:main"
reasons-mcp  = "reasons.mcp_server:main"
```

- **`reasons <verb> …`** — the primary CLI. All verbs enumerated in the README's command table (`init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `embed`, `similar`, `lookup`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `pin-lines`, `compact`).
- **`reasons-mcp`** — an MCP stdio server exposing the same operations to an MCP host (Claude Desktop, etc.), enabling an LLM agent to manage the belief network via tool calls. `tests/test_ask_mcp.py` and `tests/test_mcp_server.py` exercise this path.
- **Programmatic use** — `reasons/api.py` is the intended import surface for embedding the engine in Python.

Installation paths from README: `pip install ftl-reasons`, `uv tool install ftl-reasons`, or `uvx ftl-reasons <cmd>`.

---

## 7. Configuration

Configuration is deliberately lightweight and env-var-driven:

- **Storage location**: SQLite file, default `reasons.db` in the current directory (a sample is checked in at the repo root). Postgres connection is configured via `pg.py` when the `pg` extra is installed.
- **Embeddings**: `REASONS_EMBED_URL` (e.g., `http://localhost:8080`) and `REASONS_EMBED_MODEL` (e.g., `my-embedding-model`). `similar` accepts `--query-prefix "query: "` for instruction-tuned embedders. `--batch-size` triggers a self-check (compare batched vs single-vector) before use.
- **LLM backends**: chosen by which extra is installed; `langfuse` is auto-used for tracing when present.
- **Per-node metadata** (stored in `metadata.py`): source path, source hash, `pin_lines` (start/end), access tags, labels. These are the knobs that drive `check-stale` / `check-quotes` / `--visible-to` filtering.
- **Pytest**: configured via `[tool.pytest.ini_options] testpaths = ["tests"]`; CI at `.github/workflows/tests.yml`.

There is no `settings.py` or `.env` loader — this is consistent with the zero-dependency core.

---

## 8. Module Boundaries

The intended layering (based on import structure and README semantics) is:

1. **`storage.py` / `pg.py` are the only modules that should issue raw DB queries.** Every other module — `derive`, `contradictions`, `network`, `export_markdown`, `check_stale` — goes through the storage layer. This keeps the SQLite ↔ Postgres swap contained.
2. **The reasoning layer (`derive`, `verify`, `contradictions`, `repair`, `review*`) must not import from adapter modules** (`llm`, `mcp_*`, `hf`, `embeddings`, `cluster`). Anything that needs an LLM or a network call sits *above* the reasoning layer, in per-verb command modules.
3. **`llm.py` is the single LLM gateway.** `ask.py`, `import_agent.py`, `propose_update.py`, `review*.py`, and `mind_service.py` should import `llm`, never a concrete provider SDK directly. Langchain providers are hidden behind it.
4. **`embeddings.py` is the single embeddings gateway.** `cluster.py` and the `embed`/`similar` CLI verbs use it; nothing else should construct HTTP to an embedding endpoint.
5. **`cli.py` must remain a dispatcher.** It should not contain business logic for individual verbs — that lives in the same-named module. This is what makes ~75 narrow tests tractable.
6. **`reasons_lib` mirrors `reasons`.** Because both packages are declared, any internal change must be applied consistently, or one path will drift. This is the single most important boundary to verify before contributing (see *Topics to Explore*).
7. **`mcp_server.py` stays thin.** It should wrap `api.py`/`cli.py` calls, not reimplement reasoning, so the CLI and the MCP surface stay behaviorally identical.

---

## 9. Extension Points

- **New CLI verb** — add `cli._cmd_<verb>` (argparse registration) + a same-named `reasons/<verb>.py` with a `run(...)` function; export the same function from `api.py` so it's callable programmatically and via MCP.
- **New justification type** — touch `derive.py` (evaluation logic), `storage.py`/`pg.py` (schema field), and add a migration test under `tests/test_migrate_*`.
- **New storage backend** — clone the `pg.py` interface; add an extra to `pyproject.toml`; register in `storage.py`'s backend selector.
- **New LLM provider** — extend `llm.py`; add a `[project.optional-dependencies]` extra; the rest of the codebase already routes through `llm`.
- **New MCP tool** — add a tool registration in `mcp_server.py` that delegates to an `api.py` function; add a test in `tests/test_mcp_server.py` / `test_ask_mcp.py`.
- **New export format** — model after `export_markdown.py` / `export_card.py` / `build_wiki.py`; register a CLI verb; ship a round-trip test (`tests/test_roundtrip.py`).
- **New source-integrity check** — model after `check_stale.py` / `check_quotes.py`; store needed state in `metadata.py`.
- **New semantic algorithm** — add under `cluster.py` or a new module that only imports `embeddings.py`.

---

## 10. Known Constraints

- **Zero required dependencies is a hard invariant.** Adding a top-level dependency to `[project].dependencies` would break the "runs on stdlib" promise and is likely rejected in review.
- **SQLite is the default and only fully-featured backend.** README explicitly states embedding storage and `similar` are "SQLite only." Postgres exists for node/justification storage but is not feature-parity across every verb.
- **Single-writer assumption on SQLite.** No concurrency control is described; SQLite's built-in locking is relied on. Long-running `embed` jobs on large graphs will hold the DB while re-vectorising.
- **Embedding endpoints are untrusted.** `embeddings.py` deliberately sends **one text per request** by default and validates batch-vs-single consistency (`--batch-size` self-check) because a misconfigured local server returned altered vectors silently — a documented foot-gun.
- **Data sent to embedding endpoints includes OUT nodes and access-tagged nodes by default.** Mitigated by `--status IN` and `--visible-to TAG,TAG`. This is an exfil-surface consideration for users behind private endpoints.
- **Similarity is advisory only.** The README is explicit: cosine scores are a *hint*, "no ground to merge, retract or justify a belief."
- **Python ≥ 3.10** required (per `requires-python`).
- **`reasons.db` committed at repo root** — convenient for demos, but contributors must remember not to commit local mutations.
- **Large test surface (2,149 tests)** — a full run is the de-facto integration gate; CI (`tests.yml`) relies on it.

---

## Topics to Explore

- [general] `reasons-vs-reasons-lib` — Both `reasons/` and `reasons_lib/` are declared in `[tool.setuptools] packages` and contain near-identical module lists; determine which is canonical, whether one re-exports the other, and how divergence is prevented (this is the highest-risk duplication in the repo).
- [file] `reasons/storage.py` — The single persistence boundary for SQLite; read it to understand the node/justification/nogood schema and the methods every other module calls.
- [function] `reasons/derive.py:recompute` — The heart of the TMS engine: retraction cascade and restoration logic; its handling of SL/CP/outlist validity determines most of the correctness guarantees.
- [file] `reasons/pg.py` — The only alternate backend; compare its public surface to `storage.py` to see exactly how far Postgres parity extends.
- [file] `reasons/mcp_server.py` — The MCP tool surface; check whether tools delegate to `api.py` (thin) or reimplement logic (which would be an architectural smell and a source of CLI/MCP drift).

---

## Beliefs

- `core-has-no-required-dependencies` — `[project].dependencies` is empty in `pyproject.toml`; every non-stdlib capability is behind an optional extra.
- `reasons-cli-and-reasons-mcp-are-separate-entry-points` — `pyproject.toml` declares `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` as distinct console scripts.
- `storage-and-pg-are-the-only-persistence-layers` — Every reasoning and command module reaches durable state through `storage.py` (SQLite) or `pg.py` (Postgres); no other module issues raw DB calls.
- `embeddings-module-avoids-sdk-dependency` — `embeddings.py` talks to an OpenAI-compatible endpoint over plain HTTP (`REASONS_EMBED_URL`), so semantic search works with zero extra installed.
- `embedding-storage-is-sqlite-only` — The README states vectors and `similar` are "SQLite only," so Postgres deployments do not have embedding-backed search.
- `python-310-or-later-is-required` — `requires-python = ">=3.10"` in `pyproject.toml`; stdlib features used by the core assume 3.10 semantics (match statements, `int | None`).
