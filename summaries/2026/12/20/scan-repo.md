---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Scan: repo

# Repository Reconnaissance: ftl-reasons

## 1. Critical Files

1. **`reasons/network.py`** — The core TMS engine. Almost certainly holds the node/justification data model, IN/OUT propagation, retraction cascades, restoration, and the backtracking hooks. Every other module in the package composes on top of this. Highest-value file in the repo.
2. **`reasons/cli.py`** — Primary entry point (`reasons = reasons.cli:main`). Its subcommand dispatch is a complete map of the system's feature surface — each command reveals which module owns which operation.
3. **`reasons/storage.py`** — Persistence layer. The committed `reasons.db` at the repo root confirms SQLite is the default store; the schema and round-trip logic here defines the durability contract.
4. **`reasons/api.py`** — Programmatic facade. Likely the stable surface used by `mcp_server`, `mind_service`, and the test suite; understanding it tells you how components are composed without the CLI.
5. **`reasons/mcp_server.py`** — Second installed entry point (`reasons-mcp`). Exposes TMS operations to LLM agents via MCP — key to understanding the intended AI-assistant usage model.
6. **`reasons/contradictions.py`** — Nogood recording and dependency-directed backtracking: the most algorithmically distinctive part of a TMS (choosing which *premise* to retract, not an arbitrary node).
7. **`reasons/metadata.py`** — Shared metadata types: source references, content hashes, line pins. Referenced by grounding, export, and repair features across many modules — likely shared vocabulary for the whole package.
8. **`reasons/check_stale.py`** — Source-freshness checking (whole-file hashes, pinned-line hashing, MOVED detection). A distinctive feature tying beliefs to live source files; complex enough to have three dedicated test files.
9. **`reasons/derive.py`** — LLM-driven derivation of new beliefs; the center of the agent workflow (derive → review → verify → repair).
10. **`reasons/llm.py`** — LLM provider abstraction behind the optional extras (anthropic, vertexai, langfuse, openai). Also the model for how this repo handles optional dependencies repo-wide.
11. **`reasons/verify.py`** — Verification of derived claims/quotes against sources; the gatekeeper of the derive pipeline.
12. **`reasons/pg.py`** — Optional Postgres backend (`psycopg`). Read alongside `storage.py` to understand the backend abstraction and dispatch (see `test_pg_dispatch.py`).
13. **`tests/conftest.py`** — Shared fixtures (temp DBs, seeded networks). With 2,149 tests across ~63 files, the test suite is the de facto behavior spec; conftest shows canonical setup.
14. **`CLAUDE.md`** — Repo-level orientation and conventions (paired with `.claude/skills/reasons`). Fastest way to orient before reading code.

## 2. Architecture Sketch

The system is a layered, library-first application: a **stdlib-only core TMS engine** (`network.py` + `contradictions.py`) implementing Doyle's belief network with IN/OUT propagation, SL/CP justifications, nogoods, and dependency-directed backtracking; a **persistence layer** (`storage.py` on SQLite by default, `pg.py` as an optional Postgres backend, `merkle.py` for content snapshots); and a set of **interface adapters** — an argparse CLI (`cli.py`), an MCP server for LLM agents (`mcp_server.py`), a programmatic API (`api.py`), plus service/event plumbing (`mind_service.py`, `pubsub.py`). Around the core sit two distinctive subsystems: **source grounding** (nodes reference source files with content hashes, line pins, and verbatim quotes, validated by `check_stale.py`/`check_quotes.py`/`verify.py`) and an **LLM-assisted curation workflow** (`derive`, `ask`, `review*`, `repair*`, `propose_update`, `compact`, `cluster`) that treats the belief network as an agent's auditable knowledge base. Notably, `pyproject.toml` declares **zero runtime dependencies** — everything heavy is an optional extra, so optional modules must use guarded/lazy imports. The main open question is the near-complete duplication between `reasons/` and `reasons_lib/` (the latter lacks `check_quotes`, `embeddings`, `export_card`, `merkle`); entry points point to `reasons/`, so it's likely canonical, but confirm early.

## 3. Module Map

| Area | Modules | Responsibility |
|---|---|---|
| **Core engine** | `network.py`, `contradictions.py`, `api.py` | Nodes, justifications, propagation, nogoods, backtracking, challenge/defend |
| **Persistence** | `storage.py`, `pg.py`, `merkle.py` | SQLite default, optional Postgres, content-hashed snapshots |
| **Interfaces** | `cli.py`, `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `pubsub.py` | Human CLI, agent MCP access, long-running service, event bus |
| **Source grounding** | `metadata.py`, `check_stale.py`, `check_quotes.py`, `verify.py` | Tie beliefs to files: hashes, line pins, quote verification, staleness |
| **LLM/agent workflow** | `llm.py`, `derive.py`, `ask.py`, `review*.py`, `repair*.py`, `propose_update.py`, `report_*.py`, `compact.py`, `cluster.py`, `embeddings.py` | AI-assisted belief derivation, critique, repair, summarization, semantic search |
| **Import/export** | `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `hf.py` | Markdown/JSON/Hugging Face interop |
| **`reasons_lib/`** | (mirror subset of the above, minus 4 modules) | Unclear — investigate relationship to `reasons/` |
| **`tests/`** | 63 files, 2,149 tests | Behavior specification; `conftest.py` is the shared setup |
| **Root** | `pyproject.toml`, `CLAUDE.md`, `.claude/skills/reasons`, `reasons.db`, `.github/workflows/tests.yml` | Packaging (zero deps + extras), agent docs, CI, committed dev DB |

## 4. Exploration Strategy

1. **Orient on docs**: `CLAUDE.md` and the `.claude/skills/reasons` directory — conventions and likely an architecture summary.
2. **Map the surface**: `reasons/cli.py:main` — every subcommand is a pointer to the module that implements it.
3. **Read the engine**: `reasons/network.py` — data model (Node, Justification, outlists), propagation, cascade/restoration. This is the longest stop; everything else references these semantics.
4. **Understand persistence**: `reasons/storage.py` (schema, round-trips), then `reasons/pg.py` for the backend dispatch pattern.
5. **See the composition**: `reasons/api.py` — how the pieces are wired together programmatically.
6. **Tackle the signature algorithm**: `contradictions.py` + `test_backtracking.py`, `test_nogood_id.py`, `test_dialectical.py` — nogoods, backtracking, challenge/defend.
7. **Grounding subsystem**: `metadata.py` → `check_stale.py` → `check_quotes.py`/`verify.py` — the source-pinning model.
8. **Agent layer**: `llm.py` → `derive.py` → `review*.py`/`repair*.py` → `mcp_server.py` — how LLMs read and write the belief network.
9. **Confirm test contracts**: `tests/conftest.py`, then skim `test_example.py` and `test_roundtrip.py` for canonical usage.
10. **Resolve the duplication**: diff a couple of `reasons/` vs `reasons_lib/` files and check which package the tests import — this determines the true source of truth.

## Topics to Explore

- [file] `CLAUDE.md` — Repo-level conventions and architecture notes; the fastest orientation before touching code
- [file] `reasons/cli.py` — Primary entry point; its subcommand dispatch maps every feature to its owning module
- [function] `reasons/cli.py:main` — Argument parsing and command routing; a complete index of the system's surface
- [file] `reasons/network.py` — The core TMS engine: node model, SL justifications, outlists, propagation, cascades, restoration
- [general] `nogoods and dependency-directed backtracking` — The signature algorithm (in `contradictions.py`): tracing contradictions back to the responsible premise with minimal disruption
- [file] `reasons/storage.py` — SQLite schema and node/justification round-trips; the durability contract behind `reasons.db`
- [file] `reasons/pg.py` — Optional Postgres backend; reveals the storage abstraction and dispatch mechanism
- [file] `reasons/api.py` — Programmatic facade used by MCP, services, and tests; shows how components compose
- [file] `reasons/mcp_server.py` — Agent-facing entry point (`reasons-mcp`); defines how LLM assistants interact with the belief network
- [file] `reasons/metadata.py` — Shared metadata types: source references, hashes, line pins — the vocabulary of the grounding subsystem
- [file] `reasons/check_stale.py` — Source-freshness checking with pinned-line hashes and MOVED detection; the most intricate grounding feature
- [file] `reasons/derive.py` — LLM-driven belief derivation; the hub of the propose → review → verify → repair workflow
- [file] `reasons/llm.py` — LLM provider abstraction over optional extras (Anthropic, Vertex, Langfuse, OpenAI); template for lazy-import patterns repo-wide
- [file] `tests/conftest.py` — Shared fixtures showing canonical setup; gateway to the 2,149-test behavior spec
- [general] `reasons vs reasons_lib package duplication` — Nearly identical packages with divergent file sets; entry points point to `reasons/`, but the relationship (fork? generated copy? embedded variant?) must be confirmed before editing anything
