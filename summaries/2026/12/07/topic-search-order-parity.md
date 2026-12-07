---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Compare `ts_rank` vs FTS5 `bm25()` on the same corpus to see whether top-20 selection is stable across backends.

# Comparing `ts_rank` vs FTS5 `bm25()` on the Same Corpus

## What the question asks

You want to check whether the *top-20 ranked results* from the two backends are stable — i.e., the same queries return substantially overlapping sets of node IDs regardless of which search engine ranked them. That requires three things:

1. A call site that ranks with `ts_rank` (Postgres).
2. A call site that ranks with FTS5's `bm25()` (SQLite).
3. A harness that runs both over an identical corpus and compares the ordered top-20 sets.

## What the codebase actually has

### `ts_rank` side — exists, but only once

- `reasons/pg.py:748` is the sole `ts_rank` usage:
  ```
  "ORDER BY ts_rank(to_tsvector('english', text), "
  ```
  It lives inside the `PgApi.search()` method (`reasons/pg.py:736`), whose signature is `search(self, query, visible_to=None, format="markdown", include_out=False)`. The ranking vector is built on the fly with `to_tsvector('english', text)`, backed by `idx_rms_nodes_fts` (`reasons/pg.py` `INDEXES`: `CREATE INDEX ... USING gin(to_tsvector('english', text))`). Tests exist for presence/absence of results (`tests/test_pg.py:283-296`, `TestSearch.test_search_by_text`, `..._by_id`, `..._no_results`) but none assert ranking order or top-20 composition.

### FTS5 side — exists, but **`bm25()` is never called**

- `find_bm25_usages` returns **0 matches**. No explicit `bm25()` invocation anywhere.
- SQLite's FTS5 uses `bm25()` **implicitly** as the default rank function when a query does `ORDER BY rank`, but no observation shows an `ORDER BY rank` clause. So today the FTS5 backends either:
  - return SQLite's internal order (which happens to be `bm25`-ranked for `MATCH`), or
  - don't guarantee any ranking at all.
- The FTS5 tables themselves:
  - Node search: `reasons/storage.py:22` and `:78` define `nodes_fts USING fts5(id, text, tokenize='porter unicode61')`.
  - Chunk search: `tests/test_search_sources.py:23` (and mirrors in `tests/test_ask.py:365,620,732,785`) use `fts5(text, content=chunks, content_rowid=id)` (contentless indexed tables).
- The search entry points are:
  - `reasons/api.py:3350` `_fts_search(query, db_path)` — "FTS5 full-text index with porter stemming and progressive relaxation."
  - `reasons/api.py:3166` `search(...)` — public API, falls back to substring matching (`_substring_search`, `:3386`) if FTS5 is absent.
  - `reasons/ask.py:219` `search_source_chunks(...)` — ranks chunks from `rag_fts.db`.
  - `reasons/api.py:3396` `_or_search` and `:3412` `_merge_ranked` — merge ranked lists across OR/relaxed queries.

### There is no shared corpus, and no stability test

- The two test suites build **different databases**:
  - `tests/test_search_sources.py:_create_fts_db` inserts 3 hand-written chunks (`'Retraction cascades...'`, `'Nodes are justified by SL...'`, `'The belief network can be exported...'`).
  - `tests/test_pg.py` uses a `pg_api` fixture against `rms_nodes` — a separate, differently-populated schema.
- Existing assertions never compare rankings across backends. `test_top_k_limits` (`tests/test_search_sources.py`) only asserts `len(results) <= 1`; `test_basic_search` checks `results[0]["filename"] == "architecture.md"` — a property that holds even if the top-20 tail is completely different from Postgres.

**Conclusion:** the comparison you describe is *not implemented*. Neither backend is exercised against the other on a shared corpus, and `bm25()` is not even invoked explicitly.

## Why the comparison is not trivial even once wired up

Even if you point both backends at the same documents, the two rankers are not equivalent functions:

| Aspect | Postgres `ts_rank` | FTS5 `bm25()` |
|---|---|---|
| Statistic | Term-frequency weighting of the query vs `tsvector`, with optional per-position weights (`A`,`B`,`C`,`D`). **No IDF.** | Okapi BM25: term frequency, inverse document frequency, document-length normalization (`k1`, `b`). |
| Stemmer | `'english'` Snowball dictionary | `'porter unicode61'` in `storage.py:22/78`; **default** tokenizer for the chunks tables in tests. |
| Stop words | English stop-word list applied | Not removed by default in `porter unicode61` unless configured |
| Score range | Not normalized; ordering-only. | Also ordering-only, different magnitude. |
| Tie-breaking | Arbitrary unless a second `ORDER BY` column is added. | Arbitrary unless `ORDER BY rank, id` is used. |

So a fair "top-20 stability" test has to compare **ordering / set overlap**, not score values. Note also that `_fts_search` at `reasons/api.py:3351` performs **progressive relaxation** — if the strict AND-query returns too few rows, it retries with looser queries and `_merge_ranked` (`:3412`) fuses the lists. That makes the SQLite top-20 depend on fallback thresholds that have no analogue on the Postgres side, which is a real source of instability you should measure explicitly.

## What a stable-top-20 harness would need

1. **One canonical corpus.** Take `rms_nodes` rows (or `nodes` rows) and insert the *same text into the same order* into an FTS5 table with the *same tokenizer* the production path uses (`porter unicode61`, `reasons/storage.py:78`) — otherwise you're comparing stemmers, not rankers.
2. **A corpus with enough documents** (≥ 20) so "top-20" is not degenerate; the three-row fixture in `tests/test_search_sources.py` cannot reveal tail instability.
3. **Explicit `bm25()` invocation** on the SQLite side, e.g. `SELECT rowid FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY bm25(nodes_fts) LIMIT 20`, so you're measuring `bm25` specifically, not default `rank`.
4. **Explicit `ORDER BY ts_rank(...) DESC LIMIT 20`** on the Postgres side, matching `reasons/pg.py:748`.
5. **Metrics**: Jaccard overlap of the two top-20 sets, Kendall tau / Spearman rho of the common items, and a per-query report of items in only one list. A reasonable stability threshold (e.g., Jaccard ≥ 0.8) should be codified as a test.
6. **Query set**: include single common terms, single rare terms (where IDF vs no-IDF will diverge most), multi-term AND, multi-term OR (to exercise `_or_search`/`_merge_ranked`), and phrases.

## Topics to Explore

- [function] `reasons/pg.py:search` — The only `ts_rank` call site; confirm the `WHERE` clause (`@@ to_tsquery(...)`) and whether the returned rows are limited to 20 before or after ranking.
- [function] `reasons/api.py:_fts_search` — Implements porter-stemming progressive relaxation; every top-N result passes through this, so any cross-backend comparison must replicate its fallback stages or it will measure the wrong thing.
- [function] `reasons/api.py:_merge_ranked` — Determines how relaxed FTS5 result lists are fused; this is what makes the SQLite top-20 order not purely `bm25` order.
- [file] `tests/test_search_sources.py` — The closest existing harness (`_create_fts_db` + `TestSearchSourceChunks`) — a good template to extend into a shared-corpus, cross-backend test.
- [general] `tokenizer-compatibility` — `'english'` (Postgres) vs `'porter unicode61'` (SQLite) vs the default tokenizer used in chunk tests; without alignment, ranking differences are stemmer artifacts.

## Beliefs

- `pg-search-uses-ts-rank-with-english-dict` — The only Postgres ranking path is `ORDER BY ts_rank(to_tsvector('english', text), ...)` at `reasons/pg.py:748`.
- `fts5-bm25-not-explicitly-invoked` — There are zero `bm25` references in the codebase; FTS5 ranking relies on the implicit default and/or the order produced by `_fts_search`.
- `fts5-node-index-uses-porter-unicode61` — `nodes_fts` is created with `tokenize='porter unicode61'` at `reasons/storage.py:22` and `:78`, and migrated/rebuilt if a different tokenizer is detected in `_init_schema`.
- `no-cross-backend-ranking-test-exists` — `tests/test_search_sources.py` and `tests/test_pg.py:TestSearch` use disjoint fixtures and neither asserts top-K composition across backends.
- `fts-search-applies-progressive-relaxation` — `_fts_search` (`reasons/api.py:3351`) loosens the query across stages and merges via `_merge_ranked` (`:3412`), so the SQLite "top-20" is not equivalent to a plain `bm25` top-20.
