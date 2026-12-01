---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Repo Overview

# Repository Overview — `tests/` tree inferential analysis

> **Caveat before we start:** The provided tree is *test-only*. Every statement below about the runtime architecture is inferred from test names and the domain vocabulary they expose (justifications, defeaters, nogoods, outlists, Merkle, roundtrip, review gating). Treat this as a high-confidence reconstruction that a reader should confirm against the actual source tree. I've called out assumptions explicitly where inference is thin.

---

## 1. Purpose

This is a **belief-revision / justification-based reasoning system** with an AI-agent memory layer on top. In plain terms:

- It models knowledge as **beliefs** connected by **justifications** (inference steps) and **defeaters** (reasons a justification fails), which is classic Truth-Maintenance System (TMS) territory — and the presence of `test_nogood_id.py` and `test_outlist.py` pins it specifically to the **ATMS (Assumption-based TMS)** family.
- It exposes that belief network as a **service**: an HTTP API (`test_api.py`), a CLI (`test_cli.py`), and a **Model Context Protocol server** (`test_mcp_server.py`, `test_ask_mcp.py`) so an LLM agent can "ask" the network questions (`test_ask.py`).
- It is **federated with Hugging Face** as a transport for beliefs (`test_import_hf.py`, `test_export_card.py`, `test_hf_default_org.py`) and persists to **PostgreSQL** (`test_pg.py`, `test_pg_dispatch.py`).
- It treats the knowledge base as a **versioned, auditable artifact**: Merkle hashing (`test_merkle.py`), review gating (`test_review*.py`, `test_report_gated.py`), access tags (`test_access_tags.py`), staleness checks (`test_check_stale.py`), and lossless import/export roundtrips (`test_roundtrip.py`).

The problem it solves: **maintaining a single, auditable, machine-queryable source of truth for an agent's beliefs where every conclusion is traceable to its premises, every challenge is recorded, and contradictions are surfaced rather than silently swallowed.**

---

## 2. Architecture

The system is layered, with a strict **core-engine → service → interface** gradient:

```
┌──────────────────────────────────────────────────────────────────┐
│ Interfaces     CLI · HTTP API · MCP server · mind_service         │
├──────────────────────────────────────────────────────────────────┤
│ Workflows      research · review · propose_update · report ·      │
│                repair · summarize · build_wiki                    │
├──────────────────────────────────────────────────────────────────┤
│ Reasoning      ask · derive · dialectical · backtracking ·        │
│                cluster · network · contradictions · classify      │
├──────────────────────────────────────────────────────────────────┤
│ Kernel         beliefs · justifications · defeaters · premises ·  │
│                nogoods · outlists · metadata · source_type        │
├──────────────────────────────────────────────────────────────────┤
│ Integrity      verify · merkle · deduplication · compact ·        │
│                dangling_dependents · dependents_integrity         │
├──────────────────────────────────────────────────────────────────┤
│ Storage        storage · pg · pg_dispatch · network_cache         │
├──────────────────────────────────────────────────────────────────┤
│ Ingest/Egress  import_json · import_beliefs · import_agent ·      │
│                import_hf · export_card · export_markdown ·        │
│                migrate_defeaters · pin_sources · search_sources   │
└──────────────────────────────────────────────────────────────────┘
```

**Design patterns used (inferred):**

- **Repository pattern** — `test_storage.py` plus `test_pg.py` and `test_pg_dispatch.py` imply a `Storage` interface with a Postgres implementation dispatched at runtime. `test_pg_dispatch.py` specifically suggests backend selection is a first-class dispatch concern, not a hardcoded import.
- **Strategy pattern for backends** — in-memory vs. persistent, with `test_network_cache.py` implying a caching layer that can sit in front of expensive graph queries.
- **Observer / pub-sub** — `test_pubsub.py` indicates belief changes emit events rather than only persisting.
- **Command pattern** — CLI, HTTP routes, and MCP tools are three thin adapters over the same command surface (`test_ask.py` vs `test_ask_mcp.py` vs `test_cli.py`).
- **Merkle / content-addressing** — `test_merkle.py` means beliefs are hashed; this is the mechanism enabling `test_roundtrip.py` to assert lossless export/import and `test_check_stale.py` to detect drift.
- **ATMS constraint model** — `test_nogood_id.py` and `test_outlist.py` mean the engine tracks *nogoods* (sets of assumptions that cannot coexist) and *outlists* (assumptions under which a node is out), which is what makes `test_any_mode.py` and `test_backtracking.py` meaningful instead of trivial.

---

## 3. Key Components

### Kernel (belief model)
- **`test_add_justification.py`, `test_remove_justification.py`** — Justifications are first-class, mutable relations on beliefs. Their existence as separate add/remove tests means justifications are individually addressable and can be retracted without deleting the belief.
- **`test_defeat_justification.py`, `test_defeat_with_scope.py`, `test_classify_defeaters.py`, `test_migrate_defeaters.py`** — Defeat is *scoped* and *classified*. The classifier likely distinguishes undermine / rebut / undercut (standard defeasible-reasoning taxonomy). `migrate_defeaters` implies the schema for defeaters has already evolved and must be backwards-compatible.
- **`test_repair_premises.py`, `test_review_premises.py`** — Premises are editable and reviewable independently of conclusions, which is what makes the system auditable.
- **`test_metadata.py`, `test_metadata_extended.py`** — Beliefs carry structured metadata; the split into base + extended tests implies metadata is versioned/extensible.
- **`test_nogood_id.py`, `test_outlist.py`** — ATMS bookkeeping. These are the modules a naive implementation would skip and regret.

### Reasoning engine
- **`test_derive.py`, `test_derive_budget.py`** — Forward derivation with an explicit **budget** (node count, depth, or time). This is the module most likely to blow up without limits.
- **`test_ask.py`, `test_any_mode.py`** — Query answering; "any mode" implies existential vs. universal quantification (ANY vs ALL over supporting environments), again an ATMS-consistent reading.
- **`test_backtracking.py`** — Non-deterministic search over justification alternatives.
- **`test_dialectical.py`** — Pro/con argument trees; likely builds on `classify_defeaters`.
- **`test_cluster.py`** — Groups beliefs for summarization/wiki output.
- **`test_network.py`, `test_network_cache.py`** — Graph traversal over beliefs; the cache is a separate concern because graph queries are the hot path.
- **`test_contradictions.py`** — Detects inconsistent environments. Pairs with `test_repair.py`.

### Integrity
- **`test_dangling_dependents.py`, `test_dependents_integrity.py`** — The classic TMS failure mode: deleting a premise while dependents still point at it. These tests exist because that bug is inevitable without guardrails.
- **`test_deduplication.py`, `test_compact.py`** — Merge duplicate beliefs, compress the graph.
- **`test_verify.py`, `test_merkle.py`** — Cryptographic verification that the stored graph matches its hash.
- **`test_check_stale.py`, `test_check_stale_issue25.py`** — Staleness detection, with a named regression fixture (`issue25`) meaning staleness had a specific historical bug.

### Interfaces
- **`test_api.py`** — HTTP layer.
- **`test_cli.py`** — Command surface.
- **`test_mcp_server.py`, `test_ask_mcp.py`** — MCP server, with `ask` specifically promoted to a tool. This is the LLM-facing entry point.
- **`test_mind_service.py`** — A service facade that coordinates storage + reasoning + events; likely the seam the API and MCP server both call.

### Workflows
- **`test_review.py`, `test_review_justifications.py`, `test_review_premises.py`, `test_report_gated.py`** — Review is a state machine over beliefs/justifications/premises; reporting is *gated* on that state.
- **`test_research.py`, `test_propose_update.py`, `test_summarize.py`, `test_build_wiki.py`** — Higher-order operations producing derived artifacts (wiki pages, summaries, update proposals).
- **`test_pin_sources.py`, `test_search_sources.py`, `test_source_type.py`** — Source provenance is tracked and pinning freezes a belief against its source.

### Ingest / Egress
- **`test_import_json.py`, `test_import_beliefs.py`, `test_import_agent.py`, `test_import_hf.py`, `test_export_card.py`, `test_export_markdown.py`, `test_roundtrip.py`** — Multiple serialization targets; `roundtrip` is the invariant test tying them all together.
- **`test_hf_default_org.py`** — Fallback org resolution for Hugging Face, meaning HF org is configurable.

### Cross-cutting
- **`test_llm.py`** — LLM provider integration, likely for classification, summarization, or research.
- **`test_pubsub.py`** — Event bus.
- **`test_access_tags.py`, `test_hide_out.py`** — Visibility control; `hide_out` likely masks beliefs from unprivileged consumers.

---

## 4. Data Flow

```
Sources ──import_json / import_beliefs / import_hf / import_agent──▶
   │
   ▼
[Belief + Justification + Premise + Defeater graph]  ◀── add_justification / remove_justification
   │
   ├──▶ derive (budgeted) ──▶ new beliefs
   ├──▶ classify_defeaters ──▶ typed defeat edges
   ├──▶ contradictions / nogoods / outlists ──▶ inconsistency flags
   │
   ▼
[Integrity pass] verify · merkle · deduplication · compact · check_stale · dependents_integrity
   │
   ├──▶ repair / repair_premises ──▶ mutated graph
   │
   ▼
[Review gate] review_justifications · review_premises ──▶ access_tags / hide_out
   │
   ├──▶ ask / any_mode / network / dialectical ──▶ answers to API / CLI / MCP
   ├──▶ report_belief / report_gated ──▶ gated outputs
   ├──▶ summarize / cluster / build_wiki / export_markdown / export_card ──▶ artifacts
   └──▶ pubsub ──▶ subscribers
```

The key architectural decision visible here is that **writes are staged through review and integrity before becoming queryable**. `report_gated.py` is the proof: outputs are filtered by review state, not merely stored with a flag.

A second decision: **derivation is budgeted and cached**, not lazy-and-unbounded. `test_derive_budget.py` and `test_network_cache.py` together mean the system prefers bounded forward closure with caching over on-demand recomputation.

---

## 5. Dependencies

| Dependency | Evidence | Why |
|---|---|---|
| **PostgreSQL driver / ORM** | `test_pg.py`, `test_pg_dispatch.py` | Primary persistent store; the graph is too large and too relational for a document store. |
| **`huggingface_hub`** | `test_import_hf.py`, `test_export_card.py`, `test_hf_default_org.py` | Belief datasets are distributed as HF datasets/repos, enabling sharing and versioning for free. |
| **MCP SDK** | `test_mcp_server.py`, `test_ask_mcp.py` | Exposes the network as tools to LLM agents. |
| **HTTP framework** (FastAPI/Flask-class) | `test_api.py` | Public service surface. |
| **LLM provider SDK** | `test_llm.py` | Classification, research, summarization. |
| **Graph library** (or hand-rolled) | `test_network.py`, `test_network_cache.py` | Belief traversal. |
| **`pytest` + `conftest.py`** | `tests/conftest.py` | Shared fixtures — DB connections, in-memory stores, seeded belief networks. |

Notably **absent**: no `test_redis.py`, no `test_docker.py`. The system appears to rely on Postgres for durability and in-process caches (`network_cache`) for speed — a deliberate simplicity choice.

---

## 6. Entry Points

- **`test_cli.py`** — `mind`-style CLI, likely subcommands mirroring the workflow modules (`ask`, `review`, `derive`, `repair`, `export`, `import`).
- **`test_api.py`** — HTTP service; routes map onto the workflow surface.
- **`test_mcp_server.py` / `test_ask_mcp.py`** — MCP server process; `ask` is the flagship tool.
- **`test_mind_service.py`** — Programmatic facade; the thing both the API and MCP server instantiate. **If you are embedding this, `mind_service` is the entry point, not the CLI.**

---

## 7. Configuration

Inferred knobs:

- **Storage backend selection** — `test_pg_dispatch.py` implies a runtime switch between an in-memory and a Postgres backend.
- **`derive_budget`** — `test_derive_budget.py` implies explicit configuration of derivation limits (depth/count/time).
- **HF default org** — `test_hf_default_org.py` means `HF_ORG` falls back to a configured default when unspecified.
- **Access tags / visibility** — `test_access_tags.py`, `test_hide_out.py` imply configurable tag vocabularies.
- **Source types** — `test_source_type.py` implies a configurable enumeration of provenance kinds.
- **LLM provider & model** — `test_llm.py`.

Config is almost certainly environment-variable driven (standard for a Postgres-backed service) with per-request overrides for budgets and tags.

---

## 8. Module Boundaries

The test tree strongly implies these dependency rules:

- **`storage` must not import the reasoning engine.** `test_pg.py` and `test_pg_dispatch.py` are pure persistence tests; if storage depended on `derive` or `ask`, those tests could not be isolated.
- **Interfaces (`api`, `cli`, `mcp_server`) must not import each other.** They are sibling adapters over `mind_service`. `test_ask.py` and `test_ask_mcp.py` being separate files is the tell.
- **Kernel types (`belief`, `justification`, `defeater`, `nogood`, `outlist`) are leaf modules.** Integrity, reasoning, and storage all import them; they import nothing upward.
- **`llm` is a pluggable edge, not a core dependency.** Reasoning (`derive`, `ask`) must work without an LLM — otherwise `test_derive.py` and `test_classify_defeaters.py` would be LLM-mocked end-to-end, and they aren't named as such.
- **`pubsub` is imported by writers, not readers.** Event emission is a side effect of mutation, keeping read paths pure.

---

## 9. Extension Points

1. **New storage backend** — Add a class satisfying the `storage` interface and wire it into the `pg_dispatch`-style dispatcher. `test_storage.py` is the contract test to satisfy.
2. **New defeater class** — Extend `classify_defeaters` with a new type; `test_defeat_with_scope.py` shows scoping is already parameterized, so scope vocabularies are extensible.
3. **New exporter / importer** — Add `export_*` / `import_*` modules and include them in `test_roundtrip.py`'s matrix. Roundtrip is the acceptance bar: if it doesn't survive roundtrip, it isn't done.
4. **New MCP tool** — Follow `test_ask_mcp.py`'s pattern: thin wrapper over a `mind_service` method, with the same access-tag filtering applied.
5. **New workflow** — `research`, `review`, `propose_update` each look like a self-contained orchestration module composed of kernel + reasoning calls. A new workflow should follow that shape and register with the CLI/API/MCP surfaces.

---

## 10. Known Constraints

- **Postgres is required for multi-user / persistence.** In-memory is a test convenience (`test_storage.py`), not a deployment story.
- **Derivation is bounded.** `test_derive_budget.py` exists because unbounded forward closure explodes. Any new rule must respect the budget contract.
- **Graph mutations must maintain dependent integrity.** `test_dangling_dependents.py` and `test_dependents_integrity.py` mean deletes are not naive — removing a belief requires cascade or refusal.
- **Exports must be lossless.** `test_roundtrip.py` constrains every new serialization format.
- **Reports are gated by review state.** You cannot bypass `report_gated` to emit unreviewed beliefs.
- **Merkle hashing means content is addressable.** Mutating a belief in place changes its identity; the system must handle re-hashing (`check_stale`).
- **The MCP server is an LLM-facing surface**, so `access_tags` and `hide_out` filtering must apply there too, not just in the HTTP API.
- **ATMS semantics are load-bearing.** Nogood and outlist bookkeeping cannot be treated as an optimization — they define query correctness in `any_mode`.

---

## Topics to Explore

- [file] `tests/conftest.py` — The fixtures here define the canonical belief-network shapes used across all tests; reading it first will make the rest of the test suite legible.
- [function] `tests/test_mind_service.py` — The facade that API, CLI, and MCP all delegate to; it is the single best map of the runtime call graph.
- [file] `tests/test_pg_dispatch.py` — Reveals how the storage backend is selected at runtime, which constrains how you can extend persistence.
- [general] `atms-vs-jtms-semantics` — Whether this is a genuine ATMS (nogoods/outlists/environments) or a JTMS with ATMS-inspired naming; `test_nogood_id.py` and `test_outlist.py` are the deciding evidence.
- [file] `tests/test_roundtrip.py` — The lossless-serialization contract that every importer/exporter must satisfy; it is the acceptance gate for the entire ingest/egress layer.

---

## Beliefs

- `derive-requires-budget` — Forward derivation is bounded by an explicit budget and cannot run unbounded.
- `reports-require-review-gate` — Belief reporting passes through review-state gating before output.
- `storage-supports-postgres-backend` — PostgreSQL is a first-class persistent backend selected via runtime dispatch.
- `merkle-enables-roundtrip-integrity` — Merkle hashing underpins the lossless import/export roundtrip invariant.
- `mcp-server-exposes-ask-tool` — The MCP surface exposes `ask` as a tool, making the belief network queryable by LLM agents.
