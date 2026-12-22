---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Repo Overview

# ftl-reasons — Repository Overview

**TL;DR:** A modern, dependency-free implementation of Doyle's (1979) Truth Maintenance System. Beliefs are stored as nodes in a dependency graph; when a premise is retracted, everything built on it cascades OUT, and when it returns, dependents restore automatically. It's wrapped in a ~30-command CLI, an MCP server for AI agents, provenance tracking against source files (hashes, line pins, quote verification), semantic search, and LLM-assisted review.

---

## 1. Purpose

The problem: when you hold hundreds of claims with dependencies ("X because Y"), retracting Y should invalidate X and everything downstream — and re-asserting Y should restore them. Humans can't track that manually; ordinary note-taking tools don't even try.

`ftl-reasons` automates it. Core semantics from Doyle's TMS:

- **Nodes** are beliefs, IN or OUT. **Premises** are believed by default; **derived nodes** are believed via **justifications** (a node is IN if *any* of its justifications is valid).
- **Retraction cascades / restoration without rederivation** — the propagation engine does both automatically.
- **Nogoods** record contradictions and trigger **dependency-directed backtracking**, which retracts the *responsible premise* with minimal disruption, not an arbitrary node.
- **Outlists** enable non-monotonic reasoning ("believe X unless Y") and a dialectical layer (`challenge`/`defend`) for formal argumentation.

Beyond the 1979 paper, it's hardened for real research use: source-file provenance with staleness detection, quote verification, line pinning, markdown interchange (`beliefs.md`), embedding-based similarity, token-budgeted summaries for LLM context, and an MCP server so AI agents (note `.claude/skills/reasons/SKILL.md` and `CLAUDE.md`) can query and manipulate the network.

## 2. Architecture

Layered, hexagonal-flavored, with a strictly dependency-free core:

```
   humans ──▶ cli.py │ api.py │ mcp_server.py   ◀── agents (MCP)
                        mcp_client.py
                             │
   Domain core:  network.py, contradictions.py, derive.py,
                 review*/repair*/verify, metadata.py
                             │
   Persistence:  storage.py (SQLite default) ⇄ pg.py (Postgres dispatch)

   Side services:  llm.py, embeddings.py, cluster.py, compact.py,
                   check_stale.py, check_quotes.py, merkle.py
   Interchange:    import_beliefs.py, import_agent.py, hf.py,
                   export_markdown.py, export_card.py, build_wiki.py
   Integration:    pubsub.py (change events), mind_service.py, report_*.py
```

Notable structural fact: **two shipped packages**. `reasons/` and `reasons_lib/` have nearly identical module sets — every module in `reasons_lib/` has a same-named counterpart in `reasons/`, which additionally contains `check_quotes.py`, `embeddings.py`, and `merkle.py`. Both entry points bind only to `reasons`, and the README never mentions `reasons_lib`. This looks like either an app/library split (a vendored copy for embedding into a larger "mind" system — see `mind_service.py`, `import_agent.py`) or an in-progress migration. It's the first thing I'd clarify before contributing.

Other patterns worth naming:

- **Command-per-module**: nearly every CLI verb maps 1:1 to a module, and the test suite mirrors that (`test_check_stale.py`, `test_compact.py`, …).
- **Content-addressed provenance**: source-file hashes, per-line pin hashes, embedding text-hash staleness, Merkle integrity (`merkle.py`).
- **Defensive integration**: the embedding path distrusts external servers (see §10).
- **Auditability**: propagation history is logged (`reasons log`).

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | The heart: belief graph, IN/OUT propagation, cascades, restoration, dependent tracking (`test_network_cache.py` suggests cached dependent queries) |
| `reasons/storage.py` + `reasons/pg.py` | Persistence; SQLite default (`reasons.db`), PostgreSQL via the `pg` extra, dispatched per `test_pg_dispatch.py` |
| `reasons/contradictions.py` | Nogoods + dependency-directed backtracking |
| `reasons/derive.py` | CP-justification derivation (`--cp`), budget-limited per `test_derive_budget.py` |
| `reasons/cli.py` | Thin dispatcher for ~30 subcommands |
| `reasons/mcp_server.py` / `mcp_client.py` | Agent-facing MCP surface (`reasons-mcp`) and outbound MCP access |
| `reasons/llm.py` | Single gateway to model providers (Anthropic/Vertex/OpenAI + Langfuse tracing) used by `ask.py`, `review*.py`, `propose_update.py` |
| `reasons/check_stale.py`, `check_quotes.py` | Provenance integrity: file-hash staleness (line-aware, `--git` pinned-commit mode) and `«…»` quote verification against sources |
| `reasons/embeddings.py`, `cluster.py` | Semantic similarity and clustering |
| `reasons/compact.py` | Token-budgeted summaries for LLM context injection |
| `reasons/import_beliefs.py`, `export_markdown.py` | Round-trippable `beliefs.md` interchange (see `test_roundtrip.py`); `hf.py` adds Hugging Face registries |
| `reasons/pubsub.py`, `mind_service.py`, `report_*.py` | Change events and integration with an external "mind" system |

## 4. Data Flow

1. **Authoring in**: CLI verbs (`add`, `retract`, `assert`, `nogood`, `challenge`, `defend`), `import-beliefs` from `beliefs.md` (auto-detects `nogoods.md`), `import_agent.py`, `hf.py`, LLM-proposed changes via `propose_update.py`, or MCP calls through `mcp_server.py`.
2. **Persist**: nodes, justifications (inlist/outlist), nogoods, metadata, source hashes, line pins, and embedding vectors go through `storage.py` into SQLite (or `pg.py` → Postgres).
3. **Propagate**: `network.py` recomputes truth values; `contradictions.py` handles nogoods and backtracking; every state change is appended to the audit log.
4. **Enrich/verify**: `hash-sources`/`pin-lines` record provenance; `check_stale.py` and `check_quotes.py` validate it later; `embeddings.py` computes vectors keyed to text hashes; `repair.py`/`repair_premises.py` fix integrity issues (dangling dependents are explicitly tested).
5. **Consume**: `status`/`show`/`explain`/`trace` for humans; `search`/`lookup`/`similar` for retrieval; `compact` for LLM context; `export` JSON, `export-markdown`, `export_card.py`, `build_wiki.py` for artifacts; `pubsub.py` for event consumers.

The dialectical flow is itself data: `challenge` creates a challenge node and retracts the target; `defend` adds a justification that restores it — all through the same propagation machinery.

## 5. Dependencies

The base package declares **`dependencies = []`** — the core TMS is pure standard library (including `sqlite3`). Everything heavy is opt-in via extras:

- `pg` — psycopg 3, PostgreSQL backend
- `cluster` — sentence-transformers + scikit-learn
- `mcp` — Model Context Protocol server/client
- `llm`/`api`/`vertex`/`langfuse`/`openai` — LangChain provider adapters and tracing
- `test` / `test-pg` — pytest, pytest-cov, pyyaml

Rationale: `uvx ftl-reasons` works instantly anywhere, and features degrade gracefully when extras are absent. Semantic search is a deliberate exception — `embeddings.py` talks to any OpenAI-compatible `POST {url}/v1/embeddings` endpoint (e.g., local llama.cpp) with **no extra dependency**.

## 6. Entry Points

- `reasons` → `reasons.cli:main` — the CLI (`init`, `add`, `retract`, `assert`, `status`, `explain`, `trace`, `nogood`, `challenge`, `defend`, `check-stale`, `embed`, `similar`, `compact`, import/export, …).
- `reasons-mcp` → `reasons.mcp_server:main` — MCP server so AI agents can query and mutate the belief network; `test_ask_mcp.py` shows Q&A flows over it.
- `reasons/api.py` — in-process programmatic API.
- CI: `.github/workflows/tests.yml` runs the 2,149-test suite.

## 7. Configuration

- **Feature selection** via extras groups in `pyproject.toml`.
- **Environment variables**: `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` for the embedding endpoint.
- **Per-command flags**: `--budget` (compact), `--top`/`--show-out`/`--format` (search/similar), `--visible-to TAG,TAG` (access-tag privacy filtering when shipping text to external services), `--git`/`--upgrade-hashes` (check-stale), `--batch-size`/`--check` (embed).
- **Database location**: `reasons.db` in the working directory (created by `reasons init`); one sits at the repo root. Postgres selected via the `pg` path.

## 8. Module Boundaries

Inferred rules (verify in code before relying on them):

- `cli.py`, `api.py`, `mcp_server.py` are orchestration layers only; logic lives in feature modules.
- `storage.py` is the sole DB touchpoint; `pg.py` handles backend dispatch — nothing else should import `sqlite3`/`psycopg` directly.
- `llm.py` is the single gateway to LangChain/providers; feature modules (`ask`, `review*`, `propose_update`) don't import providers themselves.
- The domain core (`network.py`, `contradictions.py`, `derive.py`) has no third-party imports — consistent with the empty core dependency list.
- The `reasons` ↔ `reasons_lib` boundary is undefined from the tree alone; both ship in the wheel, but only `reasons` is referenced by entry points and README.

## 9. Extension Points

- **New CLI command** → new module + dispatch entry in `cli.py` + mirrored `tests/test_<feature>.py` (the established convention).
- **New MCP tool** in `mcp_server.py`.
- **New storage backend** by following the `storage.py`/`pg.py` dispatch pattern.
- **New export artifact** following `export_markdown.py`/`export_card.py`/`build_wiki.py`.
- **New integrity check** following the `check_*.py` pattern (they're standalone, exit-coded, `--format json`-capable).
- **New model provider** via `llm.py` plus a pyproject extra group.

## 10. Known Constraints

- Python ≥ 3.10; core runs on stdlib only.
- **SQLite-first**: embedding vectors are SQLite-only; the `pg` backend doesn't cover semantic search.
- **Local, single-writer model**: a `reasons.db` file per working directory; no multi-user concurrency story (pubsub exists for eventing, not coordination).
- **Embedding servers are distrusted by design**: `embed` sends one text per request sequentially because some llama.cpp builds silently corrupted batched/concurrent vectors; `--batch-size` verifies batch-vs-solo consistency; a model whose vector dimension changes under the same name is a hard error.
- **Search semantics**: OUT nodes are hidden from `search`/`lookup` unless `--show-out` — easy to be surprised by.
- **check-stale heuristics**: line-pinned nodes are stale only if those exact lines changed (text found elsewhere = MOVED); pre-hash pins check whole files; binary/non-UTF-8 files checked whole.
- Similarity scores are explicitly *not* grounds for merging/retracting beliefs — only justifications and nogoods change belief status.

---

## Topics to Explore

- [general] `dual-package-structure` — Why `reasons/` and `reasons_lib/` ship near-identical module sets, which one is canonical, and why `reasons_lib` lacks `check_quotes.py`, `embeddings.py`, and `merkle.py`. Start by diffing `reasons/cli.py` against `reasons_lib/cli.py`.
- [file] `reasons/network.py` — The propagation engine: how IN/OUT recompute, cascade, and restore work, and how dependents are tracked/cached.
- [function] `reasons/cli.py:main` — The declared console-script target; trace how ~30 subcommands dispatch to feature modules and where new commands plug in.
- [file] `reasons/mcp_server.py` — The agent-facing tool surface: which operations AI clients can perform on the belief network, and how it pairs with `test_ask_mcp.py`.
- [file] `.claude/skills/reasons/SKILL.md` — How AI assistants are taught to operate the system; reveals the intended human+agent operating model.

## Beliefs

- `core-installs-with-zero-dependencies` — pyproject.toml declares `dependencies = []`; Postgres, MCP, clustering, and all LLM providers are opt-in extras, so the core TMS runs on the Python standard library (including sqlite3) alone.
- `console-scripts-target-reasons-package` — Both entry points bind into `reasons` (`reasons.cli:main`, `reasons.mcp_server:main`); neither touches `reasons_lib`.
- `reasons-module-set-is-superset-of-reasons-lib` — Every module file in `reasons_lib/` has a same-named counterpart in `reasons/`, which additionally ships `check_quotes.py`, `embeddings.py`, and `merkle.py`.
- `sl-justification-valid-when-inlist-in-and-outlist-out` — A node is IN exactly when at least one of its justifications has every inlist node IN and every outlist node OUT, so asserting an outlisted node automatically retracts its dependent.
- `embedding-vectors-persist-sqlite-only` — The `embed`/`similar` semantic-search feature stores vectors per node and model alongside a text hash, and works only under the SQLite backend, not the PostgreSQL one.
