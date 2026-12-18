---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Scan: repo

# Reconnaissance: `ftl-reasons` (Truth Maintenance System)

This is a 1979 Doyle TMS reimplementation: a belief network where nodes hold IN/OUT truth values, justifications (SL/CP, plus outlist for non-monotonic defaults) determine belief, and nogoods drive dependency-directed backtracking. Everything — CLI commands, propagation, storage, LLM/embedding integration — is built around that core.

**One immediate observation:** `reasons/` and `reasons_lib/` are near-identical mirror packages shipped side-by-side (both listed in `[tool.setuptools] packages`). `reasons_lib/` is missing only `check_quotes.py` and `merkle.py`. Understanding which is canonical is step one — do not read both in full.

---

## 1. Critical Files

| File | Why it matters |
|------|----------------|
| `pyproject.toml` | Single source of truth for packaging, the two entry points (`reasons`, `reasons-mcp`), optional extras that gate most modules (pg, mcp, llm, cluster, vertex, openai, langfuse), and test config. |
| `reasons/storage.py` | The persistence core — everything else reads/writes through it. Holds the node/justification/nogood schema, SQLite↔Postgres abstraction, and almost certainly the propagation cascade on retract/assert. Start here after config. |
| `reasons/api.py` | The programmatic surface the CLI and MCP server both wrap. Defines the vocabulary (`add`, `retract`, `assert`, `nogood`, `explain`, `trace`) that tests exercise. |
| `reasons/cli.py` | Primary entry point (`reasons.cli:main`). A map of every user-facing command to API calls — fast way to inventory capabilities and defaults. |
| `reasons/network.py` | Likely the in-memory dependency-graph model (justifications, dependents, diamond handling) that storage serializes. Core data structures. |
| `reasons/derive.py` | Derivation of new nodes from existing ones — a core reasoning op that must respect the propagation engine rather than bypass it. |
| `reasons/pg.py` | Postgres backend; shows how storage is abstracted behind a driver interface (or leaks). Key for understanding backend-agnostic constraints (README notes embeddings are SQLite-only). |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp:main`) — exposes the network as MCP tools. Reveals how the API is expected to be used by agents. |
| `reasons/llm.py` | Boundary layer for LangChain/Vertex/OpenAI/Langfuse; clarifies which features are optional and network-dependent. |
| `reasons/mind_service.py` | Service orchestration atop the API — likely the highest-level coherent "agent" workflow; useful for seeing intended end-to-end usage. |
| `tests/conftest.py` | Fixture definitions reveal the canonical construction path (fresh DB, sample networks) and signal which APIs are considered stable/public. |
| `tests/test_backtracking.py` | The hardest-to-get-right behavior (nogood → minimal premise retraction). Encodes the invariants the engine must satisfy. |
| `tests/test_dialectical.py` | Challenge/defend via outlist — the non-monotonic reasoning contract, and the clearest spec of `--unless` semantics. |
| `CLAUDE.md` | Maintainer-authored repo guidance; likely contains architecture intent and conventions not stated in the README. |

*(README already read — it's the definitive behavioral spec for every command.)*

---

## 2. Architecture Sketch

A local-first library: `storage.py` owns persistence (SQLite by default, optional Postgres via `pg.py`) and the propagation engine that computes IN/OUT values by walking justifications — inlists must be IN, outlists OUT — cascading retraction downward and restoring dependents upward without rederivation. A thin `api.py` sits above storage and is then wrapped by two front ends: a CLI (`cli.py`) and an MCP server (`mcp_server.py`). Around the core is a halo of optional capabilities gated by extras — LLM/agent integration (`llm.py`, `import_agent`, `propose_update`, `mind_service`), semantic search (`embeddings`, `cluster`, `hf`), and document interchange (`import_beliefs`, `export_markdown`, `build_wiki`, `check_stale`, `check_quotes`, `merkle`). The parallel `reasons_lib/` tree suggests an unfinished rename or vendored mirror, and is a packaging question rather than an architectural one.

---

## 3. Module Map

**`reasons/`** — main package:
- **Core engine:** `storage.py`, `api.py`, `network.py`, `derive.py`, `contradictions.py`, `verify.py`, `repair.py`/`repair_premises.py`, `merkle.py`
- **Entry points:** `cli.py`, `mcp_server.py`, `mcp_client.py`
- **Interchange / I-O:** `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `compact.py`, `check_stale.py`, `check_quotes.py`, `metadata.py`
- **Review / argumentation:** `review*.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `ask.py`, `review_justifications.py`
- **Integrations (optional extras):** `llm.py`, `hf.py`, `embeddings.py`, `cluster.py`, `network.py`, `pubsub.py`, `mind_service.py`, `pg.py`

**`reasons_lib/`** — shadow copy of `reasons/` lacking `check_quotes.py` and `merkle.py`; determine canonical status before investing time.

**`tests/`** — pytest suite (~2,149 tests), one file per module or behavior; `conftest.py` for fixtures. Acts as the executable spec.

**Root** — `pyproject.toml` (config), `README.md` (behavioral spec), `CLAUDE.md`, `CHANGELOG.md`, `reasons.db` (sample database), `.github/workflows/tests.yml` (CI).

---

## 4. Exploration Strategy

1. **Config first:** `pyproject.toml` + `CLAUDE.md` — establish packaging, entry points, optional deps, and any maintainer notes.
2. **Resolve the duplication:** determine whether `reasons_lib/` is legacy, a mirror, or actively divergent — this determines whether you read one tree or two.
3. **Core data model:** `reasons/storage.py`, then `reasons/network.py` — understand nodes, justifications, nogoods, and how propagation is triggered.
4. **Public surface:** `reasons/api.py`, then `reasons/cli.py:main` — see how commands map onto the engine.
5. **Hard behaviors verified by tests:** `tests/test_backtracking.py` and `tests/test_dialectical.py` — confirm your mental model against the invariants.
6. **Second interface + services:** `reasons/mcp_server.py`, then `reasons/mind_service.py`.
7. **Optional halos:** `reasons/pg.py` (backend abstraction), `reasons/llm.py` (optional integrations), then I/O modules as needed.

---

## Topics to Explore

- [file] `pyproject.toml` — Packaging, both entry points, optional-extras boundaries that gate most modules; read first.
- [file] `CLAUDE.md` — Maintainer-authored architecture intent and conventions not captured in the README.
- [general] `reasons-vs-reasons_lib-duplication` — Determine which package is canonical and whether divergence is intentional; blocks deciding what to read.
- [file] `reasons/storage.py` — Persistence core and likely home of propagation; the schema all other modules depend on.
- [file] `reasons/network.py` — In-memory dependency graph, justifications, dependents, diamond handling.
- [general] `propagation-engine` — Retraction cascade and restoration-without-rederivation; the algorithmic heart of the TMS.
- [file] `reasons/api.py` — Public programmatic surface shared by CLI and MCP server.
- [function] `reasons/cli.py:main` — Command dispatch; fastest inventory of user-facing capabilities and defaults.
- [file] `reasons/derive.py` — Derivation of new nodes; must respect propagation rather than bypass it.
- [file] `reasons/pg.py` — Postgres backend; reveals how storage abstracts (or fails to abstract) backends.
- [file] `reasons/mcp_server.py` — Second entry point; exposes the network as agent-facing MCP tools.
- [file] `reasons/mind_service.py` — Highest-level orchestration; shows intended end-to-end agent usage.
- [file] `tests/conftest.py` — Fixtures reveal canonical construction path and which APIs are treated as stable.
- [file] `tests/test_backtracking.py` — Executable spec for nogood → minimal premise retraction.
- [file] `tests/test_dialectical.py` — Executable spec for outlist semantics and challenge/defend.
