---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: The writer that opens `rag_fts.db` for write, inserts into `chunks(id, text, cluster, filename, section)`, and issues `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (or installs sync triggers); this is the missing piece from the observations.

# The Missing `rag_fts.db` Writer

## Short answer: it does not exist in the observed codebase

Everything the observations surface about `rag_fts.db` is **read-side** or **test-fixture** code. No production module opens the file for write, creates the `chunks` table, inserts chunks, or issues the `rebuild` statement / installs sync triggers. That is exactly the gap the observations encode.

### What exists (read side + configuration)

1. **Query consumer** — `reasons/ask.py:240-243` is the only production SQL against the chunk index:
   ```sql
   FROM chunks_fts
   JOIN chunks c ON c.id = chunks_fts.rowid
   WHERE chunks_fts MATCH ?
   ORDER BY chunks_fts.rank
   ```
   This tells us the writer *must* produce a `chunks` table keyed by `id` and a contentless-external-content FTS5 table `chunks_fts` whose `rowid` mirrors `chunks.id`.

2. **Docstring contract** — `reasons/ask.py:389` documents the parameter as *"path to FTS5 index of source document chunks (rag_fts.db)"*, so the file is a first-class artifact of the RAG pipeline, not a test artifact.

3. **CLI surface** — `reasons/cli.py:3816`, `:3828`, and `:3904` add three flags (`--sources-db`, another `chunks` DB flag, and the `report` evidence DB) that let callers point at `rag_fts.db`. All three are **consumers** of the DB; none write it.

### What does not exist (write side)

- `find_insert_into_chunks` matches **only** `tests/test_ask.py`, `tests/test_report_belief.py`, and `tests/test_search_sources.py`. No `reasons/*.py` module inserts into `chunks`.
- `find_fts_rebuild_calls` matches `rebuild` only in `tests/test_ask.py:367, 622, 734, 787`, plus unrelated `network._rebuild_dependents()` calls in `reasons/network.py` / `reasons/import_agent.py` / `reasons/storage.py`. None of those touch `chunks_fts`.
- `find_fts_sync_triggers` for `CREATE TRIGGER` returns **zero** matches anywhere — so the "sync triggers" alternative is not used either.

### What the tests spell out as the intended writer

The three test files effectively define the writer's contract that a production module must satisfy:

| Concern | Where specified | Schema/action |
|---|---|---|
| Base table | `tests/test_ask.py:362`, `:729`, `:782`; `tests/test_search_sources.py:25-35` | `chunks(id, text, cluster, filename, section)` |
| FTS table | `tests/test_ask.py:365`, `:620`, `:732`, `:785`; `tests/test_search_sources.py:23` | `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` |
| Population | `tests/test_ask.py:367`, `:622`, `:734`, `:787` | `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` |
| Alternative population | `tests/test_report_belief.py:174`; `tests/test_search_sources.py:40-48` | explicit `INSERT INTO chunks_fts(rowid, text) VALUES (...)` |

The two population strategies in the tests matter:

- **`rebuild`** is the coherent, contentless-FTS5 pattern — a single statement re-imports every row of `chunks` into the index. Any production writer that touches `chunks` must either call this after each batch or install `AFTER INSERT/UPDATE/DELETE ON chunks` triggers. Since `find_fts_sync_triggers` returns nothing, the current *intended* strategy (per tests) is "write chunks, then `rebuild`".
- **Manual `INSERT ... (rowid, text)`** (`tests/test_report_belief.py:174`) is only correct because the FTS table is external-content; skipping it leaves the index out of sync with `chunks`, which is the failure mode the writer must avoid.

### What the observations still do not contain

The observations prove the writer is absent, but they do not show:

- **Where chunk extraction happens** — no module in the snapshot tokenizes source documents into `(id, text, cluster, filename, section)` rows. `reasons/build_wiki.py` writes markdown from beliefs, not source chunks, so it is not the producer either.
- **Where `cluster` and `section` come from** — no code path assigns these columns.
- **Where the connection to `rag_fts.db` is opened** — the only `sqlite3.connect` in the snapshot is `reasons/storage.py:127` (belief DB). There is no `Storage`-equivalent class for the chunks DB.
- **Transaction boundaries / WAL mode** for the chunk writer.

### Conclusion

The production writer is **not present** in the gathered observations. The tests in `tests/test_ask.py`, `tests/test_search_sources.py`, and `tests/test_report_belief.py` are the only executable specification of that writer; the production query at `reasons/ask.py:240-243` is the only executable consumer. Whoever implements the missing writer must: (1) create `chunks` with the five observed columns, (2) create `chunks_fts` as an external-content FTS5 over `chunks(text)` with `content_rowid=id`, and (3) after any mutation either run `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` or install `AFTER INSERT/UPDATE/DELETE ON chunks` triggers — because `find_fts_sync_triggers` confirms no triggers exist today.

## Topics to Explore

- [file] `reasons/ask.py` — The reader/consumer of `rag_fts.db`; lines 240-243 define the join contract (`chunks_fts.rowid == chunks.id`) that the missing writer must satisfy.
- [file] `reasons/cli.py` — Lines 3816, 3828, 3904 are the three CLI flags (`--sources-db`, chunks DB, report evidence DB) that funnel a `rag_fts.db` path into the read path; verify whether any of them also write.
- [file] `tests/test_search_sources.py` — The most compact fixture (lines 23-48); shows both `chunks` inserts and manual `chunks_fts` inserts, useful as a template for the missing writer and its tests.
- [general] `chunk-extraction-pipeline` — Where, if anywhere, source documents are chunked into `(id, text, cluster, filename, section)`; nothing in the snapshot points at this producer, so it needs a fresh `rg` for `cluster`/`section` writes or a call to `INSERT INTO chunks`.
- [general] `chunks-fts-sync-strategy` — Whether the production design intends `rebuild` after each batch (matching the tests) or `CREATE TRIGGER` sync; the zero `CREATE TRIGGER` matches today only pin the tests' behavior, not the intended production behavior.

## Beliefs

- `chunks-fts-writer-absent-from-production` — No module under `reasons/` contains `INSERT INTO chunks`, `INSERT INTO chunks_fts(...) VALUES('rebuild')`, or `CREATE TRIGGER`; those patterns appear only in `tests/test_ask.py`, `tests/test_search_sources.py`, and `tests/test_report_belief.py`.
- `rag-fts-reader-requires-chunks-table` — `reasons/ask.py:240-243` joins `chunks_fts` to `chunks` on `chunks.id`, so any writer must create the base `chunks` table and keep its `id` in sync with `chunks_fts.rowid`.
- `chunks-fts-is-external-content-fts5` — The schema used everywhere is `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` (e.g. `tests/test_ask.py:365`), which mandates an explicit `rebuild` or trigger after any `chunks` mutation.
- `chunks-fts-populated-by-rebuild-not-triggers` — In the observed tests, the only population mechanism used alongside a fresh schema is `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367, 622, 734, 787`), and `CREATE TRIGGER` has zero matches repo-wide.
- `cli-surfaces-rag-fts-path-without-writing` — `reasons/cli.py:3816`, `:3828`, `:3904` expose the `rag_fts.db` path only as argument help text for read commands; no corresponding write command or ingestion subcommand is present in the observations.
