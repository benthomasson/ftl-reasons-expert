---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The installed `mcp` package's `mcp/server/fastmcp/utilities/func_metadata.py` and `tools/base.py` are where signature→pydantic→`inputSchema` actually happens; reading them resolves every version-specific hedge above.

# Where the `inputSchema` actually comes from (and what these observations can't tell us)

## The short answer

The premise is correct in spirit but **the observations do not contain the two files in question**. Both `mcp/server/fastmcp/utilities/func_metadata.py` and `mcp/server/fastmcp/tools/base.py` came back with `"error": "File not found"`. So I cannot show you the `create_model` / `model_json_schema` / `Tool(inputSchema=...)` lines from this evidence — and I should not pretend otherwise.

What I *can* do is (a) state exactly what the repo side proves about the contract those files must satisfy, and (b) tell you what to run to close the gap.

## What the repo evidence establishes

**1. The dependency is a floor, not a pin.**

`pyproject.toml:19` declares `mcp = ["mcp>=1.0"]`. There is no upper bound, no lockfile in the observation set. That is the actual root cause of the "version-specific hedges": any 1.x FastMCP can be installed, and the internal module layout (`utilities/func_metadata.py`, `tools/base.py`) is not a stable public API. The `File not found` errors are consistent with either (i) the package not being installed in the scanned environment, or (ii) the installed version using a different internal path.

**2. There is exactly one schema source: the function signature.**

`reasons/mcp_server.py:25` creates `mcp = FastMCP("reasons")`, and 26 `@mcp.tool()` decorator sites span lines 57–582. Every tool is a plain Python function with annotated, defaulted parameters:

- `reasons/mcp_server.py:57` — `search(query: str, output_format: str = "markdown", depth: int = 1, include_out: bool = False, limit: int = 0, offset: int = 0)`
- `reasons/mcp_server.py:222` — `nogood(node_ids: list[str])` (required array)
- `reasons/mcp_server.py:267` — `propose_update(belief_ids: list[str] | None = None, …)`
- `reasons/mcp_server.py:317` — `propose_retract(…, tags: list[str] | None = None)`

There is **no hand-written JSON Schema anywhere in the repo**. Therefore `func_metadata.py` (whatever its installed path) must be doing the whole job: `inspect.signature` → dynamic pydantic model → `model_json_schema()` → the `inputSchema` field on the tool object built by `tools/base.py`. The `str` defaults and the `list[str] | None = None` parameters are precisely the cases that exercise string/enum-free primitives and `anyOf`/optional array generation.

**3. The generated schema is a runtime contract, not decoration.**

`reasons/mcp_client.py:82` reads `t.inputSchema` directly off discovered tools:

```python
"input_schema": t.inputSchema,
```

So the key name (`inputSchema`, camelCase, on the tool object) must match what `tools/base.py` sets. If a future `mcp` 1.x version renamed that attribute, this line is where the repo would break — which is why reading `tools/base.py` for the installed version is the right move.

**4. Docstrings are the description source.**

The `Args:` blocks inside `search` (`reasons/mcp_server.py:63–70`) and the others are Google-style. Whether FastMCP folds those into per-parameter `description` fields or only uses the summary as the tool description is a version-specific behavior that lives in `func_metadata.py`, not in this repo.

**5. The `reasons_lib` shim is irrelevant to schema generation.**

`reasons_lib/mcp_server.py` is a one-line `from reasons.mcp_server import *  # noqa`. Tool registration happens at import of `reasons/mcp_server.py`, so the shim inherits whatever the real module produced. No separate schema path exists.

## What is missing to actually resolve the hedges

- The installed `mcp` version (`importlib.metadata.version("mcp")` / `pip show mcp`) — needed to know which layout to expect.
- The real contents of `func_metadata.py` and `tools/base.py` for that version, or their relocated equivalents (some 1.x releases put the tool class in `mcp/server/fastmcp/server.py` or expose `mcp.server.fastmcp.tools` rather than `tools.base`).
- The remaining ~200 lines of `reasons/mcp_server.py` (the file is 600 lines; 400 were returned), to confirm no tool uses `Annotated`/`Field` overrides that would change schema output.
- The surroundings of `reasons/mcp_client.py:82`, to see how `input_schema` is consumed downstream.

Until those are supplied, the claim "reading them resolves every hedge" is a **good pointer, not a verified result**.

## Topics to Explore

- [general] `installed-mcp-version` — Run `importlib.metadata.version("mcp")` and `python -c "import mcp.server.fastmcp as f; print(f.__file__)"` to determine whether the `utilities/func_metadata.py` path even exists in the installed wheel
- [function] `reasons/mcp_server.py:propose_update` — The `belief_ids: list[str] | None = None` parameter at line 267 is the sharpest test of optional/array `anyOf` schema generation
- [file] `reasons/mcp_client.py` — Line 82 consumes `t.inputSchema`, making the generated schema an external contract that pins the camelCase attribute name
- [file] `reasons/mcp_server.py` — Lines 57–582 contain all 26 tool signatures; diffing them against the emitted schema is the fastest way to catch pydantic coercion surprises
- [general] `fastmcp-schema-pipeline` — Locate the actual `create_model` → `model_json_schema` → `Tool.inputSchema` chain in the installed package to replace inference with fact

## Beliefs

- `mcp-dependency-has-no-upper-bound` — `pyproject.toml:19` declares `mcp = ["mcp>=1.0"]`, so FastMCP internal module paths and schema-generation behavior are unconstrained across 1.x releases.
- `input-schema-requires-function-signature` — No repo file contains a literal JSON Schema; every tool's `inputSchema` is derived solely from the annotated parameters of its `@mcp.tool()` function in `reasons/mcp_server.py`.
- `mcp-client-requires-inputschema-attribute` — `reasons/mcp_client.py:82` reads `t.inputSchema`, so the tool object produced by `tools/base.py` must expose that exact camelCase attribute for client discovery to work.
- `optional-list-params-exercise-anyof-generation` — `propose_update` (line 267) and `propose_retract` (line 317) declare `list[str] | None = None`, which forces the schema generator to emit union/optional array schemas rather than plain `type: array`.
- `fastmcp-internal-paths-unverified` — Both `mcp/server/fastmcp/utilities/func_metadata.py` and `mcp/server/fastmcp/tools/base.py` returned `File not found`, so the internal pipeline cannot be confirmed from these observations.
