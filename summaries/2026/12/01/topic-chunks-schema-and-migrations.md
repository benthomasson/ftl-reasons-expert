---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Find production DDL or migration code defining `chunks` and `chunks_fts`; tests imply an FTS5 external-content table over `chunks.id`.

## Findings

**No production DDL or migration code defining `chunks` or `chunks_fts` appears in the observations.** The only definitions found are in tests. Production code references `chunks_fts`, but assumes the schema already exists.

### Production references to `chunks_fts`

`reasons/ask.py` lines 240–243 query the table:

```python
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

This is consistent with an FTS5 external-content table over `chunks.id`, but `reasons/ask.py` does not define it.

### Definitions found only in tests

The tests create both tables explicitly:

- `tests/test_ask.py:356` — `CREATE TABLE chunks (...)`
- `tests/test_ask.py:365` — `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`
- `tests/test_ask.py:367` — rebuilds the FTS index

The same pattern repeats in `tests/test_ask.py` at lines 599/620/622, 723/732/734, and 776/785/787.

Other test fixtures:

- `tests/test_report_belief.py:171` — creates `chunks`
- `tests/test_report_belief.py:172` — creates `chunks_fts`
- `tests/test_report_belief.py:174` — inserts directly into `chunks_fts(rowid, text)`
- `tests/test_search_sources.py:15` — creates `chunks`
- `tests/test_search_sources.py:23` — creates `chunks_fts`
- `tests/test_search_sources.py:40–48` — inserts `rowid, text` entries

These match the expected FTS5 external-content declaration:

```sql
CREATE VIRTUAL TABLE chunks_fts
USING fts5(text, content=chunks, content_rowid=id)
```

### Production storage schema does not define chunks

`reasons/storage.py` defines the main SQLite schema in `SCHEMA`:

- `nodes`
- `justifications`
- `nogoods`
- `repos`
- `propagation_log`
- `network_meta`
- `nodes_fts`
- `node_tags`
- `node_sources`

Relevant line: `reasons/storage.py:71` creates `nodes_fts`, not `chunks_fts`.

The migration logic in `Storage._init_schema` also operates only on existing tables such as `nodes` and `justifications`; it does not create or migrate `chunks` or `chunks_fts`.

`Storage.save()` drops and recreates `nodes_fts` around line 226, again only for `nodes_fts`.

`reasons_lib/storage.py` is only a re-export:

```python
from reasons.storage import *
```

`reasons/pg.py` contains PostgreSQL DDL for `rms_*` tables, not `chunks` or `chunks_fts`.

### Conclusion

The observed codebase contains **runtime usage of `chunks_fts` but no production schema definition for either `chunks` or `chunks_fts`**. The schema is either:

1. created in a production module not captured by these observations,
2. created by an external setup/migration script not matching the searched patterns, or
3. missing from the observed production storage layer.

Given the provided observations, the production DDL/migration code for `chunks` and `chunks_fts` cannot be identified.

## Topics to Explore

- [file] `reasons/ask.py` — Inspect the full query path around lines 240–243 to determine which database/connection supplies `chunks_fts` and how it is initialized.
- [file] `reasons/storage.py` — Review `SCHEMA` and `Storage._init_schema` to confirm that the main storage layer intentionally excludes `chunks`/`chunks_fts`.
- [general] `chunks-schema-owner` — Search the repository for `.sql` files, migration directories, dynamic SQL, or alternative database setup code that creates `chunks` and `chunks_fts`.
- [function] `reasons/storage.py:Storage._init_schema` — Understand the migration mechanism and whether another module is expected to extend the schema after storage initialization.
- [file] `tests/test_search_sources.py` — Compare the test fixture DDL with production expectations to identify any missing production setup.

## Beliefs

- `chunks-fts-production-ddl-missing` — No production DDL or migration in the observed files defines `chunks` or `chunks_fts`; their only observed definitions are in tests.
- `ask-query-requires-chunks-fts` — `reasons/ask.py` requires a preexisting `chunks_fts` FTS5 table and a `chunks` table because it joins `chunks.id` to `chunks_fts.rowid` and matches against `chunks_fts`.
- `tests-implement-chunks-fts-external-content` — Tests define `chunks_fts` as `fts5(text, content=chunks, content_rowid=id)`, making it an external-content FTS5 table over `chunks.id`.
- `storage-schema-defines-nodes-fts-not-chunks-fts` — `reasons/storage.py` creates `nodes_fts` in its main schema but does not create `chunks_fts`.
- `reasons-lib-storage-is-reexport` — `reasons_lib/storage.py` only re-exports `reasons.storage`, so it does not contain a second schema definition.
