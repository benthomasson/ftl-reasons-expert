---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: cmd_ask in reasons/cli.py

## Overview

`cmd_ask` is the CLI handler for the `reasons ask` subcommand. It is a thin shell around `reasons.ask.ask()` — the actual QA pipeline (FTS5 search over beliefs + LLM synthesis) — plus a small amount of lifecycle management for optional MCP servers that can be supplied as additional data sources. Unlike almost every other `cmd_*` function in this file, it does **not** go through `reasons.api`; it reaches directly into `reasons.ask`.

---

## 1. Purpose

`reasons ask "<question>"` answers natural-language questions about the belief network. `cmd_ask`:

- Refuses to run against PostgreSQL (via `_require_sqlite`) because the `/ask` pipeline is SQLite-only.
- Optionally connects one or more MCP (Model Context Protocol) servers so the LLM backend can call them as tools during synthesis.
- Invokes `reasons.ask.ask(...)` with the user-supplied options, prints the synthesized answer (or the raw match dump when `--no-synth` is used).
- Guarantees that any MCP subprocesses opened during the call are torn down, even if `ask()` raises.

It exists to be a **syntactic adapter**: turn the `argparse.Namespace` into a keyword-argument call to `ask()`, and wrap the optional subprocess lifecycle in a `try/finally`.

---

## 2. Contract

**Preconditions** (relied on, not enforced by types):
- `args` is an `argparse.Namespace` produced by `main()`, therefore it carries every attribute declared on the `ask` parser (`question`, `no_synth`, `timeout`, `model`, `simple`, `full_sources`, `natural`, `dual`, `mcp`) plus the global `--db` / `--pg`.
- `args.question` is a non-empty string (argparse enforces positional presence).
- `args.mcp` is either `None` or a list of strings that are runnable shell commands.
- `ask(...)` and `McpBridge` are importable at call time.

**Postconditions on success**:
- The formatted result is printed to `stdout`.
- Every bridge appended to `mcp_servers` has had `.close()` called exactly once.

**Postconditions on failure**:
- Any bridge already appended is still closed (because of `finally`).
- The original exception is re-raised — the function does **not** swallow it.

**Invariant**:
- Nothing is appended to `mcp_servers` before its `connect()` returns. Therefore the `finally` clause is *not* a full resource-cleanup guard: a bridge whose `connect()` raises after partially establishing a subprocess is not in the list, so it never gets `.close()`ed. Whether that leaks depends on `McpBridge.connect()`'s own cleanup semantics.

---

## 3. Parameters

`cmd_ask(args)` takes a single positional `args: argparse.Namespace`. Attributes actually read:

| Attribute | Type | Meaning | Edge case |
|---|---|---|---|
| `args.pg` | `str \| None` | PG conninfo (never used directly; inspected by `_require_sqlite`) | If set, or env `REASONS_PG_CONNINFO` set → `sys.exit(1)` |
| `args.db` | `str` | SQLite DB path, forwarded as `db_path` | Must be a valid DB, else `ask()` will fail later |
| `args.question` | `str` | The user's question | Positional, always present |
| `args.timeout` | `int` | LLM timeout seconds (default 600 per parser) | Not validated here |
| `args.no_synth` | `bool` | Skip LLM synthesis, print raw matches | Absent `format` defaults handled via `getattr` |
| `args.format` | `str \| None` (optional) | Output format for `--no-synth` (`compact`/`markdown`/`json`/`minimal`) | Read with `getattr(args, "format", None)`, so `None` if never set — passed through to `ask()` to pick its own default |
| `args.model` | `str \| None` | Model name | Falsy → replaced with `"claude"` |
| `args.simple` | `bool` | Single-pass synthesis (better for small models) | |
| `args.full_sources` | `str \| None` | FTS5 chunks DB path; passed as `sources_db` | |
| `args.natural` | `bool` | Strip IDs/status from LLM context | |
| `args.dual` | `bool` | Run TMS and FTS-RAG separately, then merge | Requires `--full-sources` (enforced in `ask()`, not here) |
| `args.mcp` | `list[str] \| None` | One or more MCP server commands (argparse `action="append"`) | Falsy (empty or `None`) skips MCP entirely |

**Assumptions not enforced by the type system**:
- The caller is expected to have run argument parsing that produced the ones above. If `args.question` is missing, the function crashes with `AttributeError` — no defensive `getattr`.
- `McpBridge` is assumed to accept a single string command; no validation is done before `connect()`.

---

## 4. Return Value

Returns `None`. The only observable outcome is:
- `stdout`: whatever string `ask()` returned, printed via `print(result)` (a trailing newline is added).
- Possibly `stderr` from `_require_sqlite` on rejection.

Callers (`main()`'s `commands["ask"]`) do nothing with the return value.

---

## 5. Algorithm

1. **Gate on backend**: `_require_sqlite(args, "ask")`.
   - Reads `args.pg` or `REASONS_PG_CONNINFO`; if either is truthy, prints `"Error: ask is not supported with --pg"` to `stderr` and `sys.exit(1)`.
2. **Lazy import** of `.ask.ask` (avoids paying import cost / optional deps when the subcommand isn't used).
3. Initialize `mcp_servers = []`.
4. **Enter `try`**:
   1. If `args.mcp` is truthy, import `.mcp_client.McpBridge`.
   2. For each `cmd` in `args.mcp`:
      - Construct `McpBridge(cmd)`.
      - `bridge = McpBridge(cmd); bridge.connect()`.
      - Append to `mcp_servers` **after** `connect()` succeeds.
   3. Call `ask(...)` with every CLI knob mapped to its keyword:
      - `question=args.question`
      - `db_path=args.db`
      - `timeout=args.timeout`
      - `no_synth=args.no_synth`
      - `format=getattr(args, "format", None)` (only meaningful with `no_synth`)
      - `model=args.model or "claude"`
      - `simple=args.simple`
      - `sources_db=args.full_sources`
      - `natural=args.natural`
      - `dual=args.dual`
      - `mcp_servers=mcp_servers or None` (empty list → `None` so `ask()` sees unladen state)
   4. `print(result)`.
5. **`finally`**: For every bridge in `mcp_servers`, call `bridge.close()`. Even if `ask()` raised, even if only *some* bridges were created because of an earlier failure.
6. Exception (if any) propagates out; `main()` doesn't catch it, so the traceback surfaces to the shell.

---

## 6. Side Effects

- **Subprocess/network**: `McpBridge.connect()` may spawn a subprocess or open a socket to an MCP server.
- **LLM calls**: `ask()` may invoke an external model (default `claude`) — cost/network/credential usage.
- **I/O**: Reads SQLite DB at `args.db`; optionally reads the FTS5 sources DB at `args.full_sources`; writes to `stdout`.
- **Process/OS state**: MCP subprocesses are terminated by `bridge.close()` in the `finally`.
- No in-memory global state is mutated.

---

## 7. Error Handling

- `_require_sqlite` swallows the error *by exiting*: it prints a message to `stderr` and calls `sys.exit(1)` — no exception class.
- `try/finally` provides **cleanup but not swallowing**. Any exception from:
  - `McpBridge(...)`,
  - `bridge.connect()`,
  - `ask()`,
  - `print(result)` (rare), or
  - `bridge.close()`
  propagates. Note that an exception raised inside the `finally` block (`bridge.close()`) will **replace** any in-flight exception from the `try` block — Python 3 chains it as `__context__`, but the original error is masked by the close error. Worth considering whether to guard `close()` calls.
- No explicit `except`, no exit code from this function on ask failure — the traceback is the error path.

---

## 8. Usage Patterns

- Dispatched from `main()` via `commands["ask"] = cmd_ask`.
- Typical invocation:
  ```
  reasons ask "why is svc-x IN?" --model ollama:qwen2.5 --timeout 900
  reasons ask "..." --no-synth --format json
  reasons ask "..." --mcp snowflake-mcp --mcp filesystem-mcp --full-sources rag_fts.db --dual
  ```
- Caller obligations: must have already been through `parser.parse_args()` and selected `cmd_ask`; must not expect any return value; must be tolerant of tracebacks since no user-friendly error path is installed here — unlike many sibling commands (e.g. `cmd_add`, `cmd_show`) that print `Error: ...` and `sys.exit(1)`.

---

## 9. Dependencies

Internal (all inside `reasons/`):
- `reasons.cli._require_sqlite` — the SQLite-only gate.
- `reasons.ask.ask` — deferred import; the actual QA pipeline.
- `reasons.mcp_client.McpBridge` — deferred import, only when `args.mcp` is set.

External:
- Any MCP server binaries named in `--mcp`.
- Any LLM backend reachable by the `model` string (claude CLI, ollama, api:<model>, vertex:<model>).

Notably it does **not** import or call `reasons.api` even though the module docstring says "each command calls an api function" — that is the one structural exception in the file.

---

## Topics to Explore

- [file] `reasons/ask.py` — The QA pipeline behind `ask()`: how FTS5 search, model choice, `no_synth`/`simple`/`natural`/`dual`, and MCP servers interact.
- [function] `reasons/ask.py:ask` — The exact signature against which `cmd_ask` binds its kwargs (especially the `format=None` default).
- [file] `reasons/mcp_client.py` — Whether `McpBridge.connect()` cleans up its own partial state when it raises, and whether `close()` is idempotent.
- [function] `reasons/cli.py:_require_sqlite` — Why `ask` (and `embed`/`similar`/`derive`, etc.) are SQLite-only while other commands honor `_backend_kwargs`' PG path.
- [file] `tests/test_cli.py` — How `cmd_ask` is exercised (mocked `ask`, MCP behavior, exit codes).

## Beliefs

- `cmd-ask-requires-sqlite` — `cmd_ask` calls `_require_sqlite` first, so a set `--pg` or `REASONS_PG_CONNINFO` causes `sys.exit(1)` before any ask logic runs.
- `cmd-ask-bypasses-api-module` — `cmd_ask` imports `reasons.ask.ask` directly and does not call `reasons.api`, unlike most other `cmd_*` functions in `cli.py`.
- `cmd-ask-closes-mcp-in-finally` — MCP bridges appended to `mcp_servers` are always `close()`d via a `finally` block, even when `ask()` raises.
- `cmd-ask-appends-bridge-after-connect` — A bridge is appended to `mcp_servers` only after `bridge.connect()` returns, so a bridge whose connect fails is not closed by the `finally` block.
- `cmd-ask-default-model-is-claude` — When `args.model` is falsy, `cmd_ask` passes `model="claude"` to `ask()`.
- `cmd-ask-normalizes-empty-mcp-to-none` — `mcp_servers or None` converts an empty list to `None`, so `ask()` receives `mcp_servers=None` when `--mcp` was not supplied.
