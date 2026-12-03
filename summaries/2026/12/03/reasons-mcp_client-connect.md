---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: connect in reasons/mcp_client.py

# `McpBridge.connect` — Explanation

## 1. Purpose

`connect` is the **blocking bootstrap step** for `McpBridge`. It turns a freshly constructed (inert) bridge object into a live, usable MCP client by:

- Creating an event loop (`self._loop`),
- Spawning a daemon thread that runs the loop and drives the MCP stdio session (`_run_loop` → `_session_lifecycle`),
- Blocking the caller until the background session has finished initialization (`initialize()` + `list_tools()`), the session is assigned, and a shutdown event exists,
- Surfacing any initialization failure (or a 30-second timeout) as an exception on the caller's thread.

It exists because the MCP SDK is `async`-only, while the rest of the codebase (`ask.py`, tool dispatch) is synchronous. `connect` is the synchronization point that converts "spawn an async session in a background thread" into a plain synchronous constructor-like call.

## 2. Contract

**Preconditions**
- `McpBridge.__init__` already ran successfully, so `mcp` is importable (`_require_mcp()` was enforced).
- `self.command` is a non-empty, shell-like string that `shlex.split` can parse into at least one token (executable at `parts[0]`). This is **not** enforced by the type system or the constructor.
- `connect` has not already succeeded on this instance (the method is **not idempotent**).

**Postconditions (success)**
- `self._loop` is a running asyncio event loop in a daemon thread.
- `self._session` is a live, initialized `ClientSession`.
- `self._tools` is populated from `session.list_tools()`.
- `self._instructions` may be populated (or stay `""`).
- `self._shutdown` is an `asyncio.Event` that, when set (via `close`), causes `_session_lifecycle` to return and the background loop to stop.
- `self._ready.is_set()` is `True`, `self._error` is `None`.
- `call_tool`, `list_tools`, and `get_instructions` are safe to use.

**Postconditions (failure)**
- Raises `TimeoutError` (30 s) if `_ready` was never set, **or** re-raises whatever exception `_session_lifecycle` caught.
- On failure, `self._loop`/`self._thread` may still be live. `self._shutdown` may be `None`, and `self._session` may be a half-initialized (possibly already-closed) session. The instance is in a poisoned state and must not be used.

**Invariants**
- `_ready.set()` is always preceded by every write the caller needs to observe (`_session`, `_tools`, `_instructions`, `_shutdown` or `_error`), so a successful `_ready.wait()` acts as a memory barrier.
- `_ready` means "the initialization *attempt* finished" — on both success **and** error, it is set.

## 3. Parameters

`connect(self)` takes no arguments besides `self`.

- `self.command` — the only input; supplied to `McpBridge.__init__`. Expected format: a command line like `"python -m my_server --flag value"`. It is split with `shlex.split`, which handles quoting/escaping but **does not** invoke a shell, so no globbing, `$VAR` expansion, or `&&`/`|` operators.
- Edge cases: empty string → `shlex.split` returns `[]` → `parts[0]` raises `IndexError` **outside** the `try` block; unmatched quotes → `ValueError` from `shlex.split`, also outside the `try`.
- `self._ready`, `self._error`, `self._loop`, `self._thread` — mutable instance state read/written by `connect`. Not parameters, but they are the handshake channels to the background thread.

## 4. Return Value

- Returns `None` on success.
- Raises on failure:
  - `TimeoutError` if the handshake does not complete in 30 s (message includes `self.command`).
  - The original exception object from initialization (`self._error`) otherwise — this is *not* wrapped, so callers may see `McpError`, `ConnectionError`, `ImportError`, or anything the SDK raises.
- The caller must treat "returned normally" as "bridge is ready" and should handle both the timeout and the re-raised exception. On either failure, the caller is responsible for not using the object further, and ideally calling `close()` — but see the caveat in §7/§9.

## 5. Algorithm

1. `self._loop = asyncio.new_event_loop()` — allocate a loop **before** starting the worker thread so the thread sees a non-`None` loop (a happens-before relationship established by `Thread.start()`).
2. Create a `threading.Thread(target=self._run_loop, daemon=True)` and store it in `self._thread`.
3. `.start()` the thread. The worker runs:
   - `asyncio.set_event_loop(self._loop)`
   - `self._loop.run_until_complete(self._session_lifecycle())`
   which drives the MCP stdio session to completion (see file context).
4. On the caller thread, block on `self._ready.wait(timeout=30)`.
   - If it returns `False` (not set within 30 s) → `raise TimeoutError(...)`.
   - If it returns `True`, look at `self._error`.
5. If `self._error` is truthy, `raise self._error`. The exception raised on the worker thread has been ferried across via the `threading.Event`.
6. Otherwise, return `None`.

Note the ordering guarantee from `_session_lifecycle`:
- Success path: `self._shutdown = asyncio.Event()`, `self._ready.set()`, then `await self._shutdown.wait()`.
- Error path (inside the `try`): `self._error = e`, `self._ready.set()`.

So when `wait()` returns `True`, exactly one of "`_error` set" or "`_shutdown` set" is true, and the check on line 5 distinguishes them.

## 6. Side Effects

- Allocates an `asyncio` event loop (file descriptors for self-pipe, etc.).
- Spawns an OS thread (`daemon=True`, inherits the default thread name).
- Indirectly (via `_session_lifecycle` → `stdio_client`) **spawns a child subprocess** for the MCP server and opens stdio pipes to it.
- Blocks the calling thread for up to 30 s.
- Mutates instance attributes: `_loop`, `_thread`, plus `_session`, `_tools`, `_instructions`, `_shutdown`, `_error` from the worker.
- Makes network/syscall I/O on the worker to `session.initialize()` and `list_tools()`.

## 7. Error Handling

- **`TimeoutError`** — raised locally when `_ready.wait(30)` returns `False`. Note that on this path the worker thread keeps running; `close()` may not be able to shut it down cleanly because `_shutdown` is still `None` at that point (`close` requires `_shutdown` to signal a stop, and will then try to `join(5)` a live thread and `loop.close()` a *running* loop — `BaseEventLoop.close()` raises `RuntimeError: Cannot close a running event loop`).
- **Re-raised `self._error`** — whatever exception was caught inside `_session_lifecycle`'s `try` block. Preserves the original type; no wrapping or chaining.
- **Silent failures for pre-`try` exceptions** — `shlex.split(self.command)`, `parts[0]`, `StdioServerParameters(...)`, and `async with stdio_client(...)` / `ClientSession(...)` all execute **before** the `try:` in `_session_lifecycle`. If any of them raises, `_error` is never set and `_ready` is never set; the worker thread dies with an unhandled exception (printed by the default threads excepthook), and `connect` will **wait the full 30 s and then raise `TimeoutError`** with a misleading message.
- **No retries, no wrapping, no cleanup on failure** — `connect` does not set `_shutdown`, does not `join` the worker, and does not close the loop on failure. Cleanup is solely the caller's responsibility via `close()`.

## 8. Usage Patterns

Typical usage via context manager:

```python
with McpBridge("npx @acme/mcp-server") as bridge:   # __enter__ -> connect()
    tools = bridge.list_tools()
    result = bridge.call_tool("search", {"q": "..."})
```

Manual usage:

```python
bridge = McpBridge(cmd)
try:
    bridge.connect()
except Exception:
    bridge.close()   # may raise RuntimeError if the worker is still holding the loop
    raise
try:
    bridge.call_tool(...)
finally:
    bridge.close()
```

Caller obligations:
- Must call `close()` for a clean shutdown (signals `_shutdown`, joins the worker, closes the loop).
- Must **not** reuse a bridge after `connect` raised; the loop/thread/subprocess may still be live.
- Should not call `connect()` twice on the same instance — it overwrites `_loop`/`_thread` without closing the previous ones (leaks a thread, loop, and subprocess).
- When using `with McpBridge(...)`: if `connect()` raises inside `__enter__`, Python will **not** call `__exit__`, so a failed `with` leaks resources unless the caller catches and calls `close()` manually.

## 9. Dependencies

- `asyncio` — `new_event_loop`, `Event`, `run_until_complete` (in `_run_loop`).
- `threading` — `Thread`, `Event` (`_ready`).
- `shlex` — used in `_session_lifecycle`, indirectly a dependency of `connect`'s success.
- `mcp` SDK — `ClientSession`, `StdioServerParameters`, `stdio_client` (verified importable in `__init__` via `_require_mcp`).
- Class-internal: `self._run_loop`, `self._session_lifecycle`, `self.close`, `self.call_tool`.

## Topics to Explore

- [function] `reasons/mcp_client.py:_session_lifecycle` — Shows exactly what runs inside the try/except, why `shlex.split`/`StdioServerParameters` failures bypass `_error`, and how `_shutdown` gates loop lifetime.
- [function] `reasons/mcp_client.py:close` — Reveals the failure mode when `connect` times out (`_shutdown is None` → cannot signal, `join` times out, then `loop.close()` on a running loop raises).
- [function] `reasons/mcp_client.py:call_tool` — Demonstrates the post-`connect` concurrency contract: `asyncio.run_coroutine_threadsafe(...).result(timeout=60)`.
- [file] `tests/test_ask_mcp.py` — Shows how the connect/close lifecycle is exercised, including which failure modes the tests do and do not cover.
- [general] `mcp-stdio-transport` — Understanding `stdio_client` (subprocess spawn + pipes) clarifies why `connect`'s 30 s timeout is the right knob and what can hang.

## Beliefs

- `connect-raises-timeout-after-30s` — If `_ready` is not set within 30 seconds, `connect` raises `TimeoutError` and never returns a partially-initialized bridge.
- `connect-rethrows-initialization-errors` — Exceptions from `session.initialize()` or `session.list_tools()` are stored on `self._error` and re-raised by `connect` after `_ready` is set.
- `connect-requires-shlex-parseable-non-empty-command` — `shlex.split`/`parts[0]` failures occur before the `try` block in `_session_lifecycle`, so `_error` is not set, the worker thread dies, and `connect` waits the full 30 s before raising `TimeoutError`.
- `connect-posts-ready-after-session-initialized` — `_ready.set()` happens only after `_session` is assigned, `_tools` is populated, and `_shutdown` is created, so a normal return implies those attributes are usable.
- `connect-enables-cross-thread-tool-calls` — After `connect` returns, `call_tool` bridges into the background loop via `asyncio.run_coroutine_threadsafe(..., self._loop)` using the loop established by `connect`.
- `connect-is-not-idempotent` — Calling `connect` a second time overwrites `self._loop` and `self._thread` without closing the previous loop, thread, or subprocess.
