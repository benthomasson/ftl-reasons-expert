---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: How the MCP server acquires/passes its connection (and whether `autocommit=True` is set), which is where the borrowed-connection failure originates.

# How the MCP server acquires and passes its connection

## The short version

The MCP server never acquires, holds, or passes a *connection object*. It resolves and caches a **database path string** and hands that string to the `reasons.api` layer on every tool call. The `reasons.api` layer then opens a fresh connection per call. `autocommit=True` is **never set anywhere** — the only autocommit configuration in the codebase is an explicit `autocommit=False`.

## 1. What the MCP server actually keeps

In `reasons/mcp_server.py` the only module-level state is:

```python
mcp = FastMCP("reasons")
_db: str | None = None
```

- `_db` is typed `str | None` — it is a **path**, not a `sqlite3.Connection` or `psycopg.Connection`.
- `_find_db()` resolves the path: `REASONS_DB` env var → walk upward from `os.getcwd()` for `reasons.db` → fall back to `api.DEFAULT_DB`.
- `_get_db()` lazily computes `_db = _find_db()` and returns the cached string.

So the MCP server's "connection" is really just a lazy-resolved filesystem path. There is no pool, no shared handle, and no connection lifecycle managed at this layer.

## 2. How it passes it down

Every `@mcp.tool()` in `mcp_server.py` calls into `reasons.api` with `db_path=_get_db()`, e.g.:

- `search` → `api.search(..., db_path=_get_db(), ...)`
- `show` → `api.show_node(node_id, db_path=_get_db())`
- `add` → `api.add_node(..., db_path=_get_db())`
- `list_beliefs` → `api.list_nodes(..., db_path=_get_db())`
- etc.

The import block confirms this indirection: `mcp_server.py` imports only `json`, `os`, and `from reasons import api` — **no `psycopg`, no `sqlite3`, no connection factory**. The `reasons_lib/mcp_server.py` shim is just `from reasons.mcp_server import *`.

Downstream, `reasons/api.py` opens a brand-new connection per call — the same `conn = sqlite3.connect(db_path)` pattern appears at `api.py:51`, `884`, `984`, `1015`, `1039`, `1066`, `1086`, `1898`, `2335`, `2871`, `3625`, and `5993`. There is no reuse or borrowing exposed through the MCP conduit.

## 3. Whether `autocommit=True` is set

**No.** The only hit for the string `autocommit` in the entire codebase is `reasons/pg.py:107`:

```python
self.conn = psycopg.connect(conninfo, autocommit=False)
```

So:
- The SQLite path (`reasons/api.py`) uses default `sqlite3` transaction behavior — no `autocommit=True` anywhere.
- The PostgreSQL path explicitly opts **into** manual transaction management with `autocommit=False`.

## 4. Where the borrowed-connection failure actually originates

The "borrowed connection" concept lives entirely in `PgApi.__init__` in `reasons/pg.py`:

```python
def __init__(self, conninfo, domain_id):
    _require_psycopg()
    if isinstance(conninfo, str):
        self.conn = psycopg.connect(conninfo, autocommit=False)
        self._owns_conn = True
    else:
        self.conn = conninfo
        self._owns_conn = False
    self.domain_id = str(domain_id)
```

- If `conninfo` is a **string** → `PgApi` creates its own connection with `autocommit=False` and marks it owned.
- If `conninfo` is a **connection object** → `PgApi` *borrows* it and sets `_owns_conn = False`.

The cleanup path (`reasons/pg.py`, `close()` / `__exit__`):

```python
def close(self):
    if self._owns_conn:
        self.conn.close()

def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()
    self.close()
```

Two structural consequences for borrowed connections:

1. **Not closed:** `close()` is a no-op when `_owns_conn` is `False`. Handing in a shared connection means it outlives the `PgApi` instance.
2. **Not commit-normalized on the success path:** `__exit__` only rolls back *on exception*; it does not commit or roll back on the normal path. Individual methods (e.g. `init_db`, `add_node`) call `self.conn.commit()` themselves. Because the connection is `autocommit=False`, an uncommitted or half-applied transaction on a borrowed handle survives past the borrow boundary and leaks into the next user.

That is where a "borrowed-connection" failure originates: **a shared `psycopg` connection with `autocommit=False` and `_owns_conn=False` can leave an open transaction behind** (idle-in-transaction, lock contention, stale snapshot, or "transaction already in progress" on reuse). The MCP server does not trigger this — it never passes a connection, only a path string. If the failure is being reported as "from the MCP server," it is actually surfacing one level below, in the `PgApi` borrowed-connection branch, reached by a caller that does hand in a shared connection (e.g. CLI code or the `api.py` dispatch that maps `db_path` to `PgApi`).

## 5. What these observations do **not** establish

To fully pin the failure trace you still need:

- The `reasons/api.py` dispatch that decides whether a `db_path` string becomes a SQLite connection or a `PgApi` instance (and whether it ever hands `PgApi` a cached connection).
- The actual error/traceback and the call site that constructs `PgApi(conn, domain_id)` with a borrowed handle.
- Whether `PgApi.__exit__`'s "rollback only on exception" is used at the same call sites that pass a borrowed connection.
- The empty results for `inspect_storage_connection_initialization` and `inspect_mcp_server_connection_tests` mean there is no `Storage` class and no connection/autocommit tests surfaced — so the failure is likely untested.

## Topics to Explore

- [function] `reasons/api.py:_connect` or db-dispatch — Locate how `db_path` is turned into a SQLite connection vs. `PgApi`, since this is the missing link between MCP and `pg.py`.
- [function] `reasons/pg.py:PgApi.__exit__` — Confirm whether any caller relies on `__exit__` to commit; with `autocommit=False` this is the leak point for borrowed connections.
- [file] `reasons/cli.py` — Search for `PgApi(` / shared-connection construction to find the code path that actually passes a borrowed connection.
- [general] `borrowed-connection-repro` — Reproduce borrowing one `psycopg` connection across two `PgApi` instances to observe the open-transaction failure mode.
- [file] `reasons/api.py` — Confirm the per-call `sqlite3.connect(db_path)` sites and whether any are cached globally.

## Beliefs

- `mcp-server-caches-path-not-connection` — `reasons.mcp_server` stores a resolved DB path in `_db` via `_get_db()`, never a connection object.
- `mcp-tools-pass-db-path-to-api` — Every `@mcp.tool()` forwards `db_path=_get_db()` into a `reasons.api` function.
- `pgapi-implements-borrowed-connection` — `PgApi.__init__` accepts a connection object, sets `_owns_conn=False`, and skips closing it in `close()`.
- `pgapi-autocommit-is-false` — The only autocommit configuration is `psycopg.connect(conninfo, autocommit=False)` at `reasons/pg.py:107`.
- `borrowed-connection-leaks-uncommitted-transaction` — Because `__exit__` rolls back only on exception and no commit is forced, a borrowed `autocommit=False` connection can retain an open transaction past its borrow.
