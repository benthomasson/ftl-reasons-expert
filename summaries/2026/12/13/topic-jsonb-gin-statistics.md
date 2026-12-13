---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Why `ANALYZE rms_justifications` is required before EXPLAIN for JSONB GIN plans, and what `default_statistics_target` does to them

# Why `ANALYZE` First, and What `default_statistics_target` Does

## First, a caveat from the observations

The searches returned **zero** matches for `ANALYZE rms_justifications`, `default_statistics_target`, and `EXPLAIN` in the codebase. So this is **not** something the app does — it's a manual PostgreSQL workflow (psql, psycopg ad‑hoc, etc.) you run against a database the app created.

What the observations *do* confirm is the schema that this workflow is relevant to:

- `reasons/pg.py:41` — `rms_justifications` table with `antecedents JSONB` and `outlist JSONB` columns.
- `reasons/pg.py:85` — `CREATE INDEX ... USING gin(antecedents)`.
- `reasons/pg.py:86` — `CREATE INDEX ... USING gin(outlist)`.
- `reasons/pg.py:3272` — a query that actually uses the GIN operator: `antecedents @> %s::jsonb OR outlist @> %s::jsonb`.
- `reasons/pg.py:1676` — another `outlist @> %s::jsonb` query.

Those `@>` operators are the only ones in the codebase that can use the GIN indexes above (the `jsonb_array_elements_text` usages at 1212/1215/1878/1886 are unnesting, not index-scannable). Everything else (`=`, `!=`) uses the B‑tree index at `reasons/pg.py:81`.

So the question is really: *"When I run `EXPLAIN` on one of those `@>` queries against a freshly-created `rms_justifications`, why is the plan bad unless I run `ANALYZE` first?"*

## Why `ANALYZE` must come before `EXPLAIN`

`EXPLAIN` does not compute statistics — it only *reads* what the planner already has. Those inputs are:

1. `pg_class.reltuples` / `relpages` (row count & size estimate)
2. `pg_statistic` rows for the columns being filtered
3. GUC defaults for missing stats (`DEFAULT_CONTAINMENT_SELECTIVITY`, MCV/histogram defaults)

`init_db()` (`reasons/pg.py:110–146`) only issues `CREATE TABLE` and `CREATE INDEX`. **Neither populates `pg_statistic`.** Autovacuum hasn't fired yet on a fresh DB. So at that moment:

- `reltuples = -1` (or 0)
- There is no `most_common_vals` / `n_distinct` / histogram for `antecedents` or `outlist`

For a JSONB `@>` predicate with no stats, the planner falls back to a hardcoded containment selectivity constant (very small, on the order of `0.001`). That guess drives two bad outcomes for GIN:

- **Seq-scan path**: the planner assumes a full scan is cheap because it thinks `reltuples` is tiny → `EXPLAIN` shows `Seq Scan` and the GIN index is silently unused.
- **Bitmap path**: the planner may over‑ or under‑estimate the number of matching posting lists → wrong cost, expensive bitmap heap scan.

`ANALYZE rms_justifications` fixes both: it updates `reltuples` and writes `pg_statistic` entries for `antecedents`/`outlist` (most-common values, `[]` frequency, `n_distinct`, null fraction). Only then does `EXPLAIN` reflect what a real GIN bitmap scan will actually cost.

> Rule of thumb: run `ANALYZE rms_justifications` (or `VACUUM ANALYZE`) after `init_db()` and after any bulk import, *before* you trust an `EXPLAIN`.

## What `default_statistics_target` changes

`default_statistics_target` is a *planner* GUC (`postgresql.conf`, or per‑session `SET`, or per‑column via `ALTER TABLE ... SET STATISTICS`). Its default is **100**. It controls, per column, how many values `ANALYZE` collects into `pg_statistic`:

- `target` = number of histogram bins, and the MCV list length (roughly `target` entries).
- `0` → no stats for that column (planner falls back to constants — exactly the bad case above).
- `-1` → inherit (table → column → server).
- Max `10000`.

For `rms_justifications.antecedents` / `.outlist` specifically:

| Effect of a higher target | Effect of a lower target |
|---|---|
| More MCVs capture common JSONB values (e.g. `[]`, `["x","y"]`) → more accurate `n_distinct` and containment selectivity | Fewer samples; rare JSONB values are lumped into "not common" → containment selectivity is overestimated |
| Better GIN bitmap cost estimates in `EXPLAIN` → correct index usage more reliably | GIN index may look more expensive than seq scan and be skipped |
| `ANALYZE` gets slower, `pg_statistic` bloats | `ANALYZE` is fast, stats lighter |

It does **not** affect:

- GIN index build or size (`fastupdate`, `gin_pending_list_limit`, `jsonb_path_ops` opclass)
- The `gin_fuzzy_search_limit` safety net
- The choice of `jsonb_ops` vs `jsonb_path_ops` (both are still planner-relevant, but via operator support, not stats)

The practical takeaway for this schema: if you frequently run the `@>` queries at `reasons/pg.py:3272` and `:1676` against a large `rms_justifications`, `ALTER TABLE rms_justifications ALTER COLUMN antecedents SET STATISTICS 500;` (and same for `outlist`), then `ANALYZE`, gives the planner enough MCV data to choose a GIN bitmap scan confidently — especially after bulk loads that skew toward a few common JSONB array values.

## Topics to Explore

- [file] `reasons/pg.py` — `init_db` builds schema + GIN indexes but never runs `ANALYZE`; consider adding it at end of `init_db`
- [function] `reasons/pg.py:init_db` — Where the GIN indexes at lines 85–86 are created; the natural place to attach post-init statistics
- [general] `jsonb_path_ops-vs-jsonb_ops` — The two GIN opclasses for JSONB differ in operator coverage and index size; both currently default to `jsonb_ops`
- [general] `gin-fastupdate-and-pending-list` — `fastupdate`/`gin_pending_list_limit` affect GIN maintenance and scan cost but not planner statistics
- [general] `autovacuum-analyze-thresholds` — Why a freshly-loaded `rms_justifications` may still have no stats even after `init_db` returns

## Beliefs

- `jsonb-gin-indexes-can-serve-containment` — The GIN indexes at `reasons/pg.py:85-86` are usable by the `@>` predicates at `reasons/pg.py:1676` and `:3272`.
- `app-never-runs-analyze-or-explain` — Neither `pg.py` nor any other file in the observations issues `ANALYZE` or `EXPLAIN`.
- `init-db-does-not-produce-statistics` — `init_db` (`reasons/pg.py:110`) creates tables and indexes but leaves `pg_statistic` empty for `rms_justifications`.
- `default-statistics-target-is-a-column-guc` — `default_statistics_target` controls MCV/histogram sample size per column and is not set anywhere in the codebase.
- `jsonb-columns-default-to-jsonb-ops` — The GIN indexes use the default `jsonb_ops` opclass (no `USING gin(... jsonb_path_ops)` in `reasons/pg.py:85-86`), so `?`, `?|`, `?&`, `@>`, `<@` are all index-supportable.
