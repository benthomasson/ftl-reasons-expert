---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Scan: repo

# Repository Reconnaissance: ftl-reasons

## 1. Critical Files

1. **`reasons/network.py`** — Almost certainly the core TMS engine: the belief graph (nodes, IN/OUT status), SL/CP justifications with inlists/outlists, and the propagation machinery for retraction cascades and restoration. Every other module either reads this graph, writes to it, or persists it. This is the domain heart.

2. **`reasons/cli.py`** — Declared entry point (`reasons = reasons.cli:main`). The subcommand dispatch is a complete inventory of the feature surface and shows which module implements each user verb. Best single-file orientation map.

3. **`reasons/storage.py`** — Persistence layer and schema. Default backend is SQLite (`reasons.db`); `test_roundtrip.py` and `test_storage.py` indicate full-network serialization. This defines the storage API contract that `pg.py` must also satisfy.

4. **`reasons/pg.py`** — PostgreSQL backend (behind the `pg` extra). Together with `test_pg_dispatch.py`, reading this reveals where the backend abstraction boundary actually sits.

5. **`reasons/__init__.py` + `reasons_lib/__init__.py`** — The tree contains two near-identical packages. `reasons` is a superset by exactly three modules (`check_quotes.py`, `embeddings.py`, `merkle.py`). Whether `reasons_lib` is a shim, a vendored snapshot, or an in-flight refactor **is the single biggest open question** in this recon — resolve it before trusting any module as canonical.

6. **`reasons/contradictions.py`** — Nogood recording and dependency-directed backtracking: the algorithmically distinctive part of Doyle's design (retracting the *responsible premise* with minimal disruption, not an arbitrary node).

7. **`reasons/metadata.py`** — The grounding model: source-file references, content hashes, line pins, and access tags. Underpins `check-stale`, `check-quotes`, `hash-sources`, `pin-lines`, and the `--visible-to` privacy controls threaded through embed/search/report.

8. **`reasons/llm.py`** — The provider seam over the optional LLM extras (langchain-anthropic, vertexai, openai, langfuse). All AI-assisted features (`ask`, `derive`, `review*`, `propose_update`) presumably route through it.

9. **`reasons/derive.py`** — Likely the LLM-driven derivation pipeline that writes new beliefs/justifications into the graph (`test_derive_budget.py` suggests spend/depth limits). The main machine write-path.

10. **`reasons/ask.py`** — Natural-language Q&A over the network (`test_ask.py`, `test_ask_mcp.py`). The flagship read-path; shows how retrieval, justification traces, and the TMS combine.

11. **`reasons/mcp_server.py`** — Second declared entry point (`reasons-mcp`). The tool schema defined here is the agent-facing API contract.

12. **`tests/conftest.py`** — Shared fixtures for a 2,149-test suite (~65 files, roughly one per feature). Its imports will also settle the `reasons` vs `reasons_lib` question definitively.

13. **`CLAUDE.md`** — Agent-authored repo guidance; likely the fastest architecture shortcut available. Read before anything else.

## 2. Architecture Sketch

A dependency-free Python core (`dependencies = []` — stdlib sqlite3/argparse/hashlib only) implements a Doyle-style truth maintenance system: `network.py` maintains a graph of premise and derived nodes with non-monotonic justifications, and runs the propagation engine that cascades retractions, restores dependents, and backtracks through justification graphs when nogoods are recorded. State persists through a swappable storage layer (SQLite by default via `storage.py`, PostgreSQL via the `pg` extra), exposed through two entry points: the CLI (`cli.py`) and an MCP server (`mcp_server.py`). An extras-gated LLM layer (`llm.py` as the provider seam; `ask`, `derive`, `review*`, `verify`, `cluster`, `embeddings`) both reads the graph and writes new justifications into it, while a grounding layer (`metadata.py`, `check_stale.py`, `check_quotes.py`) ties beliefs to source files via hashes and line pins. Interchange and sync use beliefs.md markdown (`import_beliefs.py`/`export_markdown.py`), Hugging Face Hub (`hf.py`), and content-addressed state (`merkle.py`, `pubsub.py`). The glaring anomaly is the near-duplicate `reasons_lib` package — shim, vendored copy, or refactor-in-progress — which must be resolved first.

## 3. Module Map

| Package / Path | Responsibility |
|---|---|
| `reasons/` | The entire product. Internal clusters: **Core TMS** (`network`, `contradictions`, `storage`, `pg`, `merkle`, `metadata`); **CLI & reporting** (`cli`, `compact`, `export_markdown`, `export_card`, `report_belief`, `report_gated`, `build_wiki`); **Source grounding** (`metadata`, `check_stale`, `check_quotes`); **Interchange/sync** (`import_beliefs`, `import_agent`, `export_*`, `hf`, `pubsub`); **LLM/agent layer** (`llm`, `ask`, `derive`, `review`, `review_justifications`, `review_premises`, `verify`, `propose_update`, `repair`, `repair_premises`, `cluster`, `embeddings`, `mind_service`, `api`, `mcp_server`, `mcp_client`) |
| `reasons_lib/` | Near-identical mirror of `reasons` minus `check_quotes`/`embeddings`/`merkle`. Purpose unknown — investigate before anything else |
| `tests/` | Pytest suite, ~1 test file per feature; `conftest.py` is the shared harness |
| `.github/workflows/` | CI — reveals which optional extras are actually exercised |
| `.claude/skills/reasons` | Repo-specific agent skill; secondary |
| Root docs | `CLAUDE.md` (read first), `CHANGELOG.md` (recent trajectory), `pyproject.toml` (read — note the extras matrix defines the layering) |

## 4. Exploration Strategy

1. **Orientation (cheap, high yield):** `CLAUDE.md`, then `CHANGELOG.md` for recent direction; skim `tests.yml` for the CI extras matrix.
2. **Resolve the two-package mystery:** read both `__init__.py` files, `grep -rn reasons_lib`, diff `reasons/storage.py` vs `reasons_lib/storage.py`, and check imports in `tests/conftest.py`. Everything downstream depends on which package is canonical.
3. **Entry point:** `reasons/cli.py:main` → map each subcommand to its implementing module.
4. **Core domain:** `network.py` (node/justification model, propagation semantics), then `contradictions.py` (nogoods + backtracking); confirm understanding against `test_backtracking.py` and `test_dialectical.py`.
5. **Persistence:** `storage.py` schema and round-trip behavior; then `pg.py` for the dispatch pattern.
6. **Grounding:** `metadata.py`, then `check_stale.py`/`check_quotes.py` for the hash/pin lifecycle.
7. **LLM layer:** `llm.py` → `derive.py` → `ask.py`; then the audit cluster (`verify`, `review*`, `repair*`, `propose_update`).
8. **Agent surfaces:** `mcp_server.py`, `api.py`, `mind_service.py`, `import_agent.py`.
9. **Interchange:** `import_beliefs.py`/`export_markdown.py` (beliefs.md format), `hf.py`, `merkle.py`.

## Topics to Explore

- [file] `CLAUDE.md` — Agent-authored repo guide; fastest available architecture summary and conventions
- [general] `reasons-vs-reasons_lib-duplication` — Two near-identical packages (reasons adds check_quotes/embeddings/merkle); resolving which is canonical gates every other conclusion
- [function] `reasons/cli.py:main` — Declared entry point; the dispatch table is a complete feature inventory
- [file] `reasons/network.py` — Core TMS engine: nodes, justifications, propagation, cascades, restoration
- [general] `justification-semantics` — SL vs CP justifications, inlist/outlist non-monotonic reasoning, nogoods, dependency-directed backtracking — the domain vocabulary used everywhere
- [file] `reasons/contradictions.py` — Nogood recording and minimal-disruption backtracking; the algorithmic heart of the system
- [file] `reasons/storage.py` — SQLite persistence and schema; defines the storage contract
- [file] `reasons/pg.py` — PostgreSQL backend and backend-dispatch mechanism
- [file] `reasons/metadata.py` — Sources, hashes, line pins, access tags — the grounding model behind check-stale/check-quotes
- [file] `reasons/llm.py` — Provider seam for all LLM extras; every AI feature routes through it
- [file] `reasons/derive.py` — LLM-driven belief derivation with budget control; the main machine write-path
- [file] `reasons/ask.py` — NL Q&A over the belief graph; flagship read-path (see also test_ask_mcp)
- [file] `reasons/mcp_server.py` — Second entry point; the agent-facing tool contract
- [file] `tests/conftest.py` — Shared fixtures for 2,149 tests; also settles canonical imports
- [file] `reasons/import_beliefs.py` — The beliefs.md interchange format; a headline round-trip workflow shared with export_markdown
