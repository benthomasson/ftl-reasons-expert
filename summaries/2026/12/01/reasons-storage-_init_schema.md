---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _init_schema in reasons/storage.py

# `_init_schema`

## Purpose

`Storage._init_schema()` initializes the SQLite database schema for a `Storage` instance and performs lightweight, in-place migrations for existing databases.

It exists so that `Storage.__init__` can safely open either:

- a brand-new database file, or
- an older database created by a previous version of the schema

and leave the connection with a schema compatible with the current code.

It does three main jobs:

1. Create all objects defined in `SCHEMA` if they do not already exist.
2. Add missing columns to existing `nodes` and `justifications` tables.
3. Backfill derived tables (`node_tags`, `node_sources`) once, when those tables first appear, and seed `network_meta` for a new database.

## Contract

### Preconditions

- `self.conn` is an open `sqlite3.Connection`.
- `self.db_path`, `self._project_name`, and `self._is_new` have already been set by `Storage.__init__`.
- `SCHEMA` contains idempotent `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` / `CREATE VIRTUAL TABLE IF NOT EXISTS` statements.
- Existing databases that need the `node_sources` backfill have the expected base columns on `nodes`, especially `source`, `source_hash`, and `metadata_json`.
- Any `metadata_json` values read during migration are either empty or valid JSON objects.

### Postconditions on success

- All tables and indexes in `SCHEMA` exist.
- Existing `nodes` rows have the migrated columns added if they were missing:
  - `source_url`
  - `created_at`
  - `updated_at`
  - `reviewed_at`
  - `verified_at`
  - `retracted_at`
  - `supporting_justification`
  - `text_hash`
- Existing `justifications` rows have `content_hash` added if missing.
- If `node_tags` did not exist before `SCHEMA` ran, it is populated from each node’s `metadata_json["access_tags"]`.
- If `node_sources` did not exist before `SCHEMA` ran, it is populated from each node’s `source`, `source_url`, `source_hash`, and selected metadata fields.
- If this is considered a new database via `self._is_new`, `network_meta` gets initial rows for:
  - `schema_version`
  - `project_name`
  - `created_at`
  - `updated_at`
- `self.conn.commit()` is called at the end.

### Important invariants

- Existing `network_meta` values are not overwritten because the seed uses `INSERT OR IGNORE`.
- The `node_tags` / `node_sources` backfills are attempted only when those tables were absent before `SCHEMA` was executed.
- The function does not delete existing application data.
- The migration is column-existence based, not schema-version based. It runs on every `Storage` construction and no-ops for columns that already exist.

## Parameters

There are no explicit runtime parameters other than `self`.

Relevant `Storage` state used by the function:

- `self.conn`: live SQLite connection. Must permit DDL and DML.
- `self._is_new`: boolean set in `Storage.__init__` from whether the database path existed before connecting. It is not derived from table contents.
- `self._project_name`: optional project name. If empty, the database filename stem is used.
- `self.db_path`: `Path` to the SQLite file, used for the fallback project name.
- `self.conn.executescript(SCHEMA)`: depends on `SCHEMA` being valid SQL for the installed SQLite, including FTS5 support.

Edge cases:

- If the database file exists but is empty or partially initialized, `self._is_new` is `False`, so `network_meta` seeding is skipped.
- If `_project_name` is empty, `self.db_path.stem` becomes the project name for a new database.
- If `metadata_json` is empty, `None`, or `''`, it is treated as `{}`.
- If an existing database lacks a column that the migration assumes already exists, this method can fail with `sqlite3.OperationalError`.

## Return Value

Returns `None`.

The caller, `Storage.__init__`, does not inspect a return value. If this method raises, construction of `Storage` fails and the exception propagates to the caller.

## Algorithm

1. Snapshot existing table names before running `SCHEMA`:

   ```python
   pre_tables = set(r[0] for r in self.conn.execute(
       "SELECT name FROM sqlite_master WHERE type='table'"
   ).fetchall())
   ```

   This is used to distinguish “table was just created by this migration” from “table already existed.”

2. Execute the main schema script:

   ```python
   self.conn.executescript(SCHEMA)
   ```

   This creates missing tables, indexes, and the FTS5 virtual table. It does not execute `PROPOSALS_SCHEMA`; that is separate.

3. Inspect `nodes` columns with `PRAGMA table_info(nodes)`.

   If `source_url` is missing, add it:

   ```sql
   ALTER TABLE nodes ADD COLUMN source_url TEXT DEFAULT ''
   ```

   Then add missing timestamp columns:

   - `created_at`
   - `updated_at`
   - `reviewed_at`
   - `verified_at`
   - `retracted_at`

   Then add missing:

   - `supporting_justification INTEGER DEFAULT NULL`
   - `text_hash TEXT DEFAULT ''`

4. Inspect `justifications` columns with `PRAGMA table_info(justifications)`.

   If `content_hash` is missing, add:

   ```sql
   ALTER TABLE justifications ADD COLUMN content_hash TEXT DEFAULT ''
   ```

5. If `node_tags` was not present before `SCHEMA` ran, backfill it from `nodes.metadata_json`.

   For each node:

   - parse `metadata_json` as JSON, defaulting to `{}`
   - read `access_tags`
   - for each tag `t`, insert `(node_id, "access:" + str(t))` with `INSERT OR IGNORE`

   This mirrors the save path’s convention for access tags.

6. If `node_sources` was not present before `SCHEMA` ran, backfill it from `nodes`.

   For each node row:

   - skip nodes with falsy `source`
   - parse metadata JSON
   - insert into `node_sources`:
     - `node_id`
     - `source_type = metadata.get("source_type", "")`
     - `source_ref = source`
     - `source_url = source_url or ""`
     - `source_hash = source_hash or ""`
     - `pinned_sha = metadata.get("pinned_sha", "")`
     - `pinned_lines = metadata.get("pinned_lines", "")`

   This is not an `INSERT OR IGNORE`; it assumes the table is newly created and therefore empty.

7. If `self._is_new` is true, seed `network_meta`:

   - current UTC timestamp in ISO format with second precision
   - project name from `self._project_name or self.db_path.stem`
   - insert:
     - `schema_version`: `SCHEMA_VERSION`
     - `project_name`
     - `created_at`
     - `updated_at`

   Uses `INSERT OR IGNORE`.

8. Commit the connection.

## Side Effects

- Executes DDL: creates tables, indexes, and the FTS5 virtual table.
- Executes `ALTER TABLE` statements on legacy databases.
- Inserts backfill rows into `node_tags` and `node_sources`.
- Inserts initial `network_meta` rows for a new database.
- Commits all changes.
- Leaves the connection open and usable.
- `executescript(SCHEMA)` may commit any pending transaction before running; the overall migration is not wrapped in a single explicit transaction.
- May create SQLite FTS shadow tables as a side effect of creating `nodes_fts`.

## Error Handling

This function does not catch exceptions.

Possible failures:

- `sqlite3.OperationalError` if:
  - `SCHEMA` is invalid for the installed SQLite,
  - FTS5 is unavailable,
  - an `ALTER TABLE` fails,
  - a migration query references a missing legacy column,
  - a table/view name conflict exists.
- `json.JSONDecodeError` if `metadata_json` is not valid JSON during backfill.
- `TypeError` if `metadata_json` parses to something unexpected and the code attempts to iterate a non-iterable, e.g. `access_tags=None`.
- Other `sqlite3.DatabaseError` subclasses for database corruption or constraint issues.

Because the migration is not wrapped in an explicit transaction, a failure can leave the database partially migrated. Some DDL/DML may already be committed or persisted. The constructor will fail, and `Storage` will not be returned to the caller.

## Usage Patterns

This method is called exactly once from `Storage.__init__`, after:

- setting `self.db_path`
- setting `self._is_new`
- setting `self._project_name`
- opening `self.conn`
- enabling WAL journal mode
- enabling foreign keys

Callers should not normally call `_init_schema()` directly. It is an internal initialization hook.

When modifying the schema in the future, the code must be updated in two places:

1. `SCHEMA`, so new databases get the new column/table.
2. `_init_schema`, so existing databases receive an `ALTER TABLE` migration if needed.

The current migration style is forward-only and column-presence based.

## Dependencies

- `sqlite3` connection and SQL execution.
- `json.loads` for reading legacy metadata.
- `datetime.now(timezone.utc)` for new-database metadata timestamps.
- `SCHEMA` from `reasons.storage`.
- `SCHEMA_VERSION` from `reasons.metadata`.
- `self.db_path.stem` for fallback project naming.
- SQLite FTS5 support because `SCHEMA` creates `nodes_fts` as an FTS5 virtual table.

## Assumptions Not Enforced by Types

- `self._is_new` accurately means “new database.” It is based only on file existence, not on whether the file already contains tables.
- Legacy `nodes` tables are assumed to already contain `source`, `source_hash`, and `metadata_json` before the `node_sources` backfill. The migration adds `source_url` but does not add those other columns.
- `metadata_json` is assumed to contain a JSON object, and `access_tags` is assumed to be iterable.
- `node_tags` / `node_sources` are assumed to be either completely absent or fully initialized. If a previous migration created the table and then failed before backfilling, this method will not retry the backfill on the next run because `pre_tables` will now contain the table.
- `SCHEMA` is assumed to be the canonical current schema. Any column present in current code but missing from both `SCHEMA` and the explicit migration logic will not be added to old databases.
- The migration is not designed to be atomic across all steps; failures may require manual recovery.

## Topics to Explore

- [file] `reasons/storage.py` — See how `_init_schema` interacts with `save()` and `load()` schema compatibility paths.
- [function] `reasons/storage.py:Storage.save` — Shows how `node_tags` and `node_sources` are rewritten and preserved after migration.
- [file] `reasons/metadata.py` — Contains `SCHEMA_VERSION` and metadata helpers used during new-database initialization.
- [general] `schema-migration-transactionality` — Examine whether this multi-step migration should be wrapped in an explicit transaction and how partial migration should be recovered.
- [general] `sqlite-fts5-availability` — `SCHEMA` requires FTS5 support because it creates `nodes_fts` as an FTS5 virtual table.

## Beliefs

- `init-schema-backfills-only-when-derived-table-is-new` — `_init_schema` attempts `node_tags` and `node_sources` backfills only when those tables were absent before `SCHEMA` ran.
- `is-new-is-file-existence-based` — `self._is_new` is determined by whether the database path existed before connecting, not by inspecting schema contents.
- `schema-initialization-propagates-errors` — SQL and JSON errors during `_init_schema` are not caught and therefore fail `Storage.__init__`.
- `network-meta-seeded-only-for-new-files` — Initial `network_meta` rows are inserted only when `self._is_new` is true.
- `init-schema-assumes-source-hash-on-old-nodes` — The `node_sources` backfill selects `nodes.source_hash` without a migration step that adds it if missing.
