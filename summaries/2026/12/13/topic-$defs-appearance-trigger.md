---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: No parameter anywhere uses an `Enum`/`BaseModel`, so `$defs` cannot appear today; identifying the first realistic candidate (e.g. an `Enum` for `output_format` or `action`) clarifies the migration cost.

## Why `$defs` cannot appear today

The JSON Schema for each MCP tool is derived from the function signature of the `@mcp.tool()`-decorated functions in `reasons/mcp_server.py`. FastMCP hands those signatures to Pydantic, which emits an `inputSchema` where each property is a **self-contained inline schema** — `{"type": "string"}`, `{"type": "integer"}`, `{"type": "array", "items": {"type": "string"}}`, etc. `$defs` only appears when the type graph contains a **reusable composite** that Pydantic needs to hoist by reference (`Enum`, `BaseModel`, `Annotated` model, list-of-model, etc.).

Three observations from the codebase confirm the invariant:

1. **`Enum|BaseModel` has zero matches** (`find_enum_or_basemodel_usage`). Every parameter in `reasons/mcp_server.py` is `str`, `int`, `bool`, `list[str]`, or `X | None` — see `search` at line 58, `list_beliefs` at 103, `compact` at 252, `status` at 544, `list_gated` at 557, `what_if` at 176. None of these requires a reference type.
2. **`$defs` has zero matches** (`find_schema_defs_usage`) — consistent with (1) since there is nothing to reference.
3. **The only schema consumer sites are `reasons/ask.py:357` and `reasons/mcp_client.py:82`**, which receive whatever FastMCP emits and iterate `input_schema["properties"]`. No consumer today has ever seen a `$ref`/`$defs` shape, because none has been produced.

`output_format` and `action` are declared as `str` on purpose and only describe their allowed values in docstrings (`search` line 64: `"markdown", "json", "minimal", or "names-only"`; `what_if` line 184: `"retract", "assert", or "supersede"`). A string hint validates nothing, so the schema stays flat and `$defs` never triggers.

**Bottom line:** the *only* change that unblocks `$defs` is replacing at least one parameter's `str` hint with an `Enum` (or a `BaseModel`). `Literal[...]` will not do it — Pydantic renders `Literal` as an inline `enum` array, not a `$ref`.

## The first realistic candidate

Two candidates stand out. They differ sharply in surface area vs. payoff.

### `output_format` — highest leverage, but the value sets diverge

`find_output_format_usage` shows 23 references across 5 tools. That makes it the obvious candidate for reuse: one `OutputFormat` enum feeds five tool schemas. But the list of allowed values is **not identical** across the tools:

| Tool | Line | Documented values |
|---|---|---|
| `search` | 64 | `"markdown"`, `"json"`, `"minimal"`, `"names-only"` |
| `list_beliefs` | 112 | `"json"`, `"names-only"` |
| `compact` | 258 | `"default"`, `"names-only"` |
| `status` | 548 | `"json"`, `"names-only"` |
| `list_gated` | 563 | `"json"`, `"names-only"` |

A single enum either over-admits (`compact(output_format="json")` becomes silently accepted but falls through to the default renderer) or you must split into two enums (`OutputFormat` for `search`, `BareFormat` for the rest). The cost is not "swap the type hint"; it is "negotiate the vocabulary first."

### `action` — smallest pilot, cleanest closed set

`what_if` (`mcp_server.py:176`) declares `action: str = "retract"` with exactly three documented values at line 184: `"retract"` (default), `"assert"`, `"supersede"`. The branch logic at lines 189–196 compares against string literals:

```python
if action == "assert":
    ...
elif action == "supersede":
    ...
else:  # retract
```

This is the smallest realistic migration: one signature, one docstring, two comparisons. It won't unlock reuse across tools (only `what_if` gains a `$defs` block), but it validates the end-to-end pattern — schema shape, coercion, consumer behavior — at a fraction of the cost.

## Migration cost, concretely

**If you pilot `action` (recommended first step):**

1. Add `from enum import StrEnum`; define `class Action(StrEnum): retract = "retract"; assert_ = "assert"; supersede = "supersede"`. Use `StrEnum` (or `(str, Enum)`) so `action == "assert"` at line 189 continues to work unchanged — plain `Enum` would break those comparisons.
2. Change `mcp_server.py:176` from `action: str = "retract"` to `action: Action = Action.retract`.
3. Update the docstring at line 184 so it doesn't lie about the type.
4. Callers (`what_if(node_id, action="retract")`) keep working — FastMCP/Pydantic coerces the string to the enum on the way in.
5. After this, `$defs` appears in `what_if`'s `inputSchema` as `{"$defs": {"Action": {"enum": [...]}}, "properties": {"action": {"$ref": "#/$defs/Action"}}}` (approximate). The two consumer sites — `ask.py:357` and `mcp_client.py:82` — only walk `properties`, so they tolerate it; but this must be confirmed empirically.

**If you then follow with `output_format`:**

1. Change the hints at `mcp_server.py:58, 103, 252, 544, 557`.
2. Update comparisons at lines 122, 551, 566 (`if output_format == "names-only"`) — works automatically with `StrEnum`/`(str, Enum)`.
3. Update call sites at lines 70 and 260 (`api.search(format=output_format, ...)`, `api.compact(format=output_format, ...)`) — the `api` layer expects `str`, so either rely on `StrEnum` inheritance or pass `.value`.
4. Update docstrings at lines 64, 112, 258, 548, 563.
5. Update `reasons/cli.py:3125` and `:3170`, which currently read/handle `args.format` as a string — should share the new enum vocabulary to avoid drift.
6. Tests in `tests/test_mcp_server.py:80, 611, 617, 623, 629, 637` pass keyword strings (`output_format="json"`); they should pass through Pydantic coercion, but confirm.

**What is missing from the observations:** the actual `inputSchema` output of a `@mcp.tool()` function, and the FastMCP/Pydantic code path that generates it. The `$defs` shape above is inferred from Pydantic v2's standard behavior, not observed in this repo. The fastest way to lock the migration shape is a throwaway `@mcp.tool()` that takes one enum parameter and dumping `mcp.get_tools()["x"].inputSchema`.

## Topics to Explore

- [function] `reasons/mcp_server.py:what_if` — Smallest enum pilot (`action: str` at line 176, branches at 189–196); validates `$defs` end-to-end at low cost
- [function] `reasons/mcp_server.py:search` — Highest-leverage `output_format` candidate at line 58; its value set (`markdown|json|minimal|names-only`) differs from `list_beliefs`/`compact`, so it exposes the vocabulary-split decision
- [file] `reasons/ask.py` — Consumer of `input_schema` at line 357; verify it tolerates a `$ref`/`$defs` schema once enums are introduced
- [file] `reasons/cli.py` — Secondary consumer of the `output_format` vocabulary at lines 3125 and 3170; keeps the CLI flag and MCP enum from drifting apart
- [general] `fastmcp-schema-generation` — Empirically dump the `inputSchema` for a temporary enum parameter to confirm the exact `$defs` shape before migrating

## Beliefs

- `mcp-server-uses-only-primitive-hints` — Every `@mcp.tool()` parameter in `reasons/mcp_server.py` is typed `str`, `int`, `bool`, `list[str]`, or `X | None`, and no parameter uses `Enum` or `BaseModel`.
- `codebase-has-zero-defs-and-zero-enums` — The repository contains zero occurrences of `Enum`, `BaseModel`, or `$defs`, consistent with FastMCP/Pydantic emitting only inline property schemas from primitive hints.
- `output-format-value-sets-diverge-across-tools` — `search` admits `markdown|json|minimal|names-only` (`mcp_server.py:64`), `list_beliefs`/`status`/`list_gated` admit `json|names-only` (lines 112, 548, 563), and `compact` admits `default|names-only` (line 258) — so no single `OutputFormat` enum covers all five tools without runtime narrowing or split enums.
- `what-if-action-is-a-closed-three-value-set` — `what_if` (`mcp_server.py:176`) declares `action: str = "retract"` with documented alternatives `"assert"` and `"supersede"` (line 184), the cleanest closed set among all tool parameters.
- `input-schema-consumers-enumerate-properties` — `reasons/ask.py:357` and `reasons/mcp_client.py:82` consume MCP `inputSchema`/`input_schema` by walking `properties`, so any new `$ref`/`$defs` shape must be tolerated there rather than in `mcp_server.py` itself.
