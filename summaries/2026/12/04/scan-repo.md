---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Scan: repo

# Recon Notes: `ftl-reasons`

## Key observations up front

- **Two nearly-identical packages** exist: `reasons/` (33 files) and `reasons_lib/` (32 files, same names minus `merkle.py`). `pyproject.toml` ships **both**. `reasons` is the one wired to the entry points (`reasons.cli:main`, `reasons.mcp_server:main`). This duplication is the single biggest thing to resolve before diving deep — is `reasons_lib` a library-facing rename, a vendored snapshot, or dead weight?
- **Zero required dependencies.** This is a stdlib-first project; every external concern (Postgres, MCP, LLM, embeddings, Langfuse) is gated behind an extra. That means the *core* (TMS engine + SQLite persistence) is self-contained.
- **`network.py` is almost certainly the belief network graph**, not HTTP networking (see `test_network.py`, `test_network_cache.py`, `test_dialectical.py`). This is the most important object to find.
- **`api.py` is likely the Anthropic/LangChain integration** (the `api` extra requires `langchain-anthropic`), not the public programmatic API — the public surface is probably CLI + `Network`/`storage`.
- **`propagate`** is a command but has no dedicated file — propagation likely lives inside `storage.py` or `network.py`. Worth locating early.
- `reasons_lib` lacks `merkle.py`, so `reasons/merkle.py` is the freshest addition (likely source-hash pinning for `check-stale` / `hash-sources`).

---

## 1. Critical Files

| File | Why it matters |
|------|----------------|
| `pyproject.toml` | Entry points, extras (pg/mcp/llm/cluster), and the **two-package** declaration. Ground truth for what's shipped. |
| `reasons/cli.py` | **Primary entry point.** Argparse surface enumerates every capability; `main()` is the dispatch map for the whole product. |
| `reasons/network.py` | Almost certainly the in-memory **belief graph** (`Network`, `Node`, `Justification`, `Nogood`) — the core data model of the TMS. |
| `reasons/storage.py` | **SQLite persistence** + likely propagation/cascade logic. Round-trip schema == the real data model. `test_storage.py` is authoritative here. |
| `reasons/contradictions.py` | **Nogoods + dependency-directed backtracking** — the hardest and most distinctive algorithm in the repo. |
| `reasons/derive.py` | SL/CP justification evaluation and derivation; the retraction/restoration cascade almost certainly begins here. |
| `reasons/verify.py` | Consistency checking of IN/OUT state vs. justifications — fastest way to validate your mental model of propagation. |
| `reasons/mcp_server.py` | **Second entry point.** Exposes the belief graph as an MCP tool server; shows which operations are considered "public reasoning verbs." |
| `reasons/pg.py` | Postgres backend — the *only* alternative storage backend; used to separate "engine" from "persistence." |
| `reasons/merkle.py` | Content hashing for `hash-sources` / `check-stale` / `pin sources` — small but load-bearing for the staleness features. |
| `reasons/llm.py` + `reasons/api.py` | Optional LLM layer (`ask`, `compact`, `cluster` sit on top). Flagged by the `llm` and `api` extras. |
| `tests/conftest.py` | Test fixtures are the de-facto public API contract — will reveal how a `Network` is constructed and seeded. |
| `CLAUDE.md` | Contributor conventions & invariants for this repo; often documents decisions the code doesn't. |

---

## 2. Architecture Sketch

`reasons` is a **CLI-first Truth Maintenance System** layered as: `cli.py` → an in-memory `Network` (nodes, SL/CP justifications, outlists, nogoods) in `network.py` → a persistence/engine layer in `storage.py` (SQLite by default, `pg.py` for Postgres). Propagation is a graph-walk that recomputes IN/OUT from justifications and cascades retraction/restoration; `contradictions.py` implements the nogood-driven backtracking that picks the responsible premise. A second surface, `mcp_server.py`, exposes the same network as MCP tools for agent use. Everything else is peripheral: import/export (`import_beliefs`, `export_*`, `build_wiki`), presentation/LLM helpers (`ask`, `compact`, `cluster`, `llm`, `api`), and integrations (`hf`, `pubsub`, `mind_service`, `mcp_client`). The duplication of `reasons/` and `reasons_lib/` suggests an in-progress split between a CLI package and an importable library package.

---

## 3. Module Map

**Core engine (stdlib)**
- `network.py` (graph model), `storage.py` (persistence + propagation), `derive.py` (justification evaluation), `contradictions.py` (nogoods/backtracking), `verify.py`, `repair.py`, `repair_premises.py`

**Entry points / transport**
- `cli.py`, `mcp_server.py`, `mcp_client.py`, `mind_service.py`

**Import / Export / Interchange**
- `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `hf.py`

**Presentation / LLM layer**
- `ask.py`, `compact.py`, `cluster.py`, `llm.py`, `api.py` (Anthropic), `network` caching in `network.py`

**Reasoning workflows / governance**
- `check_stale.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`

**Infrastructure**
- `storage.py` / `pg.py` (backends), `metadata.py`, `merkle.py`, `pubsub.py`

**Docs & meta**
- `README.md`, `CLAUDE.md`, `.claude/skills/reasons`, `tests/`

---

## 4. Exploration Strategy

1. **Orient on intent & shipping:** `pyproject.toml` → `README.md` → `CLAUDE.md` (especially for the `reasons` vs `reasons_lib` decision).
2. **Find the map:** `reasons/cli.py` (`main`) — it enumerates every verb and therefore every module you'll need.
3. **Read the model before the algorithm:** `reasons/network.py`, then `storage.py` (schema + propagation). Use `tests/conftest.py` and `tests/test_storage.py` to confirm object shape.
4. **Then the hard reasoning:** `derive.py` → `contradictions.py` → `verify.py` → `repair*`. Cross-check with `test_derive.py`, `test_contradictions.py`, `test_dialectical.py`, `test_check_stale_issue25.py`.
5. **Then the second surface:** `mcp_server.py` + `mcp_client.py`, using `test_mcp_server.py`/`test_ask_mcp.py`.
6. **Only after that:** optional integrations (`pg.py`, `llm.py`/`api.py`, `cluster.py`, `hf.py`) — they're all behind extras and can't affect core semantics.
7. **Last:** import/export and workflow modules — they're shallow adapters once the model is clear.

---

## Topics to Explore

- [file] `pyproject.toml` — Entry points, extras, and the two-package (`reasons` + `reasons_lib`) shipping decision.
- [file] `reasons/cli.py` — Primary entry point; arg-parser enumerates the entire product surface.
- [function] `reasons/cli.py:main` — Dispatch map connecting every CLI verb to its module; the quickest index of the codebase.
- [file] `reasons/network.py` — Likely the core TMS object model: `Network`, `Node`, `Justification`, `Nogood`.
- [file] `reasons/storage.py` — SQLite persistence + (likely) the propagation/cascade engine; defines the real schema.
- [file] `reasons/derive.py` — SL/CP justification evaluation and derivation; entry point of retraction/restoration cascades.
- [file] `reasons/contradictions.py` — Nogood recording and dependency-directed backtracking (signature algorithm).
- [file] `reasons/verify.py` — Consistency checker between stored state and justification validity; fastest mental-model validator.
- [file] `reasons/mcp_server.py` — Second entry point; exposes the belief graph as MCP tools and indicates the "public reasoning verbs."
- [file] `tests/conftest.py` — Test fixtures are the de-facto programmatic API contract for building/seeding a `Network`.
- [file] `tests/test_storage.py` & `tests/test_contradictions.py` — Highest-signal tests for propagation, cascade, and backtracking behavior.
- [file] `reasons/merkle.py` — Source-hash pinning for `hash-sources` / `check-stale`; smallest file with outsized semantic weight.
- [file] `CLAUDE.md` — Contributor conventions and invariants, including any ruling on `reasons` vs `reasons_lib`.
- [general] `justification-types` — SL vs CP vs outlist (non-monotonic) semantics; the concept that unifies derive, contradictions, and verify.
- [general] `reasons-vs-reasons_lib` — Resolve the duplicate package: library namespace, compatibility shim, or unfinished refactor?
