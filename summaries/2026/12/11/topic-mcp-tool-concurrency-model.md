---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Investigate FastMCP's dispatch (threadpool vs event loop) for sync `@mcp.tool()` functions to determine real parallel write exposure.

## Investigation: FastMCP dispatch for sync `@mcp.tool()` functions

### What the repository actually shows

`reasons/mcp_server.py` creates a single FastMCP instance:

- `reasons/mcp_server.py:25` — `mcp = FastMCP("reasons")`

Every tool registered on that instance is a **plain synchronous function**:

- `search` at `reasons/mcp_server.py:57`
- `show` at `reasons/mcp_server.py:74`
- `explain` at `reasons/mcp_server.py:87`
- `add` at `reasons/mcp_server.py:127`
- `retract` at `reasons/mcp_server.py:145`
- `assert_belief` at `reasons/mcp_server.py:159`
- `accept_proposal` at `reasons/mcp_server.py:483`
- and the rest through `topics` at `reasons/mcp_server.py:582`

There is no `async def` tool in this server, and there is no explicit thread offload in `reasons/mcp_server.py`: no `anyio.to_thread`, no `run_in_executor`, no `ThreadPoolExecutor`. The only threadpool hit in the observations is unrelated: `reasons/repair_premises.py:10` and `reasons/repair_premises.py:151`.

The write-capable tools call synchronous `reasons.api` functions directly, for example:

- `add` calls `api.add_node(...)` at `reasons/mcp_server.py:127`
- `retract` calls `api.retract_node(...)` at `reasons/mcp_server.py:145`
- `assert_belief` calls `api.assert_node(...)` at `reasons/mcp_server.py:159`
- `nogood` calls `api.add_nogood(...)` at `reasons/mcp_server.py:222`
- `accept_proposal` calls `api.accept_proposal(...)` at `reasons/mcp_server.py:483`

All of these use `db_path=_get_db()`. `_get_db()` lazily caches a module-global `_db` value and has no synchronization primitive around that global mutation.

The MCP tests do not answer the dispatch question. `tests/test_mcp_server.py` calls the decorated Python functions directly, e.g. `mcp_server.search(...)` and `mcp_server.propose_retract(...)`. That bypasses FastMCP’s request dispatch entirely, so those tests exercise tool logic, not threadpool/event-loop behavior.

### The key conclusion

From the observations alone, the exact FastMCP dispatch behavior is **not proven**, because the installed `mcp.server.fastmcp` implementation is not included.

The codebase’s exposure depends entirely on that implementation:

1. **If FastMCP runs sync tools directly inside its async handler**, e.g. `fn(**arguments)` inside an async `Tool.run`, then a sync tool call blocks the event loop. In one MCP server process, two tool bodies will not execute in parallel, so write exposure from FastMCP dispatch is largely serialized. Long-running sync tools such as `propose_update` at `reasons/mcp_server.py:267` would also block other MCP requests.

2. **If FastMCP offloads sync tools to a threadpool**, e.g. via `anyio.to_thread.run_sync` or `run_in_executor`, then multiple sync tool bodies can run concurrently up to the thread limiter. In that case the write-capable tools above are real parallel write candidates: `add`, `retract`, `assert_belief`, `add_justification`, `nogood`, `propose_update`, proposal accept/reject/withdraw, etc.

So the repository has no in-repo protection against parallel writes. It is written as if tool calls are serialized or as if the underlying `reasons.api` layer handles all concurrency correctly.

### What to inspect to settle it

Inspect the installed `mcp` package, not just this repo. Look for the implementation of:

- `FastMCP.call_tool` / `ToolManager.call_tool`
- `Tool.run`
- `FuncMetadata.call_fn_with_arg_validation`

The decisive question is whether a sync callable is invoked as:

```python
result = fn(**arguments)
```

or offloaded as:

```python
result = await anyio.to_thread.run_sync(...)
# or
result = await loop.run_in_executor(...)
```

A quick local inspection:

```python
import inspect
from mcp.server.fastmcp.tools import base

print(inspect.getsource(base.Tool.run))
```

Also check the `mcp` version. `pyproject.toml` declares the optional extra as `mcp = ["mcp>=1.0"]`, so dispatch behavior can vary by installed version.

### Real write-exposure caveats

Even if FastMCP uses a threadpool, actual DB write races depend on `reasons/api.py` and the storage layer:

- Does each API call open its own SQLite connection, or is a connection shared?
- Is SQLite configured with WAL, `busy_timeout`, and appropriate transaction scopes?
- Are writes transactionally serialized by SQLite file locking, or can concurrent calls raise `database is locked`?
- Does the MCP server ever use PostgreSQL? The MCP server shown here always calls `reasons.api.*(db_path=_get_db())`; it does not pass `pg_conninfo` / `domain_id`, so this path appears SQLite-oriented.

Also note that concurrency requires both sides to allow it: FastMCP dispatching sync tools to threads and the MCP transport/client actually sending overlapping requests. A client that serializes requests reduces exposure even if the server is threadpool-based.

## Topics to Explore

- [general] `installed-fastmcp-dispatch` — Inspect `mcp.server.fastmcp` `Tool.run` and `FuncMetadata.call_fn_with_arg_validation` to see whether sync tools are directly called or offloaded to `anyio.to_thread` / executor.
- [function] `reasons/mcp_server.py:_get_db` — Confirm the lazy global `_db` cache and evaluate whether concurrent tool calls can race on first initialization.
- [file] `reasons/api.py` — Trace write functions such as `add_node`, `retract_node`, `accept_proposal`, and their connection/transaction handling.
- [general] `sqlite-locking-and-wal` — Determine whether SQLite file locking serializes writes, causes `database is locked` errors, or is configured with WAL/busy timeout.
- [general] `mcp-version-pin` — Check the exact installed `mcp` version because `mcp>=1.0` permits FastMCP behavior changes across releases.

## Beliefs

- `mcp-server-tools-are-sync` — Every `@mcp.tool()` function in `reasons/mcp_server.py` is declared with `def`, not `async def`, so FastMCP’s sync-callable handling determines dispatch behavior.
- `mcp-server-has-no-explicit-thread-offload` — `reasons/mcp_server.py` contains no `anyio.to_thread`, `run_in_executor`, or `ThreadPoolExecutor`; the only threadpool usage in the observations is unrelated in `reasons/repair_premises.py`.
- `write-tools-call-synchronous-api` — Write-capable MCP tools such as `add`, `retract`, `assert_belief`, `nogood`, and `accept_proposal` call synchronous `reasons.api` functions with `db_path=_get_db()`.
- `mcp-server-caches-db-path-in-global` — `_get_db()` lazily writes and returns a module-global `_db` value without an explicit lock, so concurrent tool dispatch would share and potentially race on that cache.
- `fastmcp-dispatch-unverified` — The provided observations do not include the installed `mcp.server.fastmcp` implementation, so threadpool-vs-event-loop dispatch cannot be proven from the repository code alone.
