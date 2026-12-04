---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Query `pg_stat_user_indexes` for `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` to verify both are actually scanned at runtime.

# Verifying That `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` Are Actually Scanned

## 1. What the observations establish

Both GIN indexes are declared in the `INDEXES` DDL block:

- `reasons/pg.py:85` — `CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents);`
- `reasons/pg.py:86` — `CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist ON rms_justifications USING gin(outlist);`

That block is a single string executed inside `PgApi.init_db` via `cur.execute(INDEXES)` (the `INDEXES` name is bound near `reasons/pg.py:79`, and used in `init_db`). So on any database where `init_db()` has run, **both indexes exist** — even on pre-existing tables, thanks to `IF NOT EXISTS`. The DDL guarantees existence; it does **not** guarantee the planner ever picks them.

Nothing in the codebase currently reads catalog statistics:

- `find_pg_stat_user_indexes_usage` → `total_count: 0`
- `find_index_related_tests` → `total_count: 0`

So there is **no existing instrumentation** for this. Any verification is ad-hoc, either via a SQL client or a new test.

## 2. The query to run

`pg_stat_user_indexes` is a system view that reports cumulative counters per user index. The minimal query is:

```sql
SELECT
    schemaname,
    relname         AS table,
    indexrelname    AS index,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE indexrelname IN (
    'idx_rms_justifications_antecedents',
    'idx_rms_justifications_outlist'
);
```

On PostgreSQL 16+ you can also select `last_idx_scan` to see the most recent scan timestamp.

Interpretation:

| Column | Meaning |
|---|---|
| `idx_scan` | Number of times this index was chosen by the planner (cumulative). `0` ⇒ never used since the last stats reset. |
| `idx_tup_read` | Index entries returned by the index scan. Non‑zero ⇒ the planner picked it and the scan produced rows. |
| `idx_tup_fetch` | Heap rows fetched afterwards (irrelevant for index-only-ish GIN reads, but useful for detecting large postings). |

That view is backed by `pg_stat_all_indexes`, which in turn is populated by the collector process (`track_counts = on`, the default). If `track_counts` is off, or the server hasn't been running long, the counters will be misleading.

## 3. Why a single `pg_stat_user_indexes` read is not sufficient

`idx_scan` is **cumulative across all queries touching `rms_justifications`** since the last counter reset. A non-zero value proves the index was *used at some point*, but not that it was used by *the query you care about*. The workflow that actually answers the question is:

1. Reset counters for the table (PostgreSQL ≥ 9.3):
   ```sql
   SELECT pg_stat_reset_single_table_counters('rms_justifications'::regclass);
   ```
2. Run exactly one workload of interest — e.g. `PgApi.add_justification` or the queries at `reasons/pg.py:276`, `:962`, `:1211`, `:1875`.
3. Re-run the `pg_stat_user_indexes` query above.
4. For a conclusive answer, run `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` on the exact SQL with representative parameters and inspect the plan node for `Bitmap Index Scan on idx_rms_justifications_antecedents`.

`pg_stat_user_indexes` cannot, by itself, tell you *which* query used the index — that requires `pg_stat_statements`, or the plan-level `EXPLAIN` check.

## 4. The two GIN-specific caveats

- **GIN `fastupdate`**: both indexes are created with default options, so `FASTUPDATE=on`, meaning new tuple entries go to a pending list. This delays visibility to `idx_scan` slightly (entries are eventually folded into the main structure), and inflates `idx_tup_read` variance. Not a correctness issue, but worth knowing if a check is run immediately after a bulk insert from `_add_node_raw` (`reasons/pg.py:~180-195`) or `add_justification` (`reasons/pg.py:~320-330`).
- **GIN only fires for specific operators**: `jsonb` GIN indexes built with the default `jsonb_ops` class are consulted by `@>`, `<@`, `?`, `?|`, `?&`. A query that expands the array with `jsonb_array_elements` / `jsonb_array_elements_text` **cannot use the index** — it must read the whole table. This is a real risk here, because several of the touched queries look like joins to `jsonb_array_elements_text`:

  - `reasons/pg.py:1211` — `"(EXISTS (SELECT 1 FROM rms_justifications j, "` (implied lateral/`jsonb_array_elements` join on the next line)
  - `reasons/pg.py:1875` and `:1883` — `"FROM rms_justifications j, "` (same pattern)

  If the actual predicates are `EXISTS (SELECT 1 FROM jsonb_array_elements_text(j.antecedents) a WHERE a = %s)`, the GIN index will **never** be chosen and `idx_scan` will stay at `0` for those code paths. That is exactly the kind of finding `pg_stat_user_indexes` exposes.

## 5. What the observations do not cover

- The actual `WHERE` predicate lines for the queries around `:276`, `:962`, `:1211`, `:1875`, `:1894` are not visible — only the `FROM`/`JOIN` line is captured. Without those predicates you cannot predict which queries *should* use the GIN indexes; the runtime `idx_scan` result is the only signal.
- The server's `postgresql.conf` (`track_counts`, `autovacuum`, `default_statistics_target`) is not in scope.
- Whether `ANALYZE` has ever been run on `rms_justifications` — without statistics the planner may reject the GIN index even when the operator is compatible.
- Whether `domain_id` selectivity defeats the GIN path: queries like `reasons/pg.py:1383` (`WHERE domain_id = %s`) would go through `idx_rms_justifications_node` or a DOMAIN scan, not a GIN scan — so low `idx_scan` on the GIN indexes there is expected and correct.

## 6. Recommended workflow (concise)

1. In a shell connected to the target DB:
   ```sql
   SELECT pg_stat_reset_single_table_counters('rms_justifications'::regclass);
   ```
2. Exercise one code path (e.g. call `PgApi.add_justification`, which reaches the query at `reasons/pg.py:700` / `:1454` / `:1875`).
3. Re-run the `pg_stat_user_indexes` select above.
4. For each zero row, take the corresponding SQL from `reasons/pg.py` (line range in the `locate_rms_justifications_table_queries` output), substitute real parameters, and run `EXPLAIN (ANALYZE, BUFFERS)` to see whether the planner rejected the GIN index — or whether the query uses an operator the GIN index can't serve.

## Topics to Explore

- [file] `reasons/pg.py` — Read the full SQL strings at lines ~250–280, ~940–980, ~1180–1240, ~1860–1900 to see whether the predicates use GIN-compatible `@>`/`?` operators or `jsonb_array_elements_text` unnesting that bypasses the indexes.
- [function] `reasons/pg.py:PgApi.init_db` — Confirms the `INDEXES` DDL (including lines 85–86) is applied; note the `IF NOT EXISTS` behavior on pre-existing deployments.
- [general] `pg-stat-user-indexes-vs-explain-analyze` — Understand why catalog counters lag behind actual per-query plans (fastupdate, cumulative counts, `track_counts`), and pair them with `EXPLAIN (ANALYZE, BUFFERS)`.
- [general] `gin-operator-classes-for-jsonb` — Why `jsonb_ops` GIN supports `@>` but not unnest-based membership checks; relevant to deciding whether these two indexes are useful at all for the existing queries.
- [general] `pg-stat-reset-single-table-counters` — The workflow to isolate a single code path from cumulative counters before re-reading `pg_stat_user_indexes`.

## Beliefs

- `rms-justifications-indexes-created-by-init-db` — Both GIN indexes are declared in the `INDEXES` string at `reasons/pg.py:85-86` and applied by `PgApi.init_db` via `cur.execute(INDEXES)`.
- `pg-stat-user-indexes-not-wired-into-codebase` — There is no code that queries `pg_stat_user_indexes`; verification requires an external SQL client or a new test.
- `gin-requires-containment-operators` — `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` are only consulted by the planner for operators like `@>`, `?`, `?|`, `?&`, not for `jsonb_array_elements_text` unnesting.
- `idx-scan-is-cumulative-per-table` — `pg_stat_user_indexes.idx_scan` aggregates across all queries touching `rms_justifications` until `pg_stat_reset_single_table_counters` is called, so attribution requires reset-then-replay.
- `fastupdate-on-by-default` — Both GIN indexes are created without `WITH (fastupdate = off)`, so inserts go to a pending list first, delaying the appearance of the index in `idx_scan` after bulk writes.
