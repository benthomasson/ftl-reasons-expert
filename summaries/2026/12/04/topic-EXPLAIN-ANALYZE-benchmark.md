---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Add a benchmark script that runs `EXPLAIN (ANALYZE, BUFFERS)` against realistic row counts for `rms_justifications` to confirm whether BitmapOr of both GIN indexes is chosen.

# Adding a `BitmapOr` GIN Benchmark for `rms_justifications`

## Why this exists

`reasons/pg.py` declares **two** JSONB GIN indexes on the same table:

- `reasons/pg.py:85` — `idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents)`
- `reasons/pg.py:86` — `idx_rms_justifications_outlist ON rms_justifications USING gin(outlist)`

Both columns are queried with `@>` / `?` style predicates inside the EXISTS/NOT EXISTS subqueries around `reasons/pg.py:1184‑1232` (e.g. the `(EXISTS (SELECT 1 FROM rms_justifications j, ...) OR EXISTS (SELECT 1 FROM rms_justifications j, ...))` blocks at lines **1211–1214**). When a WHERE clause ORs a predicate on `antecedents` with a predicate on `outlist`, the ideal plan is `BitmapOr` over two `Bitmap Index Scan` children (one per GIN index) followed by a single `Bitmap Heap Scan` — vs. two separate index scans, a seq scan, or an index scan on only one of the two.

At small row counts PostgreSQL will always fall back to a Seq Scan; there is no coverage today that shows the planner actually picks the two-index BitmapOr path once the table crosses the tipping point. That is exactly what this benchmark script needs to prove.

## What the observations tell us (and what they don't)

What is present in the observations:

| Fact | Source |
|---|---|
| Table DDL for `rms_justifications` with `antecedents` / `outlist` JSONB columns | `reasons/pg.py:41‑51` |
| Both GIN indexes created in `INDEXES` script | `reasons/pg.py:85‑86` |
| Query templates that OR-together predicates over those JSONB columns | `reasons/pg.py:1184, 1194, 1211‑1214, 1266, 700, 962` |
| `init_db()` runs the raw `SCHEMA` + `INDEXES` scripts | `reasons/pg.py:151‑165` |
| Isolation pattern (unique `domain_id` per test, deletes on teardown) | `tests/conftest.py:16‑40` |
| Package entry points / optional dependency (`psycopg[binary]>=3.1`) | `pyproject.toml:22, 13` |

What is **missing** and blocks a complete, self-contained script:

1. **The exact query under test.** No SQL string in the observations selects from `rms_justifications` with a plain `WHERE antecedents @> ... OR outlist @> ...`. The OR-together pattern at `reasons/pg.py:1211‑1214` is inside EXISTS/UNION-style subqueries — that shape rarely produces a BitmapOr because the planner can rewrite it. To trigger BitmapOr, the benchmark has to construct a flattened query like:
   ```sql
   SELECT id FROM rms_justifications
   WHERE antecedents @> %s::jsonb OR outlist @> %s::jsonb
   ```
   which is what the EXISTS blocks effectively reduce to at the row level. This is a **judgment call** we should document in the script.
2. **A "realistic row count."** Nothing in the observations tells us the production scale. Express it as a tunable `--rows` default (e.g. 100k / 500k / 1M) so the benchmark can sweep across the tipping point.
3. **Existing benchmark / `EXPLAIN` harness.** The repo grep for `benchmark|bench|EXPLAIN` returned zero matches, and there is no `scripts/` directory referenced anywhere — the script will be the first of its kind.
4. **CI wiring.** There is no hook that runs the script automatically; the pattern used by `tests/conftest.py` (guard on `DATABASE_URL`, skip otherwise) is the natural model.

## Shape of the script

Place it at `scripts/bench_gin_bitmap_or.py` (new top-level `scripts/` dir; `pyproject.toml:22` currently exposes only `reasons` and `reasons-mcp`, so add a `[project.scripts]` entry only if desired). It should mirror the fixture style already in `tests/conftest.py:16‑40`:

1. **Resolve a connection.** `os.environ["DATABASE_URL"]` — same guard as `tests/conftest.py:15`. Skip/fail cleanly when unset.
2. **Create an isolated domain.** Generate a `uuid.uuid4()` exactly like `tests/conftest.py:20‑24`, then instantiate `PgApi(conninfo, domain_id)` (constructed via `reasons/pg.py:97‑108`) and call `init_db()` (`reasons/pg.py:151`) so the `SCHEMA` and `INDEXES` — and therefore the two GIN indexes at lines **85‑86** — are created if they do not exist. The index names matter: the assertion should look for `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` inside the plan.
3. **Seed N rows.** Bypass the per-row `_add_node_raw` loop (~`reasons/pg.py:191‑205`) because that would be far too slow at 1M rows. Instead, insert directly from the same cursor using `executemany` or `COPY`:
   - `rms_nodes` rows first — FK at `reasons/pg.py:50` requires the parent to exist.
   - Then `rms_justifications` rows with JSONB antecedents/outlist spread across a realistic distribution (a long tail of small `["a:N"]` arrays plus a small head of hot tokens, so the GIN selectivity is not degenerate).
   - Commit, then `ANALYZE rms_justifications;` — **required** before `EXPLAIN (ANALYZE, ...)` gives stable planner estimates.
4. **Run the plan.** Use `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` on a query whose WHERE clause contains a `@>` on `antecedents` OR a `@>` on `outlist`. Using `BUFFERS` is important — it is the only signal that both indexes were actually read (each `Bitmap Index Scan` node will show `Shared Hit Blocks` > 0, and both parents should appear under the same `BitmapOr`).
5. **Assert / report.** Parse the returned JSON: walk `Plan` nodes and flag `succeeded = any(n["Node Type"] == "BitmapOr" and len(n["Plans"]) == 2 and {p["Index Name"] for p in n["Plans"]} == {"idx_rms_justifications_antecedents", "idx_rms_justifications_outlist"})`. Print the raw plan on failure so a reviewer can see whether the planner chose `Seq Scan`, a single index, or something else.
6. **Sweep (optional).** Accept `--rows 100000,500000,1000000` and print a table of `(rows, chosen_plan, buffers)` so we can pinpoint the row count where the planner flips to BitmapOr.
7. **Cleanup.** Copy the `DELETE FROM rms_justifications WHERE domain_id = %s` cascade from `tests/conftest.py:26‑34` so the benchmark leaves the cluster clean.

## What a successful run looks like

The plan for the candidate query should ideally read:

```
Bitmap Heap Scan on rms_justifications
  ->  BitmapOr
        ->  Bitmap Index Scan on idx_rms_justifications_antecedents
        ->  Bitmap Index Scan on idx_rms_justifications_outlist
```

Until the script proves this, the indexes at `reasons/pg.py:85‑86` are not *jointly* verified — at most one may be used individually, and the OR-of-two-JSONB predicates at `reasons/pg.py:1211‑1214` may be silently degenerating into a Seq Scan in production.

## Topics to Explore

- [file] `reasons/pg.py` — Contains both the schema at lines 41–51 and the two GIN indexes at lines 85–86; the benchmark seeds exactly these objects
- [function] `reasons/pg.py:init_db` — Idempotently creates the schema and both GIN indexes; the benchmark must call it before seeding
- [function] `reasons/pg.py:PgApi._add_node_raw` — Shows the canonical insert path for `rms_justifications`; a benchmark should bypass it via bulk INSERT/COPY for scale
- [general] `gin-bitmapor-plan-shape` — How PostgreSQL builds `BitmapOr` over two GIN indexes and what `BUFFERS` output confirms both were read
- [general] `jsonb-gin-statistics` — Why `ANALYZE rms_justifications` is required before EXPLAIN for JSONB GIN plans, and what `default_statistics_target` does to them

## Beliefs

- `rms_justifications-has-two-gin-indexes` — `rms_justifications` gets one GIN index on `antecedents` (`reasons/pg.py:85`) and one on `outlist` (`reasons/pg.py:86`), both created unconditionally by `init_db()`.
- `antecents-outlist-or-requires-bitmapor` — For the planner to use both GIN indexes in a single query, the WHERE clause must carry an OR between a `@>` predicate on `antecedents` and a `@>` predicate on `outlist`; otherwise only one index is eligible.
- `no-existing-explain-harness` — No file in the repository currently contains `EXPLAIN`, `ANALYZE`, `BUFFERS`, or `BitmapOr`, so this benchmark is the first plan-level check in the project.
- `benchmark-requires-database-url` — The existing test infra (`tests/conftest.py:15`) treats `DATABASE_URL` as the sole PostgreSQL gate; the benchmark should reuse the same guard and the unique-`domain_id` cleanup pattern at `tests/conftest.py:20‑34`.
- `init_db-enables-gin-plans` — `PgApi.init_db` (`reasons/pg.py:151‑165`) is the only code path that executes the `INDEXES` script, so any benchmark or test that wants the GIN indexes to exist must call `init_db` first.
