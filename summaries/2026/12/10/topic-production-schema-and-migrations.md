---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Locate production creation of `chunks` and `chunks_fts`; triggers may exist in migration SQL outside the searched matches.

## Where production creates `chunks` and `chunks_fts`

**Short answer: the searched code does not create either object in production.** Every observed creation is in test fixtures, and the only production code that touches `chunks_fts` merely *reads* from it.

### Evidence

**Production code reads `chunks_fts` but never builds it.**
`reasons/ask.py:240-243` issues:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

So production code assumes both `chunks_fts` and `chunks` already exist in the DB it is opened against — but nothing in the searched Python creates them.

**`reasons/storage.py` creates only `nodes_fts`, not `chunks_fts`.**
- `FTS_CREATE` (line 22) builds `nodes_fts`.
- `SCHEMA` (lines 25-91) contains `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `nodes_fts`, `node_tags`, `node_sources`.
- `EMBEDDINGS_SCHEMA` (lines 107-117) and `PROPOSALS_SCHEMA` (lines 119-143) add `node_embeddings` and `proposals`.
- `Storage._init_schema` (lines ~135-215) runs those scripts and performs migrations — again, no `chunks` or `chunks_fts`.
- `reasons_lib/storage.py` is only `from reasons.storage import *`, so it inherits the same absence.

**No `CREATE TRIGGER` anywhere in the Python results.** The `find_trigger_creation_python` search returned zero matches. That means the insert/delete/update triggers that a contentless FTS5 table like `chunks_fts` normally needs are not present in any Python file.

**All `chunks`/`chunks_fts` creations are test-local.**
- `tests/test_ask.py`: `CREATE TABLE chunks (...)` at lines 356, 599, 723, 776 and `CREATE VIRTUAL TABLE chunks_fts USING fts5(...)` at 365, 620, 732, 785.
- `tests/test_report_belief.py:171-174`.
- `tests/test_search_sources.py:15-23`.

Those tests populate the FTS table either via `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (test_ask.py:367, 622, 734, 787) or by direct `INSERT INTO chunks_fts(rowid, text)` (test_report_belief.py:174, test_search_sources.py:40-48). They do **not** create triggers — even in tests, sync is manual.

### Interpretation

Given the hint that *"triggers may exist in migration SQL outside the searched matches"*, the likely situation is:

1. The **`chunks` table and its FTS companion (`chunks_fts`) plus the FTS5 sync triggers are created by SQL that is not in this codebase's Python** — e.g., an Alembic/plain `.sql` migration file, a corpus-ingest CLI in another package, or a packaging step that ships a pre-seeded SQLite DB.
2. The `find_migration_sql_fts_or_triggers` search returned `total_count: 0`. That either means (a) there are no `.sql` files in the repo at all, or (b) the search pattern/glob did not include them. **This is the key gap the observations cannot close.**
3. If no such migration SQL exists anywhere, then `reasons/ask.py` is effectively coupled to a DB whose `chunks`/`chunks_fts` schema is provisioned out-of-band — meaning the code is "aspirational" relative to `reasons.storage.Storage`, which will happily create a `nodes`-only DB that immediately breaks `ask()`.

### What the observations are missing (to close the loop)

- Any file whose extension is `.sql` (e.g., `migrations/*.sql`, `schema/chunks.sql`) that was not covered by the searches.
- Any Python outside the repo, or any `CREATE TRIGGER` generated programmatically (e.g., f-strings containing `CREATE TRIGGER` were not in scope of `find_trigger_creation_python`).
- The command/entry point that owns corpus ingestion and creates the `chunks` table — `reasons ask` is a *consumer*, not a producer.
- Any `sqlite3` write against `chunks` outside `tests/`. None appeared in `find_chunks_table_creation_python`.

### Practical consequence

Until the migration SQL is located, treat `chunks`/`chunks_fts` as an **external schema contract**: production `reasons/ask.py` depends on a database shaped by something other than `reasons.storage.Storage`. That is the schema-side counterpart of the standard FTS5 contentless pattern (which requires `AFTER INSERT/UPDATE/DELETE` triggers on `chunks` targeting `chunks_fts`), and those triggers are **not** in any Python result here.

## Topics to Explore

- [file] `reasons/ask.py` — Production consumer of `chunks_fts`; shows the exact SQL contract (`MATCH`, `rank`, `JOIN ... ON c.id = chunks_fts.rowid`) that any migration must satisfy.
- [function] `reasons/storage.py:Storage._init_schema` — The production schema initializer that creates `nodes_fts` but omits `chunks`/`chunks_fts`; confirms the schema is not built by the main Storage class.
- [file] `tests/test_ask.py` — The only place in the repo that shows the expected shape of `chunks` (columns) and `chunks_fts` (contentless FTS5 over `chunks.text`, `content_rowid=id`).
- [general] `chunks-fts-trigger-sync` — FTS5 contentless tables need `AFTER INSERT/UPDATE/DELETE` triggers on the content table; investigate whether the missing triggers live in migration SQL, or whether callers are expected to run `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`.
- [general] `corpus-ingest-entrypoint` — The process that populates `chunks` before `reasons ask` runs; likely holds the `CREATE TABLE chunks` / `CREATE VIRTUAL TABLE chunks_fts` / `CREATE TRIGGER` statements that the Python searches did not find.

## Beliefs

- `reasons-ask-requires-chunks-fts` — `reasons/ask.py:240-243` joins `chunks_fts.rowid` to `chunks.id` and `MATCH`es on `chunks_fts`, so `ask()` fails at query time unless both tables already exist in the opened database.
- `production-python-schema-omits-chunks` — No production Python file creates a `chunks` table or a `chunks_fts` virtual table; the only creations are in `tests/` (`test_ask.py`, `test_report_belief.py`, `test_search_sources.py`).
- `chunks-fts-is-contentless` — Test fixtures define `chunks_fts` as `fts5(text, content=chunks, content_rowid=id)` (`tests/test_ask.py:365, 620, 732, 785`), which is the FTS5 "contentless external-content" mode that requires triggers or explicit `'rebuild'` inserts to stay in sync.
- `no-create-trigger-in-python` — `find_trigger_creation_python` returned zero matches, so any FTS sync triggers for `chunks_fts` must come from SQL files or programmatic execution not captured by the searches.
- `storage-fts-only-covers-nodes` — `reasons/storage.py` only defines `nodes_fts` (via `FTS_CREATE` at line 22 and inside `SCHEMA` at line 78); `Storage._init_schema` leaves `chunks`/`chunks_fts` entirely unmanaged.
