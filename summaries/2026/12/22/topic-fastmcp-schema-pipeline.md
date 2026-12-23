---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Locate the actual `create_model` → `model_json_schema` → `Tool.inputSchema` chain in the installed package to replace inference with fact

# Locating the `create_model` → `model_json_schema` → `Tool.inputSchema` chain

## Headline finding: the chain is not in this repo — and the observations prove it

All three greps ran against the `reasons` package, and the two producer-side symbols came back empty:

| Search | Result | Interpretation |
|---|---|---|
| `create_model` | 0 matches | Never called in project source |
| `model_json_schema` | 0 matches | Never called in project source |
| `inputSchema` | 1 match — `reasons/mcp_client.py:82` | The repo's only touchpoint, and it's a **read**, not a write |
| `Tool` symbol definitions | 0 | The class behind `t` at line 82 is defined in the SDK, not here |

Both `create_model` (Pydantic v2) and `.model_json_schema()` execute inside the **installed `mcp` package in site-packages**. What the repo owns is only the chain's two endpoints.

## Endpoint 1 — producer: `reasons/mcp_server.py`

- **Line 16**: `from mcp.server.fastmcp import FastMCP` — the guarded import (try/except raising the `pip install 'ftl-reasons[mcp]'` hint) is the repo's *only* connection to the schema machinery.
- **Line 25**: `mcp = FastMCP("reasons")`.
- **Line 57 onward**: every tool is a plain annotated function registered by `@mcp.tool()` — `search` (line 58: `def search(query: str, output_format: str = "markdown", depth: int = 1, include_out: bool = False, limit: int = 0, offset: int = 0) -> str`), then `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace` — with a twelfth decorator already visible at line 250 of this 600-line file.
- There is no hand-written JSON Schema and no manual `Tool` construction anywhere. The annotations, defaults, and `Args:` docstrings on these functions are the sole raw material.

## Endpoint 2 — consumer: `reasons/mcp_client.py:82`

Inside `McpBridge._session_lifecycle` (line 62), `session.list_tools()` is called at line 77, and the comprehension at lines 78–84 builds `self._tools` with:

```python
"name": t.name,                  # line 80
"description": t.description or "",  # line 81
"input_schema": t.inputSchema,   # line 82 — protocol camelCase renamed to snake_case here
```

That single line is why the grep found exactly one hit: the protocol field name exists at one point in the repo, where it's consumed and immediately re-keyed to `input_schema` for downstream code (per the module docstring, `ask.py`). The `t` is an instance of the SDK's `mcp.types.Tool` — which is exactly why `find_tool_symbol` found no `Tool` definition in-repo.

## The middle of the chain (SDK side — inference, pending verification)

The expected chain inside site-packages, producer → consumer:

1. `FastMCP.tool()` / `ToolManager.add_tool` in `mcp/server/fastmcp/server.py` registers each decorated function.
2. `Tool.from_function(fn, name, description)` in `mcp/server/fastmcp/tools/base.py` — the FastMCP `Tool` model expected to carry the `inputSchema` field.
3. It calls `func_metadata(fn)` in `mcp/server/fastmcp/utilities/func_metadata.py`, which inspects the signature and calls **Pydantic v2's `create_model`** to synthesize an arguments model from annotations and defaults.
4. `.model_json_schema()` on that generated model produces the JSON Schema stored on the Tool.
5. The `tools/list` handler converts to the wire-level `mcp.types.Tool` (`mcp/types.py` — the field is literally spelled `inputSchema`, camelCase) and serializes it over stdio.
6. `ClientSession.list_tools()` reconstitutes those objects — the `t` accessed at `mcp_client.py:81–84`.

Steps 2–5 are inference from SDK knowledge — the observations contain nothing from site-packages, and that's the missing piece.

## Replacing inference with fact — what to run next

```bash
SITE=$(python -c "import mcp, os; print(os.path.dirname(mcp.__file__))")
python -c "import importlib.metadata as md; print(md.version('mcp'))"   # pin the version FIRST

grep -rn "create_model" "$SITE/server/fastmcp/"
grep -rn "model_json_schema" "$SITE/server/fastmcp/"
grep -n "inputSchema" "$SITE/types.py" "$SITE/server/fastmcp/tools/base.py"
```

Then read the functions the greps land in — expected: `func_metadata` (or a helper like `func_params_to_model`) in `utilities/func_metadata.py`, and `Tool.from_function` in `tools/base.py`. Record `file:line` **together with the pinned `mcp` version**, because call sites have moved between SDK releases (schema computed at registration vs. list time; `inputSchema` vs. an internal `parameters` field converted at list time). Since both APIs are Pydantic v2 — `model_json_schema` doesn't exist on v1 models — the installed `pydantic` version is part of the fact set.

An empirical cross-check that needs no source reading — run the repo's own client against the repo's own server:

```python
from reasons.mcp_client import McpBridge
b = McpBridge("reasons-mcp")
b.connect()
print(b.list_tools()[0])  # the 'search' entry: input_schema produced by the chain
```

If the resulting `input_schema` contains properties `query/output_format/depth/include_out/limit/offset` matching the signature at `mcp_server.py:58`, the chain is confirmed end-to-end. One subtlety to settle while reading `func_metadata.py`: whether the `Args:` docstring blocks (e.g., `search`'s parameter docs, lines ~61–67) are parsed into per-parameter `description`s in the schema — older SDK versions ignored them; newer ones merge them.

## Topics to Explore

- [file] `<site-packages>/mcp/server/fastmcp/utilities/func_metadata.py` — Expected home of the `create_model` call; read `func_metadata` to see exactly how `search()`'s annotations and defaults become a Pydantic model, and whether docstring `Args:` text reaches the schema.
- [file] `<site-packages>/mcp/server/fastmcp/tools/base.py` — FastMCP's `class Tool` and `from_function()`; the expected `model_json_schema()` call site and the first assignment to `inputSchema`.
- [file] `<site-packages>/mcp/types.py` — The protocol-level `Tool` model with the literal camelCase `inputSchema` field; the wire contract read at `mcp_client.py:82` that any refactor must preserve.
- [function] `reasons/mcp_client.py:_session_lifecycle` — The repo's sole consumption point: tools are listed once at connect, `inputSchema` is renamed to `input_schema`, and the snapshot is cached for the bridge's lifetime.
- [general] `mcp-sdk-version-drift` — Schema-generation call sites moved across SDK releases; pin the installed `mcp` (and `pydantic`) versions before recording any file:line as fact.

## Beliefs

- `schema-chain-lives-in-site-packages` — `create_model` and `model_json_schema` occur zero times in the `reasons` repository (0 grep hits each); both execute inside the installed `mcp` package.
- `inputschema-single-read-site` — `inputSchema` is referenced exactly once in the repo, at `reasons/mcp_client.py:82`, where it is read from a `tools/list` result and re-keyed to `input_schema` before being cached in `McpBridge._tools`.
- `tool-schemas-derive-from-signatures` — Every tool served by `reasons-mcp` is registered via `@mcp.tool()` on an annotated module-level function in `reasons/mcp_server.py`, with no hand-written JSON Schema or manual `Tool` construction, so all schemas are SDK-generated from function signatures.
- `bridge-snapshots-tools-at-connect` — `McpBridge` populates `self._tools` exactly once, during `_session_lifecycle()` inside `connect()`; `list_tools()` thereafter returns the cached snapshot, so server-side schema changes mid-session are never re-fetched.
- `mcp-import-guards-differ` — `reasons/mcp_server.py` fails at import time when `mcp` is missing, while `reasons/mcp_client.py` defers the failure to `McpBridge.__init__` via `_require_mcp()`, and the two modules cite different install targets (`ftl-reasons[mcp]` vs `mcp>=1.0`).
