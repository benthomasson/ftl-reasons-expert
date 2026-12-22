---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Scan: repo

# Reconnaissance Report: ftl-reasons

## 1. Critical Files

| File | Why it matters |
|------|----------------|
| `reasons/network.py` | The core TMS engine — nodes, SL/CP justifications, outlists, nogoods, propagation, retraction cascades, restoration, dependency-directed backtracking. Everything else in the repo is a surface over this. (Targeted by `test_network`, `test_backtracking`, `test_dialectical`, `test_defeat_*`.) |
| `reasons/cli.py` | Primary entry point (`reasons = reasons.cli:main`). Its command dispatch table is a complete index of the system — every command maps to a module. |
| `reasons/storage.py` | Persistence layer. Base deps are `[]`, so this must be stdlib `sqlite3` — the schema (nodes, justifications, dependents, nogoods, embeddings, pins) *is* the durable domain model. `test_roundtrip` confirms serialize/deserialize fidelity. |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). Exposes the system to LLM agents over MCP — reveals the intended primary consumer: agents maintaining a belief network. |
| `reasons/llm.py` | LLM provider abstraction backing the `anthropic`/`vertex`/`openai`/`langfuse` extras — keys, models, observability. All agent features route through here. |
| `reasons/ask.py` | Retrieval + LLM answer synthesis over the belief network (`test_ask`, `test_ask_mcp`, `test_research`). The main "read" path for agents. |
| `reasons/propose_update.py` (+ `review.py`, `review_premises.py`) | The governed "write" path — how belief edits are proposed and reviewed. This is the agent workflow's integrity mechanism. |
| `reasons/check_stale.py` | The signature provenance feature: beliefs pinned to source files/lines, hash-based staleness, MOVED detection, git modes. Deceptively subtle; large surface area. |
| `reasons/merkle.py` | Content-addressed hashing of network state — an integrity/sync mechanism. Notably **absent from `reasons_lib/`**, suggesting it's recent. |
| `reasons/metadata.py` | Access tags / visibility model (`test_access_tags`, `--visible-to` flags on embed/check-quotes, `report_gated.py`). Cross-cutting and security-relevant. |
| `reasons/import_beliefs.py` | Parser for the `beliefs.md` interchange format (with `nogoods.md` auto-detection) — the human-readable serialization of the whole system; `export_markdown.py` is its inverse. |
| `tests/conftest.py` | Fixtures show canonical construction/usage faster than any documentation. |
| `CLAUDE.md` | Repo conventions; most likely place explaining the `reasons_lib/` anomaly and intended workflows. |

**Anomaly to resolve early:** `reasons_lib/` is a near-complete duplicate of `reasons/`, missing only `check_quotes.py`, `embeddings.py`, and `merkle.py` — all recently emphasized features. Hypotheses: a frozen compatibility snapshot from before a rename, or a deliberately trimmed library surface. Neither entry point references it. Resolve by grepping for `import reasons_lib`, diffing the two `__init__.py` files, and checking `CHANGELOG.md`.

## 2. Architecture Sketch

This is a local-first, stdlib-pure core with opt-in heavy features: a Doyle-style truth maintenance engine (`network.py`) persisted to SQLite (`storage.py`) or Postgres (`pg.py`, via a dispatch layer), exposed through two frontends — a rich CLI (`cli.py`) for humans and an MCP server (`mcp_server.py`) for LLM agents. Above the engine sits an agent intelligence layer with read paths (`ask.py`, `compact.py`, `report_*.py`, `embeddings.py` for semantic search) and governed write paths (`derive.py`, `propose_update.py`, `review*.py`), all funneling through a multi-provider LLM abstraction (`llm.py`/`api.py`). A provenance layer (`check_stale.py`, `check_quotes.py`, pin-lines) anchors beliefs to specific lines of source code via hashes, while `merkle.py` content-addresses network state and `pubsub.py`/`mind_service.py` suggest an optional long-running service mode. Interchange happens via `beliefs.md` markdown (import/export), the Hugging Face Hub (`hf.py`), and JSON export; the repo dogfoods itself (`reasons.db` at root, `.claude/skills/reasons` shipping agent instructions).

## 3. Module Map

**`reasons/`** (the real package — both entry points live here):
- **Core engine:** `network.py`, `contradictions.py`, `verify.py`, `metadata.py`
- **Persistence:** `storage.py` (SQLite), `pg.py` (Postgres backend + dispatch), `merkle.py`, `repair.py`, `repair_premises.py`
- **Human interface:** `cli.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `compact.py`
- **Agent interface:** `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `api.py`, `pubsub.py`
- **LLM intelligence:** `llm.py`, `ask.py`, `derive.py`, `propose_update.py`, `review*.py`, `report_belief.py`, `report_gated.py`
- **Provenance & interchange:** `check_stale.py`, `check_quotes.py`, `import_beliefs.py`, `import_agent.py`, `hf.py`
- **Semantic search:** `embeddings.py`, `cluster.py`

**`reasons_lib/`** — near-duplicate subset; purpose unknown (see anomaly above).

**`tests/`** — 2,149 tests mirroring every module; `conftest.py` is the shared fixture hub.

**Meta/config:** `CLAUDE.md`, `CHANGELOG.md`, `.claude/skills/reasons` (agent-facing skill docs), `pyproject.toml` (extras define the dependency layering), `.github/workflows/tests.yml`, `reasons.db` (dogfooded database).

## 4. Exploration Strategy

1. **Orientation:** `CLAUDE.md` → skim `CHANGELOG.md` → resolve the `reasons_lib` question (grep + diff + changelog). This prevents confusion when grepping symbols later.
2. **Entry point:** `reasons/cli.py` — read the dispatch table to build the mental index; confirm which functionality is CLI-only vs. MCP/library-only (ask, derive, review, hf, wiki appear to have no CLI command — they're agent/API surface).
3. **Core domain:** `network.py` (propagation, cascade, backtracking) → `storage.py` (schema) → `metadata.py` (visibility) → `merkle.py` (integrity).
4. **Verification of understanding:** `tests/conftest.py` plus `tests/test_backtracking.py` and `tests/test_dialectical.py` — small, high-signal tests that confirm your model of the engine.
5. **Agent surfaces:** `mcp_server.py` → `llm.py` → `ask.py` → `propose_update.py`/`review.py` (the read/write agent loop).
6. **Provenance & interchange:** `check_stale.py` → `import_beliefs.py`/`export_markdown.py` → `embeddings.py` (self-contained, can come last).

## Topics to Explore

- [file] `CLAUDE.md` — Repo conventions and the likeliest explanation for the `reasons_lib/` duplication; read before touching code.
- [general] `reasons-lib-duplication` — Why `reasons_lib/` mirrors `reasons/` minus `check_quotes`/`embeddings`/`merkle`; grep for its importers and diff the `__init__.py` files.
- [file] `reasons/cli.py` — The single command surface; its dispatch table is a complete index of the system.
- [file] `reasons/network.py` — The TMS core: nodes, SL/CP justifications, outlists, nogoods, cascade, restoration, backtracking.
- [general] `truth-maintenance-propagation` — The IN/OUT labeling algorithm and retraction/restoration semantics every other module depends on.
- [file] `reasons/storage.py` — SQLite schema and round-tripping; the durable domain model (zero base deps means stdlib-only).
- [file] `reasons/metadata.py` — Access tags and visibility rules that gate embedding, export, and reporting across modules.
- [file] `reasons/merkle.py` — Content-addressed state hashing; the newest integrity/sync mechanism and absent from `reasons_lib`.
- [file] `reasons/mcp_server.py` — The LLM-agent API surface; defines exactly what agents can do to the belief network.
- [file] `reasons/llm.py` — Provider abstraction behind the anthropic/vertex/openai/langfuse extras; the choke point for all LLM calls.
- [file] `reasons/ask.py` — Retrieval-plus-LLM synthesis over beliefs; the agent read path.
- [file] `reasons/propose_update.py` — The governed write path (with `review.py`): how belief edits are proposed and accepted.
- [file] `reasons/check_stale.py` — Source-pinning and staleness detection; the feature that anchors beliefs to lines of code.
- [file] `reasons/import_beliefs.py` — The `beliefs.md` interchange format shared with `export_markdown.py`; the human-facing serialization.
- [file] `tests/conftest.py` — Canonical fixtures; the fastest way to learn intended usage patterns.
