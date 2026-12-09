---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Confirm whether `chunks`/`chunks_fts` exist anywhere (migrations, older branches, other services) or whether the codebase genuinely renamed them to `nodes`/`nodes_fts`.

# Confirmation: `chunks`/`chunks_fts` vs `nodes`/`nodes_fts`

**Short answer: these are not the same table, and there was no rename.** The codebase maintains **two separate SQLite stores** for two different concepts:

1. **TMS node storage** — `nodes` + `nodes_fts` (SQLite, in the main reasons DB) and `rms_nodes` + `idx_rms_nodes_fts` (Postgres), defined in `reasons/storage.py` and `reasons/pg.py`.
2. **RAG source-chunk index** — `chunks` + `chunks_fts` (a separate DB, e.g. `rag_fts.db`), queried by `reasons/ask.py` and created in test fixtures.

They coexist in the code and target different data. There is no rename and no compatibility shim.

---

## Evidence

### 1. `chunks`/`chunks_fts` are live code, not legacy

`reasons/ask.py` (lines 240–243) queries the source-chunk index directly:

```sql
FROM chunks_fts
JOIN chunks c ON c.id = chunks_fts.rowid
WHERE chunks_fts MATCH ?
ORDER BY chunks_fts.rank
```

This is called from `search_source_chunks` (referenced at `reasons/api.py:4588`) which supplies a `sources_db` parameter. The docstrings make the separation explicit:

- `reasons/ask.py:389` — `"sources_db: path to FTS5 index of source document chunks (rag_fts.db)."`
- `reasons/cli.py:4024` — `"Path to FTS5 chunks database (e.g. rag_fts.db)"`
- `reasons/cli.py:4100` — `"FTS5 chunks database for source evidence (e.g. rag_fts.db)"`

So `chunks`/`chunks_fts` are the schema of a **different database file** (conventionally `rag_fts.db`), not the main reasons DB.

### 2. `nodes`/`nodes_fts` are the TMS store

`reasons/storage.py` defines them explicitly:

- Line 22: `FTS_CREATE = f"CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')"`
- Line 25: `CREATE TABLE IF NOT EXISTS nodes (...)`
- Line 78: `CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts USING fts5(id, text, tokenize='porter unicode61');`

Postgres does the equivalent with `rms_nodes` + `idx_rms_nodes_fts` (`reasons/pg.py:23`, `:84`).

### 3. The schemas are genuinely different — this can't be a rename

| Table | Columns (from observations) |
|---|---|
| `nodes` (`storage.py:25`) | `id, text, truth_value, supporting_justification, source, source_url, source_hash, text_hash, date, metadata_json, created_at, updated_at, reviewed_at, verified_at, retracted_at` |
| `chunks` (`tests/test_ask.py:356`) | `id, text, cluster, filename, section` |

And the FTS designs differ:

- `nodes_fts` is a **contentless-style FTS table dropped and rebuilt on every save** — `reasons/storage.py:259` (`DROP TABLE IF EXISTS nodes_fts`) then `:292` (`INSERT INTO nodes_fts (id, text) VALUES (?, ?)`).
- `chunks_fts` uses an **external-content FTS5 table** — `tests/test_ask.py:365` / `tests/test_search_sources.py:23`: `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`, with `'rebuild'` reindexing (`tests/test_ask.py:367`).

Different columns, different FTS wiring, different tenant model (`domain_id` in Postgres vs. `cluster`/`filename`/`section` in `chunks`). These are not the same table under different names.

### 4. No migration or rename exists

The `search_migration_rename_terms` results contain **no `RENAME TO`, no `ALTER TABLE chunks`, no `chunks → nodes` migration**. The only migrations present are unrelated:

- `reasons/storage.py:159–210` — adds columns (`source_url`, `created_at`, `supporting_justification`, `text_hash`) to `nodes`, and rebuilds `nodes_fts` **when the tokenizer changed** (lines 177–182). This rebuild is `DROP TABLE nodes_fts` + `CREATE` + `INSERT ... SELECT id, text FROM nodes` — i.e., it operates only on the node FTS index, not on chunks.
- `reasons/pg.py:130–150` — adds `source_url`/timestamps to `rms_nodes`.

So the only "FTS migration" in the codebase is about tokenizer compatibility, not renaming.

### 5. Tests confirm the two-store model

Test files that exercise the RAG path create their own throwaway `chunks`/`chunks_fts`:

- `tests/test_ask.py:356, 365, 599, 620, 723, 732, 776, 785`
- `tests/test_report_belief.py:171–174`
- `tests/test_search_sources.py:15, 23, 40–48`

Test files that exercise the TMS path create/inspect `nodes_fts`:

- `tests/test_api.py:355–367` (`DROP TABLE nodes_fts`, recreate, `INSERT ... SELECT id, text FROM nodes`)

No test renames one into the other; the fixtures model two distinct schemas.

### 6. What is *not* observable here

The observations do **not** cover:

- **Git history / branches.** No `git log`, `git branch`, or `git show` output is provided. Whether an *older commit* used `chunks`/`chunks_fts` for what is now `nodes`/`nodes_fts` cannot be ruled out from the data given. (Nothing in the current tree suggests it, but the diff surface is unobserved.)
- **The producer of `rag_fts.db`.** The codebase *consumes* `chunks`/`chunks_fts` (in `reasons/ask.py`, `reasons/api.py`, `reasons/cli.py`), but no code creates it outside the tests. The pipeline that populates `rag_fts.db` likely lives in a separate tool/repo.
- **Other services.** Whether an external service (indexer, RAG ingest job) owns the `chunks`/`chunks_fts` schema is unknown from these files.

If you need to be certain about history, run something like `git log -S 'chunks_fts' -- reasons/storage.py` and `git log -S 'CREATE TABLE chunks'` to check for a prior rename commit.

---

## Conclusion

- `chunks` / `chunks_fts` **do exist** in the current tree — as the schema of the **RAG source-chunk database** (`rag_fts.db`), created in tests and queried by `ask.py`/`api.py`/`cli.py`.
- `nodes` / `nodes_fts` **also exist** — as the **TMS node store**.
- There is **no rename** from `chunks` → `nodes` (or the reverse). The only FTS "migration" in `storage.py:177–182` is a tokenizer rebuild, not a rename.
- Any remaining uncertainty is about git history and the *producer* of `rag_fts.db`, neither of which is in the observations.

## Topics to Explore

- [file] `reasons/ask.py` — The `search_source_chunks` path (lines ~240–250, ~385–390) shows how `chunks_fts` is queried and what a `rag_fts.db`-shaped DB is expected to look like.
- [file] `reasons/storage.py` — `_init_schema` (lines ~157–210) plus `save()` (lines ~250–295) contain the only FTS "migration" (tokenizer rebuild) and the drop/rebuild of `nodes_fts`; useful to rule out any hidden rename logic.
- [function] `reasons/api.py:__init__` (or wherever `PgApi`/`Storage` are constructed with a `sources_db` argument) — Confirms whether `rag_fts.db` and the reasons DB are opened as distinct files.
- [general] `rag-fts-producer` — Identify the external process/repo that populates `chunks`/`chunks_fts` in `rag_fts.db`; this is the owning service for that schema.
- [diff] `git log -S 'chunks_fts'` on `reasons/storage.py` and `reasons/ask.py` — Directly answers whether `chunks`/`chunks_fts` were ever renamed to/from `nodes`/`nodes_fts` in history.

## Beliefs

- `chunks-and-nodes-coexist` — The codebase operates two distinct SQLite stores: `nodes`/`nodes_fts` in the reasons DB and `chunks`/`chunks_fts` in a separate source-chunk DB (e.g. `rag_fts.db`), with no rename between them.
- `chunks-fts-is-external-content` — `chunks_fts` is declared as an external-content FTS5 table (`fts5(text, content=chunks, content_rowid=id)`) and is reindexed via `'rebuild'` (`tests/test_ask.py:365,367`), unlike `nodes_fts`.
- `nodes-fts-is-dropped-and-rebuilt` — `Storage.save` drops and recreates `nodes_fts` on every save (`reasons/storage.py:259,292`), so `nodes_fts` is a content-copying FTS index, not an external-content table.
- `storage-migration-is-tokenizer-only` — The only FTS index migration in `Storage._init_schema` (`reasons/storage.py:177–182`) rebuilds `nodes_fts` when the tokenizer differs; no migration renames or aliases `chunks`/`chunks_fts` to `nodes`/`nodes_fts`.
- `source-chunks-requires-sources-db-path` — `search_source_chunks` and the `ask`/CLI paths require an explicit `sources_db` path (e.g. `reasons/ask.py:389`, `reasons/cli.py:4024`), which is why the `chunks` schema is not in `reasons/storage.py`.
