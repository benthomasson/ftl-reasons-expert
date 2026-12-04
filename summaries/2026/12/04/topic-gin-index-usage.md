---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Run `EXPLAIN ANALYZE` on the `antecedents @> ... OR outlist @> ...` query to confirm the GIN indexes from `reasons/pg.py` are used.

# Running `EXPLAIN ANALYZE` on the `antecedents @> ... OR outlist @> ...` query

## What the observations do (and don't) confirm

**Confirmed from `pg_file_initial_section`:**

- The GIN indexes are declared in the `INDEXES` constant near the top of `reasons/pg.py` (approx. lines **84–85**):
  ```sql
  CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents
    ON rms_justifications USING gin(antecedents);
  CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist
    ON rms_justifications USING gin(outlist);
  ```
- The columns are `JSONB` (in `SCHEMA`, lines **45–46**): `antecedents JSONB NOT NULL DEFAULT '[]'` and `outlist JSONB NOT NULL DEFAULT '[]'`.
- `PgApi.init_db` (around line **128–132**) is the only place that executes `INDEXES` (`cur.execute(INDEXES)`), so the indexes exist **only after** `init_db()` has been called against the target database.
- `PgApi.__init__` accepts a `conninfo` string and calls `psycopg.connect(conninfo, autocommit=False)`, which is the DSN you would reuse in a standalone script.

**Missing / insufficient:**

- None of the searches (`antecedents_outlist_queries`, `pg_query_functions`, `existing_explain_or_index_tests`) returned any match for `@>`, `EXPLAIN`, `ANALYZE`, `def .*search`, or similar. **The actual SQL string containing `antecedents @> ... OR outlist @> ...` is not visible in the observations**, so we cannot cite the exact function/line that issues it.
- The `gin_index_definitions` search returned `total_count: 0` despite the definitions clearly existing in the file — that search result is unreliable (probably a scope/regex/case artifact) and should be ignored in favor of the raw file content.
- No test in `tests/test_pg.py` (250 lines shown, and no match for `EXPLAIN`) exercises a query plan.

So the procedure below is the correct one; treat it as *how to verify*, and confirm the exact call site before wiring it into a test.

## How to run `EXPLAIN ANALYZE` and read the plan

**1. Ensure the indexes actually exist (fresh databases won't have them):**

```python
from reasons.pg import PgApi
PgApi(conninfo, domain_id).init_db()   # executes INDEXES → creates GIN indexes
```

If `init_db()` has never been called on this database, the planner has nothing to use and you will see a `Seq Scan` regardless — that is the first thing to rule out.

**2. Refresh statistics on the table** (the planner needs row estimates to prefer GIN over a seq scan):

```sql
ANALYZE rms_justifications;
```

**3. Run the plan with the exact predicate shape, using `(ANALYZE, BUFFERS)`, on the same connection string `PgApi` uses:**

```python
import psycopg

with psycopg.connect(conninfo) as conn:      # same conninfo as PgApi
    with conn.cursor() as cur:
        cur.execute(
            """
            EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
            SELECT id, node_id
              FROM rms_justifications
             WHERE domain_id = %s
               AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)
            """,
            (domain_id, '["some-node"]', '["some-node"]'),
        )
        for row in cur.fetchall():
            print(row[0])
```

The plan should show **`Bitmap Index Scan on idx_rms_justifications_antecedents`** and **`Bitmap Index Scan on idx_rms_justifications_outlist`**, typically combined by a **`BitmapOr`** node (since the predicate is a disjunction), then a `Bitmap Heap Scan on rms_justifications` filtered by `domain_id`.

**4. If you see a `Seq Scan` on a tiny/dev dataset, force index usage to prove the index is *usable*:**

```sql
SET LOCAL enable_seqscan = off;
-- re-run the EXPLAIN ANALYZE above
```

If the plan flips to `Bitmap Index Scan` under `enable_seqscan = off`, the index is valid; the earlier seq scan was just a cost-based choice on low-cardinality data. If it stays `Seq Scan` even with `enable_seqscan = off`, the plan is not applicable — most likely because `init_db()` has not run, the operand is not a JSONB array, or the `@>` was applied to a non-`JSONB` expression (e.g., `text`).

**5. Things the plan may legitimately show instead of two bitmap index scans:**

- A single `Bitmap Index Scan` on one index and a `Seq Scan` guard on the other index — allowed when one side dominates.
- An `OR` that has been rewritten — verify with `EXPLAIN` (without `ANALYZE`) first so you do not pay the full query cost while iterating.

**6. Beware the transaction semantics:** `PgApi.__init__` opens the connection with `autocommit=False`, so any `EXPLAIN ANALYZE` executed through an existing `PgApi.conn` runs inside the surrounding transaction. `EXPLAIN ANALYZE` on a `SELECT` is read-only, so you only need to `COMMIT`/`ROLLBACK` if you added writes — but do not forget to close the cursor.

## Topics to Explore

- [file] `reasons/pg.py` — Locate the exact call site that builds the `antecedents @> ... OR outlist @> ...` SQL; the observations did not surface it, so the line numbers for the query and its parameters still need confirmation.
- [function] `reasons/pg.py:init_db` — Confirms the `INDEXES` constant is executed only here; a database missing these GIN indexes will never use them in the plan.
- [function] `reasons/pg.py:PgApi.__init__` — Shows how `conninfo` is wrapped in `psycopg.connect(..., autocommit=False)`; reuse this to keep the test connection identical to production.
- [file] `tests/test_pg.py` — Provides the `pg_api` fixture patterns and `pytest.mark.pg` / `skip_no_pg` conventions you would extend for a plan-asserting test.
- [general] `jsonb-gin-opclass` — Understand `jsonb_ops` (default) vs `jsonb_path_ops` and why `@>` on a JSONB array uses this GIN opclass rather than a btree.

## Beliefs

- `gin-indexes-defined-in-indexes-constant` — The `antecedents` and `outlist` GIN indexes are declared in the `INDEXES` constant in `reasons/pg.py` (approximately lines 84–85).
- `init-db-creates-gin-indexes` — The GIN indexes are only present after `PgApi.init_db` executes `cur.execute(INDEXES)`; a fresh database will seq-scan until then.
- `jsonb-gin-enables-containment` — Both `antecedents` and `outlist` are `JSONB` (SCHEMA lines 45–46), so `@>` on these columns is served by the default `jsonb_ops` GIN opclass of the declared indexes.
- `pg-api-uses-autocommit-false` — `PgApi.__init__` opens connections with `psycopg.connect(conninfo, autocommit=False)`, so any `EXPLAIN ANALYZE` issued on that connection runs inside an explicit transaction.
- `no-explain-tests-exist` — Searches for `EXPLAIN|ANALYZE|index|GIN` and for `@>` returned zero matches across the visible test file `tests/test_pg.py`, so there is currently no automated plan assertion to extend.
