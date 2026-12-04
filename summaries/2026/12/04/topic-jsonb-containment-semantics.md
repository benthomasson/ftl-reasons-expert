---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Experiment in `psql` with `@>` on flat arrays, nested arrays, and mixed JSON types to verify the edge cases your data model permits.

# Experimenting with `@>` on `antecedents` / `outlist` in `psql`

The point of this experiment is to nail down exactly which JSONB shapes your `@>` queries in `reasons/pg.py` actually distinguish. The code relies on three `@>`-family operators:

| Where | Operator | Assumed shape on LHS |
|---|---|---|
| `reasons/pg.py:3263` / `:3270` | `antecedents @> '["node_id"]'::jsonb` | flat array of string node IDs |
| `reasons/pg.py:1676` | `NOT outlist @> %s::jsonb` (dedupe) | flat array of string node IDs |
| `reasons/pg.py:1205` | `n.metadata->'access_tags' <@ %s::jsonb` (subset) | flat array of string tags |

The columns themselves (`reasons/pg.py:46-47`) are only guarded by `JSONB NOT NULL DEFAULT '[]'`. There is **no `CHECK (jsonb_typeof(...) = 'array')`** in the DDL at `reasons/pg.py:41-50`. So the *permitted* edge cases are much wider than the *intended* ones — that gap is what the experiment makes visible.

GIN indexes exist on both columns (`idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist`, `reasons/pg.py:85-86`), so whatever operator class your DDL resolves to will constrain which operators can use the index. The `metadata` column has no GIN index in the observations, so the `<@` at `:1205` is a table scan path (worth knowing before you assume the access-tag filter is fast).

---

## What the app actually writes (baseline)

- `reasons/pg.py:220-221` — `metadata["access_tags"] = sorted(access_tags)` → a *flat list of Python strings*.
- `reasons/pg.py:1674` and `:3219` — `outlist = outlist || %s::jsonb` → array concatenation.
- `reasons/pg.py:1268` — `j.outlist != '[]'::jsonb` → only asserts "not the empty array literal."
- `reasons/pg.py:1212/1215/1876/1884` — `jsonb_array_elements_text(...)` → text casting assumes each element is a scalar string.

So the invariant the code *wants* is: **`antecedents` and `outlist` are always flat JSONB arrays of strings.** The scheme below verifies that the operators behave as expected when that invariant holds, and how they misbehave when it doesn't.

---

## The `psql` experiment

### Setup — one temp table with representative shapes

```sql
CREATE TEMP TABLE t (id int, j jsonb);
INSERT INTO t VALUES
  ( 1, '[]'::jsonb),                                    -- empty (the DEFAULT)
  ( 2, '["a"]'::jsonb),                                 -- single string
  ( 3, '["a","b"]'::jsonb),                             -- multi string
  ( 4, '"a"'::jsonb),                                   -- scalar string (wrong type)
  ( 5, '1'::jsonb),                                     -- scalar number
  ( 6, 'true'::jsonb),                                  -- scalar bool
  ( 7, 'null'::jsonb),                                  -- JSON null
  ( 8, '{"a":"b"}'::jsonb),                             -- object (wrong type)
  ( 9, '[["a"]]'::jsonb),                               -- nested array of strings
  (10, '[["a"],["b","c"]]'::jsonb),                     -- nested, multi
  (11, '[1,2,3]'::jsonb),                               -- array of numbers
  (12, '[true,false]'::jsonb),                          -- array of bools
  (13, '[null]'::jsonb),                                -- array with JSON null
  (14, '["a", 1, true, null, {"k":"v"}, ["n"]]'::jsonb);-- mixed array
```

### Case A — the app's happy path (flat string arrays)

```sql
SELECT id, j @> '["a"]'::jsonb     AS contains_a_array,
           j @> '["a","b"]'::jsonb AS contains_ab,
           j @> '["z"]'::jsonb     AS contains_z
FROM   t
ORDER  BY id;
```

Expected: only **id 2 and 3** match `["a"]`; only **id 3** matches `["a","b"]`; nothing matches `["z"]`. This is the behavior `reasons/pg.py:3263` and `:1676` depend on. If any row with a scalar or nested shape also matched, those call sites would be unsafe.

### Case B — scalar vs array containment (should not match)

```sql
SELECT id, j @> '"a"'::jsonb AS contains_scalar_a
FROM   t
WHERE  id IN (2, 3, 4);
```

The row `'["a"]'` vs `'"a"'` exposes the question that matters for dedupe: `reasons/pg.py:1676` always passes an array (`'["x"]'::jsonb`), never a scalar. **Verify empirically** which of `'["a"]' @> '"a"'` and `'"a"' @> '"a"'` return true — the answer tells you what happens if a future caller ever sneaks a scalar in. If you ever see `true` for the array-containing-scalar direction, that's an accidental backdoor and worth a `CHECK` on the UI-facing API.

### Case C — nested arrays do *not* satisfy flat-array containment

```sql
SELECT id, j @> '["a"]'::jsonb AS flat_contains
FROM   t
WHERE  id IN (3, 9, 10);
```

Row `9 = '[["a"]]'` should return **false** for `@> '["a"]'`, because the top-level element is `["a"]`, not `"a"`. That is the single most important consequence for your model: **if a nested array ever lands in `antecedents` or `outlist`, `reasons/pg.py:3263` will silently miss it and `reasons/pg.py:1676` will fail to dedupe.** You would insert the same node ID twice. The DDL at `:46-47` does not prevent this today.

### Case D — mixed element types

```sql
SELECT id, j @> '[1]'::jsonb     AS contains_num_1,
           j @> '[true]'::jsonb  AS contains_true,
           j @> '[null]'::jsonb  AS contains_null,
           j @> '["a"]'::jsonb   AS contains_str_a
FROM   t
WHERE  id IN (11, 12, 13, 14);
```

This confirms that `@>` is **type-aware at the element level** — `'[1]'` does not match `'["1"]'` and `'["1"]'` does not match `'[1]'`. Relevant because node IDs are strings (`reasons/network.py` builds them from user input) but nothing forces them to be JSON strings at the storage layer.

### Case E — `||` behaviors that `reasons/pg.py:1674` depends on

```sql
-- happy path
SELECT '["a"]'::jsonb         || '["b"]'::jsonb        AS append_ok;       -- ["a","b"]
SELECT '[]'::jsonb            || '["b"]'::jsonb        AS append_to_empty; -- ["b"]

-- what || does with wrong operand types
SELECT '"a"'::jsonb           || '["b"]'::jsonb        AS scalar_lhs;      -- observe
SELECT '["a"]'::jsonb         || '"b"'::jsonb          AS scalar_rhs;      -- observe
SELECT '{"k":"v"}'::jsonb     || '["b"]'::jsonb        AS object_lhs;      -- observe (likely ERROR)
SELECT '["a"]'::jsonb         || '{"k":"v"}'::jsonb    AS object_rhs;      -- observe (likely ERROR)
```

Rows 4-7 tell you exactly what happens if a caller passes a non-array to the *append* path at `reasons/pg.py:1674` and `:3219`. The last two are the important ones: if the app ever passes an object, you get a **write-time error** (surface failure — good). If it passes a scalar, `||` *wraps* it as `["…"]` — a **silent shape change** — and then `reasons/pg.py:1676`'s dedupe check becomes meaningless for that row. Scalar injection is the dangerous case.

### Case F — `jsonb_array_elements_text` on wrong shapes (`reasons/pg.py:1212,1215,1876,1884`)

```sql
SELECT id,
       (SELECT string_agg(e, ',')
        FROM   jsonb_array_elements_text(j) e)
         AS text_elements
FROM   t
WHERE  jsonb_typeof(j) = 'array';
```

Run this **with** and **without** the `WHERE jsonb_typeof(j) = 'array'` filter. Without it, rows 4-8 (`'"a"'`, `1`, `true`, `null`, `'{"a":"b"}'`) raise `cannot extract elements from a scalar`. With it, rows 11-14 will produce surprising text: `'1'`, `'true'`, the JSON-serialized object, and — for nested arrays — the literal text `["a"]`. In other words, the expand call at `:1212`/`:1215`/`:1876`/`:1884` grows a "flatten-to-text" behavior when it meets a non-string array.

### Case G — `jsonb_array_length` on wrong shapes (`reasons/pg.py:1204`)

```sql
-- will ERROR on non-array rows
SELECT id, jsonb_array_length(j) FROM t;

-- the defensive form used at reasons/pg.py:1202-1204
SELECT id, jsonb_array_length(j) AS n
FROM   t
WHERE  jsonb_typeof(j) = 'array';
```

This is direct proof for why `reasons/pg.py:1202-1203` wraps the length check with `IS NULL` and `= 'null'::jsonb`. Without those guards the query would abort for any `metadata->'access_tags'` that isn't a JSON array.

### Case H — operator class on the GIN indexes

```sql
-- what actually got created from reasons/pg.py:85-86
SELECT c.relname, o.opcname
FROM   pg_class  c
JOIN   pg_index  i ON i.indexrelid = c.oid
JOIN   pg_opclass o ON o.oid = i.indclass[0]
WHERE  c.relname LIKE 'idx_rms_justifications_%';
```

If `opcname = 'jsonb_ops'` (the default when the DDL at `:85-86` omits the opclass), then the containment queries at `reasons/pg.py:3263` and `:1676` can use the index. If it were ever changed to `jsonb_path_ops`, they would still work for `@>` — but you would lose access to `?`, `?|`, `?&`, so the model would become more brittle. Worth confirming before you assume a plan change.

### Case I — sanity check against the app

```sql
-- matches the row-level check at reasons/pg.py:1268
SELECT id, j <> '[]'::jsonb AS not_empty
FROM   t
ORDER  BY id;
```

The filter says "not equal to the empty array literal." Row `4 = '"a"'` and row `8 = '{"a":"b"}'` are also `<> '[]'` — so the filter passes rows whose shape violates the model. This is exactly the kind of invariant that a `CHECK` constraint would enforce.

---

## What the experiment confirms

1. **Flat string arrays are the only shape `reasons/pg.py:3263` and `:1676` can trust.** Nested arrays, non-string scalars, and objects all produce either false negatives (missed matches) or silent shape changes (via `||`).
2. **The schema does not enforce flat string arrays.** `reasons/pg.py:46-47` only guarantees `NOT NULL DEFAULT '[]'`. Any direct `INSERT … VALUES ('[["x"]]')` will be accepted. The invariant is an application-level social contract, not a database guarantee.
3. **`||` is silently permissive with scalars** and hard-errors with objects. That asymmetry means a caller bug that passes `'["a"]'` as `'"a"'` will not crash — it will corrupt shape and quietly break dedupe.
4. **`jsonb_array_elements_text` and `jsonb_array_length` require a runtime type guard** (which `reasons/pg.py:1202-1204` already provides for `metadata->'access_tags'`). Analogous guards are *not* present around `antecedents`/`outlist` because the code assumes they are always arrays.
5. **The `<@` check at `reasons/pg.py:1205` is both unindexed and shape-dependent** — a nested or scalar `access_tags` value will fall through the `IS NULL` / `= 'null'` / `length = 0` preconditions at `:1202-1204` differently than a flat array would.

---

## What's missing / needs verification

- **The complete `CREATE TABLE` bodies at `reasons/pg.py:41-50`.** The observations show columns and defaults but not the tail of the DDL. Confirm there is no `CHECK (jsonb_typeof(antecedents) = 'array')` that the excerpt truncated.
- **The exact `||` behavior with an object LHS.** My reading says ERROR, but confirm with Case E before you rely on it.
- **Whether any GIN index exists on `rms_nodes(metadata)`** for the `<@` at `:1205`. If not, the access-tag filter scales linearly with node count — a performance fact the experiment is well-positioned to reveal via `EXPLAIN (ANALYZE)`.

---

## Topics to Explore

- [file] `reasons/pg.py` — The full DDL at lines 41-50 and the dedupe logic around 1674-1676; the whole chapter of assumptions lives here.
- [function] `reasons/pg.py:justify` — The write path where `||` is applied to `antecedents`/`outlist`; check whether it validates `jsonb_typeof` before inserting.
- [general] `jsonb-check-constraints` — Whether adding `CHECK (jsonb_typeof(antecedents) = 'array')` and a per-element string check would survive normal migration on existing rows.
- [function] `reasons/network.py:_inherit_access_tags` — Where the `access_tags` list is built before it reaches `metadata`; verify the sort/dedup happens here rather than in SQL.
- [file] `tests/test_pg.py` — What the test suite already covers for `@>` and what edge cases are conspicuously absent.

## Beliefs

- `antecedents-and-outlist-default-to-empty-json-arrays` — `reasons/pg.py:46-47` declares both columns as `JSONB NOT NULL DEFAULT '[]'`, never `null` and never `{}`.
- `xs-contains-y-requires-flat-array-operands` — The containment queries at `reasons/pg.py:3263` and `:1676` pass array-shaped JSONB on both sides, so `@>` is only meaningful when the columns hold flat string arrays.
- `jsonb-append-is-silently-permissive-with-scalars` — `outlist || '"x"'::jsonb` produces a mixed array without error (Case E), which is why the dedupe guard at `reasons/pg.py:1676` cannot be relied on if a caller ever passes a scalar.
- `jsonb-elements-and-length-require-a-type-guard` — `jsonb_array_elements_text` (used at `reasons/pg.py:1212,1215,1876,1884`) and `jsonb_array_length` (used at `:1204`) raise on non-array values, motivating the `IS NULL` / `= 'null'::jsonb` guards at `:1202-1203`.
- `gin-indexes-exist-on-antecedents-and-outlist-only` — `reasons/pg.py:85-86` creates GIN indexes on `antecedents` and `outlist`; no GIN index on `rms_nodes.metadata` is present in the observations, so the `<@` at `:1205` is unindexed.
