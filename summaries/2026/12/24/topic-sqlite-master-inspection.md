---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Run `SELECT sql FROM sqlite_master WHERE name='chunks_fts';` against the real `rag_fts.db` to get the authoritative schema.

# Why `sqlite_master` is the only authority on `chunks_fts`

**The one-sentence version:** this repo *consumes* `rag_fts.db` but never *creates* it, so every schema claim in the codebase is an assumption — and `sqlite_master` is SQLite's own record of the DDL that was actually executed when the real database was built.

## 1. Nobody in this repo owns `rag_fts.db`

A grep for `rag_fts` returns exactly four hits, and all of them are prose:

- `reasons/cli.py:4012` — help text: *"Also search source document chunks from FTS5 index (e.g. rag_fts.db)"*
- `reasons/cli.py:4024` — help text: *"Path to FTS5 chunks database (e.g. rag_fts.db)"*
- `reasons/cli.py:4100` — help text: *"FTS5 chunks database for source evidence (e.g. rag_fts.db)"*
- `reasons/ask.py:404` — docstring: *"sources_db: path to FTS5 index of source document chunks (rag_fts.db)."*

The path arrives via a CLI flag. There is no `CREATE TABLE chunks` or `CREATE VIRTUAL TABLE chunks_fts` anywhere under `reasons/` — the only virtual-table creation in production code is `nodes_fts` (`reasons/storage.py:22` and `:78`). Whatever pipeline chunks the source documents and builds the FTS index lives **outside this repo**. From this repo's perspective, the file's schema is a black box.

## 2. The tests encode an assumption, not a fact

The test fixtures build their own stand-in databases, and they're consistent about the shape:

```sql
-- tests/test_search_sources.py:23 (also test_report_belief.py:172; test_ask.py:365, 620, 732, 785)
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)

-- tests/test_search_sources.py:14-21
CREATE TABLE chunks (id INTEGER PRIMARY KEY, text TEXT, cluster TEXT, filename TEXT, section TEXT)
```

Read out of that fixture:

- **External-content FTS5** (`content=chunks, content_rowid=id`): the index stores tokens only; text lives in `chunks`, fetched via the rowid↔`id` mapping. That's why some fixtures sync with the FTS5 rebuild command — `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` (`tests/test_ask.py:367, 622, 734, 787`) — while `tests/test_search_sources.py:40-48` inserts `(rowid, text)` pairs directly.
- **No tokenizer specified**, so default `unicode61` is assumed. Note the repo's *own* FTS table makes a different choice: `nodes_fts` uses `tokenize='porter unicode61'` (`reasons/storage.py:22, 78`).
- **Column names** `text`, `cluster`, `filename`, `section` — which is exactly what the runtime query leans on.

The runtime consumer is the query in `reasons/ask.py:255-258`:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

…and the tests assert results carry `text`, `filename`, `section` keys (`TestSearchSourceChunks.test_returns_list_of_dicts`). So the de facto contract is: an FTS5 table over a `chunks` table with those columns. But a fixture is a *mock* of the contract, not evidence about the real database.

## 3. The repo already treats `sqlite_master` as ground truth

This recommendation isn't a novel pattern — it's the established one, pointed at a table the repo doesn't own:

- `reasons/storage.py:177` — `"SELECT sql FROM sqlite_master WHERE name = 'nodes_fts'"` (introspecting its own FTS table's DDL)
- `reasons/storage.py:161` — `"SELECT name FROM sqlite_master WHERE type='table'"` (discovery)
- `tests/test_api.py:366` — same query, verifying schema after init.

`sqlite_master` is SQLite's system catalog: one row per table/index/view/trigger, with the `sql` column holding the original `CREATE` statement as executed. For an FTS5 virtual table that's the full `CREATE VIRTUAL TABLE ... USING fts5(...)` including options like `content=`, `content_rowid=`, and `tokenize=`.

## 4. Running it

```bash
sqlite3 rag_fts.db "SELECT sql FROM sqlite_master WHERE name='chunks_fts';"
```

Two practical extensions, both mirroring `storage.py`'s own usage:

```sql
-- Discovery, like storage.py:161
SELECT name FROM sqlite_master WHERE type='table';

-- The full contract: the FTS table AND its content table
SELECT sql FROM sqlite_master WHERE name IN ('chunks', 'chunks_fts');
PRAGMA table_info(chunks);
```

The second extension matters: the recommendation as stated only gets you the FTS DDL, but the query at `ask.py:255` reads columns from `chunks` too (`filename`, `section` per the test assertions), and the FTS DDL says nothing about the content table's columns. (FTS5 shadow tables like `chunks_fts_data` will also appear in `sqlite_master` — that's normal; the name filter isolates the row you want. And if the query returns *no* row, the table doesn't exist under that name in the real file — itself a decisive finding.)

## 5. What a mismatch would break

- **Missing/renamed column or table** → `sqlite3.OperationalError` at query time (`test_bad_db_raises` in `tests/test_search_sources.py` shows OperationalError propagates out of `search_source_chunks` rather than being swallowed).
- **Not external-content** (no `content=chunks, content_rowid=id`) → the `JOIN chunks c ON c.id = chunks_fts.rowid` at `reasons/ask.py:256` loses its meaning, since rowids may not correspond to anything in `chunks`.
- **Tokenizer mismatch** → the sneaky one: no error, just silently different `MATCH ?` results. This is why reading the `tokenize=` clause out of the real DDL matters more than it seems.

## What the observations can't tell us

- **The SELECT list** of the query at `ask.py:255` — the grep captured only the `FROM`/`JOIN`/`WHERE`/`ORDER BY` lines, so exactly which `chunks` columns are required is *inferred from test assertions*, not from the query itself. Read `search_source_chunks` in full before trusting the column list.
- **The producer** of `rag_fts.db` — no ingestion code exists in this repo, so there's no DDL to cross-reference; the file (or its build pipeline) is the only witness.
- `reasons/embeddings.py` is a red herring for this question: it manages the `node_embeddings` table for belief nodes via an OpenAI-compatible endpoint. The "RAG" in `rag_fts.db` is lexical FTS5 search, not vector search.

---

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Read the full implementation (around lines 230–280) to see the exact SELECT list, the stop-word fallback exercised by `test_stop_words_fallback_still_searches`, and precisely which `chunks` columns the real database must provide.
- [file] `reasons/storage.py` — Contains the precedent for this recommendation: `sqlite_master` introspection of `nodes_fts` (line 177), table discovery (line 161), and the tokenizer choices for `nodes_fts` (lines 22, 78) worth comparing against whatever the real `chunks_fts` uses.
- [general] `rag-fts-db-producer` — Track down the pipeline that builds `rag_fts.db`; it is not in this repo (only help-text mentions), and its DDL is the true contract the query at `ask.py:255` depends on.
- [function] `reasons/cli.py:cmd_search_sources` — See how the `--db` path (help text at line 4024) is plumbed into `search_source_chunks`, and what the user sees before an OperationalError surfaces.
- [general] `fts5-external-content-sync` — How external-content FTS5 indexes stay in sync with their content table (triggers vs the `'rebuild'` command vs direct `(rowid, text)` inserts); the fixtures use two different strategies, and the real database's strategy determines whether its index is trustworthy.

## Beliefs

- `rag-fts-db-not-created-by-this-repo` — All four mentions of `rag_fts.db` in the codebase are help strings or docstrings (reasons/cli.py:4012, 4024, 4100; reasons/ask.py:404); no production code creates or migrates that database.
- `chunks-fts-ddl-exists-only-in-tests` — Every `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` in the repo appears in test files (tests/test_search_sources.py:23; tests/test_report_belief.py:172; tests/test_ask.py:365, 620, 732, 785), so test fixtures — not production code — define the assumed schema.
- `search-source-chunks-requires-rowid-to-id-mapping` — The query at reasons/ask.py:256 joins `chunks_fts.rowid` to `chunks.id`, so it only works against a database where the FTS index's rowids correspond to the content table's `id` (external-content mode with `content_rowid=id`).
- `sqlite-master-introspection-is-repo-convention` — reasons/storage.py:177 already reads `SELECT sql FROM sqlite_master WHERE name='nodes_fts'`, establishing `sqlite_master` as the repo's mechanism for retrieving authoritative FTS5 DDL; the recommendation extends that convention to a table the repo consumes but does not own.
- `chunks-fts-tokenizer-mismatch-fails-silently` — Test fixtures create `chunks_fts` with no `tokenize=` option (default unicode61) while `nodes_fts` uses `tokenize='porter unicode61'` (reasons/storage.py:22, 78); if the real `rag_fts.db` uses a stemming tokenizer, `MATCH ?` returns different rows without raising any error.
