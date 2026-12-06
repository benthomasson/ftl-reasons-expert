---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files

| File | Why it matters |
|------|---------------|
| `pyproject.toml` | Declares both entry points (`reasons.cli:main`, `reasons.mcp_server:main`), both packages (`reasons`, `reasons_lib`), zero hard deps, and every optional extra (`pg`, `cluster`, `mcp`, `llm`, `api`). This is the map of what's core vs. bolted on. |
| `README.md` + `CLAUDE.md` | Domain primer. The README fully specifies the data model (IN/OUT nodes, premises, SL/CP justifications, outlist, nogoods, cascade, restoration). `CLAUDE.md` likely adds conventions for this exact codebase. Read before code. |
| `reasons/cli.py` | Primary entry point. Maps every user command to internal calls — the single best index of what the package *does*. |
| `reasons/mcp_server.py` | Second entry point (MCP server). Shows how the same core is exposed to LLM agents. |
| `reasons/storage.py` | Almost certainly the schema + persistence layer (SQLite default per README). Defines node/justification/nogood records — the shared data model everything else consumes. |
| `reasons/network.py` | The reasoning engine itself: dependency graph, retraction cascade, restoration. The core of Doyle's TMS lives here. |
| `reasons/derive.py` | Derivation logic — creating nodes with justifications and wiring antecedents. Central to how beliefs are constructed. |
| `reasons/contradictions.py` | Nogoods + dependency-directed backtracking. This is the "smart retraction" feature that distinguishes a TMS from a naive boolean store. |
| `reasons/api.py` | The programmatic / public API surface (installed as `api` extra too). Reveals the stable contract independent of CLI. |
| `reasons/pg.py` | Alternative Postgres backend. Any storage abstraction (`storage` vs `pg`) must be reconciled here — check dispatch logic. |
| `reasons/llm.py` | LLM integration layer; part of the `llm` extra. Downstream of `ask.py`, `propose_update.py`, `report_belief.py`. |
| `reasons/metadata.py` | Node metadata schema (access tags, sources, visibility). Cross-cutting — likely used by nearly every module. |
| `reasons/import_beliefs.py` | The primary external interop path (`beliefs.md` format, auto-detecting `nogoods.md`). Representative of the import/export family. |
| `tests/conftest.py` | Best executable documentation of how to instantiate a network and assert on cascades; reveals fixture shapes you'll reuse. |
| `reasons_lib/*` | A near-mirror of `reasons/` (missing only `check_quotes.py`), also installed as a package. Must understand its relationship — legacy vendored copy, or the library beneath the CLI. |
| `reasons/__init__.py` | Public exports. Small file but defines the canonical import surface for the package. |

## 2. Architecture Sketch

Two installed packages — `reasons` (application/CLI) and `reasons_lib` (near-identical mirror, likely a vendored/legacy library) — both ship. `reasons.cli` and `reasons.mcp_server` are the two entry points; both delegate through `api.py`/`mind_service.py` into a reasoning engine (`network.py`, `derive.py`, `contradictions.py`, `repair*.py`) that operates on a justification graph with IN/OUT truth values, cascading retraction, automatic restoration, outlist-based defaults, and nogood-driven backtracking. Persistence is abstracted over SQLite (`storage.py`) with an optional Postgres backend (`pg.py`) and identity/hashing helpers (`merkle.py`, `metadata.py`). Around that core sit interop modules (import/export of `beliefs.md`, cards, wiki, HF), integrity/content checks (`check_stale.py`, `check_quotes.py`, `compact.py`), and optional LLM tooling (`llm.py`, `ask.py`, `cluster.py`, `propose_update.py`). All hard dependencies are empty; every external integration is behind an extra.

## 3. Module Map

- **Core reasoning engine** — `network.py`, `derive.py`, `contradictions.py`, `repair.py`, `repair_premises.py`, `verify.py`, `propose_update.py`, `review*.py`
- **Persistence & identity** — `storage.py`, `pg.py`, `metadata.py`, `merkle.py`
- **Interfaces / entry points** — `cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`, `pubsub.py`
- **Interop (I/O formats)** — `import_beliefs.py`, `import_agent.py`, `export_card.py`, `export_markdown.py`, `build_wiki.py`, `hf.py`
- **Content integrity & presentation** — `check_stale.py`, `check_quotes.py`, `compact.py`
- **LLM / AI-assisted reasoning** — `llm.py`, `ask.py`, `cluster.py`, `report_belief.py`, `report_gated.py`
- **Tests** — `tests/` (one test file per module; use as behavior specs)
- **Config & docs** — `pyproject.toml`, `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `.github/workflows/tests.yml`

## 4. Exploration Strategy

Read docs for the domain model first (`README.md` → `CLAUDE.md`), then `pyproject.toml` to see the two packages and entry points, then `tests/conftest.py` to learn instantiation idioms. Move into the data layer (`storage.py`, `metadata.py`) to lock in the record schema, then the reasoning core (`network.py`, `derive.py`, `contradictions.py`) which is where the semantics live. Only then read `cli.py`/`api.py`/`mcp_server.py` as thin facades over that core, followed by storage alternates (`pg.py`), interop (`import_beliefs.py`, `export_markdown.py`), and finally the optional LLM/integrity layers. Resolve the `reasons` vs `reasons_lib` duplication early — treat it as a decision point, not an accident.

## Topics to Explore

- [file] `README.md` — Domain model for the TMS: nodes, premises, SL/CP justifications, outlist, nogoods, cascades. Read first; every module uses this vocabulary.
- [file] `pyproject.toml` — Entry points, dual packages (`reasons`, `reasons_lib`), and optional extras that delineate core vs. bolted-on subsystems.
- [general] `truth-maintenance-system` — Doyle 1979 TMS semantics (IN/OUT, justification validity, non-monotonic outlist). This is the conceptual root of everything else.
- [file] `tests/conftest.py` — Fixture contract for constructing networks; the fastest executable map of the API you'll reuse in manual experiments.
- [file] `reasons/storage.py` — SQLite schema and record types; defines the shared data model consumed by the engine.
- [file] `reasons/metadata.py` — Node metadata (sources, access tags, visibility). Cross-cutting; needed to interpret imports and exports.
- [file] `reasons/network.py` — Core dependency graph: propagation, retraction cascade, restoration. The heart of the system.
- [file] `reasons/derive.py` — Creates justified nodes and wires antecedents; the constructor path for every belief.
- [file] `reasons/contradictions.py` — Nogood detection and dependency-directed backtracking; the feature that separates a TMS from a plain boolean store.
- [file] `reasons/cli.py` — Primary entry point. Every command (`add`, `retract`, `challenge`, `defend`, `trace`, `explain`, …) maps to a core call — best index of capability.
- [function] `reasons/cli.py:main` — Top-level dispatch; reveals argument conventions and which modules each command touches.
- [file] `reasons/api.py` — Programmatic API surface; the stable contract underneath both the CLI and MCP servers.
- [file] `reasons/mcp_server.py` — Second entry point; shows how TMS is exposed to LLM agents via MCP.
- [file] `reasons/pg.py` — Postgres backend; check for a storage dispatch/abstraction shared with `storage.py`.
- [file] `reasons/import_beliefs.py` — Primary external import (`beliefs.md` + auto-detected `nogoods.md`); representative of the whole interop family.
- [general] `reasons-vs-reasons_lib-duplication` — The two packages are near-identical and both installed (`reasons_lib` lacks `check_quotes.py`). Determine which is canonical and whether this is a vendored copy or migration in progress.
