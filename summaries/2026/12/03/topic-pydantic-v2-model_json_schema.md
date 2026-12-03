---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The pydantic v2 contract (`$defs`, `anyOf`, `required`, default emission) that determines the JSON Schema FastMCP ends up assigning to `Tool.inputSchema`.

# The pydantic v2 contract behind `Tool.inputSchema`

## What the observations actually show

The single most important finding is a **negative** one: the search for pydantic model definitions returned **zero matches**:

```
find_pydantic_model_definitions → total_count: 0
pattern: class .*BaseModel|Field\(|model_config|ConfigDict|model_rebuild
```

So `reasons/mcp_server.py` never declares a `BaseModel`, never calls `Field(...)`, and never sets `model_config` / `ConfigDict`. Every tool is a plain function decorated with `@mcp.tool()` (29 occurrences, `reasons/mcp_server.py` lines 57–582), using only builtin annotated parameters:

- `str` — `query`, `node_id`, `text`, `sl`, `unless`, `label`, `reason`, `action`, `new_id`, `status`, `namespace`, `output_format`, `new_id`
- `int` — `depth`, `limit`, `offset`, `budget`
- `bool` — `include_out`, `premises_only`
- `list[str]` — `node_ids` (`nogood`, line 222)

That means **the JSON Schema assigned to `Tool.inputSchema` is synthesized entirely by FastMCP**, not authored by this repo. The contract you need to reason about is therefore *pydantic v2's `model_json_schema()` output for a model built via `pydantic.create_model(func_signature)`* — one model per tool, generated at import time.

## The generation pipeline (as implied by the code)

1. `mcp = FastMCP("reasons")` at `reasons/mcp_server.py:25` — one server instance, created at module import.
2. Each `@mcp.tool()` decorator (lines 57, 74, 87, 100, 127, 145, 159, 175, 203, 222, 237, 250, 267, …) registers the function immediately. FastMCP's `Tool.from_function` path does roughly:
   - inspect the signature + type hints,
   - parse the `"""..."""` docstring's `Args:` block for per-parameter descriptions (all tools here have one — e.g. `search`'s Args block describes `query`, `output_format`, `depth`, `include_out`, `limit`, `offset`),
   - `create_model(...)` producing an `ArgModelBase` subclass where each parameter is a field, annotated with `Field(description=...)` when a docstring entry exists,
   - `model_json_schema()` (pydantic **v2**) → dict,
   - assign that dict to `Tool.inputSchema`.
3. Because registration happens at import, **the schema is frozen at import time**. The mutable module global `_db` (`reasons/mcp_server.py:27`, `str | None = None`) is *not* a tool parameter, so it never appears in any `inputSchema` — it's resolved lazily by `_get_db()`.
4. Downstream, `reasons/mcp_client.py:82` reads `"input_schema": t.inputSchema`, so whatever pydantic emits is exactly what the client sees.

## The pydantic v2 contract, applied to these signatures

### `properties` and primitive typing

Each parameter becomes a property named after the parameter, in **definition order**:

| Python annotation | JSON Schema fragment emitted |
|---|---|
| `str` | `{"type": "string"}` |
| `int` | `{"type": "integer"}` |
| `bool` | `{"type": "boolean"}` |
| `list[str]` | `{"type": "array", "items": {"type": "string"}}` |

Pydantic v2 also decorates each property with `"title"` derived from the field name, and adds a description when FastMCP injected one from the docstring (so `query` in `search` gets the text *"Search terms (matches all terms in any order)"*).

### `required`

Pydantic v2 emits `"required"` as a **list of field names with no default**. Two rules matter here:

- If at least one field is required, the key is present: `"required": ["query"]`.
- If *no* field is required, the key is **omitted entirely** — not `"required": []`.

Concretely, from the observed signatures:

- `search` (line 57) → `required: ["query"]` (only `query` lacks a default)
- `show` (74), `explain` (87), `assert_belief`, `trace`, `retract` → single required `node_id` (with `retract`'s `reason: str = ""` defaulted)
- `add` (127) → `required: ["node_id", "text"]`; `sl`, `unless`, `label` all default to `""`
- `add_justification` (203) → `required: ["node_id"]`
- `nogood` (222) → `required: ["node_ids"]`, and the property is the array form above — this is the only tool whose payload is a list
- `list_beliefs` (100), `compact` (250), `what_if` are *fully defaulted* → **no `required` key at all** in their schemas

### Default emission

Pydantic v2 emits `"default"` **inline on the property schema** for every field that has one. JSON Schema treats `default` as an annotation only — it does not constrain validation, and FastMCP does **not** inject defaults into the call; the Python function's own default is what actually applies. So you get pairs like:

```json
"depth":   {"type": "integer", "title": "Depth",   "default": 1},
"limit":   {"type": "integer", "title": "Limit",   "default": 0},
"offset":  {"type": "integer", "title": "Offset",  "default": 0},
"include_out": {"type": "boolean", "title": "Include Out", "default": false},
"output_format": {"type": "string", "title": "Output Format", "default": "markdown"}
```

Note the "empty string means absent" idiom in this codebase (`status: str = ""`, `namespace: str = ""`, `sl: str = ""`, `reason: str = ""` — see `list_beliefs` at line 100, `add` at 127, `retract` at 145) **survives into the schema as `"default": ""`**. Callers therefore always see a non-null string, and the `or None` coercion happens in Python (`status=status or None` in `list_beliefs`).

### `anyOf`

`anyOf` is pydantic v2's rendering of **union types**. The contract is:

- `X | None` (or `Optional[X]`) → `{"anyOf": [<schema for X>, {"type": "null"}]}`, usually accompanied by `"default": null`.
- Multi-member unions → one `anyOf` branch per member.
- A `$ref`-able member (a `BaseModel`, `Enum`, `TypedDict`) makes the branch a `{"$ref": "#/$defs/..."}` instead of an inline object.

**None of the 29 tools here can produce `anyOf`**, because no tool parameter is annotated with a union or `Optional`. The only `str | None` in the file is `_db: str | None = None` at line 27, which is a module global, not an argument of any decorated function. This is a deliberate, schema-visible design choice: optionality is expressed via sentinel defaults (`""`, `0`, `False`) rather than `null`-able types.

### `$defs`

`$defs` is only populated when the generated model **references a named type that pydantic hoists out of line** — a `BaseModel` subclass, `Enum`, `dataclass`, recursively-referenced type, or a nested model in a union. Pydantic inlines trivial primitives and inlines the top-level model itself.

Given that `find_pydantic_model_definitions` found no `BaseModel`/`Field`/`model_config` anywhere, and every parameter is `str`/`int`/`bool`/`list[str]`, **the schemas for these 29 tools should contain no `$defs` and no `$ref`** — everything is inlined under `properties`. If you ever add a parameter typed as a pydantic model or `Enum` in `reasons/mcp_server.py`, that is the change that will make a `$defs` block appear and grow `inputSchema` in size.

### Other v2 defaults worth knowing

- **`additionalProperties` is not emitted.** Pydantic v2's default model config leaves it out; it is not `false`. So the schemas do not forbid extra arguments — permissive by default.
- **`title` appears at both levels** — top-level for the synthetic arg model and per-property — unless FastMCP strips it (version-dependent; see below).
- Every tool model is a separate model, so schemas are independent: `search` and `list_beliefs` both have a `limit` property with identical shape, but there is no shared `$defs` entry for it.

### Illustrative shape for `search` (line 57)

```json
{
  "type": "object",
  "title": "searchArguments",
  "properties": {
    "query":         {"type": "string",  "title": "Query", "description": "Search terms (matches all terms in any order)"},
    "output_format": {"type": "string",  "title": "Output Format", "default": "markdown"},
    "depth":         {"type": "integer", "title": "Depth", "default": 1},
    "include_out":   {"type": "boolean", "title": "Include Out", "default": false},
    "limit":         {"type": "integer", "title": "Limit", "default": 0},
    "offset":        {"type": "integer", "title": "Offset", "default": 0}
  },
  "required": ["query"]
}
```

Contrast `list_beliefs` (line 100): same structure but all six properties have defaults and **the `required` key is absent**. Contrast `nogood` (line 222): one property, `"node_ids": {"type": "array", "items": {"type": "string"}}`, `"required": ["node_ids"]`.

## What the observations do *not* pin down

Be explicit with your colleague about the gaps:

1. **The FastMCP source is not in the observations.** `pyproject.toml` declares `mcp = ["mcp>=1.0"]` — an open-ended range. The exact `func_metadata` / `Tool.from_function` implementation (and therefore whether `title` is stripped, whether top-level `type: "object"` is enforced, whether `required` is rewritten) varies across `mcp` releases and must be read at `mcp/server/fastmcp/utilities/func_metadata.py` and `mcp/server/fastmcp/tools/base.py` in the installed version.
2. **No serialized schema is captured anywhere.** `reasons/mcp_client.py:82` reads `t.inputSchema`, but no test in `tests/test_mcp_server.py` (260 of 641 lines observed) asserts on schema shape — the tests exercise the *callable* behavior of `search`, `show`, `add`, etc., not the contract. There is no snapshot/golden-file test guarding `inputSchema`.
3. **Docstring-to-description extraction is unverified.** The `Args:` blocks in `reasons/mcp_server.py` (e.g. `search` lines ~60–68) are plausibly the source of per-property `description` values, but that mapping is FastMCP behavior, not observable here.

## Topics to Explore

- [file] `mcp/server/fastmcp/utilities/func_metadata.py` — The site where FastMCP calls `create_model` on the function signature; this is what actually produces the `$defs`/`required`/`default` output you see on `Tool.inputSchema`.
- [function] `reasons/mcp_server.py:list_beliefs` — The cleanest example of the "no required fields" branch: all six parameters defaulted, so the emitted schema should have no `required` key at all.
- [general] `inputSchema-snapshot-testing` — There is no test asserting schema shape; adding a golden-file test per tool would lock the pydantic-v2 contract against future `mcp` or parameter-type changes.
- [file] `reasons/mcp_client.py` — Line 82 is the sole consumer of `t.inputSchema`; check whether it validates or merely forwards the schema to the model provider.
- [general] `$defs-appearance-trigger` — No parameter anywhere uses an `Enum`/`BaseModel`, so `$defs` cannot appear today; identifying the first realistic candidate (e.g. an `Enum` for `output_format` or `action`) clarifies the migration cost.

## Beliefs

- `tool-input-schema-is-generated-not-authored` — No `BaseModel`, `Field(`, or `model_config` exists in the repo, so every `Tool.inputSchema` is synthesized by FastMCP from the decorated function's signature rather than declared in `reasons/mcp_server.py`.
- `required-omitted-when-all-defaulted` — Under pydantic v2, tools like `list_beliefs` (line 100) and `compact` (line 250) whose parameters all have defaults emit no `required` key, while `search` (line 57) emits `"required": ["query"]`.
- `optionality-expressed-via-sentinels-prevents-anyOf` — Because optional params use `""` / `0` / `False` defaults instead of `X | None`, none of the 29 tool schemas can contain an `anyOf` branch or a `{"type": "null"}` member.
- `no-parameter-types-prevents-defs` — All tool parameters are `str`, `int`, `bool`, or `list[str]` (`nogood` at line 222), so the generated schemas contain no `$defs` or `$ref` entries.
- `input-schema-is-frozen-at-import` — `FastMCP("reasons")` (line 25) and all `@mcp.tool()` decorators execute at module import, so each tool's `inputSchema` is fixed before any request and is unaffected by the mutable `_db` global (line 27).
