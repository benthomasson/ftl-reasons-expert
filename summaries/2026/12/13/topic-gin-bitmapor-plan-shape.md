---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: How PostgreSQL builds `BitmapOr` over two GIN indexes and what `BUFFERS` output confirms both were read

# How PostgreSQL builds `BitmapOr` over two GIN indexes — and what `BUFFERS` confirms

## What the observations actually contain (and don't)

The excerpt from `reasons/pg.py` (lines 1–500 of 3738) defines the schema and the indexes the planner has to work with:

- `INDEXES` constant in `reasons/pg.py` declares three GIN indexes:
  - `idx_rms_nodes_fts ON rms_nodes USING gin(to_tsvector('english', text))`
  - `idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents)`
  - `idx_rms_justifications_outlist ON rms_justifications USING gin(outlist)`
  - `init_db` (same file) runs `SCHEMA` and `INDEXES` in a single commit, so every fresh database gets all three GIN indexes.
- `tests/test_pg.py::TestSearch` exercises `pg_api.search("...")` (`test_search_by_text`, `test_search_by_id`, etc.), so a `PgApi.search` method exists.
- **No** occurrence of `EXPLAIN`, `ANALYZE`, `BUFFERS`, `BitmapOr`, or `BitmapAnd` appears in the observed code. The two "matches" returned by `search_bitmap_gin_buffers_references` are false positives — `--origin` argument definitions in `reasons/cli.py` at lines **3941** and **4355**, which are CLI provenance filters, not SQL planner output.
- **No** captured `EXPLAIN (ANALYZE, BUFFERS)` output appears anywhere in the observations.

So the observations are **insufficient to verify that any query in this codebase actually produces a `BitmapOr` over two GIN indexes**, and **there is no `BUFFERS` output available to inspect**. The `PgApi.search` body is not among the 500 lines returned (it lives past line 500 of `reasons/pg.py`), so the query shape cannot be checked from these observations. What follows is (a) how PostgreSQL *would* plan such a query given the observed schema, and (b) how `BUFFERS` output would confirm both GIN indexes were read — but this is inference, not a citation of a plan the codebase produced.

## How PostgreSQL *would* plan `BitmapOr` over two GIN indexes here

Given the schema, the natural candidate is a query against `rms_justifications` of the shape:

```sql
SELECT * FROM rms_justifications
WHERE antecedents @> '["a"]'::jsonb
   OR outlist     @> '["b"]'::jsonb;
```

Because the predicate is `OR` across two *different* indexed columns, the planner cannot use a single index scan. It instead uses **bitmap semantics** — which is especially natural for GIN, because a multi-key GIN scan *already* returns a TID bitmap rather than an ordered TID stream:

1. **`Bitmap Index Scan on idx_rms_justifications_antecedents`** — walks the `antecedents` GIN index, collecting matching heap TIDs into an in-memory bitmap.
2. **`Bitmap Index Scan on idx_rms_justifications_outlist`** — same for `outlist`.
3. **`BitmapOr`** — parent node that unions the two child bitmaps (in memory only; no pages touched here). Its only possible cost note is "Rows Removed by Index Recheck" if any index loses exactness.
4. **`Bitmap Heap Scan on rms_justifications`** — walks the combined TID bitmap, reads matching heap pages **in physical block order**, re-checks the original predicate (recheck), and outputs rows.

Two structural facts matter for the reader:

- `BitmapOr` never has its own page touches — the buffer accounting lives in its children (the two `Bitmap Index Scan` nodes) and in the parent `Bitmap Heap Scan`.
- GIN index scans are *always* bitmap scans in PostgreSQL; the planner will never put a plain `Index Scan` under `BitmapOr`. So the plan shape `BitmapOr → two GIN Bitmap Index Scans → Bitmap Heap Scan` is deterministic for an `OR` across two GIN-indexable predicates.

## What `EXPLAIN (ANALYZE, BUFFERS)` would show — and how to confirm both indexes were read

A typical output (illustrative shape, not captured from this repo) looks like:

```
Bitmap Heap Scan on rms_justifications  (cost=... rows=... width=...)
                                     (actual time=... rows=... loops=1)
  Recheck Cond: ((antecedents @> '["a"]'::jsonb) OR (outlist @> '["b"]'::jsonb))
  Rows Removed by Index Recheck: 0
  Heap Blocks: exact=...
  Buffers: shared hit=... read=...
  ->  BitmapOr  (cost=... rows=... width=...)
                 (actual time=... rows=... loops=1)
        ->  Bitmap Index Scan on idx_rms_justifications_antecedents
                                     (cost=... rows=... width=...)
                                     (actual time=... rows=... loops=1)
              Index Cond: (antecedents @> '["a"]'::jsonb)
              Buffers: shared hit=N1 read=...
        ->  Bitmap Index Scan on idx_rms_justifications_outlist
                                     (cost=... rows=... width=...)
                                     (actual time=... rows=... loops=1)
              Index Cond: (outlist @> '["b"]'::jsonb)
              Buffers: shared hit=N2 read=...
```

How to read `BUFFERS` to confirm **both** indexes were read:

- **Each child `Bitmap Index Scan` reports its own `Buffers:` line.** If `antecedents` contributed, the first child has a non-zero buffer count (`shared hit` + `shared read`); if the second index was used, the second child also has a non-zero count.
- **A `Buffers: shared hit=0 read=0` on one child means that index contributed nothing** — usually because the planner pruned it, or because the predicate had no matches, or because the query was parameterised so the second branch never executed.
- **`BitmapOr` itself has no `Buffers:` line** for reads of its own (it operates on in-memory bitmap structures); its `Rows Removed by Index Recheck` is the tell for lossy-bits issues, not for which indexes were visited.
- **`Bitmap Heap Scan`'s `Buffers:` line is the heap I/O only** — it tells you how many heap pages the bitmap-fetched TIDs caused, not how many GIN pages were read.
- **`loops=` on each child must be `1`.** Under a `BitmapOr` this is almost always the case; a `loops > 1` there would indicate the scan was inside a nested loop, not the flat bitmap shape being described.

The three-column pattern that confirms "both indexes were read" is therefore: **two sibling `Bitmap Index Scan` nodes, each with a positive `Buffers` count under its own `Index Cond`, under a shared `BitmapOr` under a single `Bitmap Heap Scan`.**

## What's missing in the codebase to actually verify this

To turn the above from a general PostgreSQL explanation into a verified claim about *this* repository, the following would need to be observed — none of which is present:

- The body of `PgApi.search` in `reasons/pg.py` (past line 500), to see whether it actually issues an `OR` predicate that touches two GIN-indexable columns, e.g. `antecedents @> … OR outlist @> …`.
- Any call site invoking `EXPLAIN (ANALYZE, BUFFERS) …` — neither `reasons/pg.py` nor `tests/test_pg.py` shows one.
- Any captured explain artifacts (fixtures, snapshots, log files) in `tests/` or `docs/` that would preserve a real plan — the observations contain none.
- Confirmation that `search` does *not* hide behind a text-only FTS path (`idx_rms_nodes_fts`), which would not be a `BitmapOr` case.

Without those, the correct summary is: **the schema makes `BitmapOr` over two GIN indexes plausible (both `antecedents` and `outlist` have dedicated GIN indexes), but nothing in the observations demonstrates that the code path relies on it, and no `BUFFERS` output exists to confirm both indexes were read.**

## Topics to Explore

- [file] `reasons/pg.py` — Read past line 500 to find the `PgApi.search` body and check whether it actually produces an `OR` across two GIN-indexable columns.
- [function] `reasons/pg.py:init_db` — Confirms the three GIN indexes in `INDEXES` are created on every fresh database; useful for reasoning about planner choices.
- [file] `tests/test_pg.py` — Inspect whether any test uses `EXPLAIN (ANALYZE, BUFFERS)` or asserts on plan text; the `TestSearch` class currently checks results, not plan shape.
- [general] `bitmap-or-vs-bitmap-and` — Learn when PostgreSQL picks `BitmapOr` vs. `BitmapAnd` and why GIN multi-key scans are always bitmap scans rather than plain index scans.
- [general] `buffers-hit-vs-read` — Understand what `shared hit` vs. `shared read` mean in `BUFFERS` and why `hit=0 read=0` on a child proves the index was not consulted.

## Beliefs

- `rms-nodes-fts-uses-gin` — `idx_rms_nodes_fts` is defined in `INDEXES` in `reasons/pg.py` as `GIN(to_tsvector('english', text))`.
- `rms-justifications-jsonb-uses-two-gin-indexes` — `rms_justifications` has a GIN index on `antecedents` and another on `outlist`, both created by `init_db`.
- `init-db-creates-gin-indexes` — `PgApi.init_db` executes the `INDEXES` DDL in the same commit as `SCHEMA`, so fresh databases receive all three GIN indexes atomically.
- `search-implementation-not-observed` — The body of `PgApi.search` is not among the 500 lines returned from `reasons/pg.py`, so its query shape (and therefore whether it can produce `BitmapOr`) cannot be verified from these observations.
- `no-explain-buffers-usage-observed` — No `EXPLAIN`, `ANALYZE`, `BUFFERS`, `BitmapOr`, or `BitmapAnd` string appears in the observed excerpts of `reasons/pg.py` or `tests/test_pg.py`; the only apparent matches were `--origin` CLI arguments at `reasons/cli.py:3941` and `:4355`.
