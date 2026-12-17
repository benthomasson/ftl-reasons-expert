---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The `pre_tables` + `ALTER TABLE ADD COLUMN` pattern used across `_init_schema`; consider how it would handle a rollback or a required-column rename.

The `_init_schema` symbol itself was not found in the gathered observations (`find_init_schema.count == 0`), so I cannot verify the full method signature or its transaction/error handling. The closest observed schema-initialization logic is in `reasons/storage.py` around lines 160–202, with related additive column migrations in `reasons/api.py` and `reasons/pg.py`.

## What the pattern is doing

The observed pattern is a lightweight, additive schema bootstrap:

1. **Snapshot existing table names first**  
   At `reasons/storage.py:160`, the code builds:
   ```python
   pre_tables = set(r[0] for r in self.conn.execute(...))
   ```
   This records which tables existed before schema initialization starts.

2. **Conditionally create new tables**  
   Later it checks that snapshot before creating dependent tables:
   - `reasons/storage.py:191` checks `if "node_tags" not in pre_tables:`
   - `reasons/storage.py:202` checks `if "node_sources" not in pre_tables:`

   This avoids trying to create `node_tags` or `node_sources` if they already exist.

3. **Add new columns to existing tables with `ALTER TABLE ... ADD COLUMN`**  
   The code uses additive column migrations for later schema additions:
   - `reasons/storage.py:168` adds `nodes.source_url TEXT DEFAULT ''`
   - `reasons/storage.py:171` adds dynamic `nodes` columns as `TEXT DEFAULT ''`
   - `reasons/storage.py:173` adds `nodes.supporting_justification INTEGER DEFAULT NULL`
   - `reasons/storage.py:185` adds `nodes.text_hash TEXT DEFAULT ''`
   - `reasons/storage.py:188` adds `justifications.content_hash TEXT DEFAULT ''`

   Similar additive migrations appear elsewhere:
   - `reasons/api.py:5999` adds `proposals.tags_json TEXT DEFAULT '[]'`
   - `reasons/pg.py:139` adds `rms_nodes.source_url TEXT DEFAULT ''`
   - `reasons/pg.py:147` adds dynamic `rms_nodes` columns as `TIMESTAMPTZ`

So the intended shape is: **“create missing tables conditionally; add missing columns additively.”** The `pre_tables` set handles table-level idempotency. The `ALTER TABLE ADD COLUMN` calls handle column-level evolution.

## Rollback behavior

The observed code does not show an explicit rollback mechanism. Whether rollback works depends on the surrounding transaction and exception handling, which are not visible in the observations.

- If the entire schema bootstrap runs inside a transaction and the database supports transactional DDL, a caller-level rollback can undo table creation and column additions. SQLite and PostgreSQL both support transactional DDL in many cases, but the observations do not show `BEGIN`, `COMMIT`, `ROLLBACK`, or exception handling.
- If the migration is not wrapped in a transaction, partial schema state can persist. For example, a table may be created but a later `ALTER TABLE ADD COLUMN` may fail.
- If “rollback” means downgrading the application to an older version, the additive pattern does not remove newer columns. Older code may tolerate extra columns, but the pattern itself does not perform a true downgrade.
- Repeated execution depends on duplicate-column handling. The observations show the `ALTER TABLE ... ADD COLUMN` statements but do not show `PRAGMA table_info`, `try/except`, or duplicate-column checks. Without that, a second `_init_schema` call could raise duplicate-column errors.

## Required-column rename

This pattern does **not** handle a required-column rename.

`ALTER TABLE ... ADD COLUMN` can introduce a new column, but the observed code does not:

- detect whether the old column exists,
- copy data from the old column to the new column,
- backfill existing rows beyond the supplied default,
- enforce `NOT NULL` or other required constraints,
- drop or rename the old column.

So if a column such as `old_name` must become `new_name`, this pattern would at best add `new_name` with a default. Existing data would remain in `old_name`, and code expecting `new_name` would not see migrated values unless a separate backfill migration exists.

A proper required-column rename would need an explicit migration sequence: add the new column, backfill from the old column, update application reads/writes, enforce constraints, then drop or ignore the old column. None of that is visible in the observations.

## What is missing from the observations

To fully evaluate rollback and rename behavior, we would need:

- the actual definition of `_init_schema`,
- the exact `pre_tables` query at `reasons/storage.py:160`,
- whether the `ALTER TABLE ADD COLUMN` calls are wrapped in `try/except`,
- whether schema initialization runs inside a transaction,
- whether there is column introspection such as `PRAGMA table_info(nodes)`,
- whether any explicit backfill, `DROP COLUMN`, or `RENAME COLUMN` migrations exist elsewhere.

## Topics to Explore

- [function] `reasons/storage.py:_init_schema` — Verify the enclosing method and inspect transaction boundaries, exception handling, and the full order of table creation versus column alteration.
- [file] `reasons/storage.py` — Review lines 160–202 to see how `pre_tables` is queried and whether duplicate-column errors are suppressed or inspected.
- [file] `reasons/pg.py` — Compare the PostgreSQL migration behavior around lines 139–147, especially dynamic columns using `TIMESTAMPTZ`.
- [file] `reasons/api.py` — Inspect the `proposals.tags_json` migration at line 5999 for duplicate-column guards and JSON default handling.
- [general] `sqlite-schema-migration-patterns` — Explore idempotent DDL, `PRAGMA table_info` checks, backfill migrations, and table-rebuild strategies for SQLite column renames.

## Beliefs

- `pre-tables-snapshot-at-storage-160` — `reasons/storage.py:160` builds `pre_tables` from a query over existing table names before conditional table creation.
- `node-tags-requires-pre-tables` — `reasons/storage.py:191` creates `node_tags` only when `"node_tags"` is absent from `pre_tables`.
- `node-sources-requires-pre-tables` — `reasons/storage.py:202` creates `node_sources` only when `"node_sources"` is absent from `pre_tables`.
- `add-column-pattern-is-additive` — The observed `ALTER TABLE ... ADD COLUMN` calls at `reasons/storage.py:168`, `:171`, `:173`, `:185`, and `:188` only add columns and do not rename, drop, or backfill existing columns.
- `postgres-dynamic-columns-use-timestamptz` — `reasons/pg.py:147` adds dynamic `rms_nodes` columns as `TIMESTAMPTZ`, whereas `reasons/storage.py:171` adds dynamic `nodes` columns as `TEXT DEFAULT ''`.
