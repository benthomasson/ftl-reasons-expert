---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Understand whether `LIMIT` selects the top-N candidates before the final Python sort and whether any later pagination or slicing depends on result order.

## Explanation

Short answer: for the SQL-backed path in `reasons/pg.py`, `LIMIT` is applied in SQL before any later Python sort. It selects candidates according to the SQL `ORDER BY`, which in the generic query is `ORDER BY n.id` — not according to a final Python ranking. Any later Python `sorted()` can only reorder the already-truncated candidate set. Separately, several API paths use positional Python slices for `offset`/`limit`, so pagination depends on whatever order the list has at the moment of slicing.

### SQL `LIMIT` before final Python sort

The clearest evidence is the generic query in `reasons/pg.py` around the function starting at line 1170:

- `reasons/pg.py:1170` — function accepts `limit=None, offset=0`
- `reasons/pg.py:1234` — builds `FROM rms_nodes n WHERE {where} ORDER BY n.id`
- `reasons/pg.py:1237-1239` — appends `LIMIT %s OFFSET %s`

So the database chooses the first `limit` rows after `OFFSET`, ordered by `n.id`. If a caller later sorts those rows by relevance, score, recency, or any other Python key, the sort only reorders the candidate set that `LIMIT` already chose. It cannot recover the true top-N by the final Python ordering.

Similar ordered-limit behavior appears in:

- `reasons/pg.py:1811` — `ORDER BY id DESC LIMIT %s`, so top-N by descending id
- `reasons/ask.py:243-244` — `ORDER BY chunks_fts.rank LIMIT ?`, so limit follows FTS rank
- `reasons/pg.py:748-750` — `ORDER BY ts_rank(...) ... LIMIT 20`, so limit follows FTS rank

There is also an unordered case:

- `reasons/pg.py:756` — `FROM rms_nodes WHERE domain_id = %s AND id ILIKE %s LIMIT 20` has no `ORDER BY`. If callers expect deterministic top-N or pagination, that query is order-unstable.

By contrast, `reasons/pg.py:1323-1336` (`topics`) sorts in Python first and then slices:

- `ranked = sorted(word_counts, key=lambda w: (-word_counts[w], w))[:limit]`

That path applies the limit after the final Python ranking.

### Pagination and slicing are order-dependent

The API layer uses positional Python slicing in several places:

- `reasons/api.py:852-855` — applies `nodes = nodes[offset:]` and then `nodes = nodes[:limit]`
- `reasons/api.py:3264-3267` — applies `matched_ids = matched_ids[offset:]` and then `matched_ids = matched_ids[:limit]`
- `reasons/api.py:3693` — applies `nodes = nodes[offset:offset + limit]`

Because these are list slices, they depend entirely on the current list order. If the slice happens before the final sort, pages are cut from pre-sort order. If it happens after the final sort, pages are cut from the final sorted order. The observations show the slicing, but they do not show the full surrounding function bodies, so the exact sort-vs-slice ordering must be verified in those functions.

There is also a possible double-pagination issue worth checking: `reasons/api.py:3612` passes `limit=limit, offset=offset` into a lower-level call, and `reasons/api.py:3693` slices `nodes[offset:offset + limit]` again. If those lines are in the same flow, `offset`/`limit` may be applied twice.

### Missing evidence

For `search_sources` specifically, the observations do not include a definition. `locate_search_sources_definition` found `count: 0`, and only callers/uses appear in `reasons/cli.py` and `reasons/mcp_server.py`. So if the question is about `search_sources` exactly, the data is insufficient until the actual implementation is located.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the full function around lines 1170–1239 to confirm whether callers re-sort after SQL `LIMIT/OFFSET`.
- [file] `reasons/api.py` — Check functions containing lines 786–855, 3172–3267, and 3578–3693 to determine whether Python slicing happens before or after final sort.
- [function] `reasons/pg.py:topics` — Confirms the alternative pattern: Python sort first, then `[:limit]`.
- [general] `search-sources-implementation` — The observations did not locate `search_sources`; find its real definition to verify its limit behavior.
- [function] `reasons/pg.py:search` — If this is the function around line 1170, verify the exact callers and whether they rely on id-order pagination.

## Beliefs

- `pg-limit-applied-after-id-order` — `reasons/pg.py` appends `LIMIT %s OFFSET %s` after `ORDER BY n.id`, so the generic SQL path selects candidates by id order before any later Python sort.
- `api-limit-offset-use-positional-slicing` — `reasons/api.py` applies offset/limit with list slices such as `nodes[offset:]`, `nodes[:limit]`, and `nodes[offset:offset + limit]`, making pagination order-dependent.
- `topics-limit-follows-python-sort` — `reasons/pg.py:topics` sorts `word_counts` and then slices `[:limit]`, so its limit is applied after ranking.
- `search-sources-definition-missing` — The observations contain no definition of `search_sources`, only callers in `reasons/mcp_server.py` and `reasons/cli.py`.
- `ordered-fts-limit-follows-rank` — `reasons/ask.py` and the ranked FTS query in `reasons/pg.py` apply `LIMIT` after `ORDER BY` rank, so their candidate selection is relevance-ordered.
