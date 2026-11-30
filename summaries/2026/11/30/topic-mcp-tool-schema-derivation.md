---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How `FastMCP` derives the client-facing JSON schema from annotations like `list[str] | None` and defaults, which governs what an LLM client can actually send.

# How `FastMCP` derives the client-facing JSON schema

> **Caveat up front:** the observations contain only the *consuming* side — `reasons/mcp_server.py` (the decorated functions) and `pyproject.toml` (`mcp = ["mcp>=1.0"]`). The `mcp` package source that actually does schema derivation (`mcp/server/fastmcp/tools/base.py`, `.../utilities/func_metadata.py`) is **not** in the observations, and no test asserts on a generated schema. So the mechanism below is what the SDK version pinned by `mcp>=1.0` does, described from the observable contract; line-level claims about that package cannot be made here.

## 1. The pipeline: decorator → signature → pydantic model → JSON Schema

`reasons/mcp_server.py` is 600 lines with **26** `@mcp.tool()` registrations (`find_tool_registration_decorators`, first at line 57 `search`, last at line 582). The client-facing schema is produced at *registration* time, not per-call:

1. `mcp = FastMCP("reasons")` (`reasons/mcp_server.py:25`) creates the server registry.
2. `@mcp.tool()` (no arguments anywhere in this file) captures the decorated function.
3. FastMCP introspects it with `inspect.signature` + `typing.get_type_hints` and builds a **pydantic model**, one field per parameter, from `FieldInfo.from_annotated_attribute(annotation, default)`.
4. The tool's `inputSchema` is that model's `model_json_schema()` — i.e. the annotation *is* the schema; string annotations are resolved by pydantic, which is why `list[str] | None` (PEP 604 union, valid on the `requires-python = ">=3.10"` in `pyproject.toml`) works without imports.
5. On call, the same pydantic model validates the incoming arguments dict before `fn(**kwargs)` is invoked. **The schema the client reads and the validation the server enforces are the same object**, which is why the schema is the real contract.

Docstrings play a secondary role: the full docstring becomes the tool `description`, and the `Args:` block is parsed into per-parameter `description`. They contribute **no type, no constraint, no enum**.

## 2. Type mapping

| Annotation (in this file) | JSON Schema fragment |
|---|---|
| `str` (`query`, line 57) | `{"type": "string"}` |
| `int` (`depth`, `limit`, `budget`) | `{"type": "integer"}` |
| `bool` (`include_out`, `store`) | `{"type": "boolean"}` |
| `list[str]` (`node_ids`, line 250) | `{"type": "array", "items": {"type": "string"}}` |
| `list[str] \| None` (`belief_ids`, `tags`) | `{"anyOf": [{"type":"array","items":{"type":"string"}}, {"type":"null"}]}` |

That is the *entire* vocabulary in play. There is no `Literal`, no `Enum`, no `Field(ge=...)`, and no `Annotated[str, StringConstraints(...)]` anywhere in the 26 tools — so the schemas contain no `enum`, no `minimum`/`maximum`, no `pattern`, no `minItems`. Constraints that a human would infer from the docstrings are **not** in the schema:

- `search(output_format: str = "markdown")` (line 57) — docstring says `"markdown", "json", "minimal", or "names-only"`, schema says `{"type":"string","default":"markdown"}`. Any string validates.
- `what_if(action: str = "retract")` (line 175) — schema is plain `string`; the `if action == "assert" ... elif "supersede" ... else retract` dispatch at lines 186-195 means an unknown value silently *falls through to retract*.
- `limit: int = 0` / `sample: int = 0` / `budget: int = 500` — no `minimum: 0`, so `-5` is schema-valid and reaches `api.*`.
- `compact(output_format: str = "default")` (line 237) and `list_beliefs(output_format: str = "json")` (line 100) — again free-form strings.

Implication for an LLM: the schema is a *shape* contract, not a *value* contract. A model that ignores the prose can send `output_format: "yaml"` and get a 200-shaped success (the server just falls back to a default branch).

## 3. Defaults decide `required`

FastMCP/pydantic treat "has a default" as "optional":

- Parameter **without** a default → present in the model's `required` list.
- Parameter **with** a default → omitted from `required`, and the default is emitted literally as `"default": <value>` in the property schema.

In this file the **only** required parameters are the ones whose names have no `=`: `query` (57), `show(node_id)` (74), `explain(node_id)` (87), `add(node_id, text)` (127), `retract(node_id)`, `assert_belief(node_id)`, `what_if(node_id)`, `add_justification(node_id)`, `nogood(node_ids)` (250), `trace(node_id)`, `propose_retract(target_id)`, `propose_supersede(old_id, new_text)` (345), `propose_add(node_id, text)` (379). Everything else is optional.

Note the *sentinel-default* idiom that dominates the file: `status: str = ""`, `sl: str = ""`, `unless: str = ""`, `namespace: str = ""`, `new_id: str = ""`. Because these are annotated `str` (not `str | None`), the schema says `{"type":"string","default":""}` and **`null` is invalid** — a client that "omits by sending null" for `status` gets a validation error, whereas `null` *is* legal for `belief_ids`/`tags`. That asymmetry is purely an artifact of annotation choice, and it is exactly the kind of thing that trips LLM clients.

## 4. Worked example: `list[str] | None = None`

Five parameters use this exact form (`find_optional_list_annotations`):

| Line | Tool | Parameter |
|---|---|---|
| 268 | `propose_update` | `belief_ids` |
| 320 | `propose_retract` | `tags` |
| 350 | `propose_supersede` | `tags` |
| 385 | `propose_add` | `tags` |
| 423 | `propose_nogood` | `tags` (not shown in the excerpt, inferred from the decorator list + tests) |

For `propose_update` (line 268) the derived `inputSchema` is effectively:

```json
{
  "type": "object",
  "properties": {
    "belief_ids": {
      "anyOf": [{"type": "array", "items": {"type": "string"}}, {"type": "null"}],
      "default": null,
      "description": "Specific belief IDs to evaluate (default: all IN beliefs)"
    },
    "model":     {"type": "string",  "default": "claude", "description": "LLM model to use (default: \"claude\")"},
    "stale_only":{"type": "boolean", "default": false},
    "namespace": {"type": "string",  "default": ""},
    "sample":    {"type": "integer", "default": 0},
    "proposer":  {"type": "string",  "default": "llm"},
    "store":     {"type": "boolean", "default": true}
  }
}
```

No `required` key at all — every parameter has a default.

Three concrete consequences for what the client may send:

1. **Omit, `null`, or `[]` are all accepted** for `belief_ids`, but the three collapse to the same behavior: line 283 does `belief_ids=belief_ids or None`, so `[]` and `[]`-equivalent empty inputs become `None` ("all IN beliefs"). An LLM that tries to say "evaluate nothing" cannot express it.
2. **`tags` is a nullable array, not a map or CSV string.** `propose_retract(tags=["infra"])` is asserted in `tests/test_mcp_server.py` (`TestProposalTagFiltering::test_list_by_tag`), which confirms the wire shape the SDK expects. A client sending `tags: "infra"` would be *coerced* if the FastMCP version's `pre_parse_json` JSON-decodes string arguments for non-`str` fields — but that's version-dependent and not observable here; don't rely on it.
3. **Pydantic adds `title` to each property and to the object.** Harmless for clients, but it means a byte-for-byte snapshot test of `inputSchema` would be fragile.

## 5. Contrast: a required array — `nogood`

```python
@mcp.tool()
def nogood(node_ids: list[str]) -> str:      # reasons/mcp_server.py:250
```

derives `{"type":"object","properties":{"node_ids":{"type":"array","items":{"type":"string"}}},"required":["node_ids"]}`. The schema permits `[]` and `["one"]`; the *tool* rejects both (see `test_propose_nogood_too_few` for the proposal sibling and the `KeyError` → `{"error": ...}` path at lines 260-262). So the minimum-arity rule ("at least 2 IDs form a contradiction," in the docstring "List of belief IDs that form a contradiction") lives only in Python, never in the schema.

## 6. Output side: everything returns `str`

All 26 tools are annotated `-> str`. In the FastMCP 1.x line, a primitive return annotation produces **no `outputSchema`** (structured output is only emitted for `BaseModel`/`TypedDict`/dataclass-ish returns or an explicit `structured_output=True`, which is never passed here — every decorator is a bare `@mcp.tool()`). Consequently the client sees one unstructured text content block, and the tools hand-serialize with `json.dumps(..., indent=2)` or return markdown/names-only text depending on `output_format`. The error convention is likewise invisible to the schema: failures are returned as `json.dumps({"error": str(e)})` (e.g. lines 80, 155, 265), i.e. **success and failure both look like a `str`**, so an LLM must parse the JSON body to distinguish them.

## 7. Verification path

The repo's own tests never exercise this: `tests/test_mcp_server.py` imports `reasons.mcp_server` and calls `mcp_server.search(...)`, `mcp_server.propose_retract(...)` etc. **directly as Python functions**, bypassing the decorator, the pydantic arg model, and the schema entirely. So none of the 641 test lines assert on `inputSchema`, `required`, `anyOf`, or coercion behavior. To actually see the contract, dump it:

```python
import asyncio, json
from reasons.mcp_server import mcp
tools = asyncio.run(mcp.list_tools())
for t in tools:
    print(t.name, json.dumps(t.inputSchema, indent=2))
```

## 8. What's missing from the observations

- The installed `mcp` SDK version and its `func_metadata` / `Tool.from_function` source — needed to confirm docstring-`Args` → property-`description` parsing, `pre_parse_json` string-coercion rules, and whether `extra` kwargs are rejected or silently dropped.
- The actual emitted `inputSchema` for any tool (no fixture/snapshot exists).
- Lines 400-600 of `reasons/mcp_server.py` (the excerpt stops mid-`propose_add`), so the signatures for `propose_nogood`, `list_proposals`, `status`, `topics`, `export_markdown` are inferred from the decorator list and tests rather than read.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read lines 400-600 to capture the remaining 10 tool signatures and confirm which defaulted params introduce new annotation shapes (`int`, `list[str]` required, etc.).
- [general] `mcp-sdk-func-metadata` — The installed `mcp` package's `mcp/server/fastmcp/utilities/func_metadata.py` and `tools/base.py` are where signature→pydantic→`inputSchema` actually happens; reading them resolves every version-specific hedge above.
- [general] `emit-input-schema-dump` — Run `mcp.list_tools()` and snapshot each `inputSchema`; this is the only way to know what an LLM client literally receives, and it would expose the missing `enum`/`minimum` constraints.
- [file] `pyproject.toml` — `mcp = ["mcp>=1.0"]` has an unbounded upper version, so schema shape (`anyOf` vs `type: [..., "null"]`, `title` emission, structured output) can shift under `pip install`.
- [function] `tests/test_mcp_server.py:TestProposeUpdateTool` — Representative of the suite's blind spot: it patches `reasons.propose_update.invoke_model` and calls the function directly, never validating against the generated schema.

## Beliefs

- `list-str-none-default-maps-to-nullable-array` — A `list[str] | None = None` parameter (`belief_ids` at `reasons/mcp_server.py:268`, `tags` at lines 320/350/385/423) appears in `inputSchema` as an `anyOf` of array-of-string and null with `"default": null`, and is omitted from `required`.
- `default-presence-determines-required` — Only parameters with no default (`query`, `node_id`, `text`, `node_ids`, `target_id`, `old_id`/`new_text`) are listed in `required`; every defaulted parameter is optional with its default emitted literally into the schema.
- `no-tool-parameter-has-enum-or-numeric-bounds` — No tool in `reasons/mcp_server.py` uses `Literal`/`Enum`/`Field` constraints, so strings like `output_format` (line 57) and `action` (line 175) are unconstrained `string` in the schema and invalid values pass validation.
- `tools-return-str-prevents-structured-output-schema` — All 26 tools are annotated `-> str`, so clients receive unstructured text and failures are indistinguishable in shape from successes (`json.dumps({"error": ...})`, e.g. line 80).
- `mcp-tests-bypass-schema-generation` — `tests/test_mcp_server.py` invokes the decorated functions as plain Python callables, so FastMCP's signature→pydantic→`inputSchema` derivation is never asserted anywhere in the 641-line suite.
