---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files

| File | Why it matters |
|---|---|
| `reasons/storage.py` | The heart of the TMS. Almost certainly contains the SQLite schema, node/justification/nogood data model, and the propagation loop (retraction cascade + restoration). Everything else calls into this. |
| `reasons/api.py` | Public programmatic surface. Both `cli.py` and `mcp_server.py` almost certainly delegate here, so this is the "contract" every other module uses. |
| `reasons/cli.py` | Primary entry point (`reasons = "reasons.cli:main"`). Reveals the full command surface, argument parsing, and how commands map to API calls. |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp`), exposes the engine as MCP tools. Important because it shows the *agent-facing* API separate from the human CLI. |
| `reasons/contradictions.py` | Nogood handling and dependency-directed backtracking — the feature that distinguishes Doyle's TMS from a plain DAG of dependencies. |
| `reasons/derive.py` | Derivation logic — how new nodes and SL/CP justifications are constructed and how outlists interact with derivation. |
| `reasons/verify.py` | Consistency/verification pass; likely recomputes truth values and validates the graph. Overlaps with propagation but is a distinct concern. |
| `reasons/ask.py` | Query engine on top of the belief graph; used by both CLI `ask` and MCP. Good example of a "service" layer built on `api.py`. |
| `reasons/metadata.py` | Node metadata schema (source, labels, hashes, access tags). Shared vocabulary consumed across `import_*`, `export_*`, `check_stale`, and `verify`. |
| `reasons/llm.py` | The only bridge to external LLM providers (LangChain, Ollama/OpenAI/Vertex). Isolates non-trivial optional dependencies. |
| `reasons/import_beliefs.py` + `reasons/export_markdown.py` | The `beliefs.md` round-trip format contract. Understanding this defines what the "knowledge file" looks like outside the DB. |
| `tests/conftest.py` | Reveals fixture patterns (in-memory DBs, sample belief networks, seeded graphs) that are the fastest way to learn intended usage. |
| `CLAUDE.md` | Repo-specific agent instructions — likely encodes architectural decisions and conventions not obvious from code. Cheapest context win. |
| `pyproject.toml` (already read) | Defines optional dependency buckets (`pg`, `cluster`, `mcp`, `api`, `llm`, `vertex`, `langfuse`) that mirror module boundaries. |

## 2. Architecture Sketch

`ftl-reasons` is a SQLite-backed **Truth Maintenance System** whose core graph engine — nodes, justifications (SL/CP + outlists), nogoods, and the propagation/retraction/restoration loop — lives in `storage.py` and is wrapped by a clean `api.py`. Two thin entry points (`cli.py` via `reasons`, `mcp_server.py` via `reasons-mcp`) expose that API to humans and to agents, respectively. Above the core sits a layer of opinionated services: `ask.py`, `derive.py`, `verify.py`, `contradictions.py`, `repair*.py`, `review*.py`, `propose_update.py`, plus import/export adapters for a `beliefs.md` format and `check_stale`/`check_quotes` provenance validators. Optional subsystems (`llm.py`, `hf.py`, `pg.py`, `pubsub.py`, `network.py`, `cluster.py`, `mind_service.py`) hang off the edges via extras. **Important caveat:** `reasons/` and `reasons_lib/` are near-identical parallel trees (only `check_quotes.py` differs); resolving which is canonical is the first thing to do before reading deeper.

## 3. Module Map

- **Core engine** — `storage.py`, `api.py`, `verify.py`, `derive.py`, `contradictions.py`, `repair.py`, `repair_premises.py`
- **Human interface** — `cli.py` (Typer/argparse), `build_wiki.py`, `export_markdown.py`, `export_card.py`
- **Agent interfaces** — `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `report_belief.py`, `report_gated.py`
- **Reasoning / query services** — `ask.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `propose_update.py`, `cluster.py`, `compact.py`
- **Persistence & format adapters** — `storage.py`, `pg.py`, `import_beliefs.py`, `import_agent.py`, `metadata.py`, `merkle.py`
- **Provenance validation** — `check_stale.py`, `check_quotes.py`, `hash-sources` (in `cli.py`)
- **External integrations** — `llm.py`, `hf.py`, `network.py`, `pubsub.py`
- **Config / infra** — `pyproject.toml`, `.github/workflows/tests.yml`, `CLAUDE.md`, `.claude/skills/reasons`
- **Tests** — `tests/` (≈65 files) with `conftest.py` as the shared fixture base

## 4. Exploration Strategy

1. **Orient** — `CLAUDE.md` and `README.md` (already skimmed) for conventions.
2. **Resolve duplication** — diff `reasons/` vs `reasons_lib/`; pick the canonical tree before reading logic.
3. **Core data model** — `reasons/storage.py` (schema + propagation loop).
4. **Public API** — `reasons/api.py` (functions the rest of the codebase calls).
5. **Entry points** — `reasons/cli.py:main`, then `mcp_server.py:main`.
6. **Reasoning primitives** — `verify.py` → `derive.py` → `contradictions.py` (backtracking) → `repair*.py`.
7. **Service layer** — `ask.py`, `compact.py`, `review*.py` (typical consumers of `api.py`).
8. **Format contract** — `import_beliefs.py` + `export_markdown.py` (defines `beliefs.md`).
9. **Provenance** — `metadata.py`, `merkle.py`, `check_stale.py`, `check_quotes.py`.
10. **Optional subsystems** — `llm.py`, `pg.py`, `pubsub.py`, `network.py`, `cluster.py`, `mind_service.py`.
11. **Tests as documentation** — `tests/conftest.py`, then `test_propagation`-style tests (`test_add_justification.py`, `test_dialectical.py`, `test_backtracking.py`, `test_compact.py`) to confirm behavior.

## Topics to Explore

- [general] `reasons-vs-reasons_lib-duplication` — `reasons/` and `reasons_lib/` are near-identical; determine which is canonical (only `check_quotes.py` differs) before investing in either
- [file] `CLAUDE.md` — Repo-specific agent instructions; cheapest way to learn conventions and non-obvious decisions
- [file] `reasons/storage.py` — Core TMS data model + SQLite schema + propagation/retraction/restoration engine
- [function] `reasons/storage.py:propagate` — (or equivalent) The single most important algorithm: how IN/OUT truth values cascade
- [file] `reasons/api.py` — Public programmatic API consumed by CLI, MCP, and all service modules
- [file] `reasons/cli.py` — Primary entry point; reveals the full command surface
- [function] `reasons/cli.py:main` — CLI dispatcher; the map of every user-facing operation
- [file] `reasons/mcp_server.py` — Agent-facing entry point; how the engine is exposed as MCP tools
- [file] `reasons/contradictions.py` — Nogood handling + dependency-directed backtracking (the defining TMS feature)
- [file] `reasons/derive.py` — How new nodes and SL/CP justifications are constructed
- [file] `reasons/verify.py` — Consistency/truth-value recomputation pass
- [file] `reasons/ask.py` — Query engine built on `api.py`; representative service-layer pattern
- [file] `reasons/import_beliefs.py` — Defines the `beliefs.md` import format (paired with `export_markdown.py`)
- [file] `reasons/metadata.py` — Shared node-metadata vocabulary used by provenance and import/export code
- [file] `tests/conftest.py` — Fixtures and sample belief networks; fastest concrete documentation of intended usage
