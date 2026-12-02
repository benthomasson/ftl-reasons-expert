---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Search for `Thread`, `ThreadPoolExecutor`, `run_in_executor`, `asyncio.to_thread`, and server entrypoints that invoke `api.add_node`, `api.retract_node`, or other write APIs.

# Threading & Server Write-Entry Point Search

## What the search found

### Threading primitives actually present

The grep for `Thread|ThreadPoolExecutor|run_in_executor|asyncio\.to_thread` returned **9 matches across 5 files** — all cluster into two distinct roles:

**A. Parallelism for LLM / batch jobs** (all use `concurrent.futures.ThreadPoolExecutor`):

| File | Lines | Usage |
|---|---|---|
| `reasons/build_wiki.py` | 297, 303 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/repair_premises.py` | 10, 151 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/review_justifications.py` | 152, 153 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/review_premises.py` | 171, 172 | `ThreadPoolExecutor(max_workers=parallel)` |

These are **command-line / offline batch utilities**, not server code. They fan out N workers, presumably for I/O-bound LLM calls (`as_completed` import implies result collection). Note that `repair_premises.py` is *not* in the `server_api_call_sites` list — its workers likely write results back serially rather than calling `api.retract_node`/`api.add_justification` inside the pool. That inference matters: if those workers did call `api.*` write functions concurrently, they would race on the same SQLite file (see "Concurrency concerns" below).

**B. A background thread in the MCP *client***:

- `reasons/mcp_client.py:50` — `self._thread = threading.Thread(...)`. This is client-side (spawns an MCP subprocess / reader loop), not a server.

### Threading primitives **not** found

- No `run_in_executor` anywhere.
- No `asyncio.to_thread` anywhere.

So **the codebase does not do async→thread offloading itself.** If this is an asyncio MCP server (FastMCP), any offloading of synchronous handlers happens *inside the MCP framework*, not in this repo.

---

## Server entrypoints that invoke write APIs

### Primary entrypoint: `reasons/mcp_server.py` (FastMCP)

The server (`mcp = FastMCP("reasons")`) exposes tools that are **plain synchronous functions** decorated with `@mcp.tool()`. They call `api.*` in-process with no thread hand-off:

| Tool | Line | Write API invoked |
|---|---|---|
| `add` | 139 | `api.add_node(...)` |
| `retract` | 154 | `api.retract_node(...)` |
| `assert_belief` | ~166 | `api.assert_node(...)` |
| `add_justification` | 216 | `api.add_justification(...)` |
| `nogood` | ~232 | `api.add_nogood(...)` |
| `propose_*` | 288+ | `api.propose_*` (staged proposals) |
| `accept_proposal` | ~476 | `api.accept_proposal(...)` |

Every call passes `db_path=_get_db()` — the DB path is lazily discovered once via `_find_db()` and cached in the module global `_db` (lines 44–67). **There is a single process-wide DB path and no per-request isolation.**

### Secondary entrypoints

- **`reasons/cli.py`** — the other "server-like" surface. Invokes `api.add_node` (line 47), `api.add_justification` (73), `api.remove_justification` (95), `api.retract_node` (141), `api.defeat_justification` (204), `api.add_source` (640), plus batch loops at 2625 and 2824.
- **`reasons/derive.py:657`** — one internal `api.add_node` call (derivation batch, not a server).
- **`reasons/repair.py`** — invokes `api.add_justification` (349, 602) and `api.retract_node` (465) from repair flows.

### What `api.*` *writes* do

`reasons/api.py` (line 277 `add_node`, line 473 `retract_node`) route through `_with_network(db_path, write=True)`:

- On **read**, reuses the module-global `_network_cache` keyed by `(mtime, Network)` (line 26).
- On **write**, always reloads from `Storage`, mutates the `Network`, then `store.save(...)` on `__exit__`, and publishes pubsub change events (lines ~168–190).

The cache dict `_network_cache` is a **plain dict with no lock**.

---

## Concurrency implications worth flagging

1. **MCP tools are synchronous and serial from the app's perspective.** The framework (FastMCP) *may* dispatch multiple tool calls into a threadpool — but since `mcp_server.py` never holds an explicit lock, concurrent `add`/`retract` calls against the same `db_path` would race on:
   - `_network_cache` (unsynchronized dict),
   - the load→mutate→save cycle in `_with_network(write=True)` (last writer wins; earlier writes can be clobbered because the second call re-loads the on-disk file and then overwrites it).
2. **The `ThreadPoolExecutor` sites are batch tools.** They parallelize probably LLM calls; there's no visible write→write parallelism in the API layer itself.
3. **`mcp_client.py`'s background thread** is a client, not a server; it doesn't touch `api.*`.

---

## What's missing from the observations

To fully answer "what concurrency semantics does the MCP server have," we'd still need:

- **`reasons/mcp_server.py` lines 500–600** (only 500 of 600 returned) — likely contains `mcp.run()` / `if __name__` and possibly more tools.
- **The actual bodies** of the floating `run_in_executor`/`asyncio.to_thread` wrappers — confirmed absent, but worth verifying no `.submit`/`.map` calls exist that we didn't grep for.
- **`_with_network.__exit__`** full source — the observation cuts off at `add_node` line 300; we can't confirm whether `store.save` acquires any file lock or does an atomic rename.
- **FastMCP version and dispatch model** — whether it runs sync tools in an `anyio.to_thread` worker or can override `_db` across requests.
- **The worker function bodies** inside `repair_premises.py` / `review_*.py` — to confirm they don't call `api.*` write functions inside `ThreadPoolExecutor`.

---

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Read `__exit__` fully to confirm whether `Storage.save` is atomic and whether the cache update is race-prone under concurrent writes.
- [file] `reasons/mcp_server.py` — Inspect lines 500–600 for the server bootstrap (`mcp.run()`), and confirm whether a lock or `anyio.to_thread` wrapper is present anywhere in the file.
- [function] `reasons/repair_premises.py:...` (worker referenced at line 151) — Verify whether the `ThreadPoolExecutor` workers call write APIs directly or only produce results for a serial writer.
- [file] `reasons/mcp_client.py` — Understand what `self._thread` at line 50 does (stdout reader loop? supervisor?) and how it interacts with the server process.
- [general] `mcp-tool-concurrency-model` — Investigate FastMCP's dispatch (threadpool vs event loop) for sync `@mcp.tool()` functions to determine real parallel write exposure.

## Beliefs

- `mcp-server-invokes-write-apis-synchronously` — Every `@mcp.tool()` in `reasons/mcp_server.py` (e.g. `add` at L139, `retract` at L154, `add_justification` at L216) calls `api.*` on the caller's thread with no `run_in_executor`/`asyncio.to_thread` offloading.
- `no-async-thread-offload-pattern-in-repo` — The codebase contains zero occurrences of `run_in_executor` or `asyncio.to_thread`; all threading is either explicit `ThreadPoolExecutor` in batch CLIs or one `threading.Thread` in `mcp_client.py`.
- `threadpools-are-confined-to-batch-utilities` — `ThreadPoolExecutor` appears only in `build_wiki.py`, `repair_premises.py`, `review_justifications.py`, and `review_premises.py` — never in `mcp_server.py`, `api.py`, or `cli.py`.
- `api-writes-reload-then-save-under-cache-key` — `api.add_node` (L277) and `api.retract_node` (L473) use `_with_network(db_path, write=True)`, which always reloads from disk, then `Storage.save` on exit, and only refreshes `_network_cache` afterward — so concurrent writers are last-writer-wins.
- `mcp-server-shares-one-global-db-path` — `mcp_server.py` caches the resolved DB path in the module-global `_db` (via `_get_db()` at L44–67), so all tool invocations in one server process target a single `db_path` with no per-request override.
