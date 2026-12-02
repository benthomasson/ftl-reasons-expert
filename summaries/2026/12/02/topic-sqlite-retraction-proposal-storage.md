---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Need the SQLite schema and persistence layer for retraction proposals to compare semantics.

## Short version

There are **two disconnected proposal models** in the observed code:

1. **Persistent proposal schema**: `PROPOSALS_SCHEMA` in `reasons/storage.py` defines a SQLite `proposals` table with lifecycle/status fields, action validation, snapshot/impact JSON, and indexes.
2. **In-memory LLM proposal dicts**: `reasons/propose_update.py` parses model output into dicts with `id`, `action` (`update`/`retract`), `proposed_text`, `failure_mode`, `basis`, `evidence`, and `comment`.

They overlap semantically on **retraction proposals**, but they do **not map one-to-one**, and the observed persistence layer does not show proposal CRUD or a save/load path for proposal rows.

## SQLite schema for proposals

`reasons/storage.py` defines `PROPOSALS_SCHEMA` with a `proposals` table:

- `id` — proposal primary key.
- `action` — constrained by `CHECK (action IN ('retract','supersede','add','nogood'))`.
- `target_id` — the belief being targeted.
- `new_id`, `proposed_text`, `reason`, `failure_mode`, `basis`, `evidence`, `proposer`.
- `status` — constrained to `pending`, `accepted`, `rejected`, `withdrawn`, `stale`.
- `snapshot_json`, `impact_json`, `tags_json` — proposal context/impact payloads.
- `created_at`, `updated_at`, `resolved_at`, `resolved_by`, `result_json` — lifecycle/resolution metadata.

It also defines:

```sql
CREATE INDEX IF NOT EXISTS idx_proposals_target ON proposals (target_id, status);
CREATE INDEX IF NOT EXISTS idx_proposals_status ON proposals (status);
```

This schema is proposal-oriented, not specifically retraction-only. It supports `retract`, `supersede`, `add`, and `nogood` actions.

Separately, the main `SCHEMA` in `reasons/storage.py` stores belief retraction state on the `nodes` table via `truth_value` and `retracted_at`. The `Node` object also has `retracted_at: str = ""` in `reasons/__init__.py:49`.

## Observed persistence layer

The visible persistence layer is `Storage` in `reasons/storage.py`:

- `Storage.__init__` opens SQLite and calls `Storage._init_schema`.
- `Storage._init_schema` executes `SCHEMA`, handles migrations for `nodes`, `justifications`, `node_tags`, and `node_sources`, and initializes `network_meta`.
- `Storage.save(network)` persists the whole `Network` by clearing and rewriting `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta`.
- `Storage.load()` reconstructs a `Network` from SQLite.

What is **not shown**:

- No call to `executescript(PROPOSALS_SCHEMA)` in the visible `_init_schema` excerpt.
- No migration for the `proposals` table.
- No `save_proposal`, `load_proposals`, `accept_proposal`, `reject_proposal`, `list_pending_proposals`, or equivalent CRUD methods.
- No integration between `propose_updates` output and the `proposals` table.
- No test coverage in `tests/test_propose_update.py` for SQLite proposal persistence; those tests cover formatting/parsing/markdown only.

So the schema is defined, but the observed persistence layer for proposals is incomplete or lives outside the provided excerpt.

## Semantic comparison: `propose_update.py` vs `proposals` table

| `propose_update.py` proposal field | `proposals` table column | semantic issue |
|---|---|---|
| `id` | `target_id` | In `parse_update_proposals`, `id` is the belief id. In SQLite, `proposals.id` is the proposal primary key. Persistence must generate a proposal id and set `target_id = proposal["id"]`. |
| `action: "retract"` | `action: "retract"` | Direct semantic overlap. A retraction recommendation can be stored as a pending retraction proposal. |
| `action: "update"` | No allowed `"update"` action | `PROPOSALS_SCHEMA` allows `retract`, `supersede`, `add`, `nogood`. It does **not** allow `update`. Persisting an LLM `update` proposal unchanged would violate the CHECK constraint. It would need an explicit mapping policy, likely to `supersede`, but that is not shown and is not necessarily equivalent. |
| `proposed_text` | `proposed_text` | Maps, but retraction proposals set `proposed_text` to `None` in `parse_update_proposals`; SQLite column has `DEFAULT ''`, so persistence must normalize `None` vs empty string if desired. |
| `failure_mode` | `failure_mode` | Maps. `propose_update.py` validates against `FAILURE_MODES`; schema stores it as free text with no CHECK. |
| `basis` | `basis` | Maps. `propose_update.py` defaults invalid values to `prior-knowledge`; schema default is also `prior-knowledge`. |
| `evidence` | `evidence` | Maps. |
| `comment` | `reason` | No `comment` column exists. Persistence must map `comment` into `reason`, embed it in JSON, or otherwise reconcile the difference. |
| none | `status` | Schema defaults to `pending`; LLM proposal dicts do not carry proposal lifecycle status. |
| none | `proposer` | Must be supplied by the persistence caller. |
| none | `created_at`, `updated_at` | Schema has `NOT NULL` timestamps with no default; caller must supply them. |
| none | `snapshot_json`, `impact_json`, `tags_json` | Optional context fields; not produced by `propose_updates` directly. |
| none | `resolved_at`, `resolved_by`, `result_json` | Set only after acceptance/rejection/resolution. |

Important semantic distinction: a **retraction proposal** is not the same as a **retracted belief**. The `proposals` table records a proposed action and its lifecycle. Actual retraction likely updates `nodes.truth_value` and `nodes.retracted_at`, and may emit entries into `propagation_log`. The observations do not show the `reasons retract` command implementation that connects those steps.

## What’s missing to compare fully

To compare retraction semantics end-to-end, the observations are insufficient in these places:

- Whether `PROPOSALS_SCHEMA` is actually executed anywhere. The visible `Storage._init_schema` executes `SCHEMA`, but not `PROPOSALS_SCHEMA`.
- The proposal repository/DAO layer: insert/list/update/accept/reject/withdraw operations.
- How `propose_updates` output is transformed into `proposals` rows, especially the `update` vs `supersede` mapping.
- How accepting a retraction proposal invokes the retraction command or updates `nodes.truth_value`/`retracted_at` and `propagation_log`.
- Tests for proposal persistence and status transitions.

The search result `find_proposal_related_code` reports `total_count: 0`, but `reasons/storage.py` visibly contains `PROPOSALS_SCHEMA`; treat that search result as incomplete or limited by the query.

## Topics to Explore

- [file] `reasons/storage.py` — Contains `SCHEMA` and `PROPOSALS_SCHEMA`; inspect whether `_init_schema` or later methods actually create and migrate the `proposals` table.
- [function] `reasons/storage.py:Storage._init_schema` — Determines whether the proposals schema is initialized in normal database setup.
- [function] `reasons/storage.py:Storage.save` — Shows the whole-network persistence strategy and confirms whether proposals are saved, cleared, or ignored.
- [file] `reasons/propose_update.py` — Defines the transient LLM proposal shape and the `update`/`retract` action taxonomy that must be mapped into SQLite.
- [general] `retract-command-flow` — Trace `reasons retract <id> --reason ...` to see how a retraction proposal becomes an actual `OUT` belief with `retracted_at` and propagation-log effects.

## Beliefs

- `proposals-table-action-check-excludes-update` — `PROPOSALS_SCHEMA` restricts `proposals.action` to `retract`, `supersede`, `add`, or `nogood`, while `propose_update.py` emits `update` or `retract`, so `update` proposals cannot be inserted unchanged.
- `propose-update-id-is-target-not-proposal-pk` — The `id` field returned by `parse_update_proposals` is the belief id, whereas the persistent `proposals.id` is the proposal primary key and `target_id` should hold the belief id.
- `storage-init-shown-path-does-not-execute-proposals-schema` — The visible `Storage._init_schema` executes `SCHEMA` but does not show `executescript(PROPOSALS_SCHEMA)` or a proposals-table migration.
- `storage-save-omits-proposals` — `Storage.save` rewrites nodes, justifications, nogoods, repos, propagation_log, and network_meta but does not write or clear the `proposals` table.
- `retraction-proposal-comment-maps-to-reason` — The persistent schema has `reason` but no `comment` column, while LLM proposal dicts use `comment`; persistence must map or embed that field.
