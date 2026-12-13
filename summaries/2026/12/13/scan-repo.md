---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Scan: repo

# Reconnaissance Report

## 1. Critical Files

**Tier 1 — the engine and its data model**

| File | Why it matters |
|---|---|
| `reasons/storage.py` | The persistence layer and de-facto schema definition. Everything (nodes, justifications, inlist/outlist, nogoods, source pins, hashes, embeddings, propagation log) lives in `reasons.db`. Reading this tells you the actual data model more precisely than the README. Start here after `conftest.py`. |
| `reasons/network.py` | Almost certainly the TMS core: propagation, retraction cascade, automatic restoration, multiple-justification resolution, non-monotonic outlist evaluation. The README's whole thesis lives or dies here. |
| `reasons/contradictions.py` | Nogood handling + dependency-directed backtracking — the feature that distinguishes this from a plain dependency graph (choosing the *responsible premise* rather than an arbitrary node). |
| `reasons/derive.py` | Derivation/backtracking support (and `test_derive_budget.py` suggests resource bounds). Explains how new justified nodes are produced programmatically vs. by hand. |
| `reasons/verify.py` | Integrity invariants — what "consistent" means for the network. Cheapest way to learn the intended semantics of dangling dependents, duplicate justifications, etc. |

**Tier 2 — entry points and contracts**

| File | Why it matters |
|---|---|
| `reasons/cli.py` | Primary entry point (`reasons = reasons.cli:main`). Its command tree is the most complete inventory of system capabilities — a map of the whole feature surface (~30 commands). |
| `reasons/api.py` | Programmatic facade shared by the MCP server, the LLM/agent commands, and tests. This is the stable contract; the CLI is likely a thin shell over it. |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). Exposes the belief network to agents — architecturally important because it shows what subset of the API is considered safe/meaningful for external callers. |
| `reasons/metadata.py` | Likely the shared types/enums (IN/OUT status, SL/CP justification kinds, source descriptors, access tags). Shared vocabulary used across every module. |

**Tier 3 — the heavyweight feature areas**

| File | Why it matters |
|---|---|
| `reasons/check_stale.py` | Largest single feature by test count (`test_check_stale*`, `test_pin_sources`, `test_check_quotes`): source hashing, line pinning, MOVED/STALE detection, git fallback. Highest-churn, highest-complexity subsystem. |
| `reasons/repair.py` | Repair paths for corrupt/dangling state; failure modes of the propagation model become concrete here (`test_dangling_dependents`, `test_dependents_integrity`, `test_migrate_defeaters`). |
| `reasons/embeddings.py` | The similarity/semantic-search subsystem, notably with a careful one-text-per-request protocol and staleness tracking. Good example of the project's defensive style. |
| `tests/conftest.py` | Fixtures reveal how a DB and network are constructed in tests — the fastest path to a runnable mental model, and it will confirm/deny guesses about `storage.py`. |

**Context files**

| File | Why it matters |
|---|---|
| `CLAUDE.md` + `.claude/skills/reasons/` | Project-specific conventions and agent instructions; often contains architectural notes not in the README. |
| `pyproject.toml` | Dependency layering is the architecture in miniature: **zero core dependencies**, everything else (pg, cluster, mcp, llm, api, vertex, openai) is an optional extra → confirms a dynamically-imported, plugin-style design. |
| `reasons_lib/` | A near-mirror of `reasons/` missing `check_quotes.py`, `merkle.py`, `repair_premises.py`, `review_premises.py`. This duplication is the single biggest unexplained structural fact and must be resolved before trusting any import path. |

## 2. Architecture Sketch

A single-process, SQLite-backed Truth Maintenance System with **zero runtime dependencies in the core** and every heavy capability (Postgres, embeddings, LLM, MCP) behind an optional extra and a lazy import. Two front ends — an argparse-style CLI (`reasons.cli:main`) and an MCP server (`reasons.mcp_server:main`) — both sit on a programmatic API layer (`api.py`) that owns the operations, while the actual belief semantics are split across a network/propagation core (`network.py`), contradiction/backtracking (`contradictions.py`, `derive.py`), and integrity/repair (`verify.py`, `repair*.py`). All state is durable in `reasons.db`, with `storage.py` acting as the schema of record; the engine is therefore rebuildable from disk and "propagate all" is a supported operation. A large satellite of import/export adapters (`import_beliefs`, `export_markdown`, `hf`, `build_wiki`, `export_card`, `compact`, `cluster`, `mind_service`, `pubsub`) surrounds the core as format bridges rather than participants in the semantics. `reasons_lib/` duplicates the package and appears to be a legacy or vendored distribution — treat it as suspect until confirmed otherwise.

## 3. Module Map

- **Core semantics** — `network.py`, `contradictions.py`, `derive.py`, `verify.py`, `repair.py`, `repair_premises.py`, `merkle.py`
- **Persistence** — `storage.py`, `pg.py` (Postgres backend), `metadata.py` (shared record types)
- **Interfaces** — `cli.py` (CLI), `mcp_server.py` / `mcp_client.py` (agent protocol), `api.py` (library facade)
- **Sources & provenance** — `check_stale.py`, `check_quotes.py`, `hf.py`
- **Search & retrieval** — `embeddings.py`, `cluster.py`, `compact.py`, `ask.py`
- **Import / export / interop** — `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`
- **LLM & agent workflows** — `llm.py`, `propose_update.py`, `review*.py`, `report_*.py`, `mind_service.py`
- **Messaging / distribution** — `pubsub.py`, `network.py` (note: name collision risk with the TMS "network"), `.github/workflows/tests.yml`
- **Docs & agent guidance** — `README.md`, `CLAUDE.md`, `.claude/skills/reasons/`, `CHANGELOG.md`
- **Legacy mirror** — `reasons_lib/` (subset of `reasons/`)

## 4. Exploration Strategy

1. **Ground the data model first**: `tests/conftest.py` → `reasons/storage.py`. Everything else manipulates these records; reading code before this is guesswork.
2. **Then the semantics**: `reasons/network.py` → `reasons/contradictions.py` → `reasons/derive.py` → `reasons/verify.py` → `reasons/repair.py`. This is the intellectual core and the README's claims.
3. **Then the surface**: `reasons/api.py` → `reasons/cli.py` → `reasons/mcp_server.py`, to see which operations are first-class and how they map to the engine.
4. **Then provenance**: `reasons/check_stale.py` (+ `check_quotes.py`), the largest and most defensive subsystem.
5. **Then the satellites** in order of coupling: `embeddings.py`, `compact.py`, `import_beliefs.py`/`export_markdown.py`, then the LLM/agent layer.
6. **Last**: resolve `reasons_lib/` vs `reasons/` — diff a representative module pair (e.g. `storage.py`, `network.py`) to determine whether it is legacy, a fork target, or a packaging artifact.

**Falsifiable predictions worth checking early:** (a) `reasons_lib` is unmaintained legacy and not on the import path; (b) `cli.py` is much larger than any other module and mostly argument parsing; (c) `storage.py` is the largest file by line count; (d) `network.py` and `contradictions.py` may have blurred responsibilities, with nogood backtracking partly living in `network.py` — the `test_classify_defeaters` / `test_dialectical` tests will reveal the real split.

## Topics to Explore

- [file] `tests/conftest.py` — Fixtures that construct the DB and network; the fastest way to a correct mental model of the data model and test harness.
- [file] `reasons/storage.py` — Schema of record for nodes, justifications, inlists/outlists, nogoods, source pins, hashes, and embeddings; read before any engine code.
- [file] `reasons/network.py` — The TMS engine: propagation, retraction cascade, restoration, and multi-justification resolution.
- [file] `reasons/contradictions.py` — Nogood recording and dependency-directed backtracking to the responsible premise.
- [file] `reasons/derive.py` — Programmatic derivation and backtracking (see `test_derive_budget.py`); clarifies what "derived" means operationally.
- [file] `reasons/verify.py` — The integrity invariants that define a "consistent" belief network, useful as an executable spec.
- [file] `reasons/metadata.py` — Shared enums/records (IN/OUT, SL/CP, source descriptors, access tags) used across all modules.
- [file] `reasons/api.py` — The stable programmatic contract shared by the CLI, MCP server, and tests; the true public interface.
- [function] `reasons/cli.py:main` — The primary entry point; its command tree is the authoritative inventory of supported operations.
- [function] `reasons/mcp_server.py:main` — The second entry point; shows which operations are exposed to external agents and how.
- [file] `reasons/check_stale.py` — The largest feature subsystem: source hashing, line pinning, STALE/MOVED semantics, and git-based checks.
- [file] `reasons/repair.py` — Concrete failure modes of the propagation model (dangling dependents, defeated justifications) and how they are healed.
- [file] `reasons_lib/__init__.py` — Entry point for the mirrored package; determines whether `reasons_lib` is legacy, a fork, or a packaging artifact.
- [general] `justification-semantics` — How SL, CP, and outlist justifications are represented and evaluated, and how non-monotonicity interacts with the cascade.
- [general] `propagation-lifecycle` — The end-to-end path from a CLI/API mutation through storage, propagation, log append, and durable state.
