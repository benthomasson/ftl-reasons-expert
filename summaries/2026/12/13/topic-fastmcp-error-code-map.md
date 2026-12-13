---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Which exceptions FastMCP raises for parse / method-not-found / invalid-params, and how it maps them to `-32700` / `-32601` / `-32602`. Version-dependent; needs pinning.

# FastMCP exception → JSON-RPC error mapping in `ftl-reasons`

## Short answer

The observations **do not contain FastMCP's implementation** — only its usage — so a definitive answer about which exceptions it raises can't be given from this codebase alone. What the observations *do* show is enough to answer the practical question the reader is really asking: **"Is this repo safe to rely on for those error codes, and do we need to pin?"** — the answer is **no** on the first, **yes** on the second.

Here's the split:

| Layer | Where it lives | In observations? |
|---|---|---|
| FastMCP → JSON-RPC error mapping | Installed `mcp` package (`mcp.server.fastmcp`, `mcp.server.lowlevel`, `mcp.shared.exceptions`) | ❌ Not provided |
| MCP server usage (`@mcp.tool`, tool bodies) | `reasons/mcp_server.py` | ✅ Provided (partial, 300/600 lines) |
| Dependency pin | `pyproject.toml` line 22 (`mcp = ["mcp>=1.0"]`) | ✅ Provided |

---

## What the observations actually prove

### 1. This repo never references any of the three codes or exceptions

`jsonrpc_error_references` was searched with pattern `-32700|-32601|-32602|ParseError|MethodNotFound|InvalidParams|JSONRPCError|McpError` and returned **0 matches** across the whole tree. Combined with `mcp_imports` (only `ClientSession`, `StdioServerParameters`, `FastMCP`), this means:

- The application does **not** raise, catch, or inspect `McpError`, `ParseError`, `MethodNotFound`, or `InvalidParams` anywhere.
- Whatever mapping exists between FastMCP exceptions and `-32700/-32601/-32602` is entirely the `mcp` package's job, invoked implicitly through the transport.

### 2. The pin is a floor, not a range — this is the real risk

`pyproject.toml` (35 lines, complete file shown):

```toml
mcp = ["mcp>=1.0"]
```

There is **no upper bound and no exact pin**. The reader's suspicion ("Version-dependent; needs pinning") is confirmed by the manifest: `pip install 'ftl-reasons[mcp]'` today will pull the latest `mcp` 1.x (or whatever `<2` is current), and the wire-level error codes can drift between minor releases of `mcp` without this repo noticing. The `jsonrpc_error_references` scan proves the repo would **never** catch such a drift — there's no assertion to break.

### 3. Tools sidestep the error path entirely

`reasons/mcp_server.py` (600 lines; first 300 shown) consistently wraps domain failures and returns them as JSON strings rather than raising:

- `show` (line 78–85): `try: ... except KeyError: return json.dumps({"error": f"Node '{node_id}' not found"})`
- `explain` (87–94): same pattern
- `add` (121–130): `except (ValueError, KeyError) as e: return json.dumps({"error": str(e)})`
- `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace` — same shape.

This pattern is confirmed by `tests/test_mcp_server.py` (line 641 total, 300 shown), e.g. `test_show_missing_returns_error` asserts `"error" in result` after parsing the JSON string — i.e. the test verifies a **successful** JSON-RPC response whose `content` is an error object, not an error response.

**Consequence for the reader:** calling `show` with an unknown node will **not** produce `-32602 InvalidParams`. It produces `-32602` only if the *arguments are wrong in shape* (Pydantic validation of the tool signature fails — e.g. calling `search` with `depth="abc"`). Domain "not found" is a normal result.

### 4. A real footgun: uncaught exceptions become internal errors, not `-32602`

Look at the exception tuples the tools catch:

- `show` / `explain` / `retract` / `assert_belief` / `what_if` / `trace` — catch **only `KeyError`**.
- `add` / `add_justification` — catch **`(ValueError, KeyError)`**.
- `nogood` — catches **only `KeyError`**.

`_find_db()` (lines 28–45) returns `api.DEFAULT_DB` on failure rather than raising, and `_get_db()` (47–53) lazily caches. So a fresh server with no `reasons.db` and no `REASONS_DB` env var will hand a nonexistent path to `api.show_node(...)`, which will almost certainly raise `sqlite3.OperationalError` (or similar) — **not** a `KeyError`. That exception escapes the tool, and FastMCP will surface it as an *internal* error (`-32603`) or as a transport-level failure, **not** as `-32602 InvalidParams`. None of the tests exercise this path (`TestFindDb` only asserts the fallback *path*, never calls a tool against it).

---

## How the three codes are raised (FastMCP behavior — verify against your installed version)

The observations can't confirm this, so treat the following as the model to *check* against whatever version `pip resolve` gives you. Standard behavior in the `mcp` 1.x line:

| JSON-RPC code | Symbol | Where FastMCP raises it | What triggers it here |
|---|---|---|---|
| `-32700` | `PARSE_ERROR` | Transport/JSON framing (before FastMCP sees the request) | Malformed JSON on stdin — never reaches `mcp_server.py` |
| `-32601` | `METHOD_NOT_FOUND` | `mcp.server.lowlevel.Server.call_tool` / FastMCP's tool registry, via `McpError(ErrorData(code=METHOD_NOT_FOUND, ...))` | Calling a tool that isn't one of the `@mcp.tool()` functions (e.g. `searchh`) |
| `-32602` | `INVALID_PARAMS` | Pydantic validation of the tool signature inside `ToolManager.call_tool`, wrapped as `McpError(ErrorData(code=INVALID_PARAMS, ...))` | Missing required arg (`show()`), wrong type (`depth="x"`), or a `list[str]` receiving a string |

Notably: `-32700` is not FastMCP's — it's the JSON-RPC layer. If you actually want to test that code, you have to speak raw bytes to stdio; the `ClientSession` in `reasons/mcp_client.py` (lines 14–15) won't generate one.

**Recommended fix — pin it.** Replace `mcp = ["mcp>=1.0"]` with an explicit constraint, e.g. `mcp = ["mcp>=1.2,<2.0"]` (or exact `==`), and add a test that asserts the specific `McpError.code` returned for a missing tool and for a bad argument. Otherwise any `mcp` minor bump silently changes wire behavior the client (`reasons/mcp_client.py`) may or may not handle.

---

## What's still missing from the observations

To give a *definitive* version-pinned answer you'd need:

1. The resolved `mcp` version (`pip show mcp` or `pip freeze | grep mcp`) — `>=1.0` doesn't tell us what's installed.
2. `mcp/server/fastmcp/server.py` and `mcp/server/fastmcp/tools/` from that version — the `call_tool` and `ToolManager` methods that do the Pydantic → `McpError` translation.
3. `mcp/shared/exceptions.py` — the `McpError` / `ErrorData` definitions with the `PARSE_ERROR`, `METHOD_NOT_FOUND`, `INVALID_PARAMS` constants.
4. The remainder of `reasons/mcp_server.py` (lines 300–600) and `tests/test_mcp_server.py` (lines 300–641) to confirm no later tool adds an explicit `raise McpError(...)`.
5. `reasons/mcp_client.py` in full — whether the client currently distinguishes these codes or just stringifies `e.data`.

---

## Topics to Explore

- [file] `pyproject.toml` — Line 22's `mcp = ["mcp>=1.0"]` is the sole dependency constraint; replacing it with a bounded range is the concrete fix implied by the reader's "needs pinning" concern.
- [file] `mcp.server.fastmcp.server` — The `call_tool` path where Pydantic `ValidationError` becomes `McpError(code=-32602)` and unknown tool names become `-32601`; verify against your installed version.
- [function] `reasons/mcp_server.py:_find_db` — The silent-fallback to `api.DEFAULT_DB` is what converts a missing-database condition into an uncaught `sqlite3` error inside tools, sidestepping `-32602` and likely surfacing as `-32603` instead.
- [file] `tests/test_mcp_server.py` — Existing error tests only assert `"error" in json.loads(result)`; none verify JSON-RPC-level codes, so a version bump to `mcp` would not break the suite.
- [general] `fastmcp-error-code-contract` — Add a small integration test that spawns the server over stdio and asserts `-32601` (unknown tool) and `-32602` (bad arg) so the pin is genuinely enforced rather than aspirational.

---

## Beliefs

- `mcp-dependency-has-no-upper-bound` — `pyproject.toml` declares `mcp = ["mcp>=1.0"]` with no upper cap, so the FastMCP exception→error-code mapping is unpinned.
- `no-explicit-jsonrpc-error-handling` — `reasons/mcp_server.py` contains zero references to `-32700`, `-32601`, `-32602`, `ParseError`, `MethodNotFound`, `InvalidParams`, `JSONRPCError`, or `McpError` (grep returned 0 matches).
- `tool-errors-return-json-not-raise` — Every `@mcp.tool()` in the first 300 lines of `reasons/mcp_server.py` catches `KeyError`/`ValueError` and returns `json.dumps({"error": ...})`, so domain failures arrive as successful JSON-RPC results, not `-32602`.
- `uncaught-exceptions-become-internal-errors` — Tool bodies catch only `KeyError`/`ValueError`; other exceptions (e.g. `sqlite3.OperationalError` from a missing DB via `_find_db`'s silent fallback) escape the tool and surface as internal (`-32603`) or transport errors.
- `fastmcp-is-imported-from-mcp-package` — `FastMCP` is imported as `from mcp.server.fastmcp import FastMCP` (`reasons/mcp_server.py:16`), so the exception mapping belongs entirely to the `mcp` distribution, not this repo.
