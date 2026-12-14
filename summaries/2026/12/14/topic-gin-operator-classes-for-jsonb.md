---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Why `jsonb_ops` GIN supports `@>` but not unnest-based membership checks; relevant to deciding whether these two indexes are useful at all for the existing queries.

## Short answer

A `jsonb_ops` GIN index is an **operator-class index on a `jsonb` expression**. It can accelerate operators declared by `jsonb_ops` — most notably `@>` — when the operator is applied **directly to the indexed `jsonb` column**:

```sql
antecedents @> '["node_id"]'::jsonb
outlist   @> '["node_id"]'::jsonb
```

It cannot accelerate a predicate over the output of `jsonb_array_elements_text(...)` / `unnest(...)` because that is a set-returning function. In a query like:

```sql
jsonb_array_elements_text(j.antecedents) ae(v)
...
WHERE ae.v = $1
```

the predicate is on `ae.v`, the function output, not on `j.antecedents`. The GIN index on `j.antecedents` is therefore not a candidate for that predicate. PostgreSQL would need an index on the SRF output expression, which is not how GIN operator classes work.

So: `jsonb_ops` GIN supports `@>` because `@>` is an indexable operator in the opclass. It does not support unnest-based membership because `unnest`/`jsonb_array_elements_text` is not an operator and the resulting predicate is outside the indexed expression.

## What this means for the existing queries

Assuming the two indexes in question are `GIN` indexes using `jsonb_ops` on `antecedents` and/or `outlist`:

### Queries that can potentially use the indexes

`reasons/pg.py:3265`–`3272` contains a direct positive containment query:

```python
# Use JSONB containment: antecedents @> '["node_id"]'
...
"AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)",
```

This is exactly the shape a `jsonb_ops` GIN index can help with. If both columns are indexed, PostgreSQL can consider a bitmap `OR` of two GIN index scans, depending on selectivity and planning. If only one column is indexed, that branch may be indexable while the other is filtered.

`reasons/pg.py:1676` contains:

```python
"AND NOT outlist @> %s::jsonb",
```

The positive `@>` containment form is indexable, but this is a negated containment predicate. It selects rows that do **not** contain the value, which is generally a poor fit for GIN. This query is unlikely to benefit much from a `jsonb_ops` GIN index on `outlist`, unless other predicates in the same query use an index selectively.

### Queries that cannot use the indexes as written

The unnest-style queries are at:

- `reasons/pg.py:1212` — `jsonb_array_elements_text(j.antecedents) ae(v)`
- `reasons/pg.py:1215` — `jsonb_array_elements_text(j.outlist) oe(v)`
- `reasons/pg.py:1878` — `jsonb_array_elements_text(j.antecedents) je(value)`
- `reasons/pg.py:1886` — `jsonb_array_elements_text(j.outlist) je(value)`

These expand the JSONB arrays into rows and then presumably filter or join on the extracted values. A GIN index on `antecedents` or `outlist` cannot satisfy predicates on `ae.v`, `oe.v`, or `je.value` because those are outputs of the SRF, not direct operators on the indexed JSONB column.

To use the current GIN indexes, those membership checks would need to be rewritten into supported JSONB operators on the original column, for example:

```sql
antecedents @> jsonb_build_array(%s)
-- or, for string membership in some cases:
antecedents ? %s
```

But that rewrite is only safe if the array element types and desired semantics match. `jsonb_array_elements_text` converts non-string JSON values to text, while `@>` and `?` have JSONB-specific matching semantics.

## Are the indexes useful at all?

Yes, but only for part of the workload:

- They are plausibly useful for the direct positive `@>` query at `reasons/pg.py:3272`.
- They are unlikely to help the negated `NOT outlist @> ...` condition at `reasons/pg.py:1676`.
- They do **not** help any of the `jsonb_array_elements_text(...)` / unnest-style membership queries at `reasons/pg.py:1212`, `1215`, `1878`, or `1886` as written.
- If the unnest-style membership queries dominate production traffic, the indexes may be mostly dead weight unless those queries are rewritten to use containment/existence operators or the data is normalized into a join table.

## Important caveat about the observations

The gathered “GIN index definitions” are not reliable. The regex matched 181 lines, but the listed matches are false positives such as `"merging"`, `"logging"`, and `"HuggingFace"`; no actual `CREATE INDEX ... USING GIN ...` statement appears in the observations. Also, `jsonb_ops_usage.total_count` is `0`, so the captured codebase does not show `jsonb_ops` usage directly.

So the exact index definitions — table, columns, opclass, and partial-index predicates — are missing. The conclusion above assumes the two indexes are `GIN(jsonb_ops)` indexes on `antecedents` and/or `outlist`.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the full SQL around lines 1212, 1676, 1878, and 3265 to see how predicates are combined and whether the unnest queries can be rewritten safely.
- [general] `postgres-gin-query-plans` — Run `EXPLAIN (ANALYZE, BUFFERS)` on the `@>` and unnest queries to confirm whether the GIN indexes are actually chosen.
- [general] `jsonb-ops-vs-jsonb-path-ops` — Compare `jsonb_ops` and `jsonb_path_ops` support for `@>`, `?`, `?|`, and `?&`, and evaluate index size/performance tradeoffs.
- [general] `jsonb-array-normalization` — If unnest-style membership checks dominate, explore a normalized join table or materialized view with a regular B-tree index on the extracted element.
- [repo] `reasons_lib/pg.py` — Confirm whether the root `reasons/pg.py` implementation is the only relevant PostgreSQL layer or whether the re-export shim hides additional index-related code.

## Beliefs

- `pg-has-positive-containment-queries` — `reasons/pg.py:3272` applies `@>` directly to `antecedents` and `outlist`, so those branches are eligible for GIN indexes on those columns.
- `pg-has-negated-containment-query` — `reasons/pg.py:1676` applies `NOT outlist @> %s::jsonb`, which is not a positive containment predicate and is a poor GIN candidate.
- `pg-unnest-queries-filter-srf-output` — The `jsonb_array_elements_text` expansions at `reasons/pg.py:1212`, `:1215`, `:1878`, and `:1886` put membership predicates on SRF output, not on the indexed JSONB column.
- `jsonb-ops-usage-not-found-in-code` — The `jsonb_ops` search has `total_count: 0`, so the captured code does not show the opclass declaration.
- `gin-index-definition-search-is-noisy` — The GIN search’s 181 matches include false positives and no clear `CREATE INDEX` text, so it does not establish the actual index definitions.
