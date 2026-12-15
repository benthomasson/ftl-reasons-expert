---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The migration blocks in `_init_schema` show how these tables were backfilled historically; useful for understanding which columns are expected to be populated vs. left null by the external writers.

## What the `_init_schema` migration blocks tell you

`reasons/storage.py:_init_schema` is not a versioned migration framework — it is an idempotent bootstrap/migration routine. It records what tables existed before `SCHEMA` ran, creates the current schema, then uses `PRAGMA table_info(...)`, `sqlite_master`, and one-time backfill loops to patch older databases.

That makes the migration blocks useful historical evidence: they show which columns/tables were added later and what values old rows received by default. They are not, by themselves, a complete contract for external writers.

### Column additions show “old row” defaults

Inside `reasons/storage.py:_init_schema` (roughly lines 163–186 in the returned 515-line file):

- `nodes.source_url` is added with `DEFAULT ''` if missing:
  ```sql
  ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''
  ```
  So legacy SQLite rows get an empty string, not `NULL`.

- `nodes.created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` are added with `TEXT DEFAULT ''`. They are not backfilled from older data. In practice, `reviewed_at`, `verified_at`, and `retracted_at` are expected to remain empty until a review/verify/retract event writes them.

- `nodes.supporting_justification` is added with `INTEGER DEFAULT NULL`. That is a nullable pointer to a selected justification; legacy rows get `NULL` and only later writers populate it.

- `nodes.text_hash` and `justifications.content_hash` are added with `DEFAULT ''`. These are hash-backfill columns, not historical data. They remain empty until a backfill path runs, e.g. `reasons/api.py:2915 backfill_hashes` / `reasons/merkle.py:130 backfill_hashes`.

- A parallel PostgreSQL migration exists in `reasons/pg.py:PgApi.init_db`: it checks `information_schema.columns` and adds `source_url` with `DEFAULT ''`, plus timestamp columns as nullable `TIMESTAMPTZ`. So the same logical timestamp column can be `''` in SQLite and `NULL` in PostgreSQL for legacy rows.

### Table backfills show what was derivable from legacy data

The most informative migration blocks are the one-time population of `node_tags` and `node_sources` in `reasons/storage.py:_init_schema` (roughly lines 189–221).

- `node_tags` is backfilled only from `metadata_json.access_tags`:
  ```python
  for t in meta.get("access_tags", []):
      INSERT OR IGNORE INTO node_tags (node_id, tag)
      VALUES (?, ?)  # tag = f"access:{t}"
  ```
  This tells you `node_tags` historically represented access tags first. Arbitrary tags are not backfilled by this migration; they are written later by `Storage.save()` from `node.metadata["tags"]` or by external writers.

- `node_sources` is backfilled only from legacy `nodes.source`, `nodes.source_url`, `nodes.source_hash`, and a few metadata keys:
  - `source_type`
  - `source_ref` ← `nodes.source`
  - `source_url`
  - `source_hash`
  - `pinned_sha`
  - `pinned_lines`

  The migration skips nodes with empty `source`:
  ```python
  if not source:
      continue
  ```

  It does **not** populate `node_sources.label` or `node_sources.added_at`; those columns default to empty. That is useful: if you see empty `label`/`added_at` values, the migration path did not derive them from legacy data. An external writer would have to set them.

### “External writers” context

`Storage.save()` contains the strongest comment about external writers:

> Snapshot externally-added tags/sources before clearing.  
> `add_tags()`/`add_source()` write directly to these tables, bypassing the in-memory `Network`, so we must preserve them.

So `node_tags` and `node_sources` are co-owned by:
1. migration/backfill from legacy `nodes` data, and
2. external writer methods such as `add_tags()` / `add_source()`.

That means the migration blocks tell you what the application could reconstruct historically, not necessarily what every external writer is required to populate. For example:
- `node_sources` rows may be absent because the legacy node had no `source`.
- `node_sources.label` / `added_at` may be empty because the migration never backfilled them.
- `node_tags` may contain `access:*` tags from migration but not arbitrary tags, which may come later from `save()` or external writers.

### What is missing from the observations

The observations do **not** include the actual `add_tags()` / `add_source()` implementations, so the exact external-writer contract is inferred rather than proven. The search for `external|writer|nullable|NULL|populate|expected` returned zero matches, and no schema migration tests were found. So the migration blocks are good historical evidence, but they should be confirmed against the writer implementations.

## Topics to Explore

- [function] `reasons/storage.py:Storage._init_schema` — Full idempotent migration and one-time backfill logic for SQLite.
- [function] `reasons/storage.py:Storage.save` — Shows how externally written `node_tags` / `node_sources` rows are preserved across full-network saves.
- [function] `reasons/pg.py:PgApi.init_db` — Parallel PostgreSQL schema migration; compare nullable `TIMESTAMPTZ` handling with SQLite’s empty-string defaults.
- [general] `add-source-writer-contract` — Locate `add_tags()` / `add_source()` implementations to see which `node_sources` columns they actually populate.
- [file] `reasons/api.py` — Check `reasons/api.py:5999` (`ALTER TABLE proposals ADD COLUMN tags_json TEXT DEFAULT '[]'`) and nearby schema-evolution code for the same migration pattern outside `_init_schema`.

## Beliefs

- `storage-init-schema-uses-alter-table-for-legacy-columns` — `_init_schema` conditionally adds missing `nodes` columns (`source_url`, timestamps, `supporting_justification`, `text_hash`) and `justifications.content_hash` via `ALTER TABLE`.
- `node-tags-backfill-requires-access-tags-metadata` — For existing databases without `node_tags`, `_init_schema` backfills only `metadata_json.access_tags` as `access:<tag>` rows.
- `node-sources-backfill-requires-non-empty-source` — `_init_schema` backfills `node_sources` only for `nodes` rows with non-empty `source`, leaving `label` and `added_at` at their defaults.
- `save-preserves-external-node-tags-and-sources` — `Storage.save` snapshots `node_tags` and `node_sources` before clearing and restores external rows for remaining nodes because `add_tags()` / `add_source()` bypass the in-memory `Network`.
- `sqlite-and-postgres-migrate-timestamps-differently` — SQLite adds timestamp columns with `TEXT DEFAULT ''`, while `PgApi.init_db` adds `TIMESTAMPTZ` columns without a default, leaving legacy rows `NULL`.
