---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Anthropic's `{"name","description","input_schema"}` tool definition, which this dict mirrors.

# Anthropic's `{"name","description","input_schema"}` Tool Definition

## The shape

Anthropic's Messages API expects each tool to be a JSON object with exactly three top-level keys:

| Key | Type | Purpose |
|---|---|---|
| `name` | string | Stable identifier the model uses when emitting a `tool_use` block. Must match `^[a-zA-Z0-9_-]{1,64}$` and be unique per request. |
| `description` | string | Natural-language guidance — this is the *only* thing the model sees when deciding whether/when to call the tool, so good descriptions do most of the "routing" work. |
| `input_schema` | object | A JSON Schema document (Draft 7 subset) describing the tool's arguments, normally `{"type": "object", "properties": {...}, "required": [...]}`. |

The model emits a `tool_use` block whose `input` is validated against `input_schema`. Anthropic uses **snake_case** here (`input_schema`), whereas the Model Context Protocol uses **camelCase** (`inputSchema`) — which is exactly the seam this codebase normalizes.

## How it maps in this codebase

The dict is not constructed with Anthropic's SDK directly; it is a **normalized intermediate representation** produced from MCP tool descriptors and then consumed by the `ask` pipeline.

### 1. Producer — `reasons/mcp_client.py:82`

```python
"input_schema": t.inputSchema,
```

`t` is an MCP `Tool` object (the return element of an MCP `list_tools` call). MCP exposes the schema as `inputSchema`; this line renames it to `input_schema` at the dict-construction site. The surrounding `{...}` dict (not shown in the observation window) must also populate `"name": t.name` and `"description": t.description` for the shape to be complete — the test fixtures confirm the full shape.

`find_inputSchema_usage` shows this is the **only** place in the repo where MCP's camelCase form is read (`total_count: 1`) — so `mcp_client.py` is the sole adaptation boundary.

### 2. Consumer — `reasons/ask.py:357`

```python
schema = tool.get("input_schema", {})
```

The `ask` module reads the schema back out. Using `.get(..., {})` rather than `[...]` means a malformed or absent schema degrades to an empty dict instead of raising `KeyError` — important because the schema is likely rendered into the prompt text (see "What's missing" below) rather than passed to the model's native tool-use channel.

### 3. Test fixtures — `tests/test_ask_mcp.py`

The fixtures lock in the contract:

- Line 63: `{"name": "tool_a", "description": "Tool A", "input_schema": {"properties": {}}}`
- Line 66: `{"name": "tool_b", "description": "Tool B", "input_schema": {"properties": {}}}`
- Line 74: `{"name": "list_tables", "description": "List tables", "input_schema": {"properties": {}}}`
- Line 165: a realistic schema — `{"properties": {"sql": {"description": "SQL", "type": "string"}}}`
- Lines 201 and 229: empty-parameter tools (again `{"properties": {}}`).

Note that these fixtures omit `"type": "object"` at the top level. That's technically valid JSON Schema (the `type` keyword is optional; `properties` implies object-like intent) and Anthropic's validator will accept it, but for real tool-use it's convention to be explicit. The fixtures therefore demonstrate that the code path tolerates minimally-specified schemas.

## Why the rename matters

- Anthropic's Messages API and the LangChain `ChatAnthropic` adapter installed at `reasons/llm.py:21` both speak `input_schema`.
- MCP's `Tool` dataclass (`inputSchema`) uses the JSON-RPC convention of camelCase.
- By doing the rename exactly once at `reasons/mcp_client.py:82`, every downstream consumer (e.g. `ask.py:357`) is written against the Anthropic-flavored key. This is the classic **anti-corruption layer** pattern: the protocol-specific naming stays in the client that speaks the protocol.

## What the observations do not show (gaps)

- **The full dict body in `mcp_client.py`.** We see only line 82. Lines for `"name"` and `"description"` are inferred from the test fixtures, not observed. A future reader should confirm the surrounding lines to rule out `t.title` or `t.annotations` being mixed in.
- **No `mirrors` comment exists in the codebase.** `find_mirrors_comment` returned `total_count: 0`, so the "which this dict mirrors" framing comes from the task prompt, not an in-repo comment. The mirroring is evidenced by the key names and test fixtures, not by documentation.
- **No local `list_tools` definition.** `find_list_tools_symbol` found zero definitions — `list_tools` is almost certainly a method on an `mcp.ClientSession`, not project code.
- **How `ask.py` uses the resulting `schema`.** We only see the assignment. Whether it is rendered into the prompt as text, hashed for caching, or passed to `llm.bind_tools(...)` is not observable. Notably, `_invoke_api` at `reasons/llm.py:212` calls `llm.invoke(prompt)` with a bare string and no `tools=` kwarg, which suggests schemas are serialized into the prompt text rather than using Anthropic's native `tools` parameter.
- **Whether the MCP server side (`reasons/mcp_server.py`) already emits this shape.** The server uses `@mcp.tool()` decorators and FastMCP derives schemas from the type hints; those flow through the MCP wire format as `inputSchema` and only become `input_schema` after the client-side rename.

## Topics to Explore

- [file] `reasons/mcp_client.py` — Full context around line 82 to confirm which fields (`name`, `description`) are included and whether extra MCP metadata is dropped.
- [function] `reasons/ask.py:ask` — How the `input_schema` dict is rendered into the prompt; the line 357 call site is the beginning, not the end, of the story.
- [function] `reasons/mcp_server.py:search` — Shows how FastMCP derives a JSON Schema from Python type hints, which is the *upstream* source of `inputSchema`.
- [file] `tests/test_ask_mcp.py` — Full fixture set (especially the SQL-tool case at line 165) as the executable spec for this dict shape.
- [general] `mcp-to-anthropic-schema-normalization` — The rename boundary at `mcp_client.py:82`; worth deciding whether it should live in a single helper if more MCP fields are ever forwarded.

## Beliefs

- `mcp-client-renames-inputSchema-to-input_schema` — `reasons/mcp_client.py:82` is the sole site converting MCP's camelCase `Tool.inputSchema` into Anthropic's snake_case `input_schema` key.
- `ask-tolerates-missing-input-schema` — `reasons/ask.py:357` uses `tool.get("input_schema", {})`, so a tool dict lacking `input_schema` yields `{}` instead of a `KeyError`.
- `tool-dict-contains-name-description-input-schema` — Test fixtures at `tests/test_ask_mcp.py:63,66,74,165` assert every normalized tool dict carries exactly `name`, `description`, and `input_schema`.
- `input-schema-is-json-schema-subset` — The `input_schema` values in tests range from minimal `{"properties": {}}` to typed property maps like `{"properties": {"sql": {"description": "SQL", "type": "string"}}}`, confirming JSON Schema is the expected grammar.
- `anthropic-schema-shape-is-not-documented-in-repo` — A grep for "mirrors" returns zero matches, so the correspondence to Anthropic's tool format is expressed by key names and tests, not by an in-code comment.
