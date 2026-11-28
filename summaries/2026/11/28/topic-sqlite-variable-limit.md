---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Why feeding a large `node_ids` list into an `IN (...)` clause can raise, and what chunking strategies exist.

## Why a large `node_ids` list in an `IN (...)` clause can raise

### The pattern in this codebase

The clearest example is `reasons/api.py:54-56`:

```python
placeholders = ",".join("?" * len(node_ids))
f"SELECT node_id, tag FROM node_tags WHERE node_id IN ({placeholders})",
```

For every entry in `node_ids`, a `?` bind parameter is emitted. The resulting SQL is `... IN (?,?,?,...)` with `len(node_ids)` parameters. When `node_ids` is passed from a caller (e.g., a CLI flag, an MCP tool like `reasons/mcp_server.py:223 nogood(node_ids)` or `reasons/mcp_server.py:420 propose_nogood(node_ids)`), the caller controls that length — and the `api.py` function does no batching or truncation.

### Why the driver rejects it

Both persistence layers in this repo use drivers with hard parameter-per-statement limits:

- **SQLite** (`reasons/storage.py`, `import sqlite3`): `sqlite3` enforces `SQLITE_MAX_VARIABLE_NUMBER`. Historically this is **999**; modern builds default to **32766**, but it is still finite. Exceeding it raises `sqlite3.OperationalError: too many SQL variables`.
- **PostgreSQL** (`reasons/pg.py`, `import psycopg`): psycopg v3 / the wire protocol caps a single statement at **65535** parameters. Exceeding it raises a programming/protocol error.

Note that `find_sqlite_parameter_limit_references` found **no** guard rails in the codebase — only an unrelated `999999` in `tests/test_metadata_extended.py`. So the `IN (...)` construction at `reasons/api.py:56` is unprotected against this failure mode.

### Other consequences beyond the exception

Even below the limit, a very wide `IN` list:
- forces the query planner to build a large disjunction expression tree (`reasons/api.py:897` and `tests/test_pg.py:1085` show the same shape, though the latter is a small hardcoded two-element list, so it's fine),
- increases parse time and bind overhead on every call,
- makes prepared-statement caches thrash (each distinct length produces a distinct SQL string).

## Chunking strategies

### 1. Sub-batch the IDs and iterate (already modeled in this repo)

The canonical batching loop in this codebase lives in `reasons/contradictions.py:158-163` and `reasons/propose_update.py:309-313`:

```python
for i in range(0, len(belief_ids), batch_size):
    batch = belief_ids[i:i + batch_size]
```

The same pattern works for SQL `IN (...)` calls: pick `batch_size` below the driver limit (e.g., 500 for SQLite for safety across builds, 30000 for PostgreSQL), issue N small queries, and merge results in Python. For `reasons/api.py:56`, that means iterating over `node_ids` in slices and concatenating `node_tags` rows.

### 2. PostgreSQL `= ANY(%s)` with an array parameter

`reasons/pg.py` uses psycopg v3, which supports passing a Python `list` as an array parameter. Replacing `WHERE node_id IN (%s,%s,...)` with `WHERE node_id = ANY(%s)` uses **one** parameter regardless of list length, sidestepping the 65535 limit entirely. This is the idiomatic PG fix and would be worth introducing in any new raw-SQL helpers in `reasons/pg.py`.

### 3. SQLite JSON1 `json_each`

For `reasons/storage.py` / `reasons/api.py`, a single JSON parameter can drive an `IN` set:

```sql
WHERE node_id IN (SELECT value FROM json_each(?))
```

This works on SQLite builds with JSON1 (included by default since 3.38). It reduces the parameter count to 1 and is consistent with the codebase's existing reliance on JSON columns (`metadata_json`, `antecedents_json`, etc.).

### 4. Temporary table + join

For very large lists or repeated lookups, bulk-insert IDs into a `TEMP` table (itself batched via `executemany`), then `JOIN` against it. This trades round trips for bounded parameter counts and is efficient when reused across multiple queries in the same transaction.

### 5. CTE with `VALUES` (still bounded, but pairs with chunking)

`WITH ids(v) AS (VALUES (?),(?),...)` still consumes one parameter per value, so it doesn't remove the limit — but it composes well with chunking (issue K CTEs of ≤N rows each) and is a useful trick when you also need to preserve order or add per-ID annotations.

### What the observations do not show

The snippet from `reasons/api.py:54-56` shows the construction site but not the surrounding function signature, so we cannot verify whether callers already pre-chunk. Similarly, `find_chunking_helpers` shows the `contradictions.py` / `propose_update.py` batch loops but **no existing SQL-side chunking helper** — so unless a caller pre-slices, the `IN (...)` construction in `api.py` is the failure point.

## Topics to Explore

- [function] `reasons/api.py:54` — The `node_ids` → `placeholders` construction; inspect the full function to confirm no caller-side batching.
- [function] `reasons/contradictions.py:158` — The existing `for i in range(0, len(...), batch_size)` pattern that could be generalized into a shared SQL chunker.
- [file] `reasons/pg.py` — Search for whether any query already uses `= ANY(%s)` versus `IN (%s, %s, ...)`; the mix determines how much refactoring is needed.
- [general] `sqlite-parameter-limit-tuning` — Whether the deployment target can raise `SQLITE_MAX_VARIABLE_NUMBER` at build time, and what the actual limit is on the target Python/SQLite version.
- [general] `mcp-tool-input-limits` — Whether MCP tools like `nogood` and `propose_nogood` in `reasons/mcp_server.py` cap their incoming `node_ids` length before hitting persistence.

## Beliefs

- `dynamic-in-clause-builds-one-placeholder-per-node-id` — `reasons/api.py:54` constructs `placeholders` by joining one `?` per element of `node_ids`, so the bind-parameter count equals `len(node_ids)`.
- `sqlite-backed-api-has-no-parameter-limit-guard` — No references to `SQLITE_MAX_VARIABLE`, `999`, or `32766` exist outside an unrelated test, so nothing in `reasons/storage.py` or `reasons/api.py` prevents oversized `IN` lists.
- `storage-uses-sqlite-driver` — `reasons/storage.py` initializes `self.conn = sqlite3.connect(...)`, so `reasons/api.py:56` queries run under SQLite's parameter limit.
- `pg-uses-psycopg-v3` — `reasons/pg.py` requires `psycopg[binary]>=3.1`, whose server-side statement parameter cap (65535) applies to `IN` clauses built with `%s` placeholders.
- `batch-loop-pattern-requires-manual-chunking` — The `for i in range(0, len(ids), batch_size)` loop in `reasons/contradictions.py:158` and `reasons/propose_update.py:309` is applied only to LLM calls, not to SQL `IN` constructions, so SQL callers must chunk themselves.
