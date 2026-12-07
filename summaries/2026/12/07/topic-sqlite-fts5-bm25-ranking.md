---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Learn the BM25 scoring formula, column weighting, and why FTS5 rank values are smaller-is-better.

# BM25, Column Weighting, and FTS5 `rank` Ordering

## What the code actually shows

Before the theory, let's be precise about what exists in this repo:

- **FTS5 tables are created with a virtual table schema** in `reasons/storage.py:22` and `reasons/storage.py:78`:
  - `CREATE VIRTUAL TABLE nodes_fts USING fts5(id, text, tokenize='porter unicode61')`
- **Test fixtures** create external-content tables, e.g. `tests/test_search_sources.py:23`:
  - `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`
- **One query orders by the built-in `rank` column**, in `reasons/api.py:3323`:
  - `"SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?"`
- **No explicit `bm25(...)` call and no weights argument** exists anywhere in the observations (`locate_bm25_usage` and `locate_column_weights` both returned zero matches).

So this codebase gets BM25 ranking **implicitly**, via SQLite's `rank` column, rather than by calling `bm25()` directly. That's the key fact to keep in mind — everything below explains what SQLite is doing under the hood when it evaluates `ORDER BY rank`.

## The BM25 formula

BM25 scores a document `D` against a query `Q` by summing a per-term contribution:

```
score(D, Q) = Σ_{q ∈ Q}  IDF(q)  ·  [ f(q,D) · (k₁ + 1) ] / [ f(q,D) + k₁ · (1 − b + b · |D| / avgdl) ]
```

Where:

| Symbol | Meaning | FTS5 default |
|--------|---------|--------------|
| `f(q,D)` | term frequency of `q` in `D` | — |
| `|D|` | length of document `D` in tokens | — |
| `avgdl` | average document length in the index | — |
| `IDF(q)` | inverse document frequency of `q` | `log((N − n + 0.5)/(n + 0.5) + 1)` (FTS5's variant) |
| `k₁` | term-frequency saturation | `1.2` |
| `b` | length normalisation strength | `0.75` |

Intuitions worth internalising:

1. **IDF** up-weights rare terms and down-weights common ones, so a document matching `retraction` scores higher than one matching `the`.
2. **`k₁`** saturates TF: a term appearing 100 times is not 10× better than one appearing 10 times. Contribution asymptotes at `k₁ + 1`.
3. **`b`** penalises long documents: hitting a query term in a short chunk is more informative than hitting it in a 50 KB blob, so long documents are divided down.
4. Because `b < 1`, length normalisation is *partial* — a long doc isn't punished linearly.

## Column weighting: `bm25(tbl, w₁, w₂, …)`

FTS5 exposes a scalar function `bm25(fts_table, weight_1, weight_2, …)` where each weight corresponds to one indexed column, in schema order. Each column's term-frequency contribution is multiplied by its weight **before** being summed:

```
score(D, Q) = Σ_{q ∈ Q}  IDF(q)  ·  Σ_c  w_c · TF_contrib(f(q, D_c))
```

Typical uses:

- **Zero out a metadata column**: for `nodes_fts(id, text)` (`reasons/storage.py:22,78`), the `id` column is tokenized as text. If you only want free-text hits to matter, call `bm25(nodes_fts, 0.0, 1.0)`.
- **Boost titles over bodies**: weight the title column 3× the body.
- **De-emphasise boilerplate**: down-weight a `filename` or `section` column that would otherwise piggyback on the text match.

**However — the current code does not do this.** Because `reasons/api.py:3323` uses `ORDER BY rank` (not `ORDER BY bm25(nodes_fts, …)`), every indexed column gets the **default weight of 1.0**. If you ever want to demote the `id` column in `nodes_fts`, you'd have to switch from `rank` to an explicit `bm25(nodes_fts, 0, 1)` call. There is no evidence in these observations of a deliberate weighting decision — the columns are weighted equally by omission.

## Why FTS5 `rank` values are smaller-is-better

This is the part that trips people up.

BM25 (as defined above) is a **relevance** score: higher is better. But SQLite's FTS5 `rank` column is documented as "a good default ranking function **negated** so that `ORDER BY rank` (ascending) returns the best matches first." Concretely:

```
rank = −bm25(...)
```

A very good match with BM25 `= 8.4` gets `rank ≈ −8.4`; a weak match with BM25 `= 0.3` gets `rank ≈ −0.3`. Since the default sort direction is `ASC`, SQLite sorts `-8.4` before `-0.3`, and the best match is on top. Hence: **for `rank`, smaller (more negative) is better**.

This design choice comes from SQLite's convention that
- `LIMIT` without `ORDER BY` should feel like "take the top N", and
- `ORDER BY rank` should look natural without needing `DESC`.

It also means you must **not** do `ORDER BY rank DESC` — that gives you the *worst* matches. The single call site at `reasons/api.py:3323` correctly uses bare `ORDER BY rank`, which defaults to `ASC`, which is the small-values-first behaviour.

If you ever migrate to an explicit `bm25()` call, the sign flips back: `ORDER BY bm25(nodes_fts) DESC` because `bm25()` returns a positive relevance score. Mixing the two conventions is a common bug source.

## Mapping back to this repo

| Observation | BM25 consequence |
|---|---|
| `reasons/storage.py:22`, `:78` — `fts5(id, text, tokenize='porter unicode61')` | Two indexed columns; `rank` gives them both weight 1.0. Porter stemming means `retraction`/`retract` match the same term for IDF/TF purposes. |
| `tests/test_search_sources.py:23` — `fts5(text, content=chunks, content_rowid=id)` | External-content table; only `text` is indexed. No column-weight question arises — there's only one column. |
| `reasons/api.py:3323` — `ORDER BY rank LIMIT ?` | Ascending sort on the negated BM25. Best matches first. |
| No `bm25(` matches | No column weights are applied anywhere. Ranking is whatever FTS5's default produces. |

## What's missing from these observations

To fully verify the story, you'd want to see:

1. The value of `FTS_TOKENIZE` at `reasons/storage.py:22` — the literal at line 78 says `porter unicode61`, but the constant should be confirmed.
2. `reasons/ask.py:search_source_chunks` — the observations only contain its **tests** (`tests/test_search_sources.py`), not the function itself. That function is almost certainly where `ORDER BY rank`-style ranking drives the `top_k` ordering that `test_top_k_limits` checks, and it may use `bm25()` even though the regex didn't catch it (e.g. if the call is constructed dynamically or spelled differently).
3. Whether `reasons/api.py` around line 3323 has a nearby `bm25(...)` or weight constant, or genuinely relies on plain `rank`.

## Topics to Explore

- [function] `reasons/api.py:3323` — The only visible `ORDER BY rank` call; confirm no adjacent `bm25()` call or weight tuple is passed and that `LIMIT` is fed from a caller-controlled `top_k`.
- [function] `reasons/ask.py:search_source_chunks` — The implementation behind the tests in `tests/test_search_sources.py`; verify which FTS columns it selects against and whether it uses `rank` or explicit `bm25()`.
- [file] `reasons/storage.py` — Where `FTS_TOKENIZE` and the `nodes_fts` schema live; check whether any column weights are documented or intended for the `(id, text)` pair.
- [general] `sqlite-fts5-bm25-sign-convention` — Verify against SQLite docs that the hidden `rank` column is `-bm25(...)` and that `ORDER BY rank` implies ascending; this is the invariant the call site depends on.
- [general] `porter-stemmer-idf-interaction` — Porter stemming (`tokenize='porter unicode61'`) collapses inflections into one term, changing IDF and TF; understand how that affects BM25 scores for `retraction`/`retract` queries.

## Beliefs

- `fts5-rank-is-negated-bm25` — SQLite's `rank` column for FTS5 virtual tables returns the negation of the BM25 score, so ascending `ORDER BY rank` places the strongest matches first.
- `api-sorts-rank-ascending-implicitly` — `reasons/api.py:3323` uses bare `ORDER BY rank LIMIT ?`, relying on the default `ASC` sort to yield smaller-is-better ranking.
- `no-bm25-weights-configured` — No `bm25(...)` invocation or weight tuple exists in the observed code, so `nodes_fts(id, text)` is ranked with equal column weight (1.0, 1.0).
- `nodes-fts-indexes-id-column` — The `nodes_fts` schema declared in `reasons/storage.py:22` and `:78` indexes both the `id` and `text` columns, meaning `id` token matches contribute to `rank` unless weighted down.
- `chunks-fts-is-external-content` — The test fixtures (`tests/test_search_sources.py:23`, and four sites in `tests/test_ask.py`) declare `chunks_fts` with `content=chunks, content_rowid=id`, so only the `text` column is indexed and only one weight is meaningful.
