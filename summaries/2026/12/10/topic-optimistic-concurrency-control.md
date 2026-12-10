---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Evaluate version checks or compare-and-swap to prevent last-writer-wins lost updates.

# Evaluate version checks / compare-and-swap to prevent lost updates

## Executive summary

The codebase does **not** implement version checks, compare-and-swap (CAS), optimistic locking, or any conflict-detection mechanism. The pattern searches for `version|compare_and_swap|CAS|expected_version|if_version` returned **0 matches**, `last.?writer|lost.?update|conflict|optimistic|retry...` returned **0 matches**, and concurrency-related tests returned **0 matches**. Every write path observed is effectively **last-writer-wins**.

What follows is a per-write-path analysis of where lost updates can occur, and what a CAS retrofit would need to change.

---

## Where lost updates can actually happen

### 1. `Storage.save()` in `reasons/storage.py` — the most severe case

The SQLite backend persists the *entire in-memory `Network`* on every save. Inside `Storage.save()` it does:

```python
self.conn.execute("DELETE FROM node_tags")
self.conn.execute("DELETE FROM node_sources")
self.conn.execute("DELETE FROM justifications")
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
...
self.conn.execute("DELETE FROM nodes")
self.conn.execute("DELETE FROM nogoods")
self.conn.execute("DELETE FROM repos")
self.conn.execute("DELETE FROM propagation_log")
self.conn.execute("DELETE FROM network_meta")
```

…then re-inserts everything from `network.nodes.values()`.

Consequence: two processes that each `load()` → mutate → `save()` will produce **full-snapshot overwrites**. Whoever calls `save()` second wipes every change made by the first, including to unrelated nodes. There is no `version` column on `nodes` (only `created_at` / `updated_at` text fields, and `updated_at` is unconditionally set to `now` at the end of `save()` — see the `meta["updated_at"] = now` line), no `IF NOT EXISTS`, no row-level guard. The docstring “ACID transactions ensure propagation cascades are atomic” is true *within one save*, but says nothing across concurrent saves.

### 2. PostgreSQL mutation methods in `reasons/pg.py`

`PgApi` was written as “PostgreSQL-native storage … enables concurrent writers” (module docstring). But its mutators all follow the same read → compute → write pattern **without a version token or row lock**:

- `add_justification` reads `truth_value`, inserts new justifications, calls `_compute_truth(cur, node_id)` to get `new_value`, and only *then* `UPDATE rms_nodes SET truth_value = %s`. A concurrent write that added another justification between the `SELECT` and the `_compute_truth` recompute can leave `truth_value` stale relative to the justifications actually in the table.
- `retract_node` and `assert_node` both `SELECT truth_value, metadata` and then `UPDATE ... SET truth_value = 'OUT'` / `'IN'`, then run `_propagate`. Two concurrent `retract_node` calls both “succeed” because neither checks that the row they read is still the row they wrote. The symptom is duplicate propagation-log entries and double-listed `went_out` nodes.
- None of these methods use `SELECT ... FOR UPDATE`. The `rms_nodes` scan in `what_if_retract`/`what_if_assert` is wrapped in `try/finally rollback()`, which is deliberate — but the real mutators have no such protection.

The `rms_nodes` schema does declare `updated_at TIMESTAMPTZ` but it is set unconditionally on each mutation and never used as a CAS token.

### 3. `PROPOSALS_SCHEMA` in `reasons/storage.py` — no version on the target

The `proposals` table stores `snapshot_json`, `impact_json`, `status`, `resolved_at`, `resolved_by`, `result_json`. The status `CHECK` constraint restricts values but there is **no `version` column** and no check that the target node still matches the snapshot when a proposal is accepted. A proposal generated in `propose_updates()` at T0 can be accepted at T1 against a `rms_nodes` row that was edited in between; the accept path has no token to compare, so it will happily overwrite.

### 4. `propose_updates()` and `parse_update_proposals()` in `reasons/propose_update.py`

`format_belief_for_update` (reasons/propose_update.py) renders each belief's `text`, `source`, `source_url`, `justifications`, and dependents — but **not** `updated_at`, `text_hash`, or any version token. `parse_update_proposals` returns objects with keys `id`, `action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment` — no snapshot, no expected version. Any downstream applicator therefore has no basis to reject a stale proposal. This is why the output format in `format_proposal_markdown` says “Accept by running the suggested command” rather than “Accept conditionally on version.”

### 5. `push_belief()` in `reasons/mind_service.py`

The HTTP push sends:

```python
body = {"node_id": node_id, "text": text}
if sl: body["sl"] = sl
if source: body["source"] = source
```

No `If-Match`, no `expected_version`, no `parent_updated_at`. Whatever the server receives is applied as-is, so concurrent pushes for the same `node_id` silently lose all but the last. `fetch_export` similarly has no ETag, so a client that GETs → edits → pushes is guaranteed to overwrite any interleaved edit.

---

## What a CAS retrofit would look like

The concrete change set is small but cross-cutting:

1. **Schema**: add `version INTEGER NOT NULL DEFAULT 0` (SQLite `nodes`) and `version BIGINT NOT NULL DEFAULT 0` (`rms_nodes`, `rms_nogoods`, `proposals`) with a migration that backfills `0`.
2. **SQLite `Storage.save()`**: this is the hard case because it is a full-rewrite. Options: (a) bump a single `network_meta.version` at the start of `load()`, and require it to match in `save()` (coarse but simple); or (b) move to per-node `INSERT ... ON CONFLICT ... WHERE nodes.version = excluded.version` — a bigger rewrite.
3. **PostgreSQL mutators**: either add `SELECT ... FOR UPDATE` at the top of `add_justification`/`retract_node`/`assert_node` (pessimistic), or add `WHERE id = %s AND domain_id = %s AND version = %s RETURNING version` to each `UPDATE` and raise `StaleUpdateError` when `cur.rowcount == 0` (optimistic). The `_compute_truth` recompute inside `add_justification` should be guarded by the same lock either way.
4. **Proposals**: add `target_version INTEGER` (or reuse the snapshot) to `proposals`, populate from `rms_nodes.version` at generation time, and check it on accept.
5. **`push_belief`**: add `If-Match: <etag>` (or `?if_version=N`) and return `412 Precondition Failed` on mismatch. FE should implement the matching check in the belief endpoint.
6. **`format_belief_for_update`**: add a `Version:` line to the belief formatter so proposals are at least attributable to a specific version of the node.
7. **`ParsedProposal` shape**: extend `parse_update_proposals` to require `snapshot_version` / `snapshot_text_hash` and propagate it through `format_proposals_file`.

## Test gaps

- `tests/test_propose_update.py` covers formatting (`TestFormatBeliefForUpdate`, `TestFormatProposalMarkdown`) and parsing (`TestParseUpdateProposals`), plus one integration test (`TestProposeUpdates::test_basic_flow`) that just checks the LLM was called once. **No test** drives two concurrent `Storage.save()` calls, two concurrent `PgApi.retract_node` calls, or an accept-proposal-on-modified-target scenario.
- `find_concurrency_tests` returned 0 matches, so the reproduction case is not currently codified.

---

## Topics to Explore

- [file] `reasons/storage.py` — `Storage.save()` uses `DELETE` + re-`INSERT` for every table; this is the root of full-snapshot lost updates
- [function] `reasons/pg.py:add_justification` — Read-then-`_compute_truth`-then-`UPDATE` with no `FOR UPDATE` or version check is where concurrent justifications can go stale
- [file] `reasons/pg.py` — Where to add `version` columns / `SELECT FOR UPDATE` and how to raise a stale-write error
- [file] `reasons/propose_update.py` — Where to attach `updated_at` / `text_hash` snapshots to LLM output so accept paths can CAS
- [general] `optimistic-locking-migration` — Migration + backfill plan for adding a `version` column across SQLite and PostgreSQL

## Beliefs

- `storage-save-is-last-writer-wins` — `Storage.save()` in reasons/storage.py unconditionally deletes and rewrites every row in `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta`, so concurrent saves overwrite each other.
- `pg-mutators-have-no-version-check` — `PgApi.retract_node`, `PgApi.assert_node`, and `PgApi.add_justification` in reasons/pg.py perform `SELECT` → mutate → `UPDATE` without a `FOR UPDATE` lock or a version token.
- `proposals-schema-has-no-version-column` — `PROPOSALS_SCHEMA` in reasons/storage.py stores `snapshot_json` and `status` but no `version`, so accepting a proposal cannot verify the target node is unchanged.
- `propose-update-output-is-versionless` — `format_belief_for_update` and `parse_update_proposals` in reasons/propose_update.py omit `updated_at`, `text_hash`, and any version token, so generated proposals are not attributable to a specific node state.
- `push-belief-has-no-etag` — `push_belief()` in reasons/mind_service.py POSTs `{node_id, text, sl, source}` with no `If-Match` header or expected-version field, so remote writes are last-writer-wins.
