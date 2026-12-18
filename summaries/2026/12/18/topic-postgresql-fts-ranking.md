---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: How `ts_rank` with `plainto_tsquery('english', …)` treats stop-words and ties, since the ordering is the only determinism in the non-empty branch.

## How `ts_rank` + `plainto_tsquery('english', …)` treats stop-words and ties

The relevant SQL fragments are in `reasons/pg.py`:

- `reasons/pg.py:740` — comment: `plainto_tsquery handles arbitrary user input safely`
- `reasons/pg.py:746` — matching predicate: `to_tsvector('english', text) @@ plainto_tsquery('english', %s)`
- `reasons/pg.py:748-749` — ordering: `ORDER BY ts_rank(to_tsvector('english', text), plainto_tsquery('english', %s)) DESC`

### Stop-words

Both sides use the `english` text-search configuration. `plainto_tsquery('english', input)` tokenizes the input, lowercases it, removes English stop-words, stems remaining words, and combines remaining lexemes with AND semantics. `to_tsvector('english', text)` applies the same configuration to the document text.

So in this query:

- Stop-words are removed from both the query and the document vector.
- Stop-words therefore do not help a row match and do not contribute to `ts_rank`.
- If the input is something like `"the cat"`, the effective query is `'cat'`; `"the"` is ignored.
- If the input contains only stop-words, `plainto_tsquery` returns an empty `tsquery`. Under the observed `@@` predicate, an empty query matches no rows. If the caller’s “non-empty branch” is based on raw non-empty input, it can still return zero rows; the observations do not show the branch logic.
- The only stop-word-named reference at `reasons/pg.py:941` is a docstring for a different all-terms substring search, not this `ts_rank` query.

### Ties

`ts_rank` is deterministic for a given `tsvector` and `tsquery`, but its score is not unique. With the two-argument form used at `reasons/pg.py:748-749`, it uses default weights and normalization, and many different rows can receive the same rank score—for example, documents with the same frequency of the same non-stop query lexemes. Stop-words do not break ties because they are absent from both the vector and the query.

The observed `ORDER BY` is only:

```sql
ORDER BY ts_rank(to_tsvector('english', text),
                 plainto_tsquery('english', %s)) DESC
```

No secondary key such as `id` or `created_at` appears in the observed fragment. Therefore rows with equal `ts_rank` have no specified order; PostgreSQL may return them in any order depending on plan, physical row order, parallelism, etc. If a `LIMIT` is applied elsewhere, ties can even affect which rows are returned. For deterministic tie-breaking, append a unique secondary key, e.g. `ORDER BY ts_rank(...) DESC, id ASC`.

Caveat: the observations only contain matching lines and the first 500 lines of `reasons/pg.py`; they do not include the full function body around lines 740–750. If a later string literal appends another `ORDER BY` term, the tie conclusion changes. Assuming lines 748–749 are complete, there is no tie-breaker.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the full SQL builder around lines 740–750 to confirm whether any secondary `ORDER BY` term or `LIMIT` is appended.
- [general] `postgresql-english-stopwords` — Verify the exact English stop-word list and stemming behavior used by `plainto_tsquery('english', …)`.
- [general] `postgresql-ts-rank-scoring` — Understand `ts_rank` frequency/weight scoring and when equal ranks occur.
- [general] `deterministic-search-pagination` — Choose a tie-breaker strategy (`id`, `created_at`, or composite) for stable search results.

## Beliefs

- `plainto-tsquery-english-removes-stopwords` — `plainto_tsquery('english', %s)` applies the English text-search configuration, which removes stop words and stems remaining lexemes.
- `ts-vector-english-removes-stopwords` — `to_tsvector('english', text)` uses the same English configuration, so document stop words are not indexed or ranked.
- `stopword-only-query-matches-no-rows` — A `plainto_tsquery('english', …)` call with only stop words produces an empty tsquery, which matches no rows under the observed `@@` predicate.
- `ts-rank-score-is-not-unique` — `ts_rank` can return equal scores for different rows, so rank alone does not define a total order.
- `ts-rank-order-without-tiebreaker-is-unstable` — The observed `ORDER BY ts_rank(...) DESC` has no visible secondary key, so equal-rank rows have unspecified order.
