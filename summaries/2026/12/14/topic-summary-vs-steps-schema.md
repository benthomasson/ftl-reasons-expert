---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: The missing data model. Without it, the requested validation cannot be located or added.

## The missing data model

The codebase has a clear data model for **beliefs**, but not for the **proposal / validation object** that the observed validation code operates on.

### What data model does exist

The core belief entities are dataclasses in `reasons/__init__.py`:

- `Justification` at `reasons/__init__.py:7`
- `Node` at `reasons/__init__.py:27`
- `Nogood` at `reasons/__init__.py:53`

The in-memory network container is `Network` in `reasons/network.py:17`, with metadata stored on `self.meta` at `reasons/network.py:25`.

Persistence is defined separately per backend:

- SQLite schema in `reasons/storage.py`:
  - `nodes` table at `reasons/storage.py:25`
  - `justifications` table at `reasons/storage.py:43`
  - plus `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, `node_sources`, and a `proposals` table via `PROPOSALS_SCHEMA`
- PostgreSQL schema in `reasons/pg.py`:
  - `rms_nodes` at `reasons/pg.py:23`
  - `rms_justifications` at `reasons/pg.py:41`
  - `rms_nogoods` at `reasons/pg.py:52`
  - `rms_propagation_log` at `reasons/pg.py:61`
  - `rms_network_meta` at `reasons/pg.py:70`
- Export/storage metadata helper in `reasons/metadata.py`:
  - `SCHEMA_VERSION = "1.0"` at `reasons/metadata.py:10`
  - `build_meta()` at `reasons/metadata.py:18`, returning `schema_version` at line 49

So the belief model is not missing. `Node`, `Justification`, `Nogood`, `Network`, and the two SQL schemas are all present.

### What is missing

The missing data model is the **proposal / drift-validation entity**.

There is SQLite persistence for proposals via `PROPOSALS_SCHEMA` in `reasons/storage.py`, and there are proposal-related handlers and validators:

- `reasons/derive.py:622` defines `validate_proposals(proposals, nodes)`
  - It reads `p["antecedents"]` at line 627
  - It reads `p["unless"]` at line 628
  - It reports missing nodes at lines 629-630
- `reasons/mcp_server.py:185-193` validates that `text` is required for a `what_if supersede` request
- `reasons/mcp_server.py:485-487` describes accepting a pending proposal “after drift re-validation”

But the entity search did **not** find a `Proposal` dataclass, `TypedDict`, Pydantic `BaseModel`, or equivalent. The only dataclass entity definitions found are `Justification`, `Node`, and `Nogood` in `reasons/__init__.py`.

Also, “proposal” appears overloaded:

1. `reasons/derive.py:validate_proposals` expects dict keys like `antecedents` and `unless`.
2. `reasons/storage.py` defines a `proposals` table with columns like `action`, `target_id`, `proposed_text`, `status`, `snapshot_json`, and `impact_json`.
3. `reasons/mcp_server.py` handles proposal lifecycle operations such as accept / drift re-validation.

Those are not tied together by a single canonical Python model. The validation is therefore distributed across:

- a Python function using untyped dict access,
- database `CHECK` constraints in SQLite,
- MCP request-level checks,
- and docstrings describing drift re-validation.

That is why the requested validation cannot be located or added cleanly: there is no single authoritative object to attach the validation rule to. Without a proposal/drift-validation model, you cannot tell whether the rule belongs on a dataclass, in `validate_proposals`, in the SQLite schema, in the PostgreSQL backend, in the MCP handler, or in `Network`.

### Important gap

The observations also do not show a concrete requested validation rule. They show places where validation already exists, but not the specific rule to add. So the exact target cannot be identified from the observations alone. What can be identified is the structural problem: the code has a belief model, not a proposal/validation model.

## Topics to Explore

- [file] `reasons/__init__.py` — Core `Node`, `Justification`, and `Nogood` dataclasses; likely place to compare against any missing `Proposal` model.
- [function] `reasons/derive.py:validate_proposals` — Current dict-based validation of `antecedents` and `unless`; clarifies the shape expected by derivation validation.
- [file] `reasons/storage.py` — Contains `PROPOSALS_SCHEMA` and the SQLite `proposals` table, which currently acts as an implicit proposal model.
- [file] `reasons/pg.py` — PostgreSQL schema; check whether proposal persistence and validation parity exist there.
- [general] `proposal-validation-contract` — The unstated contract connecting `derive.validate_proposals`, SQLite `PROPOSALS_SCHEMA`, and MCP proposal lifecycle handlers.

## Beliefs

- `core-entities-are-node-justification-nogood` — The dataclass entities in `reasons/__init__.py` are `Justification` at line 7, `Node` at line 27, and `Nogood` at line 53.
- `proposal-persistence-exists-without-python-model` — `reasons/storage.py` defines a SQLite `proposals` table via `PROPOSALS_SCHEMA`, but the entity search found no corresponding `Proposal` class or dataclass.
- `derive-validation-uses-dict-access` — `reasons/derive.py:validate_proposals` validates proposals through `p["antecedents"]` and `p["unless"]` at lines 627-628 rather than through a typed model.
- `mcp-supersede-requires-text` — `reasons/mcp_server.py:185-193` rejects a `what_if supersede` request when `text` is missing.
- `observed-pg-schema-has-no-proposal-table` — The observed `SCHEMA` in `reasons/pg.py:23-77` defines belief, justification, nogood, log, and metadata tables but no proposal table.
