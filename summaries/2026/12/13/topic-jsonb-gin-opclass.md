---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Understand `jsonb_ops` (default) vs `jsonb_path_ops` and why `@>` on a JSONB array uses this GIN opclass rather than a btree.

In this codebase, the JSONB indexes are created by the `INDEXES` constant in `reasons/pg.py`:

```sql
CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents
    ON rms_justifications USING gin(antecedents);
CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist
    ON rms_justifications USING gin(outlist);
```

Those definitions do **not** name a GIN opclass, so PostgreSQL uses the default JSONB GIN opclass: `jsonb_ops`. There is no observed use of `jsonb_path_ops` anywhere in the codebase.

## `jsonb_ops` vs `jsonb_path_ops`

| Opclass | What it indexes | Good for | Notes |
|---|---|---|---|
| `jsonb_ops` | JSONB keys and values, including array elements | General JSONB querying, containment, key-existence | Default GIN opclass for `jsonb` |
| `jsonb_path_ops` | Hashes of path/value pairs | Pure `@>` containment workloads | Smaller/faster for containment-only use, but supports a narrower operator set |

`jsonb_ops` is the safe default. It supports `@>` containment and also key-existence operators such as `?`, `?|`, and `?&`. `jsonb_path_ops` is often attractive when every query is pure containment because it produces a smaller index and can be faster for `@>`, but it does not support the same breadth of JSONB operators.

In this code, `jsonb_ops` is used implicitly because the DDL says `USING gin(antecedents)` and `USING gin(outlist)`. If the authors wanted `jsonb_path_ops`, they would need to write something like:

```sql
USING gin(antecedents jsonb_path_ops)
```

They do not.

## Why `@>` uses GIN instead of btree

The `rms_justifications` table defines `antecedents` and `outlist` as JSONB arrays:

```sql
antecedents JSONB NOT NULL DEFAULT '[]',
outlist JSONB NOT NULL DEFAULT '[]',
```

The code then queries them with containment:

- `reasons/pg.py:1676`: `"AND NOT outlist @> %s::jsonb"`
- `reasons/pg.py:3265`: comment `Use JSONB containment: antecedents @> '["node_id"]'`
- `reasons/pg.py:3272`: `"AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)"`

That `@>` predicate means “does this JSONB value contain this other JSONB value?” For an array, it is effectively membership/containment: “does this array contain this node id?” A btree index is not the right tool for that. Btree indexes support equality and ordering on whole values. A btree on `antecedents` could help with something like `antecedents = '["x"]'::jsonb`, but it cannot efficiently answer arbitrary containment such as `antecedents @> '["x"]'::jsonb`.

GIN is an inverted index. With the default `jsonb_ops` opclass, PostgreSQL can index the JSONB keys/values, including array elements, so `@>` can be answered by looking up candidate rows rather than scanning and comparing the whole JSONB value.

So the flow is:

1. `SCHEMA` in `reasons/pg.py` declares `antecedents` and `outlist` as JSONB arrays.
2. `INDEXES` in `reasons/pg.py` creates GIN indexes on those columns.
3. `PgApi.init_db` executes `INDEXES`.
4. Queries at `reasons/pg.py:1676`, `:3265`, and `:3272` use `@>` containment.
5. Because no opclass is specified, PostgreSQL uses the default GIN opclass `jsonb_ops`.

The observations do not include `EXPLAIN` output, so we cannot prove the planner chooses the GIN index for every query shape. But the DDL and predicates clearly make GIN the intended index type, and `jsonb_ops` is what the current DDL selects.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect `SCHEMA`, `INDEXES`, and `init_db` to see the exact JSONB column and index creation DDL.
- [general] `jsonb_path_ops-index-tradeoffs` — Evaluate whether switching `antecedents`/`outlist` to `jsonb_path_ops` would reduce index size given the code only uses `@>`.
- [general] `query-plan-for-jsonb-containment` — Run `EXPLAIN ANALYZE` on the queries at `reasons/pg.py:1676` and `reasons/pg.py:3272` to verify GIN index usage.
- [file] `reasons/pg.py` — Read around lines 3265–3272 to see how the containment query is generated and parameterized.
- [general] `jsonb-index-tests` — The observed search found no tests for `jsonb_ops`/`jsonb_path_ops`; add coverage or inspect missing test coverage for these index choices.

## Beliefs

- `jsonb-default-gin-opclass-is-jsonb-ops` — `INDEXES` in `reasons/pg.py` creates `USING gin(antecedents)` and `USING gin(outlist)` without an opclass, so PostgreSQL uses the default `jsonb_ops` GIN opclass.
- `jsonb-containment-queries-hit-antecedents-and-outlist` — `reasons/pg.py:1676` and `reasons/pg.py:3272` use `@>` against the `antecedents`/`outlist` JSONB columns.
- `jsonb-path-ops-is-not-configured` — The observed codebase contains no explicit `jsonb_path_ops` index definition or opclass usage.
- `btree-cannot-serve-jsonb-containment` — The `@>` predicates require a GIN-style index because btree does not provide an indexable containment operator for JSONB.
- `init-db-creates-jsonb-gin-indexes` — `PgApi.init_db` executes the `INDEXES` DDL, which creates `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` as GIN indexes.
