---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Run `EXPLAIN (ANALYZE, BUFFERS)` on the real visibility query with and without the GIN index to verify it beats a seq scan for your tag distribution.

# Running the GIN-vs-seq-scan verification for the visibility query

## What the instruction is really asking

Someone has proposed adding a GIN index to speed up access-tag filtering in the PostgreSQL backend (`reasons/pg.py`). The instruction is the skeptical follow-up: PostgreSQL's planner decides between an index scan and a sequential scan based on **cost estimates**, and jsonb containment estimates are notoriously crude. Whether a GIN index actually wins depends entirely on how many rows the filter passes — i.e., *your* tag distribution. `EXPLAIN (ANALYZE, BUFFERS)` is the only trustworthy arbiter because it **executes** the query and reports what actually happened: real timings, real row counts, and real page (buffer) traffic.

## The query under test

Access tags live inside the `metadata JSONB` column of `rms_nodes` (schema in `reasons/pg.py`), written by `add_node` as a sorted array: `metadata["access_tags"] = sorted(access_tags)`. The visibility predicate is assembled around `reasons/pg.py:1203-1205`:

```sql
AND (n.metadata->'access_tags' IS NULL          -- opening arm inferred; line ~1202 not in excerpt
     OR n.metadata->'access_tags' = 'null'::jsonb
     OR jsonb_array_length(n.metadata->'access_tags') = 0
     OR n.metadata->'access_tags' <@ %s::jsonb)
```

Semantics: untagged nodes (missing key, JSON null, empty array) are **always visible**; a tagged node is visible only when its tag array is *contained within* the caller's tag list (`<@` = "left is contained by right"). These rules are pinned by tests: `test_list_nodes_multi_tag_requires_all` and `test_list_nodes_untagged_always_visible` in `tests/test_access_tags.py`, and `TestGetStatus.test_visible_to_filter` in `tests/test_pg.py`. Every read command threads `visible_to` through `_parse_visible_to` (`reasons/cli.py:1365` — 302 "visib" matches across the CLI), so this predicate runs on effectively every list/status/search/export.

## The index gap today

The complete index inventory lives in two places:

- `reasons/pg.py:79-86` — btree indexes on `domain_id`, `(domain_id, truth_value)`, etc., plus three GINs: FTS on nodes (`idx_rms_nodes_fts`, line 84) and jsonb containment on `rms_justifications.antecedents`/`outlist` (lines 85–86).
- `reasons/storage.py:85,99,141-142` — SQLite-side indexes, including `idx_node_tags_tag` on a normalized `node_tags(tag)` column (more on this contrast below).

**Nothing indexes `rms_nodes.metadata`.** Today the visibility predicate is a row filter evaluated over whatever scan the planner picks — usually a seq scan of the domain's nodes.

## The candidate index

Because the predicate references the *expression* `metadata->'access_tags'` (not the whole column), the index must be an **expression GIN**:

```sql
CREATE INDEX idx_rms_nodes_access_tags
  ON rms_nodes USING gin ((metadata->'access_tags'));
```

A GIN on the bare `metadata` column will never match this predicate — the planner only considers indexes whose expression matches the query's. The in-repo precedent is exactly this pattern: `idx_rms_nodes_fts` wraps `to_tsvector('english', text)` in an expression GIN (pg.py:84). Opclass note: default `jsonb_ops` supports `<@`; the smaller `jsonb_path_ops` supports only `@>`, which would require rewriting the arm as `%s::jsonb @> n.metadata->'access_tags'`.

## How to run the A/B

psycopg's `%s` placeholders can't be EXPLAINed directly — copy the actual SQL string from `pg.py` around lines 1195–1215 and inline literals:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, text, truth_value
FROM rms_nodes n
WHERE n.domain_id = '<real-uuid>'
  AND (n.metadata->'access_tags' IS NULL
       OR n.metadata->'access_tags' = 'null'::jsonb
       OR jsonb_array_length(n.metadata->'access_tags') = 0
       OR n.metadata->'access_tags' <@ '["finance"]'::jsonb);
```

1. **Baseline** (current schema — no metadata index). Note the plan, `actual time`, `rows`, and `Buffers: shared hit/read`.
2. `CREATE INDEX ... USING gin ((metadata->'access_tags'));` then **`ANALYZE rms_nodes;`** — the planner needs fresh statistics to consider the new index.
3. Re-run and compare. Run each variant twice and compare the second run (first run's cold-cache `read` counts skew results). Optionally `SET track_io_timing = on` for real I/O times.
4. If the planner still chooses seq scan, `SET enable_seqscan = off;` to force the index and see whether it *would* win — diagnostic only.

Reading the output: a `Seq Scan` with `Filter:` shows every heap page touched (shared read ≈ table size); a `Bitmap Heap Scan` + `Bitmap Index Scan using idx_rms_nodes_access_tags` shows index pages plus only matching heap pages, with a `Recheck Cond` (GIN bitmaps are lossy above a size threshold). A large gap between estimated `rows=` and `actual rows` confirms the jsonb selectivity problem — that's the planner guessing, which is why you measure instead of trusting it.

## Why "your tag distribution" decides the outcome

- GIN **wins** when the `<@` arm is selective: large table, most nodes tagged, caller holds few/rare tags.
- GIN **loses** when the predicate passes most rows — if 90% of nodes are untagged, the OR admits them all anyway, and a bitmap scan degenerates to reading the whole table *plus* index overhead. Small tables always favor seq scan.

## The gotcha the run will likely surface

Three of the four OR arms are not GIN-indexable: `IS NULL`, `= 'null'::jsonb`, and `jsonb_array_length(...) = 0` use operators GIN doesn't support. PostgreSQL builds an index path for an OR only if **every** arm has one (BitmapOr). So with the predicate exactly as written at pg.py:1203–1205, expect the plan to *stay a seq scan even after creating the index*. Contrast pg.py:3272 — `AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)` — where both arms are indexable and the existing GINs (pg.py:85–86) can serve a BitmapOr.

If that's what you see, the index isn't wrong; the predicate shape is. Levers: split into a `UNION ALL` (untagged arm + GIN-served containment arm), or a partial index, or accept seq scan if the table is small or mostly untagged — which is precisely why the instruction says *verify* rather than assume.

## What the observations can't confirm

- **The enclosing function** of pg.py:1203–1205 — pg.py's body beyond line ~500 wasn't captured, so the full query (SELECT list, WHERE start, ORDER BY) and the predicate's opening arm are inferred. Grab the exact string from source before EXPLAINing.
- **No proposed GIN DDL exists in the repo** — none of the 12 `CREATE INDEX` statements touch `metadata`. The candidate presumably comes from a PR/review comment outside these observations.
- **Real distribution data** — table size (`pg_class.relpages`), tag cardinality, untagged fraction, typical caller tag lists. Without production-shaped data the A/B is meaningless.
- **Single-node reads** — `show_node`/`explain_node` (pg.py:2127) raise `PermissionError` for forbidden nodes (per `test_show_node_raises_on_forbidden`) rather than filtering; those are PK lookups and wouldn't benefit from this index regardless.

## Topics to Explore

- [function] `reasons/pg.py:explain_node` — See how single-node visibility is enforced (PermissionError vs filtering) and whether it reuses the list-level predicate — determines whether the GIN affects per-node reads at all.
- [file] `reasons/storage.py` — The SQLite backend normalizes tags into a `node_tags` table with a btree on `tag` (line 85); compare how the identical subset-visibility semantics are enforced relationally versus pg.py's jsonb embedding.
- [function] `reasons/cli.py:_parse_visible_to` — Where caller tags originate and how they flow into the `%s::jsonb` parameter the predicate compares against.
- [general] `jsonb-containment-selectivity` — PostgreSQL's fixed default selectivity for `@>`/`<@` (no per-value statistics like btree histograms) and the extended-statistics options that mitigate it; explains estimated-vs-actual row divergence in your EXPLAIN output.
- [general] `or-predicate-index-rewrite` — Patterns for making OR predicates indexable: BitmapOr requirements, UNION ALL splits, partial indexes — the fix if the EXPLAIN shows the GIN being ignored.

## Beliefs

- `rms-nodes-metadata-has-no-index` — None of the 12 CREATE INDEX statements in the codebase (pg.py:79-86, storage.py:85/99/141-142) cover `rms_nodes.metadata`, so every `visible_to` filter currently scans and filters rows rather than using an index on access tags.
- `visibility-predicate-is-untagged-or-subset` — The predicate at pg.py:1203-1205 admits a node when its access_tags are absent/null/empty (always visible) or a subset of the caller's tags (`<@`), as pinned by `test_list_nodes_multi_tag_requires_all` and `test_list_nodes_untagged_always_visible` in tests/test_access_tags.py.
- `visibility-or-blocks-gin-path` — Only the `<@` containment term of the visibility predicate is servable by a jsonb GIN index; the null/empty arms use operators GIN doesn't support, so the OR as a whole cannot produce an index path (no BitmapOr is possible).
- `access-tag-index-requires-expression-gin` — Because the predicate targets the expression `metadata->'access_tags'`, a serving index must be an expression GIN on that path (mirroring `idx_rms_nodes_fts` at pg.py:84); a GIN on the bare metadata column cannot be matched to the predicate.
- `sqlite-normalizes-tags-pg-embeds-tags` — storage.py stores tags relationally (node_tags table with btree at line 85) while pg.py embeds them in a JSONB column; the two backends implement identical visibility semantics over different physical designs.
