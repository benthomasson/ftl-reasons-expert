---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Function: init_db in reasons/pg.py

# `init_db` — PostgreSQL Schema Initialization

## Purpose

`init_db` is the one-shot bootstrap/setup method for a `PgApi` instance. It guarantees that, for the current `domain_id`, the PostgreSQL database has:

- All five tables (`rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`) and their indexes.
- The columns added after the initial schema (`source_url` plus four `*_at` timestamps) — provides a lightweight forward-migration path for older databases.
- The four required rows in `rms_network_meta` (`schema_version`, `project_name`, `created_at`, `updated_at`).

It exists so a caller can point the library at an empty or previously-populated database and get a usable, self-consistent network without worrying about DDL order or missing columns.

## Contract

**Preconditions**
- `self.conn` is an open psycopg (v3) connection whose `autocommit` is `False` (the `__init__` sets this for owned connections).
- `self.domain_id` is a string that can be cast to a PostgreSQL `UUID` (the meta table declares `domain_id UUID`).
- The `reasons.metadata` module is importable and exposes `SCHEMA_VERSION`.

**Postconditions (on return)**
- All `CREATE TABLE IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS` statements in `SCHEMA` / `INDEXES` have been applied.
- `rms_nodes` contains `source_url`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`.
- `rms_network_meta` has four rows keyed by `(key, self.domain_id)`. Existing rows are preserved.
- The current transaction is committed.

**Invariants**
- **Idempotent.** Calling it on an already-initialized domain is a no-op for DDL and metadata rows (thanks to `IF NOT EXISTS` and `ON CONFLICT ... DO NOTHING`).
- **Does not mutate existing metadata.** If `project_name` / `schema_version` / `created_at` already exist for this domain, they are not overwritten.
- **Does not migrate arbitrary schema drift.** Only `source_url` and the four timestamp columns are checked. Any other missing columns (future additions) require updating this method.

## Parameters

| Name | Type | Default | Meaning |
|---|---|---|---|
| `project_name` | `str` | `""` | Human-readable project name, written to `rms_network_meta` under key `project_name`. If falsy (empty string), the method substitutes `self.domain_id` — so the effect is "project_name always ends up as a non-empty value stored in metadata." |

**Edge cases**
- Passing a whitespace-only string (`"   "`) is truthy and will be stored verbatim. The fallback only triggers on actual empty string / `None`.
- Passing an empty string is common — the caller gets the domain_id as the project name.

## Return Value

```python
{"domain_id": self.domain_id, "created": True}
```

- **`created` is always `True`.** It is a hardcoded literal, not a computed flag. Callers **cannot** use it to distinguish a brand-new database from an already-initialized one. If differentiation is useful, the caller needs to query `rms_network_meta` before calling `init_db`.
- **`domain_id`** is the string form passed at construction.

## Algorithm

1. **Lazy import** `SCHEMA_VERSION` from `.metadata`. Done inside the function to avoid a circular import (metadata likely imports from this module's ecosystem).
2. **Open a cursor** in a `with` block (ensures cursor closes even on exception).
3. **`cur.execute(SCHEMA)`** — executes a multi-statement SQL block. This works because psycopg's simple-query protocol is used when no parameters are supplied.
4. **`cur.execute(INDEXES)`** — same multi-statement mode; all `CREATE INDEX IF NOT EXISTS`.
5. **Migration probe #1** — query `information_schema.columns` for `rms_nodes.source_url`. If absent, `ALTER TABLE rms_nodes ADD COLUMN source_url TEXT DEFAULT ''`.
6. **Migration probe #2–5** — loop over `("updated_at", "reviewed_at", "verified_at", "retracted_at")`; same pattern, `ALTER ... ADD COLUMN <col> TIMESTAMPTZ`. The loop uses a parameterized `%s` for the `column_name` filter but string-interpolates the identifier into the `ALTER` (safe: values come from a hard-coded tuple, and identifiers can't be parameterized anyway).
7. **Compute metadata values**:
   - `now = datetime.now(timezone.utc).isoformat(timespec="seconds")` (UTC, ISO 8601 with offset — e.g. `2024-01-01T12:00:00+00:00`).
   - `pname = project_name or self.domain_id`.
8. **Seed four metadata rows** via a loop with `INSERT ... ON CONFLICT (key, domain_id) DO NOTHING`. Existing values are preserved.
9. **`self.conn.commit()`** — flush everything inside the cursor block and any prior uncommitted work on this connection.
10. **Return** the two-key dict.

## Side Effects

- **DDL execution**: table creation, index creation, and up to five `ALTER TABLE` calls.
- **Row inserts**: up to four rows in `rms_network_meta` (only when absent).
- **Reads `information_schema.columns`** — cross-catalog read.
- **Commits the shared connection**. This is both a side effect on this domain and a flush of any earlier uncommitted statements on the same `self.conn`. Callers must not depend on "uncommitted work" surviving an `init_db` call.
- **Network I/O** — talks to PostgreSQL.

## Error Handling

- **No try/except.** Any of these propagate:
  - `ImportError` / `ModuleNotFoundError` if `reasons.metadata` fails to import.
  - `psycopg.OperationalError` (connection dropped), `psycopg.ProgrammingError` (bad SQL), `psycopg.errors.*` (permissions, invalid UUID, constraint violations).
  - Any error from `SCHEMA` / `INDEXES` / `ALTER` execution.
- **No internal rollback.** If an exception is raised mid-transaction, the psycopg connection is left in an aborted transaction state. The cursor's `with` block closes the cursor but does *not* roll back. The enclosing `PgApi.__exit__` rolls back only if the caller uses the context manager; otherwise the caller is responsible.
- **Partial state possible** if a DDL step succeeds then a later one fails — psycopg's default (non-autocommit) connection wraps DDL in the transaction, so rollback would undo the whole thing. But because `commit()` is *last*, a failure anywhere before it never persists.

## Usage Patterns

Typical usage in tests or CLI bootstrap:

```python
api = PgApi(conninfo, domain_id="00000000-0000-0000-0000-000000000001")
api.init_db(project_name="my-project")
# ... call add_node, add_justification, etc.
```

**Caller obligations**
- `self.conn` must be a live, non-autocommit psycopg3 connection.
- `self.domain_id` must be a valid UUID string (the SCHEMA meta table requires UUID).
- Do not retain prepared cursor-state assumptions across the call.
- If calling inside a larger transaction that must not be flushed, either wrap this call with a savepoint or accept that `init_db` commits everything.
- Do not rely on `created: True` to know whether the DB was new.

## Dependencies

- **External**: `psycopg` (v3). Implicitly, the multi-statement `SCHEMA`/`INDEXES` execution relies on psycopg's simple-query path (no params). A future migration to a server-side prepared mode would break the multi-statement execution.
- **Internal**: `reasons.metadata.SCHEMA_VERSION` (lazily imported), the module-level `SCHEMA` and `INDEXES` strings, `self.domain_id` (set by `__init__`), and `self.conn`.

## Assumptions Not Enforced by the Type System

1. **`self.domain_id` is a valid UUID string.** The `str` annotation does not prevent a malformed value, and psycopg will raise a `DataError` on the first metadata INSERT.
2. **`self.conn` behaves like a psycopg v3 connection** with `cursor()` and `commit()`. A sqlite connection would type-check (duck typing) but fail at runtime (`SCHEMA` uses JSONB, `UUID`, `TIMESTAMPTZ`, `information_schema`).
3. **`SCHEMA_VERSION` is convertible to TEXT** (the `value` column is `TEXT`). If metadata ever returns a non-string, psycopg will still cast it, but a wrong type (e.g. dict) would fail.
4. **`information_schema.columns` filter omits a schema qualifier.** If the same table name exists in multiple schemas, `fetchone()` can return `None` or a row depending on search_path and layer ordering — a subtle correctness assumption.
5. **`autocommit=False`.** If a caller passes an autocommit connection, each DDL is its own transaction and a failure mid-way leaves partially-applied migrations.
6. **The DB has DDL permissions** for the connected role (CREATE TABLE / INDEX / ALTER).
7. **The `rms_network_meta` primary key is `(key, domain_id)`** — required for the `ON CONFLICT (key, domain_id)` clause to be valid. This is only guaranteed by the `SCHEMA` string in this same file, not by any runtime check.

## Topics to Explore

- [file] `reasons/pg.py` — Full context of `SCHEMA`, `INDEXES`, and how migration columns are used downstream.
- [function] `reasons/metadata.py:SCHEMA_VERSION` — Where the version constant lives and how it's bumped when migrations are added.
- [function] `reasons/pg.py:PgApi.__init__` — How the connection is opened and how ownership (`_owns_conn`) of `self.conn` is decided.
- [test] `tests/test_pg.py` — Existing coverage of `init_db` idempotency and migration behavior.
- [function] `reasons/pg.py:export_network` — Where the same metadata rows are read back for serialization, showing the downstream contract.

## Beliefs

- `init-db-is-idempotent` — All DDL uses `IF NOT EXISTS` and metadata inserts use `ON CONFLICT (key, domain_id) DO NOTHING`, so re-invoking on an existing domain is safe.
- `init-db-returns-created-true-regardless` — The returned `created` field is hardcoded to `True` and cannot distinguish first-time initialization from re-initialization.
- `init-db-commits-shared-connection` — The function ends with `self.conn.commit()`, flushing any previously uncommitted statements on the shared `PgApi` connection.
- `init-db-migrates-only-five-columns` — Beyond initial table creation, only `source_url` and `updated_at`/`reviewed_at`/`verified_at`/`retracted_at` are migrated; other drift is silently ignored.
- `init-db-scopes-column-checks-by-table-name-only` — The migration probes query `information_schema.columns` by `table_name = 'rms_nodes'` without a schema filter, so a same-named table in another schema would suppress the `ALTER`.
