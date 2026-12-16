---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Broader search for dynamic SQL, `executemany`, and query construction that could approach the 999/32766 limit.

# Broader Search: Dynamic SQL, `executemany`, and the 999/32766 Limit

## Summary of the search

The repository search surfaced **one** `executemany` call, **one** unambiguously constructed `IN (...)` placeholder list, **zero** references to the actual parameter-limit constants (`999`, `32766`, `SQLITE_MAX_VARIABLE_NUMBER`), and several f-string SQL builders that expand column lists or `WHERE` fragments. The literal `999` / `32766` numbers that *did* match are unrelated `fidelity_threshold` defaults in `reasons/embeddings.py:46` and `reasons/cli.py:3958` — **not** database parameter limits.

This means: **the codebase does not defensively guard against the limit.** There is no constant, no chunker, and no comment acknowledging it. Any protection has to come from how each call site uses its arguments.

## What the observations actually show

### 1. The most direct risk — `reasons/api.py:54-56`

```python
placeholders = ",".join("?" * len(node_ids))
"SELECT node_id, tag FROM node_tags WHERE node_id IN ({placeholders})"
```

This is the textbook SQLite 999-parameter trap:

- SQLite's historical default (`SQLITE_MAX_VARIABLE_NUMBER`) is **999**; since 3.32 the default is **32766**.
- The placeholders scale linearly with `len(node_ids)`.
- There is **no chunking** visible between line 54 and the execute call — the query is built and executed in one shot.
- The caller isn't shown, so we can't confirm whether `node_ids` is itself bounded upstream.

If `node_ids` can exceed 999 (or 32766 on newer SQLite builds), this is the single most likely place to raise `sqlite3.OperationalError: too many SQL variables`.

### 2. `executemany` — `reasons/embeddings.py:392`

Only one occurrence. This is very likely a bulk insert/update of embedding vectors. In SQLite, `executemany` runs the statement once per parameter tuple — it does **not** synthesize one giant multi-row `VALUES` clause — so it is generally immune to the variable-count limit *provided the per-row parameter count is small*. Without the surrounding code we can't see the column count, but embeddings rows are typically `(node_id, model, dim, vector_blob, text_hash, embedded_at)` — six params — well under any limit. **Verdict: probably safe, but worth verifying the column count.**

### 3. Dynamic `WHERE` builders — `reasons/pg.py:1223-1236`

```python
count_params = list(params)
f"SELECT COUNT(*) FROM rms_nodes n WHERE {where}"
...
query_params = list(params)
f"SELECT n.id, n.text, n.truth_value, n.metadata, ..."
```

These are the largest dynamic-query sites in the read region. `where` is interpolated as raw SQL and `params` is a Python list. **The key question is how `where` is assembled upstream** — if `where` contains an `IN (...)` subquery whose placeholders are appended to `params`, then the parameter count scales with caller input. Since this is PostgreSQL, the limit is **65535 per statement**, not 999/32766, so the practical ceiling is much higher — but still finite. This warrants inspection of whatever method builds `where`.

### 4. Dynamic `SET` builders — `reasons/pg.py:2367` and `2777`

```python
f"UPDATE rms_nodes SET {', '.join(ts_updates)} ..."   # line 2367
f"UPDATE rms_nodes SET {', '.join(set_parts)} ..."    # line 2777
```

These grow with **the number of updated columns**, not the number of rows. Because each update touches a handful of named columns, the parameter count stays small. They are not a realistic path to the limit — flagged for completeness only.

### 5. Non-issues (important to rule out)

- **`reasons/storage.py:save()`** (read across ~500 lines) issues a separate `INSERT INTO nodes (...) VALUES (?, ...)` per row and a separate insert per justification. So even a billion-node network will *not* exceed the variable limit through `save()` — it will simply be slow. Bulk insert here is one row per statement, not many.
- **`tests/conftest.py:68`** and **`tests/test_pg.py:559`** use `f"DELETE FROM {table} WHERE domain_id = %s"` — table name is interpolated, but the value is a single parameter. Safe (modulo the table-name injection, which is a different class of bug and out of scope).
- **`reasons/api.py:897`** uses `NOT IN (SELECT DISTINCT ...)` — the IN-list is produced by a subquery, not by parameter expansion, so it does not consume parameters per row.

## Bottom line

- **Known, concrete risk:** `reasons/api.py:54-56` — unbounded `IN (...)` on SQLite, no chunking. If `node_ids` is ever supplied by a caller that aggregates across a whole network, this will break around 999 or 32766 rows depending on SQLite build.
- **Possible risk, need context:** `reasons/pg.py:1223-1236` — depends on how `where` and `params` are built; PostgreSQL's limit (65535) is larger but still finite.
- **Non-issue:** `executemany` in `reasons/embeddings.py:392` is per-row, and `storage.save()` uses per-row executes.
- **Missing from observations:** the caller of `api.py:54`, the caller/constructor of `where` in `pg.py:1223-1236`, the definition of `params` near `reasons/api.py:6355`, and the surrounding body of `embeddings.py` around line 392. These four unknowns are what would let us either clear or escalate each site.

## Topics to Explore

- [function] `reasons/api.py:54` — Find the enclosing function and every caller; determine whether `node_ids` is bounded before it reaches the `IN (...)` builder, or whether chunking is needed.
- [function] `reasons/pg.py:1223` — Identify the method that builds `where` and `params`; confirm whether `where` ever contains an `IN (...)` clause whose placeholder count grows with user input.
- [file] `reasons/embeddings.py` — Open around line 392 to confirm the `executemany` parameter tuple width and whether rows are pre-chunked / batched.
- [general] `sqlite-parameter-limit-chunking` — Check whether any helper (in `reasons/`, `tests/`, or utility modules) chunks IDs into ≤999/≤32766 batches before querying; this determines whether `api.py:54-56` is a latent bug or an already-handled edge.
- [general] `postgres-placeholder-count-audit` — Grep `pg.py` for every `p = ",".join(["%s"] * ...)` style construction to confirm no other `IN (...)` builder scales with input size.

## Beliefs

- `api.py:54-56` is the only placeholders string built from a runtime-length collection that is inserted directly into an `IN (...)` clause.
- `storage.py:save` performs per-row `INSERT` statements rather than multi-row `VALUES` or `executemany`, so bulk instance counts do not threaten the SQLite parameter limit through that path.
- `embeddings.py:392` is the sole `executemany` call in the codebase, and is therefore the only place where a naive switch to a single multi-row `VALUES` statement would introduce a new parameter-count risk.
- `pg.py` `SET` clauses at lines 2367 and 2777 grow with column count, not row count, so they cannot realistically reach PostgreSQL's 65535-parameter ceiling.
- No constant, comment, or helper in the observed matches references `999`, `32766`, or `SQLITE_MAX_VARIABLE_NUMBER`; the numeric matches for `999` are unrelated fidelity thresholds.
