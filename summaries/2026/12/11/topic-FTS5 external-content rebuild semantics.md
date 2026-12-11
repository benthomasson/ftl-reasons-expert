---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Compare `nodes_fts` drop/create with the `INSERT INTO ... VALUES('rebuild')` pattern used for external-content tables in `tests/test_ask.py`.

`nodes_fts` and the `chunks_fts` fixtures in `tests/test_ask.py` use two different FTS5 maintenance patterns because they are different kinds of FTS5 tables.

### `nodes_fts`: standalone/content-storing FTS5 table

`nodes_fts` is created as a normal FTS5 table that stores its own copy of the indexed text:

- `reasons/storage.py:22` — `FTS_CREATE = f"CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='{FTS_TOKENIZE}')"`
- `reasons/storage.py:78` — `CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts USING fts5(id, text, tokenize='porter unicode61');`

There is no `content=nodes` or `content_rowid=...` on this table. That means FTS5 does not know that `nodes` is the backing source table. Consequently, a full rebuild cannot be expressed as the FTS5 external-content special command. The code rebuilds manually:

- `reasons/storage.py:177` — inspect existing `nodes_fts` SQL via `sqlite_master`
- `reasons/storage.py:180` — `DROP TABLE nodes_fts`
- `reasons/storage.py:182` — `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes`

This is ordinary `INSERT ... SELECT` into the real FTS5 columns, not the special FTS5 `rebuild` command. The same drop/create/reinsert pattern appears in `tests/test_api.py:355-358`.

Incremental writes are also explicit:

- `reasons/storage.py:292` — `INSERT INTO nodes_fts (id, text) VALUES (?, ?)`

So `nodes_fts` is maintained as a first-class FTS5 table whose contents must be synchronized manually from `nodes`.

### `chunks_fts` in `tests/test_ask.py`: external-content FTS5 table

The `chunks_fts` fixtures use FTS5 external-content mode:

- `tests/test_ask.py:365` — `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`
- `tests/test_ask.py:367` — `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`

The same pattern repeats at `tests/test_ask.py:622`, `734`, and `787`. Here FTS5 is told that the real content lives in `chunks`, with `chunks.id` as the rowid. After rows are inserted into `chunks`, the test asks FTS5 to rebuild its index from that backing table.

That `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` is the FTS5 special command column pattern. It is not inserting a normal row; it is invoking FTS5’s rebuild operation. It preserves the virtual table definition and avoids a drop/create/reinsert cycle.

### Comparison

| Aspect | `nodes_fts` | `chunks_fts` in `tests/test_ask.py` |
|---|---|---|
| FTS5 type | Standalone FTS5 table storing `id, text` | External-content FTS5 table over `chunks` |
| Source awareness | FTS5 does not know about `nodes` | FTS5 knows `content=chunks`, `content_rowid=id` |
| Full rebuild | `DROP TABLE` + `CREATE VIRTUAL TABLE` + `INSERT ... SELECT` | `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` |
| Schema/tokenizer changes | Drop/recreate can change tokenizer/schema | Rebuild preserves existing schema |
| Incremental sync | Explicit `INSERT INTO nodes_fts (id, text) VALUES (?, ?)` at `reasons/storage.py:292` | Typically driven by external-content sync/triggers or fixture rebuild |
| Invasiveness | More invasive: virtual table is dropped | Less invasive: index is rebuilt in place |

The key distinction is that `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes` inserts real column data into a standalone FTS table, while `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` invokes FTS5’s special external-content rebuild command. The observations do not show the enclosing function names or the exact condition around `reasons/storage.py:177-180`, but the statements clearly show a manual drop/recreate/reinsert strategy for `nodes_fts`.

## Topics to Explore

- [file] `reasons/storage.py` — Contains `FTS_CREATE`, the `nodes_fts` schema check/drop path around line 177, and incremental inserts at line 292.
- [file] `tests/test_ask.py` — Shows the external-content `chunks_fts` fixture and repeated `VALUES('rebuild')` calls at lines 365-367, 620-622, 732-734, and 785-787.
- [file] `tests/test_api.py` — Mirrors the `nodes_fts` drop/create/reinsert pattern at lines 355-358.
- [general] `fts5-external-content` — FTS5 `content=`, `content_rowid=`, and the special `rebuild` command semantics.
- [general] `fts-tokenizer-migration` — Why a tokenizer/schema change may require dropping and recreating the FTS table rather than using `rebuild`.

## Beliefs

- `nodes-fts-is-not-external-content` — `nodes_fts` is created as `fts5(id, text, tokenize=...)` without `content=` or `content_rowid=`, so it stores its own text instead of pointing at `nodes`.
- `nodes-fts-rebuild-requires-manual-drop-recreate-reinsert` — A full `nodes_fts` rebuild in `reasons/storage.py` drops the virtual table and repopulates it with `INSERT INTO nodes_fts (id, text) SELECT id, text FROM nodes`.
- `chunks-fts-is-external-content` — The test fixtures create `chunks_fts` with `content=chunks` and `content_rowid=id`, making it an external-content FTS5 table.
- `chunks-fts-rebuild-uses-fts5-special-command` — Tests repopulate `chunks_fts` using `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`, not by dropping and recreating the table.
- `nodes-fts-incremental-sync-inserts-rows-directly` — `reasons/storage.py:292` writes individual rows to `nodes_fts` with `INSERT INTO nodes_fts (id, text) VALUES (?, ?)`.
