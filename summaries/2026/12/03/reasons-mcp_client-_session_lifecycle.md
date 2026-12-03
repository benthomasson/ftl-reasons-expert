---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: _session_lifecycle in reasons/mcp_client.py

## Purpose

`_session_lifecycle` is the background async coroutine that owns the full lifetime of an MCP client session inside `McpBridge`.

It exists because `McpBridge` exposes a synchronous API (`connect`, `list_tools`, `call_tool`, `close`) but MCP’s client API is async. This coroutine runs on a dedicated background event loop thread, starts the MCP server over stdio, performs initialization, discovers tools, publishes readiness back to the synchronous caller, then blocks until shutdown is requested.

In short:

- It starts the MCP server subprocess.
- Opens an MCP `ClientSession`.
- Initializes the protocol and caches instructions/tools.
- Signals readiness to `connect()`.
- Keeps the session alive until `close()` sets `_shutdown`.
- On caught failure, records the exception and signals readiness so `connect()` can re-raise it.

## Contract

### Preconditions

- `self` is a `McpBridge` instance.
- `McpBridge.__init__` has already called `_require_mcp()`, so the `mcp` package is expected to be importable.
- `self.command` is a non-empty string containing the MCP server command and arguments.
- The method is expected to run inside `_run_loop`, i.e. on the dedicated background asyncio event loop.
- `self._ready` is an initialized `threading.Event`.
- `self._error` is initially `None`.
- `self._shutdown` is initially `None`.

### Postconditions

On successful startup:

- `self._session` references an initialized `ClientSession`.
- `self._instructions` is set if `initialize()` returns a truthy `instructions` attribute; otherwise it remains the initial `""`.
- `self._tools` is populated with normalized tool dictionaries.
- `self._shutdown` is an `asyncio.Event`.
- `self._ready` is set, unblocking `connect()`.
- The coroutine remains suspended at `await self._shutdown.wait()` until `close()` signals shutdown.
- After shutdown, the `ClientSession` and stdio transport are closed as the async context managers exit.

On a caught exception inside the `try` block:

- `self._error` stores the exception.
- `self._ready` is set, unblocking `connect()`.
- The async context managers unwind and close the session/server.
- The coroutine returns normally with `None`.
- `connect()` will see `self._error` and re-raise it.

On an uncaught exception before the `try` block:

- `self._error` may remain `None`.
- `self._ready` may never be set.
- The exception propagates out of the coroutine into `_run_loop`.
- `connect()` may eventually raise `TimeoutError` waiting for `_ready`, rather than the original exception.

### Invariants

- `_ready` does not mean “startup succeeded”; it means “startup either succeeded and is waiting for shutdown, or failed inside the `try` block”.
- Callers must check `_error` after `_ready` is set.
- `_shutdown` only exists after tool discovery succeeds. Before that, `close()` cannot signal the lifecycle through `_shutdown`.
- After the coroutine exits, `self._session` may still reference a closed session. The code does not clear it.
- The method does not guard against reuse/reconnection. Calling `connect()` again would reuse the same `McpBridge` state with potentially stale fields.

## Parameters

`_session_lifecycle(self)` has no external parameters.

The effective configuration comes from instance state:

- `self.command`: expected to be a shell-like command string.
  - `shlex.split(self.command)` parses it into executable and arguments.
  - `parts[0]` becomes `StdioServerParameters.command`.
  - `parts[1:]` becomes `StdioServerParameters.args`.
  - Edge cases:
    - Empty string: `parts[0]` raises `IndexError` before the `try`, so `_ready` is not set.
    - Invalid shell quoting: `shlex.split` raises `ValueError` before the `try`.
    - Paths with spaces must be quoted inside the command string.
    - Shell metacharacters such as `|`, `;`, `>`, `$VAR` are not interpreted by this method; `shlex` only tokenizes. The executable is launched directly, not through a shell.

Other instance fields are read and mutated internally:

- `self._session`
- `self._instructions`
- `self._tools`
- `self._shutdown`
- `self._ready`
- `self._error`

## Return Value

The coroutine has no explicit `return`.

- On normal shutdown, it returns `None` after the async context managers close.
- On a caught `Exception` inside the `try`, it stores the error, sets `_ready`, and then returns `None` after cleanup.
- On an uncaught exception before the `try`, the coroutine raises out of `_session_lifecycle`; `_run_loop` does not catch it, so it propagates through `loop.run_until_complete(...)` on the background thread.

Because `_run_loop` ignores the return value, `_session_lifecycle` communicates with the caller through shared state and events rather than through a normal return value.

## Algorithm

1. Parse `self.command` with `shlex.split(self.command)`.
2. Build `StdioServerParameters(command=parts[0], args=parts[1:])`.
3. Enter `stdio_client(server_params)`.
   - This launches the MCP server as a subprocess and provides async read/write streams.
4. Enter `ClientSession(read, write)`.
   - This creates the MCP protocol session over the stdio transport.
5. Store the session in `self._session`.
6. Enter the `try` block:
   - Await `session.initialize()`.
   - If the result has a truthy `instructions` attribute, store it in `self._instructions`.
   - Await `session.list_tools()`.
   - Convert each returned tool into a normalized dict:
     - `"name": t.name`
     - `"description": t.description or ""`
     - `"input_schema": t.inputSchema`
   - Create `self._shutdown = asyncio.Event()`.
   - Set `self._ready`, unblocking `connect()`.
   - Await `self._shutdown.wait()`, keeping the session alive.
7. If an `Exception` occurs anywhere inside the `try`, store it in `self._error`, set `self._ready`, and allow the context managers to clean up.
8. When `close()` sets `_shutdown`, `await self._shutdown.wait()` returns, the `ClientSession` context exits, the stdio context exits, and the coroutine completes.

Important detail: the `try` starts only after both async context managers have entered. Startup failures such as failure to spawn the MCP server or failure entering `ClientSession` are not caught here.

## Side Effects

- Spawns an external MCP server process through `stdio_client`.
- Performs MCP protocol I/O over stdin/stdout pipes.
- Mutates `McpBridge` state:
  - sets `_session`
  - may set `_instructions`
  - overwrites `_tools`
  - creates `_shutdown`
  - sets `_ready`
  - sets `_error` on caught exception
- Blocks the background coroutine until shutdown is requested.
- On shutdown or caught error, the async context managers close the MCP session and terminate/clean up the stdio transport.
- Does not itself close the event loop or join the background thread; that is handled by `close()`.

## Error Handling

Errors are split into two categories:

### Caught and stored

Any `Exception` inside the `try` block is caught:

- failures from `session.initialize()`
- failures from `session.list_tools()`
- malformed tool attributes during list comprehension
- failures from `await self._shutdown.wait()`
- other normal exceptions in that block

For these, the method:

- sets `self._error = e`
- sets `self._ready`
- does not re-raise
- lets the async context managers close resources
- returns `None`

`connect()` then checks `_error` after `_ready` and raises the stored exception.

### Not caught by this method

Exceptions before the `try` block are not caught:

- `shlex.split` errors
- `parts[0]` `IndexError` for an empty command
- `StdioServerParameters` construction errors
- `stdio_client` startup/enter errors, such as a missing executable
- `ClientSession` enter errors

These propagate out of `_session_lifecycle`. `_run_loop` does not catch them, so the background thread likely terminates with an exception. Because `_ready` may never be set, `connect()` may report `TimeoutError` instead of the original startup error.

Also, `BaseException` subclasses such as `asyncio.CancelledError`, `KeyboardInterrupt`, and `SystemExit` are not caught by `except Exception`.

## Usage Patterns

This method is internal and should not be called directly by normal users.

Typical flow:

```python
with McpBridge("python my_mcp_server.py") as bridge:
    tools = bridge.list_tools()
    result = bridge.call_tool("some_tool", {"arg": "value"})
```

Behind that:

1. `McpBridge.__enter__` calls `connect()`.
2. `connect()` creates a new event loop and background thread.
3. The thread runs `_session_lifecycle`.
4. `connect()` waits up to 30 seconds for `_ready`.
5. If `_error` is set, `connect()` raises it.
6. The caller can use `list_tools`, `get_instructions`, and `call_tool`.
7. `close()` or context-manager exit sets `_shutdown`, allowing `_session_lifecycle` to unwind.

Caller obligations:

- Always call `close()` or use the context manager.
- Do not call `call_tool()` before `connect()` succeeds.
- Do not use the bridge after `close()`.
- Do not call `_session_lifecycle` directly.
- Be aware that tools are cached at startup and are not refreshed automatically.

## Dependencies

Internal dependencies:

- `McpBridge` instance state.
- `_run_loop`, which schedules this coroutine on the dedicated event loop.
- `connect`, which waits on `_ready` and checks `_error`.
- `close`, which signals `_shutdown`.

External dependencies:

- Python standard library: `asyncio`, `shlex`, `threading`.
- Third-party `mcp` package:
  - `ClientSession`
  - `StdioServerParameters`
  - `mcp.client.stdio.stdio_client`
- The executable named by `self.command` must exist and speak MCP over stdio.
- The MCP server must implement `initialize`, `list_tools`, and eventually `call_tool`.

## Assumptions Not Enforced by the Type System

- `self.command` is a valid, non-empty, shlex-parseable string whose first token is an executable.
- The installed `mcp` package exposes the expected API shape: `initialize()` may return `instructions`, `list_tools()` returns `.tools`, each tool has `.name`, `.description`, and `.inputSchema`, and tool content has `.text`.
- `_ready` is a `threading.Event`, while `_shutdown` is an `asyncio.Event` created in the background loop.
- `_session_lifecycle` runs on the same event loop that will later run `_call_tool_async`.
- `close()` is called after successful startup; before `_shutdown` exists, it cannot signal the lifecycle.
- The method is effectively single-use. It does not clear `_session`, `_tools`, or `_error` on reconnect/close.
- Startup failures before the `try` block are expected not to happen, or are acceptable to surface only as a `connect()` timeout.

## Topics to Explore

- [function] `reasons/mcp_client.py:connect` — Shows how readiness, startup errors, and the background loop are coordinated with the synchronous caller.
- [function] `reasons/mcp_client.py:close` — Shows how `_shutdown` stops the session lifecycle and how the background thread/loop are cleaned up.
- [function] `reasons/mcp_client.py:call_tool` — Demonstrates cross-thread coroutine scheduling and how `_session` is used after `_session_lifecycle` has initialized it.
- [file] `reasons/mcp_client.py` — Full `McpBridge` context, including lifecycle state and public synchronous wrappers.
- [general] `mcp-stdio-transport` — Useful for understanding what `stdio_client` launches, how MCP initialization works, and how server process cleanup behaves.

## Beliefs

- `_session_lifecycle-is-run-by-background-loop-thread` — `_session_lifecycle` is executed by `_run_loop` on a dedicated asyncio event loop thread created by `connect()`.
- `ready-event-signals-startup-completion-or-caught-failure` — `_ready.set()` is reached after successful initialization and tool listing, or after an `Exception` inside the `try` block.
- `pre-try-failures-bypass-error-capture` — Exceptions from `shlex.split`, `StdioServerParameters`, `stdio_client`, or `ClientSession` setup occur outside the `try` and are not stored in `_error`.
- `lifecycle-blocks-on-shutdown-event-after-ready` — After setting `_ready`, the coroutine remains suspended at `await self._shutdown.wait()` until `close()` sets the event.
- `lifecycle-catches-exception-not-baseexception` — The `except Exception` clause catches normal exceptions but does not catch `asyncio.CancelledError` or other `BaseException` subclasses.
