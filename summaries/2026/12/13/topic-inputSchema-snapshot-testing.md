---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: There is no test asserting schema shape; adding a golden-file test per tool would lock the pydantic-v2 contract against future `mcp` or parameter-type changes.

## Why this matters (and what "schema shape" means here)

`reasons/mcp_server.py` doesn't hand-write JSON Schema. It registers each tool with `FastMCP` (`mcp = FastMCP("reasons")`, then repeated `@mcp.tool()` decorators on `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, …). FastMCP introspects each decorated function's signature and docstring and converts it into a Pydantic-v2 model, then emits an `inputSchema` payload to MCP clients.

That means the tool's wire contract is a *derived* value: parameter names, Python type annotations (e.g. `list[str] | None = None` in `propose_nogood`, `int = 0` in `list_beliefs`, `str = "markdown"` in `search`), and defaults all feed into the schema. Any of the following silently changes it:

- Editing a parameter type or default in `reasons/mcp_server.py`.
- Renaming/reordering arguments.
- Upgrading `mcp` (and hence its Pydantic version) — `pyproject.toml:19` declares `mcp = ["mcp>=1.0"]` with **no upper bound**.
- Pydantic-v2 emitting schemas differently across minor versions (e.g. `anyOf` vs `oneOf` for `Optional`, inclusion of `default`, `title`, `$defs`/`$ref`).

## Where the current tests sit

`tests/test_mcp_server.py` (641 lines) is a thorough behaviour suite — but it exercises the *inner* function bodies, not the MCP layer. Examples:

- `mcp_server.search("true")` → asserts result contains `premise-a`/`premise-b`
- `mcp_server.show("premise-a")` → asserts `result["text"] == "A is true"` and `result["truth_value"] == "IN"`
- `mcp_server.list_beliefs()` → asserts `len(result["nodes"]) == 3`

None of these go through `FastMCP.list_tools()`, none inspect the generated `inputSchema`, and none call the MCP `call_tool` boundary. If `@mcp.tool()` registration emitted an invalid or reshaped schema, **these tests would still pass**.

The only schema-shaped code paths are consumed elsewhere:

- `reasons/mcp_client.py:82` — `"input_schema": t.inputSchema` (verbatim passthrough of the SDK's schema object)
- `reasons/ask.py:357` and `:487` — `schema = tool.get("input_schema", {})` (rendered into the LLM prompt)
- `reasons/ask.py:539` — `result = bridge.call_tool(tool_name, args)`

And the only tests that touch `input_schema` are in `tests/test_ask_mcp.py` (lines 49, 63, 66, 74, 165, 201, 229) via `FakeBridge` with **hand-written** `input_schema` dicts. Those validate that `_build_tools_section` renders whatever it is given; they never assert what `FastMCP` actually emits for `reasons/mcp_server.py`'s tools.

The whole-repo pattern scan `grep_schema_related_tests` (`schema|golden|snapshot|pydantic|inputSchema|input_schema`) is reported as `total_count: 0`. That result is itself suspicious given the `tests/test_ask_mcp.py` hits above, so it may be scoped rather than repo-wide (see caveats below) — but the substantive conclusion holds: **nothing asserts the schema of a real `reasons/mcp_server.py` tool.**

## What a golden-file test would buy

A per-tool golden test would:

1. Enumerate the registered tools from the `FastMCP` instance (e.g. via `mcp.list_tools()` / the tool manager, converting Pydantic models to dicts with `model_dump()`).
2. Compare each tool's `inputSchema` against a committed JSON fixture (one file per tool, or one file per tier).
3. Fail with a readable diff on any change — a parameter rename, a type change (`str` → `list[str]`), a default change, or a Pydantic-v2 shape change from a `mcp` upgrade.

That failure becomes the *signal*: any schema drift now shows up as a reviewable diff, instead of silently changing the strings fed into the LLM prompt via `_build_tools_section` (`reasons/ask.py:356-408`).

Because `mcp>=1.0` is unbounded, this is the only defence against the SDK/Pydantic changing the shape of `inputSchema` under you. It effectively **pins the contract** without pinning the dependency.

## Caveats / gaps in the observations

- `reasons/mcp_server.py` is 600 lines but only 500 are shown; `main()`, `status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal` are referenced in tests/`pyproject.toml:28` (`reasons-mcp = "reasons.mcp_server:main"`) but not visible — a complete golden suite must cover those too.
- `tests/test_mcp_server.py` is 641 lines with only 500 shown; the tail has proposal-flavoured tests (`accept_proposal`, `reject_proposal`, `show_proposal`) but nothing schema-shaped.
- The `grep_schema_related_tests` result of `0` contradicts the visible `input_schema` occurrences in `tests/test_ask_mcp.py`, so treat the grep as scoped (likely to `tests/test_mcp_server.py`) rather than whole-repo.
- No sample of the *actual* emitted `inputSchema` is present in the observations, so the precise nature of the pydantic-v2 shape being locked (e.g. whether `default`, `title`, or `$defs` appear) cannot be verified here — that is exactly what a golden file would capture.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The unshown lines 500–600 contain `status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal`, and `main()`; the golden suite must include them.
- [function] `reasons/mcp_server.py:search` — Richest parameter surface (`output_format`, `depth`, `include_out`, `limit`, `offset`) — best first candidate to snapshot.
- [file] `reasons/mcp_client.py` — Line 82 passes `t.inputSchema` through verbatim; this is the single boundary where the SDK's schema becomes the `input_schema` dict consumed downstream.
- [function] `reasons/ask.py:_build_tools_section` — Renders schema-derived strings into the LLM prompt; silent schema drift here changes prompt text for every `ask` call.
- [general] `mcp-pydantic-schema-generation` — Understand how FastMCP converts type hints like `list[str] | None` into JSON Schema (`anyOf`, `$defs`, defaults) — this is exactly the contract a golden test would freeze.

## Beliefs

- `mcp-tests-bypass-schema-layer` — `tests/test_mcp_server.py` calls tool functions directly and never exercises FastMCP tool registration or `inputSchema` generation.
- `mcp-version-unpinned-upper-bound` — `pyproject.toml:19` declares `mcp>=1.0` with no upper bound, so an SDK bump can change generated schemas without any test failing.
- `input-schema-flows-through-mcp-client` — `reasons/mcp_client.py:82` copies `t.inputSchema` verbatim into the `input_schema` key consumed by `reasons/ask.py:357` and `:487`.
- `ask-tests-use-fake-schemas` — `tests/test_ask_mcp.py` uses a `FakeBridge` with hand-written `input_schema` dicts, validating prompt rendering, not FastMCP's real output.
- `fastmcp-derives-schema-from-signature` — Each `@mcp.tool()` function's annotations and defaults (e.g. `list[str] | None = None` in `propose_nogood`) directly determine the JSON Schema exposed to MCP clients.
