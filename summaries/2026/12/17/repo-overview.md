---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Repo Overview

# Repository Overview: `ftl-reasons`

A Python implementation of Doyle's (1979) Truth Maintenance System, packaged as a CLI tool and an importable library. It tracks beliefs as nodes in a justification network and handles retraction cascades, restoration, contradictions (nogoods), dependency-directed backtracking, and non-monotonic reasoning.

---

## 1. Purpose

The project solves the problem of **belief consistency management** in reasoned corpora. When a premise is retracted, every conclusion that depended on it must be automatically retracted too — and re-derived when the premise returns. It also records contradictions and backtracks to the responsible premise with minimal disruption, rather than picking arbitrarily.

Beyond textbook TMS, it wraps the engine with:
- A source-verification layer (`check_stale.py`, `check_quotes.py`) that ties beliefs to concrete file locations and line ranges.
- Semantic search and clustering (`embeddings.py`, `cluster.py`) over belief text.
- LLM/MCP integration (`llm.py`, `ask.py`, `mcp_server.py`, `mcp_client.py`) so agents can query the network.
- Import/export in a `beliefs.md`/`nogoods.md` registry format.

The install target is `ftl-reasons` (version 0.59.0), MIT-licensed, Python ≥3.10.

---

## 2. Architecture

The system is layered as a **core engine + feature-ring + integration-ring**:

```
           ┌──────────────────────────────────────────────────┐
           │  Entry points: reasons.cli:main, mcp_server:main │
           └──────────────────────────────────────────────────┘
                              │
           ┌──────────────────┼──────────────────┐
           │                  │                  │
      CLI (cli.py)      API (api.py,        MCP (mcp_server,
                        mind_service.py)      mcp_client)
           │                  │                  │
           └──────────────────┼──────────────────┘
                              │
   ┌──────────────────────────┼──────────────────────────────┐
   │  Feature rings:                                          │
   │   • Source verification: check_stale, check_quotes        │
   │   • Ingest/egress: import_beliefs, import_agent,          │
   │     export_markdown, export_card, build_wiki              │
   │   • Semantic: embeddings, cluster, hf                     │
   │   • Non-monotonic/dialectical: review*, propose_update,   │
   │     contradictions, repair*, derive                       │
   │   • Reporting: compact, report_belief, report_gated       │
   │   • Protocol: pubsub, mcp_client                          │
   └──────────────────────────┬──────────────────────────────┘
                              │
   ┌──────────────────────────┴──────────────────────────────┐
   │  Core engine (dependency-free):                          │
   │   network.py (propagation, retraction, backtracking)     │
   │   storage.py (SQLite), pg.py (optional Postgres)         │
   │   merkle.py (integrity hashes), metadata.py              │
   └──────────────────────────────────────────────────────────┘
```

Two design patterns dominate:

- **Return-value-driven engine.** The core in `network.py` exposes operations (`assert`, `retract`, `nogood`, `propagate`) that compute the new state and persist it via `storage`. It does not raise on expected contradictions — the caller decides how to act.
- **Optional-extras feature gating.** The package's declared `dependencies = []`. Every non-core feature (MCP, LLM, Postgres, sentence-transformers, cluster) lives behind a named extra in `pyproject.toml`. The engine imports nothing from those extras; the feature modules import *them*.

**Note:** The tree contains two near-identical packages, `reasons/` and `reasons_lib/`. They share 33 module names, but `reasons/` additionally ships `check_quotes.py` and `merkle.py` that `reasons_lib/` lacks. Both are installed by setuptools (`packages = ["reasons", "reasons_lib"]`), while the entry points target `reasons.cli` and `reasons.mcp_server`. The split looks like a transitional/legacy mirror rather than an active two-tier boundary — worth confirming before editing either copy.

---

## 3. Key Components

| Area | Files | Responsibility |
|------|-------|----------------|
| **TMS engine** | `network.py` | Nodes (IN/OUT), premises vs derived, SL/CP justifications, outlist (`unless`), propagation cascade, restoration, dependency-directed backtracking, challenge/defend. |
| **Justification logic** | `derive.py`, `contradictions.py`, `repair.py`, `repair_premises.py` | Derivation from justifications, nogood detection, minimal-repair selection. |
| **Persistence** | `storage.py`, `pg.py` | SQLite is the default; `pg.py` provides an optional Postgres backend gated by the `pg` extra. |
| **Integrity / metadata** | `merkle.py`, `metadata.py` | Content hashing (Merkle-style) over nodes/edges; node metadata including source pinning, line ranges, tags. |
| **Source verification** | `check_stale.py`, `check_quotes.py` | Detects source files whose bytes changed under a pinned node; verifies quoted text (`«…»`, `”…”`) actually lives in the source. `check-stale` distinguishes STALE from MOVED and honors line-pinned hashes. |
| **Semantic** | `embeddings.py`, `cluster.py`, `hf.py` | OpenAI-compatible HTTP embedding calls (no SDK), L2-normalized vector storage, similarity ranking, `--query-prefix`, batch-safety checks; HF import helpers. |
| **LLM / agents** | `llm.py`, `ask.py`, `mcp_server.py`, `mcp_client.py` | Optional LangChain-backed helpers, Q&A over the network (`ask`), MCP server exposing tools and an MCP client. |
| **Ingest / egress** | `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py` | Parse/emit the `beliefs.md`/`nogoods.md` registry format, JSON cards, wiki pages. |
| **Dialectical** | `review.py`, `review_premises.py`, `review_justifications.py`, `propose_update.py` | Multi-agent style review flows and a review-gated reporting path (`report_gated.py`). |
| **Reporting** | `compact.py`, `report_belief.py`, `report_gated.py` | Token-budgeted summaries for LLM context injection and gated reporting. |
| **API layer** | `api.py`, `mind_service.py`, `pubsub.py` | Programmatic façade over the engine; a service wrapper; an event bus for change notification. |
| **CLI** | `cli.py` | Single entry point `main` that dispatches every documented subcommand. |

---

## 4. Data Flow

**Write path (assert/retract/nogood):**

```
CLI arg → cli.py → network.py operation
                  → dependency graph update
                  → cascade propagate (retraction or restoration)
                  → storage.py: write nodes + propagation log
                  → (optional) pubsub notification
                  → printed result (changed node list)
```

**Contradiction path:**

```
reasons nogood A B ...
  → contradictions.py detects set
  → network.py runs dependency-directed backtracking over the
    justification graph to find the responsible premise
  → retract that premise + cascade
  → log entry
```

**Verification path:**

```
reasons check-stale
  → metadata.py: enumerate pinned IN nodes
  → open source file, hash lines / ranges
  → compare with merkle/pin hashes
  → emit FRESH / STALE / MOVED per node
```

**Semantic path:**

```
reasons embed  → for each node text (one request per text, unless --batch-size):
                 POST {url}/v1/embeddings
               → L2-normalize → store vector + text hash under a model name
reasons similar QUERY → embed query → cosine over stored vectors
                        → report missing/stale vectors, rank the rest
```

**Ingest/egress:**

```
import-beliefs FILE → parse beliefs.md (+ auto-detected nogoods.md)
                    → create nodes/justifications/nogoods → propagate → persist
export / export-markdown / export-card → serialize from storage
```

---

## 5. Dependencies

**Required runtime dependencies: none.** `dependencies = []` in `pyproject.toml` — a deliberate choice that keeps the engine importable in constrained environments and makes the CLI a fast-`uvx` tool.

Optional extras:

| Extra | Pulls in | Why |
|-------|----------|-----|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite (YAML fixtures). |
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | Postgres backend in `pg.py`. |
| `cluster` | `sentence-transformers`, `scikit-learn` | Local clustering. |
| `mcp` | `mcp>=1.0` | MCP server/client. |
| `api` | `langchain-anthropic>=0.3` | Anthropic-backed `ask`. |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex-backed `ask`. |
| `langfuse` | `langfuse>=2.0` | Tracing. |
| `openai` | `openai>=1.0` | OpenAI SDK path. |
| `llm` | Anthropic + Vertex + Langfuse | Convenience bundle. |

Notably, **embeddings does not require `openai`** — `embeddings.py` speaks the OpenAI-compatible HTTP protocol directly, so a local llama.cpp server works with zero extra installs. `pyyaml` is test-only.

---

## 6. Entry Points

Two console scripts in `pyproject.toml`:

- `reasons = "reasons.cli:main"` — the CLI. Subcommands are documented in the README table: `init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `embed`, `similar`, `lookup`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `pin-lines`, `compact`, plus `ask`-adjacent flows.
- `reasons-mcp = "reasons.mcp_server:main"` — the MCP server entry point.

The library is also importable as `reasons` and `reasons_lib` (both are packaged). `api.py` and `mind_service.py` are the programmatic façades.

---

## 7. Configuration

Configuration happens through three channels:

1. **CLI flags** — every subcommand has options documented in the README (`--budget`, `--unless`, `--cp`, `--show-out`, `--query-prefix`, `--visible-to`, `--upgrade-hashes`, `--format json`, etc.).
2. **Environment variables** — for embeddings in particular: `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` (and analogous envs used by `llm.py`, `mcp_client.py`).
3. **The database file** — `reasons.db` by default; `reasons init` creates it. `pyproject.toml` sets `[tool.pytest.ini_options] testpaths = ["tests"]`.

There is no config YAML; state lives in the database and vectors/embeddings are stored per node + model name with the text hash they were computed from.

---

## 8. Module Boundaries

The layering is informal (Python has no enforcement), but the intent is clean:

- **`network.py` is self-contained.** It must not import `llm.py`, `embeddings.py`, `cluster.py`, `mcp_*`, or `pg.py` — otherwise the zero-dependency promise breaks. It depends only on stdlib plus `storage`, `metadata`, and core logic modules.
- **Optional extras import *outward*, not inward.** `embedding.py`, `llm.py`, `cluster.py`, `mcp_server.py`, `pg.py` are the leaves that import the third-party packages. Nothing in the core imports them.
- **Feature modules orchestrate the core.** `import_beliefs.py`, `check_stale.py`, `check_quotes.py`, `compact.py`, `review*.py` all import `network`/`storage`/`metadata` and drive them; they do not each reimplement propagation.
- **CLI is the top layer.** `cli.py` imports feature modules and `api.py`. Nothing imports `cli.py` except setuptools and tests.
- **`reasons/` vs `reasons_lib/`** — the two packages mirror each other but are not identical (see §2). Treat them as one boundary unit: either keep them in sync on edits, or investigate the intended split before extending either.
- **`pg.py` sits behind `storage.py`'s interface.** The SQLite backend is the reference; `pg.py` is a dispatch-compatible alternative.

---

## 9. Extension Points

- **New storage backend**: mirror `pg.py`, register in the same dispatch path as `storage.py`.
- **New CLI subcommand**: add a parser branch in `cli.py` (and, if it's a first-class capability, a matching `api.py` method and a test file under `tests/`).
- **New importer / exporter**: follow `import_beliefs.py` / `export_markdown.py` — parse or serialize to the `beliefs.md` shape.
- **New source-verifier**: add alongside `check_stale.py` / `check_quotes.py`; both consume `metadata.py` pins and write a pass/fail report. Wire into `cli.py` and add a `test_*.py`.
- **New MCP tool**: extend `mcp_server.py` and add to `test_mcp_server.py` / `test_ask_mcp.py`.
- **New LLM provider**: follow `llm.py`'s provider dispatch or add an extra in `pyproject.toml`.
- **New embedding backend**: `embeddings.py` speaks OpenAI HTTP; a different protocol goes as a sibling module with the same store/L2-norm contract.
- **New justification type**: extend `network.py` (with `derive.py`) — but note this is the highest-risk area; the cascade semantics are exercised by ~all 2,149 tests.

---

## 10. Known Constraints

- **Zero-dependency core is a hard invariant.** Adding a `import x` to `network.py`, `storage.py`, `metadata.py`, or `merkle.py` that isn't stdlib would break the install story used by the CLI.
- **SQLite is the default and the only backend for embeddings** (README explicitly: "Vectors are stored in the database ... SQLite only"). Postgres is opt-in via `pg` extra.
- **Single-writer assumption** for the DB — no distributed transaction story is documented. `pubsub.py` suggests change notification, but consistency is local.
- **Python ≥3.10** is required.
- **Embedding calls default to one text per request** in sequence because of observed vector corruption in some multi-slot llama.cpp servers. `--batch-size` triggers a self-check and aborts on mismatch.
- **Semantic scores are advisory only** — README explicitly warns that similarity scores must not be used to merge/retract/justify beliefs; those actions require justifications/nogoods or a reader.
- **Source pinning depends on text matching.** A node pinned before line hashes existed is checked against the whole file; `--git` uses a pinned commit, `--upgrade-hashes` uses an unchanged file. Binary/non-UTF-8 files are checked whole.
- **Two package copies** (`reasons/`, `reasons_lib/`) that are not byte-identical — a maintenance hazard until the split is clarified.
- **Test suite size** is documented at 2,149 tests; the surface is large, so change `network.py` with high confidence and run the whole suite.

---

## Topics to Explore

- [file] `reasons/network.py` — The TMS core; the propagation, retraction, restoration, and dependency-directed backtracking semantics all live here. Read this before touching *any* feature module.
- [file] `reasons/storage.py` — The SQLite schema and the persistence boundary that every feature module relies on. Also check `reasons/pg.py` for how the optional Postgres path mirrors the same contract.
- [general] `reasons-vs-reasons-lib-split` — Investigate why two near-identical packages exist, which one is canonical, and how `check_quotes.py` and `merkle.py` fit only into `reasons/`. This is the largest architectural ambiguity in the tree.
- [file] `reasons/merkle.py` — The integrity layer behind source pinning and `check-stale`'s MOVED detection; understanding it explains a lot of the pin/hash semantics.
- [function] `reasons/cli.py:main` — The single dispatch point for every documented subcommand; use it as the index for how the CLI layer maps to `api.py` and the feature modules.

---

## Beliefs

- `zero-required-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; every non-stdlib feature is gated behind an extra (`pg`, `mcp`, `llm`, `cluster`, `api`, `vertex`, `langfuse`, `openai`, `test`, `test-pg`).
- `reasons-package-has-two-more-modules-than-reasons-lib` — `reasons/` ships `check_quotes.py` and `merkle.py`; `reasons_lib/` does not. Every other module name is shared between the two packages.
- `cli-and-mcp-are-the-only-declared-entry-points` — `pyproject.toml` `[project.scripts]` defines exactly `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- `sqlite-is-default-backend-with-postgres-optional` — `storage.py` targets SQLite by default; `pg.py` is gated by the `pg` extra and `test-pg` adds psycopg for tests.
- `embeddings-use-openai-compatible-http-without-openai-sdk` — README states `reasons embed` needs "no extra dependency" and POSTs to `{url}/v1/embeddings`; the `openai` extra exists for LLM paths, not embeddings.
- `pyyaml-is-test-only-dependency` — `pyyaml` appears only in the `test` extra, not in core `dependencies`.
