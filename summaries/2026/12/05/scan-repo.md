---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Scan: repo

A caveat: file contents were not provided, so this is inferred from structure, names, README, tests, and packaging metadata.

## Critical Files

1. `reasons/cli.py` — Primary installed entry point (`reasons = reasons.cli:main`); reveals the real command surface and how commands map to the API.
2. `reasons/api.py` — Likely the public façade/contract used by CLI, MCP, and tests; central orchestration layer.
3. `reasons/storage.py` — Most important core file: node/justification/nogood persistence, truth-value propagation, retraction/restoration, and likely SQLite schema.
4. `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking; this is the project’s key differentiator.
5. `reasons/derive.py` — Derivation/explanation/budget behavior; likely important for tracing how conclusions are produced.
6. `reasons/metadata.py` — Source metadata and hashing; underpins `check-stale`, provenance, and source pinning.
7. `reasons/import_beliefs.py` — Import path for `beliefs.md`; important external interchange format and likely auto-detects nogoods.
8. `reasons/export_markdown.py` — Markdown export; pair with import to understand round-trip compatibility.
9. `reasons/mcp_server.py` — Secondary installed entry point (`reasons-mcp = reasons.mcp_server:main`); exposes the system over MCP.
10. `reasons/llm.py` — Shared optional LLM plumbing for ask/review/propose/repair workflows.
11. `reasons/pg.py` — Postgres persistence/backend dispatch; important if SQLite is not the only storage mode.
12. `reasons/verify.py` — Integrity/consistency checks; useful for learning invariants maintained by storage/backtracking.
13. `reasons_lib/__init__.py` — The repo contains a near-duplicate `reasons_lib` package with almost all the same modules. Resolve whether it is a compatibility mirror, stale fork, or generated duplicate before reading both trees.
14. `tests/test_backtracking.py` — Executable specification for nogood/backtracking behavior; often faster to understand than implementation alone.
15. `README.md`, `CLAUDE.md`, `pyproject.toml` — Orientation: commands, optional dependency boundaries, entry points, and any repo-specific agent instructions.

## Architecture Sketch

This appears to be a layered Truth Maintenance System with a zero-dependency core. `reasons/cli.py` and `reasons/mcp_server.py` are adapters over a public API/service layer in `reasons/api.py`. The core engine lives in `reasons/storage.py` and `reasons/contradictions.py`, where nodes, justifications, nogoods, IN/OUT propagation, retraction cascades, and dependency-directed backtracking are implemented. Provenance and interchange are handled by `metadata.py`, `check_stale.py`, `import_beliefs.py`, and `export_markdown.py`. Optional LLM/agent/review/repair/HF/cluster functionality sits above the core and depends on modules such as `llm.py`; `pg.py` is an alternate persistence backend. The parallel `reasons_lib` package is suspicious and should be checked early.

## Module Map

- **Entry points / adapters**: `reasons/cli.py`, `reasons/mcp_server.py`, `reasons/mcp_client.py`, `reasons/api.py`, `reasons/mind_service.py`
- **Core TMS engine**: `reasons/storage.py`, `reasons/contradictions.py`, `reasons/derive.py`, `reasons/verify.py`, `reasons/merkle.py`
- **Provenance / infrastructure**: `reasons/metadata.py`, `reasons/check_stale.py`, `reasons/pg.py`, `reasons/pubsub.py`, `reasons/network.py`, `reasons/hf.py`
- **Knowledge interchange / reporting**: `reasons/import_beliefs.py`, `reasons/import_agent.py`, `reasons/export_markdown.py`, `reasons/export_card.py`, `reasons/build_wiki.py`, `reasons/compact.py`, `reasons/report_belief.py`, `reasons/report_gated.py`
- **LLM and higher-level workflows**: `reasons/llm.py`, `reasons/ask.py`, `reasons/propose_update.py`, `reasons/review*.py`, `reasons/repair*.py`, `reasons/cluster.py`
- **Tests**: `tests/conftest.py` plus behavior-focused tests such as `test_storage.py`, `test_backtracking.py`, `test_roundtrip.py`, `test_contradictions.py`
- **Possible duplicate package**: `reasons_lib/` — nearly identical structure to `reasons/`; verify before treating as canonical.

## Exploration Strategy

1. Read `README.md`, `CLAUDE.md`, and `pyproject.toml`; then diff `reasons/` against `reasons_lib/` to determine the canonical package.
2. Start at `reasons/cli.py:main`, follow command dispatch into `reasons/api.py`.
3. Read `reasons/storage.py` carefully; it is the heart of the system.
4. Read `reasons/contradictions.py` next, then `reasons/derive.py` and `reasons/verify.py`.
5. Read provenance/interchange files: `metadata.py`, `check_stale.py`, `import_beliefs.py`, `export_markdown.py`.
6. Only then explore optional MCP/LLM/workflow layers: `mcp_server.py`, `llm.py`, `ask.py`, `review*.py`, `repair*.py`, `pg.py`.
7. Use tests as executable specifications, especially `test_backtracking.py`, `test_storage.py`, and `test_roundtrip.py`.

## Topics to Explore

- [general] `repo-orientation` — Read `README.md`, `CLAUDE.md`, `pyproject.toml`, and resolve the `reasons` vs `reasons_lib` duplication before diving in.
- [function] `reasons/cli.py:main` — Installed `reasons` entry point; anchor for command dispatch and user-facing workflows.
- [file] `reasons/api.py` — Public façade and likely shared contract between CLI, MCP, and tests.
- [file] `reasons/storage.py` — Core TMS engine and persistence; nodes, justifications, propagation, retraction/restoration.
- [file] `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking; the key correctness-critical logic.
- [file] `reasons/derive.py` — Derivation/explanation behavior and likely trace/budget machinery.
- [file] `reasons/metadata.py` — Source metadata, hashing, and provenance semantics behind stale checks.
- [file] `reasons/import_beliefs.py` — `beliefs.md` import format, nogood auto-detection, and external compatibility.
- [file] `reasons/export_markdown.py` — Markdown export and round-trip behavior; read with import.
- [function] `reasons/mcp_server.py:main` — Installed `reasons-mcp` entry point; compare MCP tool surface with CLI/API.
- [file] `reasons/llm.py` — Shared optional LLM integration used by ask/review/propose/repair workflows.
- [file] `reasons/pg.py` — Postgres persistence/backend dispatch; important for alternate deployment modes.
- [file] `reasons/verify.py` — Integrity checks and graph invariants after reading storage/contradictions.
- [file] `reasons_lib/__init__.py` — Determine whether `reasons_lib` is a compatibility shim, generated mirror, or stale duplicate.
- [file] `tests/test_backtracking.py` — Executable specification for contradiction handling and dependency-directed backtracking.
