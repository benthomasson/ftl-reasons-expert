---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Line 82 in reasons/mcp_client.py

# Line 82 — `"input_schema": t.inputSchema,`

This line is a single key-value pair inside a dictionary comprehension in `McpBridge._session_lifecycle`. Though not a standalone function/class, it is the mapping that translates one field of an MCP tool definition into the internal tool-dict shape used by the rest of the system.

## 1. Purpose

When `McpBridge` connects to an MCP server, it calls `session.list_tools()` and gets back SDK `Tool` objects. Each `Tool` has three relevant fields per the MCP spec:

- `name` (str)
- `description` (str | None)
- `inputSchema` (JSON Schema object, camelCase in the wire format / SDK model)

Line 82 is the piece that copies the tool's `inputSchema` into the internal dict under the key `input_schema` (snake_case). It exists so downstream code (e.g. `list_tools()` consumers such as `ask.py`) receives tool definitions in the shape expected by the Anthropic tool-use API:

```python
{"name": ..., "description": ..., "input_schema": ...}
```

So line 82 is effectively an **adapter** from MCP's naming (`inputSchema`) to the Anthropic tool-definition convention (`input_schema`), while the surrounding comprehension performs the same job for `name` and `description`.

## 2. Contract

- **Precondition:** `t` is an MCP SDK `Tool` (from `mcp.types`, usually `mcp.types.Tool`). The SDK model exposes the attribute `inputSchema`. The enclosing `try` in `_session_lifecycle` has already awaited `session.list_tools()` successfully.
- **Postcondition (of the enclosing dict):** Every entry of `self._tools` has exactly the keys `"name"`, `"description"`, `"input_schema"`, in that insertion order.
- **Invariant:** `self._tools[i]["input_schema"]` is a reference to `tools_result.tools[i].inputSchema` — **not a copy**, not validated, not defaulted. Whatever the MCP server returned is what the consumer will see.
- **Unenforced assumption:** the code assumes `t.inputSchema` is present and JSON-Schema-shaped (typically `{"type": "object", "properties": {...}, "required": [...]}`). Nothing checks this. `description` is defensively defaulted to `""` on line 81; `inputSchema` is **not** defensively defaulted on line 82.

## 3. Parameters

There are no explicit parameters. The only operand is `t`, the current MCP `Tool` produced by the comprehension's iterator:

```python
for t in tools_result.tools
```

Edge cases:

- `tools_result.tools == []` → iteration body never runs; `self._tools == []` (fine).
- `t.inputSchema is None` → stored as `None` — no error here, but likely to fail later when the schema is sent to the Anthropic API.
- `t.inputSchema` is a dict with unknown keywords → passed through verbatim; MCP does not validate schemas, and neither does this code.
- `t` lacks `inputSchema` (e.g. because of an SDK version change) → `AttributeError` is raised from this line.

## 4. Return Value

Line 82 has no return of its own — it contributes a key to a dict that becomes an element of `self._tools`. The enclosing `self._tools = [...]` produces a list of dicts that `list_tools()` returns to callers. Callers receive the schema exactly as the MCP server provided it.

## 5. Algorithm (step-by-step for the enclosing comprehension)

1. Await `session.list_tools()`, getting `tools_result`.
2. Iterate `tools_result.tools` — each element is an MCP `Tool`.
3. For each tool:
   - Take `t.name`.
   - Take `t.description`, coercing `None` → `""` (line 81).
   - Take `t.inputSchema` **verbatim** and store under key `"input_schema"` (line 82).
4. Collect into a new list and assign to `self._tools`.
5. `self._ready.set()` later unblocks `connect()` so `list_tools()` can be called.

## 6. Side Effects

- No I/O on line 82 itself. The only side effect of the comprehension is overwriting `self._tools` on the bridge instance.
- No copy is made; `inputSchema` dict objects are shared with the SDK's parsed response. Mutating a returned dict's `"input_schema"` would mutate the SDK response object too (in practice nobody does this).
- Runs on the background event-loop thread inside `_session_lifecycle`; assignment to `self._tools` happens-before `self._ready.set()`, and `threading.Event.wait()` provides the memory barrier the caller relies on to see the value.

## 7. Error Handling

- `AttributeError` if `t.inputSchema` is missing (SDK mismatch, or a non-Tool object sneaking into `tools_result.tools`).
- `KeyError`/`TypeError` should not occur here since this is a dict literal — but if `tools_result.tools` yields `None`, `t.name` on line 80 fails first.
- Any exception raised anywhere in the comprehension is caught by `except Exception as e:` at line 90, stored in `self._error`, and `self._ready.set()` is called. Then `connect()` — which was waiting on `self._ready` — sees `self._error` and re-raises it. So a bad `inputSchema` surfaces as a `connect()` failure, not silently.
- Because line 82 does no validation, a **schema-level** error (e.g. malformed JSON Schema) will fail much later — when the caller sends it to the Anthropic API — not here.

## 8. Usage Patterns

- `_session_lifecycle` is the only writer of `self._tools`; it populates the list once per connect.
- Consumers call `bridge.list_tools()` (returns `self._tools`) after `connect()` succeeds. They are expected to:
  - Treat `input_schema` as an arbitrary MCP-provided JSON Schema.
  - Not assume a `$schema` key or specific draft version.
  - Not mutate the dicts if they care about thread-safety with the bridge.
- `call_tool(name, arguments)` uses `name` to identify which tool to invoke; `input_schema` is used by the *model*/caller to decide what `arguments` to send — it is not consulted by `_call_tool_async`.

## 9. Dependencies

- **MCP SDK** (`mcp>=1.0`): `mcp.types.Tool` with the camelCase `inputSchema` attribute. This camelCase name is imposed by the MCP spec, not by Python convention — a reader might incorrectly "fix" this to `input_schema` and break the bridge.
- **Anthropic tool API convention** (by implication): the dict keys `name`/`description`/`input_schema` match Anthropic's `tools=[...]` request format.
- No other internal modules.

## Topics to Explore

- [function] `reasons/mcp_client.py:_session_lifecycle` — Produces `self._tools`; where the try/except and `self._ready.set()` handshake with `connect()` lives.
- [function] `reasons/mcp_client.py:call_tool` — How the `name` from each tool dict is later used to invoke a tool via `_call_tool_async`.
- [file] `reasons/ask.py` — Consumer of `list_tools()`; shows whether `input_schema` is forwarded verbatim to the model API.
- [general] `mcp-tool-inputschema` — The MCP spec requirement that every `Tool` include an `inputSchema` object (JSON Schema), which this line relies on.
- [general] `anthropic-tool-format` — Anthropic's `{"name","description","input_schema"}` tool definition, which this dict mirrors.

## Beliefs

- `input-schema-maps-to-anthropic-tool-format` — Line 82 renames MCP's camelCase `inputSchema` to the snake_case `input_schema` key expected by the Anthropic tool definition format.
- `input-schema-is-not-defaulted` — Unlike `description` (defaulted with `or ""`), `inputSchema` has no fallback; a missing attribute raises `AttributeError` at line 82.
- `tool-list-contains-exactly-three-fields` — Each entry in `self._tools` contains exactly the keys `name`, `description`, and `input_schema`.
- `tool-listing-errors-surface-via-connect` — Any exception raised on line 82 (or the preceding tool-listing lines) is captured in `self._error` and re-raised by `connect()` rather than swallowed.
- `bridge-assumes-mcp-spec-input-schema` — The code assumes every MCP `Tool` has an `inputSchema` attribute because the MCP spec requires it, but does not verify the assumption at runtime.
