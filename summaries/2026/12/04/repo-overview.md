---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Repo Overview

# Repository Overview: `reasons`

> This overview is inferred from the provided module tree. File contents were not included, so exact APIs, dependency versions, and import graphs should be verified by reading the referenced modules.

## 1. Purpose

`reasons` appears to be a **belief-management and reasoning system**. It stores structured beliefs, derives implications, detects contradictions and stale information, supports review/repair workflows, and exposes the belief base through multiple interfaces: CLI, HTTP/API, MCP, and a service facade.

The project solves the problem of maintaining an **auditable, consistent, queryable belief base** rather than relying on unstructured notes or opaque LLM memory. Supporting modules such as `merkle.py`, `metadata.py`, `review*.py`, `repair*.py`, and `contradictions.py` strongly suggest an emphasis on provenance, integrity, review, and correction.

## 2. Architecture

The package is a **flat Python package**: every module lives directly under `reasons/`. There are no subpackages in the tree, so architectural boundaries are enforced by naming, convention, and import discipline rather than package hierarchy.

The modules fall into these layers:

| Layer | Modules | Responsibility |
|---|---|---|
| Frontends / adapters | `cli.py`, `api.py`, `mcp_server.py`, `mind_service.py` | Expose operations to users, services, and MCP clients. |
| Core reasoning operations | `ask.py`, `derive.py`, `cluster.py`, `contradictions.py`, `verify.py`, `check_stale.py`, `compact.py`, `repair.py`, `repair_premises.py`, `propose_update.py`, `review.py`, `review_justifications.py`, `review_premises.py` | Query, derive, validate, review, repair, and update beliefs. |
| Reporting / export | `report_belief.py`, `report_gated.py`, `export_card.py`, `export_markdown.py`, `build_wiki.py` | Render or export beliefs in different formats. |
| Persistence / graph / integrity | `storage.py`, `pg.py`, `network.py`, `metadata.py`, `merkle.py`, `pubsub.py` | Store beliefs, model relationships, track metadata, verify integrity, emit events. |
| Integrations | `llm.py`, `hf.py`, `mcp_client.py`, `import_agent.py`, `import_beliefs.py` | Connect to LLMs, HuggingFace tooling, MCP peers, and import external beliefs. |

Likely design patterns:

- **Adapter pattern** for persistence and external services: `storage.py` as abstraction, `pg.py` as PostgreSQL-specific adapter; `llm.py`, `hf.py`, and `mcp_client.py` isolate external integrations.
- **Facade/service pattern** in `api.py`, `mcp_server.py`, and `mind_service.py`, wrapping core operations behind transport-specific interfaces.
- **Pipeline/transaction style** for reasoning operations: import → normalize → validate → detect contradictions → review/repair → export/report.
- **Pub/sub decoupling** via `pubsub.py`, likely for notifying other components when beliefs change.
- **Command/subcommand style** in `cli.py`, with each module implementing one operation or workflow.

## 3. Key Components

### Frontends and service entry points

- `cli.py` — Declared entry point. Likely parses subcommands and dispatches to modules such as `ask.py`, `derive.py`, `verify.py`, `export_markdown.py`, etc.
- `api.py` — HTTP or programmatic API facade over core operations.
- `mcp_server.py` — Exposes belief operations as MCP tools/resources.
- `mcp_client.py` — Client-side MCP integration.
- `mind_service.py` — Long-running service facade, likely combining API/MCP/pubsub behavior.

### Core belief operations

- `ask.py` — Query/answer interface over the belief base.
- `derive.py` — Derives new beliefs or implications from existing ones.
- `cluster.py` — Groups related beliefs.
- `contradictions.py` — Detects conflicting beliefs.
- `verify.py` — Validates belief correctness or consistency.
- `check_stale.py` — Flags outdated or stale beliefs using metadata/time information.
- `compact.py` — Consolidates or compacts the belief base.
- `propose_update.py` — Suggests belief updates.
- `repair.py`, `repair_premises.py` — Repair inconsistent beliefs or their supporting premises.
- `review.py`, `review_justifications.py`, `review_premises.py` — Review workflows for beliefs, justifications, and premises.

### Storage, graph, and integrity

- `storage.py` — Primary persistence abstraction.
- `pg.py` — PostgreSQL-specific storage adapter.
- `network.py` — Belief graph/relationship modeling.
- `metadata.py` — Metadata tracking, likely timestamps, provenance, confidence, or source information.
- `merkle.py` — Hashing/integrity verification, likely for content-addressed beliefs or tamper-evident history.
- `pubsub.py` — Event publication/subscription.

### Import/export and reporting

- `import_beliefs.py`, `import_agent.py` — Ingest beliefs from files, agents, or external systems.
- `export_card.py` — Export as cards, possibly flashcards or structured snippets.
- `export_markdown.py` — Export as Markdown.
- `build_wiki.py` — Generate wiki-style documentation from beliefs.
- `report_belief.py`, `report_gated.py` — Human-readable reports; `report_gated.py` suggests access-controlled or safety-gated reporting.

### External integrations

- `llm.py` — LLM provider abstraction or helper.
- `hf.py` — HuggingFace integration.
- `mcp_client.py` / `mcp_server.py` — MCP interoperability.

## 4. Data Flow

A typical flow appears to be:

1. **Ingestion**
   - `import_beliefs.py` or `import_agent.py` reads external beliefs.
   - `api.py`, `mcp_server.py`, or `cli.py` accepts user/agent requests.

2. **Normalization and persistence**
   - `metadata.py` attaches provenance, timestamps, or source metadata.
   - `merkle.py` computes hashes or integrity identifiers.
   - `storage.py` persists beliefs; `pg.py` provides the PostgreSQL backend.
   - `network.py` records relationships between beliefs.
   - `pubsub.py` may emit change events.

3. **Reasoning and validation**
   - `derive.py` computes implications.
   - `cluster.py` groups related beliefs.
   - `contradictions.py` detects conflicts.
   - `verify.py` checks validity.
   - `check_stale.py` identifies outdated beliefs.
   - `compact.py` reduces redundancy.

4. **Review and repair**
   - `review.py`, `review_premises.py`, and `review_justifications.py` support human or automated review.
   - `repair.py` and `repair_premises.py` correct inconsistencies.
   - `propose_update.py` suggests changes.

5. **Output**
   - `ask.py` answers queries.
   - `report_belief.py` and `report_gated.py` produce reports.
   - `export_card.py`, `export_markdown.py`, and `build_wiki.py` export content.
   - `api.py`, `mcp_server.py`, and `mind_service.py` return responses to external callers.

## 5. Dependencies

No dependency manifest such as `pyproject.toml`, `setup.py`, or `requirements.txt` is present in the provided tree, so exact dependencies and versions must be verified outside this listing.

Based on module names, likely external dependencies include:

- A PostgreSQL driver or ORM for `pg.py`.
- HTTP/LLM client libraries for `llm.py`.
- HuggingFace tooling for `hf.py`.
- An MCP SDK for `mcp_client.py` and `mcp_server.py`.
- Serialization/export libraries for `export_markdown.py`, `export_card.py`, and `build_wiki.py`.
- Possibly graph utilities for `network.py`.
- Possibly pub/sub or event libraries for `pubsub.py`.

Architecturally, the important decision is that external integrations are isolated in adapter modules rather than spread across core reasoning code. That makes the belief operations testable without live LLM, HuggingFace, MCP, or database dependencies—assuming the imports follow that intended boundary.

## 6. Entry Points

The declared entry point is:

- `cli.py`

Likely invocation forms:

```bash
python -m reasons.cli <subcommand>
```

or, if packaged with a console script:

```bash
reasons <subcommand>
```

Other runtime entry surfaces exist but are not declared as entry points in the provided metadata:

- `api.py` — likely HTTP/API server or request handler.
- `mcp_server.py` — MCP server process.
- `mind_service.py` — service daemon/facade.

The CLI likely maps subcommands to individual modules, e.g. `ask`, `derive`, `verify`, `repair`, `export-markdown`, etc.

## 7. Configuration

There is no centralized `config.py` or `settings.py` in the tree. Configuration is therefore likely handled through:

- CLI flags and subcommand options in `cli.py`.
- Environment variables consumed by integration modules:
  - `pg.py` for database connection settings.
  - `llm.py` for model provider credentials and endpoints.
  - `hf.py` for HuggingFace tokens or model settings.
  - `mcp_client.py` / `mcp_server.py` for MCP transport endpoints.
  - `pubsub.py` for event bus configuration.

This is a potential architectural weakness: integration-specific environment variables can become scattered. A future improvement would be a centralized configuration loader with typed settings and validation.

## 8. Module Boundaries

The flat package makes import discipline important. The intended dependency direction appears to be:

```text
cli.py / api.py / mcp_server.py / mind_service.py
        ↓
core operations: ask, derive, verify, review, repair, etc.
        ↓
storage.py, network.py, metadata.py, merkle.py, pubsub.py
        ↓
adapters: pg.py, llm.py, hf.py, mcp_client.py
```

Recommended rules:

- Frontend modules may import core operations and storage abstractions.
- Core reasoning modules may import `storage`, `network`, `metadata`, `merkle`, and `pubsub`.
- Core modules should not import `cli.py`, `api.py`, `mcp_server.py`, or `mind_service.py`.
- Exporters should consume read models and should not mutate storage.
- `pg.py` should be imported only behind `storage.py`, not directly by core reasoning code.
- `metadata.py` and `merkle.py` should remain low-level utilities and should not depend on high-level review/repair logic.
- Circular imports are a real risk because all modules live at the package root; introducing subpackages or a small dependency rule document would help.

## 9. Extension Points

A developer would likely add functionality in these places:

- **New CLI command** — Add a subcommand in `cli.py` and dispatch to a new or existing module.
- **New storage backend** — Add a module next to `pg.py`, implement the `storage.py` interface, and wire it into configuration.
- **New reasoning pass** — Add a module such as `infer_confidence.py` or `detect_cycles.py` and integrate it into the review/repair pipeline.
- **New export format** — Add a module beside `export_markdown.py` and `export_card.py`.
- **New MCP tool** — Extend `mcp_server.py` to expose additional belief operations.
- **New LLM provider** — Extend `llm.py` with a provider adapter rather than scattering provider-specific logic.
- **New importer** — Add an importer beside `import_beliefs.py` and `import_agent.py`.
- **New event consumer** — Extend `pubsub.py` or add a subscriber module.

## 10. Known Constraints

- **Flat package layout**: all modules are top-level under `reasons/`; this simplifies imports but makes dependency discipline harder to enforce.
- **No visible packaging metadata**: dependency installation, console scripts, and versioning are not defined in the provided tree.
- **External services likely required**: PostgreSQL for `pg.py`, LLM/HuggingFace credentials for `llm.py` and `hf.py`, and MCP endpoints for MCP integration.
- **Concurrency model is unspecified**: `mind_service.py` and `pubsub.py` suggest a long-running service, but no async/threading model is visible from the tree.
- **Integrity and provenance are first-class**: `merkle.py` and `metadata.py` imply that belief identity and auditability matter.
- **Gated reporting exists**: `report_gated.py` suggests some reports are access-controlled or filtered, which may affect API and export design.
- **Import cycles are a structural risk** because every module is a peer at package root.

## Topics to Explore

- [file] `reasons/cli.py` — Shows the declared entry point and how subcommands map to core operations.
- [file] `reasons/storage.py` — Defines the persistence abstraction and reveals the true data ownership model.
- [file] `reasons/derive.py` — Likely contains the core reasoning/inference pipeline.
- [file] `reasons/mcp_server.py` — Exposes belief operations over MCP and clarifies the external API surface.
- [general] `module-import-graph` — Verify whether the intended dependency direction is actually enforced across the flat package.

## Beliefs

- `cli-is-entry-point` — `cli.py` is the sole declared entry point in the provided repository tree.
- `package-is-flat` — All listed modules live directly under the `reasons/` package with no subpackages.
- `storage-has-postgres-adapter` — `pg.py` exists alongside `storage.py`, indicating a PostgreSQL-specific persistence adapter behind a storage abstraction.
- `mcp-integration-has-client-and-server` — The repository contains both `mcp_client.py` and `mcp_server.py`, supporting both MCP client and server roles.
- `reasoning-pipeline-includes-contradiction-and-repair` — The tree includes `contradictions.py`, `verify.py`, `repair.py`, and `repair_premises.py`, indicating consistency checking and repair stages in the belief workflow.
