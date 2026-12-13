---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether adding `CHECK (jsonb_typeof(antecedents) = 'array')` and a per-element string check would survive normal migration on existing rows.

**Short answer:** No—not with the current “normal migration” path. Adding `CHECK (jsonb_typeof(antecedents) = 'array')` to the `SCHEMA` string in `reasons/pg.py` will only affect newly created databases. Existing `rms_justifications` tables are left untouched because `init_db` uses `CREATE TABLE IF NOT EXISTS` and only performs `ALTER TABLE` migrations for `rms_nodes` columns. If you add an explicit `ALTER TABLE ... ADD CONSTRAINT ... CHECK (...)`, PostgreSQL will validate existing rows by default and the migration will fail if any existing `antecedents` value is not an array or contains non-string elements. To make it survive existing rows, you need `NOT VALID` plus optional later `VALIDATE CONSTRAINT`, or you must clean/backfill data first.

### What the current migration does

- In `reasons/pg.py`, the `rms_justifications` table is defined in `SCHEMA` around lines 40–49. `antecedents` is declared as `JSONB NOT NULL DEFAULT '[]'`, but there is no `CHECK` on its JSON shape or element types.
- `PgApi.init_db` starts around line 127. It executes:
  - `cur.execute(SCHEMA)` — but `SCHEMA` uses `CREATE TABLE IF NOT EXISTS`, so existing tables are not altered.
  - `cur.execute(INDEXES)`
  - Then it checks and adds missing columns only on `rms_nodes` (`source_url`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`) around lines 133–146.
- There is no migration code that alters `rms_justifications` constraints. So adding a `CHECK` to the table definition in `SCHEMA` will not be applied to an existing database.

### If you add an explicit constraint migration

If you add something like:

```sql
ALTER TABLE rms_justifications
ADD CONSTRAINT rms_justifications_antecedents_array
CHECK (jsonb_typeof(antecedents) = 'array');
```

PostgreSQL will scan existing rows and fail the transaction if any row violates the constraint. That is the default behavior. For a safe migration on existing rows you would need:

```sql
ALTER TABLE rms_justifications
ADD CONSTRAINT rms_justifications_antecedents_array
CHECK (jsonb_typeof(antecedents) = 'array')
NOT VALID;
```

`NOT VALID` adds the constraint without checking old rows; new and updated rows are checked. You can later run `VALIDATE CONSTRAINT` after cleaning data.

### Per-element string check caveat

A PostgreSQL `CHECK` constraint cannot contain subqueries. So a per-element check written as `NOT EXISTS (SELECT 1 FROM jsonb_array_elements(...))` is not valid inside `CHECK`. You would need a `jsonpath` expression or a function-backed check. Even then, the same migration rule applies: adding it normally will validate existing rows; use `NOT VALID` if old data may violate it.

### SQLite side

`reasons/storage.py` stores `antecedents_json TEXT` in its `justifications` table, not `JSONB`. The `jsonb_typeof` check is PostgreSQL-specific. The SQLite `_init_schema` migration path also does not add equivalent JSON-shape checks.

### Missing information

The observations do not show actual existing row values, so we cannot prove whether current data already satisfies `jsonb_typeof(antecedents) = 'array'` and “all elements are strings.” The application code generally writes lists via `json.dumps(...)`, but there is no database-level guarantee today. There is also no existing `ADD CONSTRAINT`/`NOT VALID` migration pattern in the observed code to copy.

## Topics to Explore

- [file] `reasons/pg.py` — Contains the PostgreSQL schema and migration entrypoint; inspect the `SCHEMA` and `init_db` paths for missing constraint migrations.
- [function] `reasons/pg.py:init_db` — The normal migration path; confirm it only alters `rms_nodes` columns and never touches `rms_justifications` constraints.
- [file] `reasons/storage.py` — SQLite schema and migration path; verify there is no equivalent JSON-shape validation for `antecedents_json`.
- [general] `postgres-check-constraint-migration` — Explore `NOT VALID` and `VALIDATE CONSTRAINT` patterns for safely adding checks to existing tables.
- [general] `jsonb-array-element-validation` — Compare `jsonpath` versus function-backed checks because PostgreSQL `CHECK` constraints cannot contain subqueries.

## Beliefs

- `pg-init-db-does-not-migrate-justification-constraints` — `PgApi.init_db` only adds missing `rms_nodes` columns and never alters `rms_justifications` constraints.
- `create-table-if-not-exists-skips-new-checks-on-existing-tables` — Adding a `CHECK` to the `SCHEMA` string affects new databases only because `CREATE TABLE IF NOT EXISTS` leaves existing tables unchanged.
- `add-constraint-validates-existing-rows-by-default` — A plain `ALTER TABLE ... ADD CONSTRAINT ... CHECK` scans existing rows and fails if any row violates the constraint.
- `not-valid-enables-constraint-without-backfill` — `ADD CONSTRAINT ... NOT VALID` adds a constraint without validating existing rows, so it can survive dirty data until `VALIDATE CONSTRAINT`.
- `postgres-check-constraints-cannot-contain-subqueries` — A per-element string check cannot use `EXISTS (SELECT ...)` inside `CHECK`; it needs `jsonpath` or a function-backed constraint.
