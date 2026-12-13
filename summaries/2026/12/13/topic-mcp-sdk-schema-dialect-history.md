---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Track how FastMCP's emitted `inputSchema` changed across `mcp` 1.x (title stripping, `additionalProperties`, alias handling) to know which version produced your dump.

# Tracking FastMCP's `inputSchema` Across `mcp` 1.x

## What the observations actually contain (and don't)

The observations give me the **emitter side** (`reasons/mcp_server.py`), the **consumer side** (`reasons/mcp_client.py`, `reasons/ask.py`), and the version **constraint** (`pyproject.toml`). They do **not** contain:

- Any concrete `inputSchema` JSON that was dumped from a live `tools/list` response
- The resolved `mcp` version (the dependency is `mcp = ["mcp>=1.0"]` in `pyproject.toml` — no upper bound, no lockfile)
- FastMCP's own source, so I can't cite exact per-release changes here

So the honest answer is: **the dump you're comparing against isn't in the observations, and neither is the `mcp` version that produced it.** What I *can* do is show you the exact code path that produces `inputSchema`, point at the tool signatures whose schemas are most version-sensitive, and give you a fingerprinting checklist for identifying the version from the dump itself.

## Where `inputSchema` comes from in this repo

FastMCP is imported at `reasons/mcp_server.py:16` (`from mcp.server.fastmcp import FastMCP`) and instantiated at `reasons/mcp_server.py:25` (`mcp = FastMCP("reasons")`). Every `@mcp.tool()` decorator in that file registers a Python function whose **type annotations + defaults + docstring** are the sole inputs to the emitted JSON schema. FastMCP converts the signature to a Pydantic model and calls something like `model_json_schema()` under the hood — so the emitted `inputSchema` is really a Pydantic v2 JSON-schema plus whatever FastMCP's own post-processing strips or adds.

On the consumer side:

- `reasons/mcp_client.py:77` calls `await session.list_tools()`
- `reasons/mcp_client.py:82` copies **only** `t.inputSchema` into a dict as `"input_schema"`, discarding everything else (e.g. `outputSchema`, `annotations`, `title` at the tool level)
- `reasons/ask.py:356-357` reads that dict back via `tool.get("input_schema", {})`
- `tests/test_ask_mcp.py:49` and `tests/test_ask_mcp.py:165` show the shape the app *expects* — just `{"properties": {...}}` with no `title` and no `additionalProperties`. That's a hand-rolled fixture, not a captured FastMCP emission, so it tells you the app tolerates a minimal schema but doesn't tell you what FastMCP 1.x actually emitted.

That means **any title, `additionalProperties`, or alias drift lives entirely in the `t.inputSchema` payload at line 82** — the rest of the pipeline passes it through unchanged.

## The three axis of change you asked about, mapped to this repo

### 1. `title` stripping

Pydantic v2's `model_json_schema()` emits a `"title"` for the root model and for **every property** by default (derived from the field name). FastMCP versions in the 1.x line differed in whether they stripped those titles before returning `tools/list`, largely to save tokens. Given `reasons/ask.py:357` dumps the schema straight into the LLM prompt, this is a **visible and cheap-to-check signal**:

- If your dump has `"properties": {"query": {"title": "Query", "type": "string", ...}}` at every field → pre-strip FastMCP.
- If your dump has `"properties": {"query": {"type": "string", ...}}` with no `title` → post-strip FastMCP.

The repo's own fixtures (`tests/test_ask_mcp.py:49`, `:165`) sit in the *post-strip* shape (`{"description": "SQL", "type": "string"}` with no `title`), so if you're debugging against these tests, the app author's mental model is "no titles."

### 2. `additionalProperties`

Whether object nodes carry `"additionalProperties": false` is a second signal. Pydantic defaults to omitting it unless the model uses `extra="forbid"`. Some FastMCP 1.x minor versions began injecting `additionalProperties: false` on root object schemas (a hardening/no-extra-args change), and some only injected it on nested objects. Your tools with **purely scalar parameters** will look identical across versions here; your tools with **nested object types** won't — but this repo's tools are all scalar or `list[str]`, so the interesting case is really the **root** node.

### 3. Alias handling

Pydantic's `model_json_schema(by_alias=...)` controls whether aliases appear as the property key, appear as `title`, or are omitted entirely. FastMCP toggled `by_alias` in some 1.x releases. **None of the tools in `reasons/mcp_server.py` use `Field(alias=...)`** — the signatures are plain (`query: str`, `node_id: str`, `output_format: str = "markdown"`, `tags: list[str] | None = None`, etc.). So alias handling is a **non-signal for this repo's own schemas**. It only matters if the dump you're fingerprinting came from *another* MCP server mixed into the same list.

## The strongest fingerprinting signal for *this* codebase: optional list params

If you only have one dump and want to pin an `mcp` version, the tools whose schemas shift most are the ones with `list[str] | None`:

- `propose_update(belief_ids: list[str] | None = None, ...)` at `reasons/mcp_server.py` (the tool whose body starts near line 270)
- `propose_retract(..., tags: list[str] | None = None)` (around line 336)
- `propose_supersede(..., tags: list[str] | None = None)` (around line 350)
- `nogood(node_ids: list[str])` (around line 226) — required, not optional, so it fingerprints the non-null path

The emitted representation of `list[str] | None = None` has shifted across Pydantic 2.x (which FastMCP rides on) roughly along these lines:

- `{"type": ["array", "null"], "items": {"type": "string"}, "default": null}`
- `{"anyOf": [{"type": "array", "items": {"type": "string"}}, {"type": "null"}], "default": null}`
- `{"type": ["array", "null"], "items": {"type": "string"}}` with `default` dropped

Because the default is `None`, the `required` array should **not** contain these fields; that's a stable invariant across versions.

For comparison, `search(query: str, ..., output_format: str = "markdown", depth: int = 1, ...)` gives you the *default-value* fingerprint: recent dumps should show `"default": "markdown"` and `"default": 1`; some older 1.x emissions dropped defaults entirely.

## What to check on your dump (fingerprint checklist)

If you hand me the actual `inputSchema` JSON for `search` and `nogood`, I can name a likely `mcp` minor version. Before that, look for:

1. **Root `title` present?** (pre-strip vs post-strip era)
2. **Root `additionalProperties: false` present?** (hardening era)
3. **`anyOf` vs `type: [..., "null"]`** on `belief_ids` / `tags` (Pydantic 2.5+ leans `anyOf`)
4. **`"default": null`** present on those optional-list fields? (some 1.x minors strip it)
5. **Descriptions rendered from docstring `Args:` sections?** FastMCP moves docstring arg descriptions into each property's `"description"` — if your dump has them and `tests/test_ask_mcp.py:165` expects them (`"description": "SQL"`), the emission pipeline is intact; if they're missing, a docstring-parsing change slipped through.

## Bottom line

The pipeline that governs the answer is small and clean: **`@mcp.tool()` decorated signatures → FastMCP/Pydantic → `t.inputSchema` at `reasons/mcp_client.py:82` → `ask.py:357`.** Everything you're trying to fingerprint lives at the second arrow, and the observations stop right before the actual payload. The dependency constraint `mcp>=1.0` in `pyproject.toml` means *any* 1.x behavior is possible, so you really do need the recorded `mcp.__version__` (or a lockfile) plus the dumped schema to close the loop.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Every `@mcp.tool()` decorated function here is the sole input to FastMCP's schema generation; the signatures at lines ~62, ~226, ~336, ~350 are the ones whose schemas shift most across `mcp` 1.x.
- [function] `reasons/mcp_client.py:list_tools` — The exact boundary where `t.inputSchema` is preserved verbatim (line 82) and everything else is discarded; any schema drift is observable only here.
- [file] `pyproject.toml` — Declares `mcp = ["mcp>=1.0"]` with no upper bound; a resolved-version lockfile or `importlib.metadata.version("mcp")` capture is required to identify the emitting release.
- [diff] `fastmcp-inputschema-across-1x` — Diff the emitted `inputSchema` for the same tool signatures (e.g. `search`, `nogood`, `propose_retract`) across `mcp` 1.x minors to isolate title-stripping, `additionalProperties`, and optional-list-union behavior.
- [general] `inputSchema-version-fingerprinting` — Checklist of dump signals (root `title`, `additionalProperties`, `anyOf` vs `type:[...,"null"]`, presence of `default`) to map a captured schema to an `mcp` release.

## Beliefs

- `mcp-dependency-has-no-upper-bound` — `pyproject.toml` declares `mcp = ["mcp>=1.0"]`, so any 1.x FastMCP behavior can be in effect at runtime.
- `fastmcp-is-instantiated-as-reasons` — `reasons/mcp_server.py:25` constructs the single `FastMCP("reasons")` registry whose tools produce all emitted `inputSchema` values in this repo.
- `client-exposes-only-inputSchema` — `reasons/mcp_client.py:82` copies only `t.inputSchema` into the internal `"input_schema"` key, discarding per-tool `title`, `outputSchema`, and `annotations`.
- `ask-consumes-input-schema-via-bridge` — `reasons/ask.py:357` reads `tool.get("input_schema", {})` from bridge-returned tool dicts to render tools into the LLM prompt.
- `optional-list-params-border-schema-drift` — Tools like `propose_update`, `propose_retract`, and `propose_supersede` use `list[str] | None = None` parameters, whose JSON representation (`anyOf` vs `type:[..., "null"]`, `default` presence) is the most version-sensitive signal in the emitted schema.
