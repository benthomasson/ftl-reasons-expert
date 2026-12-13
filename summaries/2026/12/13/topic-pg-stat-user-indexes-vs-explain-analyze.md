---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Understand why catalog counters lag behind actual per-query plans (fastupdate, cumulative counts, `track_counts`), and pair them with `EXPLAIN (ANALYZE, BUFFERS)`.

# Why Catalog Counters Lag Behind Actual Plans — and How EXPLAIN (ANALYZE, BUFFERS) Closes the Gap

## Honest scoping note

The gathered observations do **not** contain any direct implementation of `fastupdate`, `track_counts`, `pg_stat` reads, or `EXPLAIN (ANALYZE, BUFFERS)` in the Postgres backend. All three greps (`fastupdate`, `track_counts`, `pg_stat|n_tup|...`) returned **zero matches**, and the `EXPLAIN|ANALYZE|BUFFERS` hits are all about the belief system's `explain_node` (`reasons/api.py:1104`, `reasons/cli.py:654`, `reasons/mcp_server.py:88`) — unrelated to SQL query planning.

What the codebase *does* contain that is directly relevant:

- `reasons/pg.py` defines a `PgApi` class that issues raw SQL through psycopg v3.
- The `INDEXES` DDL at `reasons/pg.py` (around lines 78–80) creates three **GIN** indexes:
  - `idx_rms_nodes_fts ON rms_nodes USING gin(to_tsvector('english', text))`
  - `idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents)`
  - `idx_rms_justifications_outlist ON rms_justifications USING gin(outlist)`
- `PgApi.search` (called from `tests/test_pg.py::TestSearch`) is the query path that hit those GIN indexes.

So the practical explanation below is the pattern that *should* be applied to this schema, backed by the DDL you can actually see.

---

## 1. Why catalog counters (`pg_stat_*`) lag

PostgreSQL exposes three different counter families that look similar but have different lag characteristics:

| Counter source | Update trigger | Typical lag |
|---|---|---|
| `pg_stat_database`, `pg_stat_user_tables` (`n_tup_ins/upd/del`, `n_live_tup`, `n_dead_tup`, `seq_scan`, `idx_scan`) | Flushed by the **pgstat collector** every ~`PGSTAT_MIN_INTERVAL` (10s live / 1s at shutdown since PG15) | Seconds |
| `pg_stat_user_indexes` (`idx_scan`, `idx_tup_read`) | Same pgstat collector | Seconds |
| GIN index contents | Index write itself, subject to `fastupdate` | Potentially many seconds / until merge |

The relevant knobs:

- **`track_counts` (GUC, default `on`)** — if it is `off`, `pg_stat_*` tables still exist but rows never accumulate; queries silently return 0. This is the classic "why is my table reported as having 0 seq_scan?" gotcha. In this codebase, **no code sets or reads `track_counts`** (grep returned nothing), so whether it is on depends entirely on the server's `postgresql.conf`.
- **`pgstat` background process** — since PG15 cumulative statistics live in shared memory and are flushed asynchronously. Even with `track_counts = on`, a query that does `SELECT * FROM pg_stat_user_tables` immediately after an INSERT will not see updated `n_tup_ins`.
- **`autovacuum`** — `n_live_tup`/`n_dead_tup` are estimates; they are refreshed by autovacuum's analyze/vacuum cycles and can be substantially wrong after a burst of DML.

The consequence for `reasons/pg.py`: any code that tried to drive caching, cardinality estimates, or "did the search hit the index" logic off `pg_stat_user_tables` / `pg_stat_user_indexes` would be wrong the moment it runs — you cannot substitute catalog counters for observational measurement.

## 2. Why GIN `fastupdate` libels your index

`fastupdate = on` is the **default** for GIN indexes (and bytea/jsonb GIN indexes). It means:

- New index entries go into an in-memory **pending list** (`gin_pending_list_limit`, default 4 MB).
- The pending list is merged into the main index either (a) at the end of the pending list exceeding the limit, or (b) during `VACUUM` / `CHECKPOINT` / `gin_clean_pending_list()`.
- While entries sit in the pending list, they are still visible to readers, **but a GIN scan must also walk the pending list**, which can be slow, and statistics (`pg_stat_user_indexes.idx_tup_read`, `idx_scan`) do not reflect the cost of walking the pending list correctly.

The three GIN indexes created at `reasons/pg.py` (`idx_rms_nodes_fts`, `idx_rms_justifications_antecedents`, `idx_rms_justifications_outlist`) are **all subject to `fastupdate`** because none of them specify `WITH (fastupdate = off)`. The consequence is concrete:

- `PgApi.search` (implemented in `reasons/pg.py`, exercised by `TestSearch` in `tests/test_pg.py`) will **miss performance visibility** — you cannot see how much pending-list work it is doing from `pg_stat_user_indexes`.
- If any code ever tried to compare "actual index size" vs "configured index size", the pending list will introduce noise.

The fix (if you ever see slow `search` calls) is not to flip `fastupdate` off globally — that hurts insert throughput — it is to **use `EXPLAIN (ANALYZE, BUFFERS)` and `pg_stat_progress_vacuum`** to see whether pending-list walking is actually the bottleneck.

## 3. Pairing with `EXPLAIN (ANALYZE, BUFFERS)`

`EXPLAIN (ANALYZE, BUFFERS)` is the *only* synchronous, single-query source of truth about what the planner actually did. It:

- Runs the query (`ANALYZE`).
- Reports **actual rows, actual time, loops, rows removed by filter, sort/hash memory** per node.
- Reports **buffer hits / reads / dirtied / written** per node — the key number for figuring out whether a `Seq Scan` or a `GIN Scan` is cheap.
- Emits `Planning Time` and `Execution Time`.

Pairing pattern that should be used against this schema:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, text FROM rms_nodes
WHERE domain_id = $1
  AND to_tsvector('english', text) @@ plainto_tsquery($2);
```

You want to run this **after** a burst of `add_node` calls (i.e., with a non-empty GIN pending list) *and* after `VACUUM` — the two plans will differ in `Buffers` and `actual rows` at the `Bitmap Heap Scan` node. `pg_stat_user_indexes.idx_scan` will not show this difference, because it only counts index lookups, not pending-list scans.

## 4. Where this codebase *should* hook in (but does not)

Walking through `reasons/pg.py`:

- `PgApi.__init__` (visible in `read_pg_py`) — opens a psycopg connection with `autocommit=False`; no `SET track_counts`, no `SET fastupdate`, no stats statement.
- `PgApi.init_db` — executes `SCHEMA` and `INDEXES`. It has **no** `ANALYZE` after index creation and **no** `VACUUM ANALYZE`; not needed at init time but shows the pattern.
- `PgApi._add_node_raw` — writes nodes and justifications, calls `_compute_truth`, calls `_log`. No observability hook.
- `PgApi.add_node` — runs an `INSERT`, a `SELECT COUNT(*)` for `premise_count`, commits. No `EXPLAIN`, no `ANALYZE`.
- `PgApi.add_justification`, `retract_node`, `assert_node` — same pattern.
- The only exposed read path (`search`, exercised by `tests/test_pg.py`) is **not** instrumented.

So the honest conclusion for **this** codebase: **there is nothing to fix in the current code, because the code does not currently read `pg_stat_*` and does not currently gate any behavior on catalog counters.** The GIN indexes it creates are exactly the ones where `fastupdate` would bite, so if someone later adds an index-health dashboard or a "cache invalidation on update" loop driven by `pg_stat_user_indexes`, that dashboard will be wrong unless it is paired with `EXPLAIN (ANALYZE, BUFFERS)` on demand.

---

## Topics to Explore

- [file] `reasons/pg.py` — Holds `SCHEMA`, `INDEXES` (the three GIN indexes at ~lines 78–80), and all `PgApi` CRUD methods; this is where any instrumentation would have to live.
- [function] `reasons/pg.py:PgApi.init_db` — The only place DDL is executed; confirm the GIN indexes are actually created with default `fastupdate = on` and no `WITH (...)` override.
- [function] `reasons/pg.py:PgApi.search` — Not shown in the snippet but referenced by `tests/test_pg.py::TestSearch`; this is the query that will exercise the `idx_rms_nodes_fts` GIN index and its pending list.
- [general] `gin-pending-list-semantics` — Understand `gin_pending_list_limit`, when the pending list merges (checkpoint vs `gin_clean_pending_list`), and why `pg_stat_user_indexes.idx_scan` under-counts work.
- [general] `pgstat-flush-interval` — Why `pg_stat_database` / `pg_stat_user_tables` lag by seconds to minutes and why `EXPLAIN (ANALYZE, BUFFERS)` is the synchronous fallback.
- [general] `explain-analyze-buffers` — How to read `Buffers: shared hit / read / dirtied` on a GIN `Bitmap Index Scan` node and distinguish pending-list work from main-index work.

## Beliefs

- `gin-indexes-default-to-fastupdate-on` — The three GIN indexes created at `reasons/pg.py` (fts, antecedents, outlist) have no `WITH (fastupdate = off)` clause, so they inherit PostgreSQL's default `fastupdate = on`.
- `pg-backend-has-no-stat-counter-reads` — `reasons/pg.py` contains zero references to `pg_stat_*`, `n_tup_*`, `n_live_tup`, `n_dead_tup`, `idx_scan`, or `seq_scan`, so the backend currently makes no decisions based on catalog counters.
- `pg-backend-has-no-explain-analyze` — No `EXPLAIN`, `ANALYZE`, or `BUFFERS` SQL is issued anywhere in `PgApi`; the grep hits in `reasons/api.py`, `reasons/cli.py`, and `reasons/mcp_server.py` are all about the belief-graph `explain_node`, not SQL planning.
- `pg-backend-has-no-track-counts-toggling` — Neither the schema nor any `PgApi` method sets `track_counts`; whether catalog counters populate at all depends solely on the server's `postgresql.conf`.
- `fastupdate-can-cause-search-scan-lag` — Because `idx_rms_nodes_fts` is a `fastupdate` GIN index, `PgApi.search` (exercised by `tests/test_pg.py::TestSearch`) must walk the pending list until merge, so its real cost is not reflected in `pg_stat_user_indexes.idx_scan`.
- `pgapi-uses-psycopg-v3-with-dict-row` — `PgApi.__init__` connects via psycopg v3 (`from psycopg.rows import dict_row`) with `autocommit=False`, so any future instrumentation (e.g., `SET track_counts = on` or a `pg_stat_*` query) must run inside an explicit transaction.
