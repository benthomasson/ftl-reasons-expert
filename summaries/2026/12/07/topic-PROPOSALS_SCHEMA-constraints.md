---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Inspect `reasons/storage.py` for the `id` column's PRIMARY KEY / UNIQUE definition to see what actually enforces ID uniqueness.

## What enforces ID uniqueness

Although the observed regex searches returned `total_count: 0`, the direct file content contradicts that: `reasons/storage.py` clearly contains inline SQLite `PRIMARY KEY` declarations. Treat the direct read as authoritative; the search results appear mis-scoped or otherwise unreliable.

The actual enforcement for the main `nodes` table is here:

- `reasons/storage.py:24-25` — `CREATE TABLE IF NOT EXISTS nodes (... id TEXT PRIMARY KEY, ...)`

That `PRIMARY KEY` on `nodes.id` is what makes SQLite enforce uniqueness at the database level. On insert of a duplicate non-NULL ID, SQLite raises an integrity error. It also creates the underlying unique index used by SQLite for the primary key.

The schema is applied through `Storage._init_schema`:

- `reasons/storage.py:139` — `Storage.__init__` calls `self._init_schema()`
- `reasons/storage.py:146` — `_init_schema` executes `self.conn.executescript(SCHEMA)`

So for a newly created database, the `nodes.id TEXT PRIMARY KEY` constraint comes from `SCHEMA` being executed during initialization.

Other relevant `id`-related constraints:

- `reasons/storage.py:53` — `nogoods.id TEXT PRIMARY KEY`
- `reasons/storage.py:103` — `proposals.id TEXT PRIMARY KEY` inside `PROPOSALS_SCHEMA`
- `reasons/storage.py:77` — `nodes_fts(id, text, ...)` is an FTS5 virtual table; its `id` column is not a unique constraint
- `reasons/storage.py:79-83` — `node_tags` has a composite `PRIMARY KEY (node_id, tag)`, not a standalone `id` uniqueness constraint
- `reasons/storage.py:138` — `PRAGMA foreign_keys=ON` enforces foreign-key references such as `REFERENCES nodes(id)`, but it does not itself enforce ID uniqueness

One SQLite nuance matters here: for a non-`INTEGER` primary key in a normal rowid table, SQLite’s historical behavior can permit `NULL` values unless the column is explicitly `NOT NULL`, or the table is `WITHOUT ROWID`/`STRICT`. This schema declares `nodes.id TEXT PRIMARY KEY` but not `NOT NULL`, so uniqueness is enforced for non-NULL IDs, while NULL behavior should be verified if direct SQL inserts are possible. Also, `CREATE TABLE IF NOT EXISTS` means an existing database with an older/missing constraint will not automatically gain that constraint just because the current `SCHEMA` string contains it.

## Topics to Explore

- [file] `reasons/storage.py` — Read the full schema and persistence methods beyond the first 250 returned lines, especially how `PROPOSALS_SCHEMA` is executed and how `save()` inserts nodes.
- [function] `reasons/storage.py:_init_schema` — Confirm all schema scripts and migrations that run at startup, including whether existing databases are altered to add constraints.
- [general] `sqlite-text-primary-key-null-semantics` — Verify SQLite’s exact behavior for `TEXT PRIMARY KEY` NULLs and decide whether `NOT NULL`/`STRICT`/`WITHOUT ROWID` is needed.
- [general] `duplicate-id-error-handling` — Search the API, CLI, and tests for how `sqlite3.IntegrityError` from duplicate IDs is surfaced or handled.
- [general] `existing-database-migration-path` — Check whether old databases without the primary-key constraint are repaired or merely have columns added.

## Beliefs

- `nodes-id-primary-key-enforces-unique-non-null-ids` — `nodes.id` is declared `TEXT PRIMARY KEY` at `reasons/storage.py:25`, so SQLite rejects duplicate non-NULL node IDs.
- `storage-init-schema-executes-schema` — `_init_schema` calls `executescript(SCHEMA)` at `reasons/storage.py:146`, creating the `nodes` primary-key constraint on new databases.
- `foreign-key-pragma-is-not-uniqueness-enforcement` — `PRAGMA foreign_keys=ON` at `reasons/storage.py:138` enforces references to `nodes(id)` but does not itself enforce ID uniqueness.
- `nodes-fts-id-is-not-unique` — The `nodes_fts` virtual table at `reasons/storage.py:77` has an `id` column but no `PRIMARY KEY` or `UNIQUE` constraint.
- `proposals-id-primary-key-is-in-proposals-schema` — `proposals.id` is declared `TEXT PRIMARY KEY` at `reasons/storage.py:103` inside `PROPOSALS_SCHEMA`, separate from the main `SCHEMA`.
