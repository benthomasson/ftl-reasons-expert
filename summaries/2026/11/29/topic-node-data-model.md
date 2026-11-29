---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Compare the in-memory node representation in `reasons/network.py` with the persisted Postgres representation in `reasons/pg.py`.

## High-level comparison

`reasons/network.py` and `reasons/pg.py` are **two parallel APIs**, not an observed save/load pair. The in-memory side models the network as Python objects (`Network.nodes: dict[str, Node]`), while the Postgres side models it as relational tables with JSONB arrays and per-domain scoping. The observations show no `save_node`, `load_node`, `row_to_node`, or import/integration path between `Network` and `PgApi`; the persistence-function probes returned no matches.

`Node` itself is defined at `reasons/__init__.py:27`; `Network.add_node` builds and mutates those objects. `PgApi.add_node` does not build `Node` objects — it executes SQL and returns dict summaries such as `{"node_id", "truth_value", "type", "premise_count"}`.

## Node representation mapping

| Concept | In-memory `reasons/network.py` | Persisted `reasons/pg.py` |
|---|---|---|
| Identity | `Network.nodes` maps `id -> Node` (`Network.__init__`) | `rms_nodes` primary key is `(id, domain_id)` |
| Text | `Node.text` via `Network.add_node(..., text=...)` | `rms_nodes.text` |
| Truth value | `Node.truth_value`, computed by `Network._compute_truth` and mutated by `retract` / `assert_node` | `rms_nodes.truth_value`, constrained by `CHECK (truth_value IN ('IN', 'OUT'))` |
| Justifications | Embedded list: `Node.justifications: list[Justification]` | Normalized child rows in `rms_justifications` with `type`, `antecedents JSONB`, `outlist JSONB`, `label` |
| Dependents reverse index | `Node.dependents`, maintained by `Network.add_node` and rebuilt by `Network._rebuild_dependents` | No `dependents` column/table in the shown `SCHEMA`; likely queried from justification arrays using the GIN indexes |
| Source metadata | `source`, `source_url`, `source_hash`, `date` accepted by `Network.add_node` | `source`, `source_url`, `source_hash`, `date` columns exist, but `PgApi.add_node` does not expose `source_hash` or `date`; `_add_node_raw` supports them |
| Arbitrary metadata | `Node.metadata` dict | `rms_nodes.metadata JSONB DEFAULT '{}'` |
| Timestamps | ISO strings: `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` | `TIMESTAMPTZ` columns with the same names |
| Merkle hashes | `Network.add_node` computes `node.text_hash` and `Justification.content_hash` | No `text_hash` or `content_hash` columns in the shown `SCHEMA`; only `source_hash` appears |
| Access tags | Stored in `metadata["access_tags"]` and merged by `_inherit_access_tags` | Stored in `metadata` JSONB and inherited by `_inherit_access_tags(cur, ...)` |
| Retraction pin | `metadata["_retracted"]` plus `retracted_at`, handled by `Network.retract` | `retracted_at` column plus `metadata`; PG tests check `metadata["retract_reason"]` |

The core field overlap is clear: both representations carry `id`, `text`, truth state, source fields, metadata, and several timestamps. The major structural difference is that in-memory justifications live **inside** the `Node`, while Postgres stores them as **rows in `rms_justifications`** linked back to `rms_nodes`.

## Network-level comparison

| Aspect | In-memory `Network` | Postgres `PgApi` |
|---|---|---|
| Container | `Network.nodes`, `Network.nogoods`, `Network.repos`, `Network.log`, `Network.meta` | Tables `rms_nodes`, `rms_nogoods`, `rms_network_meta`, `rms_propagation_log` |
| Tenancy | No domain/tenant key visible in `Network` | Every table carries `domain_id`; `PgApi` is constructed with a `domain_id` |
| Mutation model | Immediate in-memory graph mutation; propagation in Python | Each method is a SQL transaction; no full-network load/save |
| Reference integrity | `Network.add_node` registers dependents only if antecedents/outlist nodes exist; it does not visibly reject missing refs | `PgApi.add_node` calls `_validate_refs`; tests in `tests/test_pg.py:TestRefIntegrity` expect `KeyError` for phantom refs |
| Return type | `Node` object from `Network.add_node` | Dict summary from `PgApi.add_node`; `show_node` returns dict-like status |
| Logging | `Network.log` list via `_log` | `rms_propagation_log` table via `_log(cur, ...)` |
| Nogoods | `Network.nogoods: list[Nogood]` | `rms_nogoods` with `nodes JSONB`, `discovered`, `resolution` |

A subtle mismatch is timestamp/date handling: `Network.add_node` accepts empty timestamp strings and fills `created_at`/`updated_at` with UTC ISO seconds strings; `PgApi._add_node_raw` inserts timestamps as `datetime`/ISO values into `TIMESTAMPTZ`, and it also treats an empty `date` as “now” for the `date` text column. `PgApi.add_node` does not expose `reviewed_at`, `verified_at`, or `retracted_at` at creation time, even though those columns exist in the schema.

## What the observations do not show

The observations do not include the full `Node`, `Justification`, and `Nogood` definitions beyond `reasons/__init__.py:27`, nor the bodies of `PgApi.show_node`, `_parse_justifications`, `_compute_truth`, `_validate_refs`, or the PG propagation methods. They also do not show any row-to-`Node` mapper. So we can compare the observed schemas and APIs, but we cannot fully verify how PG rows would be reconstructed into the in-memory object model.

## Topics to Explore

- [file] `reasons/__init__.py` — Full `Node`, `Justification`, and `Nogood` dataclass fields, defaults, and validation rules
- [function] `reasons/pg.py:PgApi.show_node` — How persisted rows are read back and what shape the returned dict takes
- [function] `reasons/pg.py:PgApi._parse_justifications` — How `sl` / `cp` / `unless` strings map to `antecedents` and `outlist` JSONB
- [function] `reasons/network.py:Network._compute_truth` — In-memory truth computation for SL/CP and outlist semantics
- [function] `reasons/pg.py:PgApi._validate_refs` — How Postgres-side referential integrity rejects missing antecedents/outlist nodes

## Beliefs

- `pgapi-is-not-network-serialization` — The observed code has no save/load or row-to-`Node` integration between `Network` and `PgApi`; they are separate in-memory and Postgres-native APIs.
- `rms-nodes-has-composite-domain-key` — `rms_nodes` uses `(id, domain_id)` as its primary key, while `Network.nodes` is keyed by `id` alone.
- `pg-justifications-are-normalized-jsonb-rows` — Postgres stores justifications in `rms_justifications` with `antecedents` and `outlist` as JSONB arrays, not embedded on `rms_nodes`.
- `in-memory-computes-merkle-hashes-that-pg-schema-does-not-persist` — `Network.add_node` computes `text_hash` and `Justification.content_hash`, but the shown `SCHEMA` has no corresponding columns.
- `pg-add-node-validates-refs` — `PgApi.add_node` calls `_validate_refs`, whereas the observed `Network.add_node` does not visibly reject missing antecedent/outlist references.
