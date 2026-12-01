---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Search for `rebuild`, triggers on `chunks`, or inserts into `chunks_fts` to understand how the index stays synchronized.

## How `chunks_fts` synchronization appears in the observations

The observed code does **not** show a production synchronization path for `chunks_fts`.

Key findings:

- `reasons/ask.py:240-243` queries `chunks_fts` as an FTS index:
  - `FROM chunks_fts`
  - `JOIN chunks c ON c.id = chunks_fts.rowid`
  - `WHERE chunks_fts MATCH ?`
  - `ORDER BY chunks_fts.rank`

  This is consistent with an FTS5 external-content table where FTS rowids map back to `chunks.id`. The query assumes `chunks_fts` is already populated and current.

- The FTS table definition appears only in tests:
  - `tests/test_ask.py:365`, `620`, `732`, `785` create:
    ```sql
    CREATE VIRTUAL TABLE chunks_fts
    USING fts5(text, content=chunks, content_rowid=id)
    ```
  - `tests/test_ask.py:367`, `622`, `734`, `787` issue FTS5’s manual rebuild command:
    ```sql
    INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')
    ```
  - `tests/test_report_belief.py:172-174` creates `chunks_fts` and directly inserts one row.
  - `tests/test_search_sources.py:23,40,44,48` creates `chunks_fts` and directly inserts rows.

  These are test fixture setup patterns, not evidence of production synchronization.

- There are **no SQLite trigger matches** in the observation set:
  - Search for `CREATE TRIGGER|TRIGGER` returned `0` matches.
  - Therefore, within the observed code, `chunks` inserts/updates/deletes are not automatically mirrored into `chunks_fts` by triggers.

- The `rebuild` hits outside tests are unrelated to `chunks_fts`:
  - `reasons/network.py:27` defines `_rebuild_dependents()`.
  - `reasons/import_agent.py:37,84` and `reasons/storage.py:433` call `network._rebuild_dependents()`.
  - `tests/test_dependents_integrity.py` tests that in-memory dependents index.
  - These rebuild the dependency graph index, not the SQLite FTS index for chunks.

- `reasons/storage.py` does maintain an FTS table, but it is `nodes_fts`, not `chunks_fts`:
  - `Storage.save()` drops/recreates `nodes_fts` and inserts node rows into it.
  - That is a different index and does not explain `chunks_fts` synchronization.

Conclusion: based on the observations, `chunks_fts` is queried in production (`reasons/ask.py:240-243`) but there is no observed production trigger, insert, rebuild, delete, or update path that keeps it synchronized with `chunks`. To understand actual synchronization, we would need the production schema/migrations for `chunks`, the code that writes `chunks`, and any ingestion/index-maintenance job that issues FTS5 rebuild/delete/insert commands. It may exist outside the searched code, or there may be an unaddressed staleness risk.

## Topics to Explore

- [file] `reasons/ask.py` — Confirms how `chunks_fts` is queried and whether results depend on index freshness.
- [general] `chunks-table-writers` — Find every `INSERT`, `UPDATE`, and `DELETE` on `chunks`, since those are the operations that would require FTS maintenance.
- [general] `production-schema-and-migrations` — Locate production creation of `chunks` and `chunks_fts`; triggers may exist in migration SQL outside the searched matches.
- [function] `reasons/storage.py:Storage.save` — Shows the explicit drop/recreate/insert maintenance pattern used for `nodes_fts`, useful for comparing intended FTS sync style.
- [general] `fts5-external-content-sync` — Understand how FTS5 external-content tables stay consistent via triggers, rebuild commands, or manual index maintenance.

## Beliefs

- `chunks-fts-has-no-observed-trigger-maintenance` — No `CREATE TRIGGER` or `TRIGGER` matches exist in the observed codebase.
- `chunks-fts-is-queried-as-external-content` — `reasons/ask.py:240-243` joins `chunks_fts.rowid` to `chunks.id` and searches with `MATCH` and `rank`.
- `chunks-fts-rebuild-is-test-only-in-observations` — The only observed `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` calls are in `tests/test_ask.py` at lines 367, 622, 734, and 787.
- `chunks-fts-direct-inserts-are-test-fixtures` — Direct `INSERT INTO chunks_fts(rowid, text)` statements appear only in `tests/test_report_belief.py:174` and `tests/test_search_sources.py:40,44,48`.
- `rebuild-dependents-is-not-chunks-fts` — `_rebuild_dependents()` in `reasons/network.py:27` and its callers rebuild the in-memory dependents index, not the SQLite `chunks_fts` index.
