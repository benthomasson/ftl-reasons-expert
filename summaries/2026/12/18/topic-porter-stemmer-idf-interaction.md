---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Porter stemming (`tokenize='porter unicode61'`) collapses inflections into one term, changing IDF and TF; understand how that affects BM25 scores for `retraction`/`retract` queries.

## How Porter stemming changes the `retraction` / `retract` search behavior

`reasons/storage.py:21` defines the production tokenizer as:

```python
FTS_TOKENIZE = "porter unicode61"
```

and `reasons/storage.py:22` / `reasons/storage.py:78` create `nodes_fts` with that tokenizer:

```sql
CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='porter unicode61')
```

So both the `id` and `text` columns are tokenized by `unicode61` and then Porter-stemmed. For this query family, Porter collapses the inflectional forms into one index term, roughly:

- `retraction` → `retract`
- `retracted` → `retract`
- `retracting` → `retract`
- `retractions` → `retract`
- `retract` → `retract`

This has two direct effects on BM25.

### 1. TF is aggregated across inflections

BM25 uses term frequency per document. Without stemming, a document containing `retraction` once has TF=1 for the exact term `retraction`, and a document containing `retracted retraction` has TF=1 for `retraction` but TF=1 for `retracted` separately.

With Porter stemming, all occurrences are postings for the same term `retract`. So a document containing:

```text
retraction ... retracted ... retract
```

can have TF=3 for the stemmed term `retract`.

This can boost documents that mention the concept in multiple surface forms. However, BM25 term-frequency saturation means three occurrences do not score three times as high as one occurrence; the increase is sublinear. The ranking impact is therefore strongest among documents that already match the stem, especially when one document uses several variants and another uses only one.

### 2. IDF is computed from the stemmed document frequency

BM25 IDF depends on document frequency: how many rows/documents contain the term. Porter stemming changes DF from “documents containing the exact surface form `retraction`” to “documents containing any Porter-equivalent form of `retract`.”

That DF is normally larger than the DF of a single exact inflection. Since IDF decreases as DF grows, the stemmed term `retract` generally has lower IDF than a rare exact term like `retraction` would have in a non-stemmed index.

Practical consequence:

- A query for `retraction` and a query for `retract` should resolve to the same stemmed FTS term under this tokenizer.
- Both queries see the same candidate documents, the same DF, and therefore the same IDF.
- For a single-term query, the two spellings should produce effectively the same BM25 ranking. The rarity advantage of the exact word `retraction` is lost.
- Ranking among matches is driven more by TF saturation, document length normalization, and any column weights, rather than by whether the document used `retraction` or `retract`.

### Important detail: `id` is indexed too

`nodes_fts` is declared as `fts5(id, text, ...)`. Neither column is marked `UNINDEXED`, so the tokenizer and Porter stemmer apply to both. If the BM25 call does not assign the `id` column a zero or low weight, occurrences of `retract`/`retraction` in node IDs also contribute to TF and DF. The actual BM25 invocation is not present in the observations: `locate_bm25_usage` returned zero matches, so the exact `bm25(nodes_fts, ...)` SQL and any column weights cannot be verified here.

The comments at `reasons/storage.py:17-20` also note that the tokenizer splits hyphenated and underscored words, and that `api._fts_search` queries such a word as a phrase of its parts. That logic likely matters for IDs like `retract-001`, but the `_fts_search` implementation itself is not included in the observations.

### Caveats from the observations

- The actual BM25 query implementation is missing. The storage comment references `api._fts_search`, but no `bm25` usage appears in the gathered matches.
- `tests/test_search_sources.py` creates a separate `chunks_fts` table without specifying `porter unicode61`, so those tests do not exercise the production Porter behavior.
- `tests/test_api.py:357` uses `tokenize="porter unicode61 tokenchars '-_'"`, which differs from production `FTS_TOKENIZE = "porter unicode61"` because it treats hyphen and underscore as token characters.
- `Storage._init_schema` at `reasons/storage.py:179` drops and rebuilds `nodes_fts` when an existing table’s SQL does not contain `tokenize='porter unicode61'`, confirming that the Porter configuration is treated as an index-format invariant.

## Topics to Explore

- [function] `reasons/api.py:_fts_search` — Find the actual MATCH/BM25 query, including whether `bm25(nodes_fts, ...)` passes column weights and how phrases are constructed.
- [file] `reasons/storage.py` — Review `FTS_TOKENIZE`, `FTS_CREATE`, the migration at line 179, and the `save()` path that drops/recreates `nodes_fts`.
- [general] `sqlite-fts5-porter-bm25` — Experiment directly in SQLite with `retraction`, `retracted`, and `retract` to observe aggregated TF/DF and BM25 ranking changes.
- [function] `reasons/ask.py:search_source_chunks` — Compare the separate source-chunk search path; its tests use an FTS table without the production Porter tokenizer.
- [file] `tests/test_api.py` — Inspect the custom `tokenchars '-_'` test setup around line 357 and verify it does not mask production tokenizer differences.

## Beliefs

- `nodes-fts-uses-porter-unicode61` — The production `nodes_fts` table is created with `tokenize='porter unicode61'` via `FTS_TOKENIZE` in `reasons/storage.py:21-22` and `:78`.
- `nodes-fts-indexes-id-and-text` — `nodes_fts` contains indexed `id` and `text` columns, so Porter stemming applies to both unless BM25 column weights suppress `id`.
- `porter-collapses-retraction-and-retract` — Porter stemming maps `retraction`, `retracted`, `retracting`, and `retract` to the same stem term, causing FTS5 to aggregate their TF and DF.
- `fts-tokenizer-change-rebuilds-index` — `Storage._init_schema` drops and rebuilds `nodes_fts` when the existing table SQL lacks `tokenize='porter unicode61'` (`reasons/storage.py:179`).
- `bm25-call-not-shown` — The gathered observations contain no `bm25` match or `_fts_search` implementation, so the exact BM25 SQL and column weights are not established from the provided code.
