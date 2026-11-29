---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Understand how `ORDER BY rank` maps to `bm25()` and why results are returned best-first.

## How `ORDER BY rank` maps to `bm25()`

`bm25()` does not appear literally in the source: `find_bm25_usage` returns zero matches. The connection is implicit in SQLite FTS5.

In FTS5, every virtual table has a hidden `rank` column. When you query an FTS5 table with `MATCH`, SQLite computes that column using the table’s ranking function. With the default FTS5 configuration, that ranking function is `bm25()`. So:

```sql
ORDER BY rank
```

is effectively:

```sql
ORDER BY bm25(nodes_fts)
```

assuming no custom rank configuration was applied when the FTS5 table was created.

### Where this happens in the codebase

The `nodes_fts` table is declared in `reasons/storage.py` in the `SCHEMA` constant:

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts
USING fts5(id, text, tokenize="porter unicode61 tokenchars '-_'");
```

`Storage.save()` also drops and recreates `nodes_fts` with the same FTS5 definition. Because no custom ranking function is configured, its `rank` column uses default BM25 ranking.

The two observed query sites are:

- `reasons/api.py:3244`:
  ```sql
  SELECT id FROM nodes_fts
  WHERE nodes_fts MATCH ?
  ORDER BY rank
  LIMIT ?
  ```

- `reasons/ask.py:243`, inside `search_source_chunks`:
  ```sql
  ORDER BY chunks_fts.rank
  ```

The second form uses a table-qualified hidden column, `chunks_fts.rank`, because the query joins `chunks_fts` to `chunks`. It is the same FTS5 rank column; qualification just disambiguates it in the joined query.

### Why this returns best-first

SQLite’s `ORDER BY` defaults to ascending order. FTS5’s `bm25()` is implemented so that better matches receive numerically smaller values—its output is effectively a negative relevance score. Therefore:

```sql
ORDER BY rank        -- ascending
```

returns the smallest BM25 values first, which are the best matches. Combined with `LIMIT ?`, the query returns the top-k most relevant rows.

If someone wrote `ORDER BY rank DESC`, they would get the worst matches first, which is usually the opposite of what is intended.

### Important caveat from the observations

The observations show the `nodes_fts` schema in `reasons/storage.py`, but they do not show where `chunks_fts` is created. Since `reasons/ask.py:243` relies on `chunks_fts.rank`, the `chunks_fts` table must also be an FTS5 table with default ranking behavior, but that schema is not present in the gathered snippets. This should be verified in the migrations or source-chunk indexing code.

## Topics to Explore

- [file] `reasons/storage.py` — Defines `nodes_fts` as an FTS5 virtual table and recreates it during `Storage.save()`; this schema determines that `rank` uses default BM25.
- [function] `reasons/ask.py:search_source_chunks` — Builds the FTS query and uses `chunks_fts.rank` with `LIMIT top_k` to return best-first source chunks.
- [file] `reasons/api.py` — Contains the `nodes_fts` search at line 3244; explore the surrounding function to see how ranked node IDs are consumed.
- [general] `sqlite-fts5-bm25-ranking` — Learn the BM25 scoring formula, column weighting, and why FTS5 rank values are smaller-is-better.
- [general] `chunks-fts-schema` — The observations do not include the `chunks_fts` creation SQL; finding it confirms whether it also relies on default FTS5 ranking.

## Beliefs

- `fts5-rank-maps-to-bm25` — In SQLite FTS5, the hidden `rank` column is populated by the default `bm25()` ranking function.
- `order-by-rank-returns-best-first` — Because SQLite sorts ascending by default and FTS5 BM25 values are smaller for better matches, `ORDER BY rank` returns best matches first.
- `nodes-fts-uses-default-fts5-ranking` — `reasons/storage.py` creates `nodes_fts` as an FTS5 table without an explicit custom ranking configuration.
- `api-node-search-uses-ranked-limit` — `reasons/api.py:3244` selects node IDs via `MATCH`, `ORDER BY rank`, and `LIMIT`, returning the top-k BM25-ranked IDs.
- `ask-source-search-uses-qualified-rank` — `reasons/ask.py:search_source_chunks` orders joined FTS results by `chunks_fts.rank`, which is the same hidden BM25 rank column qualified by table name.
