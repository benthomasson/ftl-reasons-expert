---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Pattern of testing `@>` with mixed string/int arrays (`'["1"]'::jsonb @> '[1]'::jsonb` is false) to see the failure mode directly in `psql`.

# Testing the `@>` type-mismatch failure mode in `psql`

## Why this matters in this codebase

The PostgreSQL backend uses JSONB containment as a *filter predicate*, not just for display. Every match/no-match decision on `antecedents`/`outlist`/`access_tags` goes through `@>` or `<@`:

- `reasons/pg.py:1676` — `"AND NOT outlist @> %s::jsonb,"` (idempotent-append guard)
- `reasons/pg.py:3265` — comment: `# Use JSONB containment: antecedents @> '["node_id"]'`
- `reasons/pg.py:3272` — `"AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)",`
- `reasons/pg.py:1205` — `"OR n.metadata->'access_tags' <@ %s::jsonb)"`

The schema (`SCHEMA` in `reasons/pg.py`) declares:

```sql
antecedents JSONB NOT NULL DEFAULT '[]',
outlist     JSONB NOT NULL DEFAULT '[]',
```

and `_add_node_raw` (around `reasons/pg.py:~175`) writes those with `json.dumps(j.get("antecedents", []))`. Node IDs are `TEXT`, so in practice antecedents should always serialize to string arrays like `["a","b"]`. But the callers on `reasons/pg.py:3272` and `:1676` build the right-hand side from Python values via `%s::jsonb` — if that side is ever built from integers, containment silently returns `false` rather than raising.

That's the exact failure mode the pattern exercises.

## The minimal `psql` reproduction

Run these in `psql` against any PG database (no schema required — they evaluate at the parser level):

```sql
-- Array vs array (the two halves of the mismatch)
SELECT '["1"]'::jsonb @> '[1]'::jsonb;      -- false   <-- symptom
SELECT '["1"]'::jsonb @> '["1"]'::jsonb;    -- true
SELECT '[1]'::jsonb   @> '["1"]'::jsonb;    -- false
SELECT '[1]'::jsonb   @> '[1]'::jsonb;      -- true

-- Top-level scalar on the right (what @> tolerates)
SELECT '["1"]'::jsonb @> '"1"'::jsonb;      -- true    (element match)
SELECT '["1"]'::jsonb @> '1'::jsonb;        -- false   (type mismatch)
SELECT '[1]'::jsonb   @> '1'::jsonb;        -- true

-- Continuation of the pattern to make the mechanism obvious
SELECT '[1, "2"]'::jsonb @> '1'::jsonb;     -- true    (number present)
SELECT '[1, "2"]'::jsonb @> '"1"'::jsonb;   -- false   (string "1" not present)
```

The key property: JSONB equality is type-strict. `"1"` (JSON string) and `1` (JSON number) are never equal, so `@>` between an array of strings and an array of numbers returns `false` — with no `ERROR`, no warning, no row-count hint. In a `WHERE antedecents @> %s::jsonb` at `reasons/pg.py:3272`, that is a silent "no justifications matched."

## Simulating the failure against the real table shape

Reproduce the table shape locally with a CTE and see the wrong-wiring outcome the way it would show up in `get_status` / `show_node` (both covered in `tests/test_pg.py`):

```sql
WITH rms_justifications(node_id, antecedents) AS (
  VALUES
    ('j1', '["a"]'::jsonb),
    ('j2', '["1"]'::jsonb),
    ('j3', '[1]'::jsonb)          -- pathological row: number sneaks in
)
SELECT node_id,
       antecedents @> '["1"]'::jsonb AS matches_string_param,
       antecedents @> '[1]'::jsonb   AS matches_number_param
FROM rms_justifications
ORDER BY node_id;
```

Result:

```
 node_id | matches_string_param | matches_number_param
---------+----------------------+----------------------
 j1      | f                    | f
 j2      | t                    | f
 j3      | f                    | t
```

If the Python caller at `reasons/pg.py:3265–3272` is written to pass `json.dumps([the_id])` where `the_id` happens to be `int 1`, the query finds `j3` and *misses* `j2` — even though the DB has a justification intending to reference `"1"`. The fix is not in the SQL; it is in ensuring the parameter is byte-for-byte `'["1"]'::jsonb`, not `'[1]'::jsonb`, matching how `_add_node_raw` stores antecedents.

## Confirm no exception is raised (the silent part)

The pattern exists *because* the failure is silent. Prove it and see the EXPLAIN:

```sql
EXPLAIN (COSTS OFF)
SELECT 1
FROM rms_justifications
WHERE antecedents @> '[1]'::jsonb;

-- Index usage still happens (schema INDEXES in pg.py declares GIN on antecedents)
-- so there is no hint that the value shape is wrong.
```

`INDEXES` in `reasons/pg.py` creates `idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents)`, so `@>` is index-eligible. A type-mismatched predicate will use the GIN index happily and return zero rows.

## What is missing in the observations

- `find_psql_usage` returned **zero matches** across the repo. There is no psql harness, `.sql` fixture, or shell test that reproduces this anywhere.
- `tests/test_pg.py` exercises `add_justification` and `outlist` behavior, but all node IDs used in tests are letters (`"a"`, `"b"`, `"blocker"` — see `TestAddNode::test_add_with_outlist`, `TestPropagation::test_outlist_blocks`). **No test asserts on JSON type-mismatch behavior** for `@>` / `<@`. So the code paths at `reasons/pg.py:3272` and `reasons/pg.py:1676` are not covered against the `'["1"]' @> '[1]'` class of bug.
- The parameter construction sites for `:1676` and `:3272` are not in the returned slice of `reasons/pg.py`, so I cannot see whether the caller uses `json.dumps([id_])` or `json.dumps(id_)` directly. The `# Use JSONB containment: antecedents @> '["node_id"]'` comment at `:3265` suggests the intended payload is a one-element *array*, which is the right shape — but the type of `node_id` inside that array is what the pattern is designed to catch.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the call sites that build the `%s::jsonb` parameters for lines 1676, 3272, and 1205 to confirm arrays are always serialized from string node IDs.
- [file] `tests/test_pg.py` — No existing test exercises `@>` type mismatch; a regression test on `add_justification` with an int-vs-string ID would lock in the expected behavior.
- [function] `reasons/pg.py:_add_node_raw` — Confirms antecedents/outlist are stored via `json.dumps(list_of_whatever_was_passed)`; if the caller ever passes ints, they will be stored as `[1]`, `[2]`, which is the root cause of the mismatch.
- [general] `jsonb-containment-type-strictness` — The PG semantics behind `@>` (container vs. element equality, scalar-on-right behavior, nested arrays) which are what the psql pattern is exercising.
- [general] `gin-index-and-jsonb-ops` — Why the `idx_rms_justifications_antecedents` / `outlist` GIN indexes (defined in `INDEXES` in `reasons/pg.py`) do not warn about type-mismatched searches.

## Beliefs

- `jsonb-containment-is-type-strict` — `'["1"]'::jsonb @> '[1]'::jsonb` evaluates to `false` in PostgreSQL, and `@>` never raises on type mismatch.
- `antecedents-and-outlist-are-jsonb-arrays` — `rms_justifications.antecedents` and `outlist` are declared as `JSONB NOT NULL DEFAULT '[]'` in `SCHEMA` in `reasons/pg.py`.
- `containment-predicates-are-index-eligible` — `INDEXES` in `reasons/pg.py` declares GIN indexes on `antecedents` and `outlist`, so `@>` on those columns can be served by the index even when the RHS has the wrong element type.
- `parameter-serialization-determines-match` — At `reasons/pg.py:3272`, the passed-in `%s::jsonb` must serialize to an array whose elements have the same JSON type as the stored antecedents (strings) or the predicate silently returns no rows.
- `no-psql-harness-exists` — `find_psql_usage` found zero references to `psql` in the repository, so the mixing-string/int failure mode is only observable by running the pattern manually.
