---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: How `@mcp.tool()` exposes functions over stdio and how tool errors are serialized to the MCP client.

# How `@mcp.tool()` Exposes Functions Over stdio

## 1. Registration: the `@mcp.tool()` decorator

The module instantiates a single registry at import time:

```python
mcp = FastMCP("reasons")
```

(`reasons/mcp_server.py`, near the top after the `from reasons import api` import — the grep on `@mcp\.tool` shows these decorators start at line 57 and continue through line 582).

Each `@mcp.tool()` call is a **registration hook**, not a wrapper that changes behavior. In FastMCP's model, the decorator:

1. Takes the Python function `__name__` as the tool name.
2. Reads its **type annotations** to build the JSON Schema for arguments (e.g. `query: str, depth: int = 1, include_out: bool = False` at `reasons/mcp_server.py:57`).
3. Uses the **docstring** as the tool description submitted to the LLM client (e.g. the `Args:` block at lines 58–71 for `search`).
4. Records the function in `mcp`'s internal tool registry so it is advertised in `tools/list`.

The module-level `mcp` object is what the MCP server runtime later boots. The module docstring (line 1: *"exposes belief network tools over stdio"*) states the intended transport.

There are **26 registered tools** (grep count at the bottom of `find_mcp_tool_decorators`), spanning core search/show/explain/list (`lines 57, 74, 87, 100`), mutation tools (add/retract/assert/what-if, `127–234`), consistency and trace tools (`247–342`), export/status (`345–416`), and the proposal workflow (`419–582`).

## 2. Transport: stdio

The server itself never opens a socket. FastMCP's default transport is **stdio** — the process reads MCP JSON-RPC frames from `stdin` and writes them to `stdout`. That is why the docstring can simply say "over stdio" without any `mcp.run(transport=...)` argument visible in the code.

On the client side we see the matching half:

```python
from mcp.client.stdio import stdio_client       # reasons/mcp_client.py:15
...
async with stdio_client(server_params) as (read, write):  # reasons/mcp_client.py:69
```

So the lifecycle is:

1. Client builds `server_params` (the command to launch the server — likely `reasons-mcp`, referenced in the usage docstring).
2. `stdio_client(...)` **spawns the server process** and wires its stdin/stdout to a pair of async streams.
3. The client sends `initialize`, `tools/list`, and `tools/call` frames through `write`; the server's registered functions are invoked on `tools/call`, their return values are marshalled back through `read`.

The sync bridge in `reasons/mcp_client.py` hides the async loop: it starts a background thread, stores the result or exception in `self._error` (`reasons/mcp_client.py:46, 91`), and re-raises on the calling thread (`reasons/mcp_client.py:56-57`). That is the *client-side* error surface — it is a Python exception, not an MCP protocol error.

## 3. Error serialization: JSON-in-content, not protocol errors

This is the key design choice. **None of the 26 tools raise `ToolError` or set `isError`.** There is no import of `ToolError`/`McpError`/`CallToolResult` anywhere in `reasons/mcp_server.py` (the `find_mcp_error_serialization` hits are all either the client's `self._error` or these JSON-in-body returns).

Instead, every tool wraps its API call in a `try/except` and returns a JSON-encoded error object as an ordinary string:

| Line | Handler | Payload |
|------|---------|---------|
| `84` | `show` catches `KeyError` | `{"error": "Node '<id>' not found"}` |
| `97` | `explain` catches `KeyError` | `{"error": "Node '<id>' not found"}` |
| `142` | list/query wrapper catches `Exception` | `{"error": str(e)}` |
| `156, 169, 200, 247, 480` | various proposal / what-if tools | `"<entity> '<id>' not found"` |
| `193` | `what_if` supersede validation | `{"error": "text is required for what_if supersede"}` |
| `219, 234, 314, 342, 376, 416, 445, 501, 520, 537` | generic `except Exception as e` | `{"error": str(e)}` |

Two patterns are visible:

- **Typed not-found errors**: `api.show_node` / `api.explain_node` raise `KeyError`, which is caught and translated into a human-readable string (lines 84, 97, 156, 169, 200, 247).
- **Generic exception escape hatch**: broader `except Exception as e` blocks (lines 142, 219, 234, 314, 342, 376, 416, 445, 501, 520, 537) stringify whatever the API raised.

### What this means over the wire

For every one of these paths the MCP response is a **successful `CallToolResult`** whose `content[0].text` is the JSON string `{"error": "..."}`. The `isError` flag is `false` because no exception escaped the handler. Consequence for the client:

- The transport-layer bridge in `reasons/mcp_client.py` **will not raise** on a missing node — the call succeeds.
- A caller must inspect the parsed JSON: `if "error" in json.loads(text): ...`.

The test suite encodes this contract directly. `tests/test_mcp_server.py` uses `json.loads(mcp_server.show("nonexistent"))` and asserts `"error" in result` (`TestShowTool::test_show_missing_returns_error`), and the same pattern recurs for `explain`, `retract`, `assert_belief`, `what_if`, `train`, `compact`, `export_markdown`, `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `nogood`, `trace`, `show_proposal`, `accept_proposal`, `reject_proposal`, `list_proposals`-adjacent paths.

### Trade-offs of this approach

- **Pro**: The error reaches the LLM as readable text it can act on and re-try against (e.g., correct the node id).
- **Con**: Clients cannot distinguish "tool ran, returned an error payload" from "tool returned a legitimate result" without inspecting the JSON shape. `isError`-aware clients will log a success.
- **Con**: The generic `except Exception as e: return json.dumps({"error": str(e)})` pattern will also swallow programming bugs (e.g., `AttributeError`, `TypeError`) as user-facing errors, so stack traces never surface in the server log.

## 4. What's not shown / missing observations

- **The entrypoint**: no `if __name__ == "__main__": mcp.run()` and no `pyproject`/console-script binding (`reasons-mcp`) is in the observed slice. We infer stdio is the transport from the docstring (line 1) and from FastMCP's default.
- **Lines 120–600 of `reasons/mcp_server.py`**: we have the first ~120 lines plus grep anchors, but the full bodies (especially `ListProposals`, `accept_proposal`, `compact`, etc.) are unseen — so extra error branches may exist.
- **`reasons/mcp_client.py` bodies beyond line 91**: the sync bridge logic is inferred from the three grep anchors (`_error = None`, `raise self._error`, `self._error = e`).
- **The transport chosen in `server_params` on the client**: only the `stdio_client` use is visible; the actual launch command is not.

## Topics to Explore

- [file] `reasons/mcp_client.py` — See the full sync-to-async bridge, how `_error` is threaded across the thread boundary, and how the returned MCP `content` payload is unpacked into a plain string for callers.
- [general] `fastmcp-tool-registration` — Inspect `FastMCP.tool()` in the `mcp` SDK to confirm how annotations and docstrings become JSON Schema entries in `tools/list`, and where `isError` is set on `CallToolResult`.
- [general] `server-entrypoint` — The `reasons-mcp` console script / `mcp.run()` call is not present in the observed slice; finding it will confirm the transport and the process wiring that `stdio_client` targets.
- [file] `tests/test_mcp_server.py` — The `*_missing_returns_error` and `*_not_found` tests are the executable contract for the JSON-in-body error format; compare against the wire-level behavior in `mcp_client.py`.
- [function] `reasons/mcp_server.py:_get_db` — Every tool resolves its DB path through this lazy accessor (`_db` global, `_find_db()` walk-up), which is orthogonal to the MCP layer but central to per-call behavior.

## Beliefs

- `tool-errors-are-json-in-content` — Tools serialize failures as `json.dumps({"error": ...})` returned as a normal string; no `ToolError`, `McpError`, `CallToolResult`, or `isError` is referenced in `reasons/mcp_server.py`.
- `stdio-is-the-server-transport` — The FastMCP instance is served over stdio (module docstring line 1) and the client connects with `stdio_client` at `reasons/mcp_client.py:69`.
- `mcp-client-raises-on-transport-errors-only` — The sync bridge stores a transport exception in `self._error` (`reasons/mcp_client.py:46, 91`) and re-raises it (`:56-57`); payload-level `{"error": ...}` results do not raise.
- `missing-node-is-detected-via-keyerror` — `show` and `explain` catch `KeyError` from `api.show_node` / `api.explain_node` and translate it to `{"error": "Node '<id>' not found"}` (`reasons/mcp_server.py:84, 97`).
- `tool-registry-contains-26-tools` — Exactly 26 `@mcp.tool()` decorators are present in `reasons/mcp_server.py`, spanning lines 57 through 582.
