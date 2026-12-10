---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: `SCHEMA` requires FTS5 support because it creates `nodes_fts` as an FTS5 virtual table.

## Explanation

The claim is true for **`reasons/storage.py:SCHEMA`**, but it should be qualified because there are two `SCHEMA` constants in the observations.

`reasons/storage.py` defines `SCHEMA` at line 24, and inside that SQL script line 78 contains:

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts USING fts5(id, text, tokenize='porter unicode61');
```

That is not a normal SQLite table. `CREATE VIRTUAL TABLE ... USING fts5(...)` requires SQLite to have the **FTS5 virtual-table module** available. When `Storage._init_schema` runs `self.conn.executescript(SCHEMA)` at `reasons/storage.py:163`, SQLite must parse and create that FTS5 virtual table. If the SQLite build does not include FTS5, schema initialization fails with an error such as “no such module: fts5”.

The FTS5 dependency is reinforced elsewhere in the same storage layer:

- `FTS_CREATE` at `reasons/storage.py:22` also creates `nodes_fts` with `fts5`.
- The tokenizer migration at `reasons/storage.py:177-182` checks the existing `nodes_fts` SQL and rebuilds it with `FTS_CREATE` if the tokenizer is outdated.
- `Storage.save` drops and repopulates the FTS table (`reasons/storage.py:259`, `reasons/storage.py:292`).
- Search code in `reasons/api.py:3595` queries `nodes_fts` with `MATCH` and `ORDER BY rank`.

There is a query-level fallback noted in `reasons/api.py:3254` if the FTS5 table is unavailable, but that does not remove the schema-creation dependency: `Storage._init_schema` still executes `SCHEMA` directly.

One important caveat: `reasons/pg.py:22` also defines a constant named `SCHEMA`, but that is a PostgreSQL schema. Its related index at `reasons/pg.py:84` uses `gin(to_tsvector(...))`, not SQLite FTS5. So the statement “`SCHEMA` requires FTS5” applies specifically to `reasons/storage.py:SCHEMA`, not to every constant named `SCHEMA`.

## Topics to Explore

- [file] `reasons/storage.py` — Defines `SCHEMA`, `FTS_CREATE`, and the migration/save paths that create or rebuild `nodes_fts`.
- [function] `reasons/storage.py:Storage._init_schema` — Executes `SCHEMA` and performs tokenizer migration for `nodes_fts`.
- [file] `reasons/api.py` — Contains the `nodes_fts MATCH` search query and fallback behavior when FTS5 search is unavailable.
- [general] `sqlite-fts5-build-requirements` — How to verify SQLite FTS5 support and what failure looks like when missing.
- [file] `tests/test_api.py` — Tests that drop, recreate, and inspect `nodes_fts` using FTS5.

## Beliefs

- `storage-schema-requires-fts5-support` — `reasons/storage.py:SCHEMA` includes `CREATE VIRTUAL TABLE ... USING fts5(...)` for `nodes_fts` at line 78, so the schema script requires SQLite FTS5.
- `storage-init-executes-schema` — `Storage._init_schema` runs `self.conn.executescript(SCHEMA)` at `reasons/storage.py:163`.
- `fts-create-defines-nodes-fts-as-fts5` — `FTS_CREATE` at `reasons/storage.py:22` creates `nodes_fts` with `fts5`; migration and save paths use it to rebuild the index.
- `api-uses-nodes-fts-match-ranking` — `reasons/api.py:3595` queries `nodes_fts` using `MATCH` and orders by `rank`.
- `pg-schema-is-not-sqlite-fts5` — `reasons/pg.py:SCHEMA` uses a PostgreSQL GIN index on `to_tsvector` at line 84, not an SQLite FTS5 virtual table.
