---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Scan: repo

# Recon: `ftl-reasons`

**First, one structural red flag worth resolving early:** the repo ships two near-identical package trees, `reasons/` and `reasons_lib/`. `pyproject.toml` declares both under `[tool.setuptools] packages`, but only `reasons` is exposed via the console scripts (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`). `reasons_lib/` is missing `check_quotes.py` and `merkle.py` and has no console entry — it is almost certainly a stale copy or a compatibility shim. **Do not read both.** Treat `reasons/` as authoritative and confirm `reasons_lib` is a re-export/legacy tree before spending time on it.

---

## 1. Critical Files

| File | Why it matters |
|---|---|
| `reasons/network.py` | Almost certainly the TMS engine itself — nodes, justifications, IN/OUT truth values, the retraction cascade, restoration. The README's whole thesis lives here. |
| `reasons/storage.py` | Persistence layer: SQLite schema for nodes, justifications, inlists/outlists, nogoods, propagation log. Everything else is written against this shape. |
| `reasons/cli.py` | Primary entry point (`reasons.cli:main`). ~40 subcommands; reading the dispatch table is the fastest map of the feature surface. |
| `reasons/api.py` | The programmatic interface the rest of the codebase and MCP server call into. Shows the "real" contract vs. CLI sugar. |
| `reasons/derive.py` | Derivation + token-budgeted search (see `test_derive_budget.py`), and likely where dependency-directed backtracking lives. |
| `reasons/contradictions.py` | Nogood recording/detection — the trigger for backtracking. Core to the "minimal disruption premise retraction" claim. |
| `reasons/metadata.py` | Shared metadata/type helpers: sources, line pins, hashes, access tags. Touched by nearly every feature module. |
| `reasons/verify.py` | Invariant checker over the belief graph — doubles as executable documentation of what a *valid* network means. |
| `reasons/pg.py` | Alternate Postgres backend with dispatch logic (`test_pg_dispatch.py`). Reveals the storage abstraction seam. |
| `reasons/llm.py` | Optional LLM/Vertex/OpenAI/Langfuse integration — clarifies where "reasoning" ends and model calls begin. |
| `reasons/embeddings.py` | Semantic search over any OpenAI-compatible endpoint; deliberately SQLite-only, with subtle batching/normalization rules. |
| `reasons/mcp_server.py` | Second entry point; the agent-facing surface. Shows what capabilities are exposed beyond the CLI. |
| `tests/conftest.py` | Fixtures for DB setup — the cheapest way to see a minimal working network instantiated. |
| `CLAUDE.md` / `pyproject.toml` | CLAUDE.md holds repo-specific agent conventions; pyproject defines extras that gate which modules even import. |

---

## 2. Architecture Sketch

`reasons/` is a **layered TMS library with three front-ends**: a `click`-style CLI (`cli.py`), a programmatic API (`api.py`), and an MCP server (`mcp_server.py`), all delegating to a shared core. The core is a **graph engine in `network.py`** operating on nodes and justifications (SL and CP types, with inlist/outlist for non-monotonic defaults), persisted through a **storage abstraction** (`storage.py` for SQLite, `pg.py` for Postgres with a dispatch seam). Contradictions recorded as **nogoods** (`contradictions.py`) drive **dependency-directed backtracking** (`derive.py`) that retracts the responsible premise and cascades. Around that core sits a **feature belt** of single-purpose modules — import/export (`import_beliefs`, `export_markdown`, `build_wiki`, `export_card`), staleness/quote auditing (`check_stale`, `check_quotes`, `merkle`, `metadata`), dialectics (`review`, `review_premises`, `review_justifications`, `repair*`, `propose_update`), semantic search (`embeddings`, `cluster`, `compact`), and optional LLM/network integrations. Optionality is enforced via `pyproject` extras (`pg`, `mcp`, `llm`, `cluster`, `api`), so imports should be lazy — worth confirming.

---

## 3. Module Map

- **Entry points / surfaces:** `cli.py`, `api.py`, `mcp_server.py`, `mcp_client.py`
- **Core engine:** `network.py`, `derive.py`, `contradictions.py`, `verify.py`, `propagate`-related logic
- **Persistence & schema:** `storage.py`, `pg.py`, `metadata.py`, `merkle.py`
- **Truth-maintenance features:** `repair.py`, `repair_premises.py`, `propose_update.py`, `review*.py`, `report_*.py`, `check_stale.py`
- **Dialectical / argumentation:** `ask.py`, `contradictions.py`, `propose_update.py`, `report_gated.py`
- **Ingest & export:** `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `compact.py`, `hf.py`
- **Retrieval & clustering:** `embeddings.py`, `cluster.py`, `network.py` (careful — name collision with the graph engine)
- **Integrations:** `llm.py`, `mind_service.py`, `pubsub.py`, `hf.py`
- **Tests:** `tests/` — 2,149 tests, heavily behavior-named (`test_backtracking.py`, `test_defeat_with_scope.py`, `test_dangling_dependents.py`), effectively a spec.
- **Legacy/duplicate:** `reasons_lib/` — unverified mirror; treat as suspect until proven otherwise.

---

## 4. Exploration Strategy

1. **Contract first:** `README.md` → `CLAUDE.md` → `pyproject.toml` extras. Establish vocabulary and what's optional.
2. **Shape of a belief:** `tests/conftest.py` then `reasons/storage.py`. Learn the schema before the algorithm.
3. **The algorithm:** `reasons/network.py` — propagation, cascade, restoration.
4. **The interesting part:** `reasons/contradictions.py` → `reasons/derive.py` — nogoods and backtracking.
5. **Invariants:** `reasons/verify.py` — read *after* the engine, as a correctness checklist.
6. **Surfaces:** `reasons/api.py` → `reasons/cli.py` (skim the dispatch table, don't read every command body) → `reasons/mcp_server.py`.
7. **Backend seam:** `reasons/pg.py` to see how far the storage abstraction actually reaches.
8. **Then outward** into features, in the order you need them — do not read all 38 modules.

---

## Topics to Explore

- [file] `reasons/network.py` — The TMS engine: node truth values, justification validity, retraction cascade, and restoration. Everything else is a client of this.
- [file] `reasons/storage.py` — The SQLite schema for nodes, justifications, inlists/outlists, and nogoods; defines the data contract the whole codebase shares.
- [file] `reasons/cli.py` — Primary entry point and the fastest high-level map of the ~40 supported operations.
- [file] `reasons/contradictions.py` — Nogood recording and detection: the trigger event for dependency-directed backtracking.
- [file] `reasons/derive.py` — Derivation and backtracking: how a nogood becomes a minimal-disruption premise retraction.
- [file] `reasons/api.py` — The programmatic contract used by the MCP server and scripts; distinguishes real API from CLI sugar.
- [file] `reasons/verify.py` — Executable specification of what a well-formed belief network is; best read as a checklist after the engine.
- [file] `reasons/pg.py` — Postgres backend and dispatch: reveals where the storage abstraction genuinely holds versus leaks.
- [file] `reasons/metadata.py` — Shared source/line-pin/hash/tag metadata touched by nearly every feature module; a hidden hub.
- [file] `reasons/mcp_server.py` — Second entry point; shows the agent-facing capability surface and how it differs from the CLI.
- [file] `tests/conftest.py` — Minimal fixture-constructed network; the cheapest on-ramp to a working example of the data model.
- [function] `reasons/cli.py:main` — The subcommand dispatch root; enumerates the feature surface in one place.
- [general] `reasons-vs-reasons_lib` — Resolve the duplicate package trees before reading anything twice; determine whether `reasons_lib/` is legacy, shim, or dead weight.
- [general] `justification-types` — SL vs CP justifications and inlist/outlist semantics; the conceptual core that `network.py` implements.
- [general] `optional-dependency-gating` — How `pg`, `mcp`, `llm`, `cluster`, `api` extras control imports; determines what actually loads in a bare install.
