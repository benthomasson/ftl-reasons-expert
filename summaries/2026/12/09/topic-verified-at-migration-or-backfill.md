---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search for any migration, cleanup script, or backfill that copies `metadata["verified_at"]` into `node.verified_at`; none is visible in the provided observations.

## Search result

Based on the provided observations, **there is no visible migration, cleanup script, or backfill that copies `metadata["verified_at"]` into `node.verified_at`**.

The observed code shows two separate storage paths:

1. `node.verified_at` is a first-class `Node` field.
   - Defined in `reasons/__init__.py:48`: `verified_at: str = ""`
   - Passed through in `reasons/network.py:84` and `reasons/network.py:112`
   - Serialized/read from node data in places like:
     - `reasons/api.py:980`: `"verified_at": node.verified_at,`
     - `reasons/api.py:2260`: `node.verified_at = ndata.get("verified_at", "")`
     - `reasons/api.py:2304`: `node.verified_at = ndata.get("verified_at", "")`
     - `reasons/api.py:4479`: `node.verified_at = ndata.get("verified_at", "")`
     - `reasons/api.py:4708`: `net.nodes[bid].verified_at = now`
   - Persisted to SQLite by `reasons/storage.py` via `node.verified_at` in the `INSERT INTO nodes (...)` tuple.
   - Loaded from SQLite by `reasons/storage.py` via `verified_at=verified_at or ""`.
   - Stored as a PostgreSQL column `verified_at TIMESTAMPTZ` in `reasons/pg.py:36`, with row mapping around `reasons/pg.py:683`, `692`, `732`, and `1348`–`1376`.

2. `metadata["verified_at"]` is written only to node metadata in the observed matches.
   - All observed writes are in `reasons/check_stale.py`:
     - `reasons/check_stale.py:273`: `node.metadata["verified_at"] = date.today().isoformat()`
     - `reasons/check_stale.py:328`: same
     - `reasons/check_stale.py:629`: `node.metadata["verified_at"] = today`
     - `reasons/check_stale.py:694`: same
     - `reasons/check_stale.py:754`: `node.metadata["verified_at"] = date.today().isoformat()`
   - The docstring at `reasons/check_stale.py:599` says: `Stores pinned_sha and verified_at in node metadata. Also backfills`
   - The observed code near that docstring still writes `node.metadata["verified_at"]`, not `node.verified_at`.
   - `tests/test_pin_sources.py:130` asserts `"verified_at" in node.metadata`, reinforcing that this metadata value belongs to the pin/source workflow.

The migration/backfill search also shows no relevant copy step:

- `reasons/storage.py:_init_schema` migrates SQLite schemas by adding timestamp columns including `verified_at`, but the observed migration loop only runs:
  - `ALTER TABLE nodes ADD COLUMN ... TEXT DEFAULT ''`
  - It does **not** run an `UPDATE nodes SET verified_at = ...` from `metadata_json`.
- `reasons/storage.py` does migrate some metadata into separate tables:
  - `node_tags` is populated from `metadata["access_tags"]`
  - `node_sources` is populated from values like `metadata["pinned_sha"]` and `metadata["pinned_lines"]`
  - It does **not** copy `metadata["verified_at"]` into `nodes.verified_at`.
- `reasons/pg.py:init_db` adds missing timestamp columns, including `verified_at TIMESTAMPTZ`, but the observed migration code only issues `ALTER TABLE rms_nodes ADD COLUMN ...`; it does not backfill from `metadata`.
- The `migrate_retract_to_defeaters` function in `reasons/api.py:1621` is unrelated: it migrates retractions into defeater nodes.
- The `backfill_hashes` paths in `reasons/merkle.py:130` and `reasons/api.py:2915` are unrelated: they backfill Merkle hashes.
- The `ALTER TABLE proposals ADD COLUMN tags_json` statement at `reasons/api.py:5999` is unrelated to `verified_at`.

So, within the supplied observations, the closest thing is the `check_stale.py` metadata stamping workflow, but it only updates `node.metadata["verified_at"]`. I do not see any code that reads `metadata["verified_at"]` and assigns it to `node.verified_at`. A full repository-wide proof would require searching the entire codebase, including non-Python scripts or generated migrations, but the provided grep results do not show such a migration or backfill.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the full functions around lines 250–760 to understand whether `metadata["verified_at"]` is the intended source of truth or only pin/source-review metadata.
- [file] `reasons/storage.py` — Review `_init_schema` migrations around timestamp columns and `node_sources` backfills to confirm no hidden copy into `nodes.verified_at`.
- [file] `reasons/pg.py` — Review `init_db` and row serialization/deserialization around `verified_at` to confirm PostgreSQL migrations only add columns and map row values.
- [file] `reasons/api.py` — Inspect contexts around lines 2260, 2304, 4479, and 4708 to confirm all `node.verified_at` assignments come from top-level node data or verification stamping, not metadata.
- [general] `verified-at-source-of-truth` — Decide whether `metadata["verified_at"]` is legacy pin-review metadata, a bug, or a value that should be backfilled into `node.verified_at`.

## Beliefs

- `metadata-verified-at-writes-are-isolated-to-check-stale` — All observed assignments to `node.metadata["verified_at"]` occur in `reasons/check_stale.py` at lines 273, 328, 629, 694, and 754.
- `node-verified-at-is-assigned-from-ndata-not-metadata` — Observed `node.verified_at` assignments in `reasons/api.py` use `ndata.get("verified_at", "")` at lines 2260, 2304, and 4479.
- `storage-load-preserves-verified-at-column` — `reasons/storage.py` save writes `node.verified_at` to the SQLite `verified_at` column, and load passes the SQLite `verified_at` value into `Node(verified_at=...)`.
- `pg-schema-migration-adds-verified-at-column-without-backfill` — `reasons/pg.py:init_db` adds a missing `verified_at TIMESTAMPTZ` column but the observed migration code does not populate it from node metadata.
- `verified-at-backfill-not-present-in-observed-migration-search` — The observed migration/backfill matches cover retraction-to-defeater migration, Merkle hash backfill, and proposal schema changes, not metadata-to-`node.verified_at` copying.
