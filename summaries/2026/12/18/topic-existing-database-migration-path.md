---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Check whether old databases without the primary-key constraint are repaired or merely have columns added.

## Explanation

Based on the observed code, old databases that lack the primary-key constraint are **not repaired** by the schema initialization logic. The init paths only add missing columns; they do not inspect or repair constraints, rebuild tables, or issue `ALTER TABLE ... ADD PRIMARY KEY` / `ADD CONSTRAINT`.

### PostgreSQL path

In `reasons/pg.py`, the fresh schema is declared with `CREATE TABLE IF NOT EXISTS`, including:

- `reasons/pg.py:23` — `CREATE TABLE IF NOT EXISTS rms_nodes (...)`
- `reasons/pg.py:38` — `PRIMARY KEY (id, domain_id)`

However, `CREATE TABLE IF NOT EXISTS` has no effect when `rms_nodes` already exists. So an older `rms_nodes` table without that primary key will not be changed by running the schema string again.

The migration code inside `PgApi.init_db` is column-focused:

- `reasons/pg.py:139` — adds `rms_nodes.source_url` if missing
- `reasons/pg.py:147` — adds `updated_at`, `reviewed_at`, `verified_at`, and `retracted_at` if missing

These checks query `information_schema.columns`, i.e. column existence, not constraints. There is no observed query against `information_schema.table_constraints`, `pg_constraint`, or equivalent, and no `ALTER TABLE ... ADD PRIMARY KEY`.

The `SCHEMA_VERSION` value is stored at `reasons/pg.py:151`, but the observed code does not branch on schema version to repair primary keys.

### SQLite path

In `reasons/storage.py`, the fresh schema similarly defines primary keys:

- `reasons/storage.py:25-26` — `CREATE TABLE IF NOT EXISTS nodes (` and `id TEXT PRIMARY KEY`
- `reasons/storage.py:61` — `name TEXT PRIMARY KEY`
- `reasons/storage.py:74` — `key TEXT PRIMARY KEY`
- `reasons/storage.py:83` — `PRIMARY KEY (node_id, tag)`

But the observed migration logic again only adds columns:

- `reasons/storage.py:168` — adds `nodes.source_url`
- `reasons/storage.py:171` — adds dynamic `nodes` columns
- `reasons/storage.py:173` — adds `nodes.supporting_justification`
- `reasons/storage.py:185` — adds `nodes.text_hash`
- `reasons/storage.py:188` — adds `justifications.content_hash`

There is no observed SQLite table rebuild, no `PRAGMA table_info`/constraint inspection, and no migration that re-creates a table with the missing primary key.

### Conclusion

The code will **merely add columns** to old databases. It does **not** appear to repair missing primary-key constraints. The primary-key definitions found by the search are mostly fresh-schema definitions in `reasons/pg.py` and `reasons/storage.py`, plus test fixtures; none of the observed `ALTER TABLE` statements add constraints. The observed migration path is ad hoc column-existence repair, not full schema/constraint migration.

The observations are sufficient to answer the question for the shown init/migration code. What is not shown is whether some external deployment script or undocumented manual migration outside these files repairs constraints.

## Topics to Explore

- [function] `reasons/pg.py:init_db` — Confirm the exact scope of PostgreSQL schema migration and that only column existence is checked.
- [file] `reasons/storage.py` — Inspect the SQLite init/migration path around lines 168–188 for any table rebuild or constraint repair.
- [general] `schema-version-migration-strategy` — Determine whether `SCHEMA_VERSION` is used anywhere to drive real schema migrations.
- [general] `old-database-test-fixtures` — Search tests for databases constructed with intentionally old schemas lacking primary keys.
- [general] `sqlite-primary-key-repair-patterns` — Understand what a real SQLite PK repair would require, typically table rebuild plus data copy.

## Beliefs

- `create-table-if-not-exists-does-not-repair-existing-tables` — `CREATE TABLE IF NOT EXISTS` in `reasons/pg.py` and `reasons/storage.py` cannot add missing constraints to existing tables.
- `pg-init-db-migrates-columns-only` — `PgApi.init_db` checks and adds `source_url` and timestamp columns but does not add or repair primary-key constraints.
- `sqlite-init-migrates-columns-only` — `reasons/storage.py:168-188` uses only `ALTER TABLE ... ADD COLUMN` and contains no observed PK repair.
- `schema-version-is-not-used-for-constraint-migration` — `SCHEMA_VERSION` is stored in metadata, but no observed code branches on it to repair primary keys.
- `primary-key-definitions-in-search-are-schema-or-test-definitions` — The `PRIMARY KEY` matches in `reasons/pg.py`, `reasons/storage.py`, and tests are not observed `ALTER TABLE ADD CONSTRAINT` migration operations.
