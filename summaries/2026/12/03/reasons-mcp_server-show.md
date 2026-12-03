---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Function: show in reasons/mcp_server.py

## Purpose

`show` exposes a single belief-node lookup as an MCP tool. It retrieves full details for a belief from the Reasons database via `reasons.api.show_node`, serializes the result as pretty JSON, and converts a missing-node `KeyError` into a JSON error object.

In the MCP server, this is the tool an LLM/client would call to inspect one belief: its text, truth value, justifications, dependents, etc. The exact detail payload is defined by `api.show_node`, not by this wrapper.

The `@mcp.tool()` decorator in the full file registers `show` with FastMCP; its docstring becomes the tool description.

## Contract

Preconditions:

- The process must be able to resolve a Reasons database path via `_get_db()`.
- `node_id` should be an exact belief identifier present in that database for a successful lookup.
- `api.show_node` is assumed to raise `KeyError` when the node does not exist.
- `api.show_node` is assumed to return a JSON-serializable object on success.

Postconditions:

- On success, returns a `str` containing `json.dumps(..., indent=2)` of whatever `api.show_node` returned.
- On a caught `KeyError`, returns a compact JSON string shaped like `{"error": "Node '<node_id>' not found"}`.
- Does not intentionally mutate the belief network.
- May lazily resolve and cache the database path in the module-level `_db` variable.

Invariants / assumptions not enforced by the type system:

- `node_id` is only typed as `str`; the function performs no runtime validation, trimming, normalization, or existence check itself.
- The database path is not a parameter. `show` always uses `_get_db()`.
- `_get_db()` caches the first resolved path in the global `_db`. Changing `REASONS_DB` or the working directory after that cache is populated will not change the database used by `show` in the same process.
- The code assumes a missing node surfaces as `KeyError`. If `api.show_node` returns `None` or returns an error dict instead, `show` will serialize that as success rather than producing the not-found error.
- The code assumes the resolved database exists and is readable. It does not check that explicitly.

## Parameters

### `node_id: str`

The belief identifier to look up, e.g. `"ansible-is-declarative"`.

Expected behavior:

- Exact string match against the belief ID in the database.
- No trimming, case folding, or namespace expansion is done here.
- An empty string or unknown ID will normally result in a `KeyError` from `api.show_node` and therefore the JSON error response.
- If called directly from Python with a non-string value, Python does not enforce the annotation. Behavior then depends on `api.show_node` and FastMCP is not involved.

## Return Value

Returns a `str` in the success and caught-`KeyError` paths.

Success path:

```python
json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
```

This is a pretty-printed JSON string, with two-space indentation. The caller must parse it to get structured data.

Caught `KeyError` path:

```python
json.dumps({"error": f"Node '{node_id}' not found"})
```

This is compact JSON because no `indent` argument is passed. Example:

```json
{"error": "Node 'missing-id' not found"}
```

The caller should:

- Parse the returned string as JSON.
- Check for an `"error"` key if using the value programmatically.
- Not assume all returned JSON is a belief detail object.

If an uncaught exception occurs, `show` does not return a value; the exception propagates.

## Algorithm

1. The MCP framework calls `show(node_id)`.
2. Enter the `try` block.
3. Evaluate `_get_db()` to obtain the database path.
   - If the module global `_db` is already set, return it.
   - Otherwise call `_find_db()`:
     - If `REASONS_DB` is set, use that.
     - Otherwise walk upward from the current working directory looking for `reasons.db`.
     - If none is found, fall back to `api.DEFAULT_DB`.
   - Cache the resolved path in `_db`.
4. Call `api.show_node(node_id, db_path=<resolved path>)`.
5. If that succeeds, serialize the returned object with `json.dumps(..., indent=2)`.
6. Return the serialized JSON string.
7. If any `KeyError` is raised during the `try` expression, return a compact JSON string containing `{"error": "Node '<node_id>' not found"}`.
8. Any other exception type is not caught by `show`.

Note that because the entire expression is inside the `try`, a `KeyError` from `_get_db()`, `api.show_node`, or even `json.dumps` would be caught and reported as a missing-node error. In practice, the expected source is `api.show_node`.

## Side Effects

- Reads from the Reasons database via `api.show_node`.
- May initialize and cache the module-level `_db` path through `_get_db()`.
- At import time, the `@mcp.tool()` decorator registers `show` as an MCP tool.
- Does not intentionally write to the database or mutate belief state.
- `json.dumps` only allocates and returns a string.

## Error Handling

Caught:

- `KeyError` anywhere inside the `try` block.
- Converted to a JSON response with an `"error"` key.
- The function does not distinguish between a genuine missing node and an unexpected internal `KeyError`.

Not caught:

- `TypeError` from JSON serialization if `api.show_node` returns non-serializable data.
- `ValueError`, `OSError`, database/sqlite errors, file-not-found errors, etc.
- Errors from `json.dumps` other than `KeyError`.
- Invalid `node_id` types if called directly outside MCP validation.

Caller obligations:

- Treat the returned string as JSON.
- Check for an `"error"` key when the lookup may fail.
- Handle uncaught exceptions if calling `show` directly in Python.
- Configure the database before the first `_get_db()` call, typically via `REASONS_DB` or by running in a directory tree containing `reasons.db`.

## Usage Patterns

Typical MCP usage:

- An MCP client calls the `show` tool with a belief ID.
- The server returns pretty-printed JSON for the belief.
- If the belief does not exist, the client receives `{"error": "Node '...' not found"}`.

Programmatic usage:

```python
raw = show("ansible-is-declarative")
payload = json.loads(raw)
if "error" in payload:
    ...
```

Operational notes:

- The database path is resolved once and cached.
- Restarting the MCP server after changing `REASONS_DB` is the safe way to switch databases.
- If the working directory changes after `_db` is cached, `show` continues using the old database path.

## Dependencies

- `json` for serialization.
- `reasons.api.show_node` for the actual belief lookup.
- `reasons.api.DEFAULT_DB` indirectly through `_find_db()`.
- `_get_db()` and `_find_db()` in `reasons/mcp_server.py` for database discovery and caching.
- `mcp.server.fastmcp.FastMCP` via the `@mcp.tool()` decorator.
- `os` for environment/cwd-based database discovery in the module context.

## Topics to Explore

- [function] `reasons/api.py:show_node` — Defines the actual belief-detail payload and missing-node behavior that `show` depends on.
- [function] `reasons/mcp_server.py:_get_db` — Controls database path discovery and caching, which affects which database `show` reads.
- [file] `tests/test_mcp_server.py` — Likely covers MCP tool behavior including success and error paths for `show`.
- [file] `reasons/mcp_server.py` — Shows how `show` fits with sibling tools and FastMCP registration.
- [general] `FastMCP exception handling` — Determines how uncaught errors from `show` are surfaced to MCP clients.

## Beliefs

- `show-returns-str` — On success and caught `KeyError`, `show` returns a `str` containing JSON, not a Python dictionary.
- `show-catches-only-keyerror` — `show` catches only `KeyError`; other exceptions such as `TypeError`, `ValueError`, or database I/O errors propagate.
- `show-uses-cached-db-path` — `show` obtains its database path from `_get_db`, which caches the first resolved path in module global `_db`.
- `show-success-json-has-indent-2` — Successful results are serialized with `indent=2`, but the `KeyError` error JSON is serialized without indentation.
- `show-requires-show-node-keyerror-for-not-found` — The `Node '<id>' not found` response depends on `api.show_node` raising `KeyError` for missing nodes.
