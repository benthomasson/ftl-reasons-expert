---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Function: list_gated in reasons/mcp_server.py

# `list_gated` — MCP tool for finding outlist-gated OUT beliefs

## Purpose

`list_gated` is an MCP tool exposed to LLM clients (Claude Code etc.) that surfaces *"would-be IN"* beliefs. In a truth-maintenance system (TMS), a belief can be OUT not because it was retracted, but because it sits behind an **outlist gate**: some other node is currently IN but, if that other node were retracted, this belief would flip to IN. `list_gated` answers: *"which OUT beliefs are being held down by which active outlist blockers?"* — i.e., it identifies candidate beliefs to resurrect by retracting the blocker. The heavy lifting is done by `api.list_gated`; this function is a thin presentation layer that adds an alternate `names-only` output mode.

## Contract

**Preconditions**
- A valid reasons database path is resolvable via `_get_db()` (env var `REASONS_DB`, an ancestor `reasons.db`, or `api.DEFAULT_DB`).
- `output_format` is `"json"` or `"names-only"` (not enforced — any other string falls through to JSON).

**Postconditions**
- Returns a `str`; never returns `None`, dict, or list.
- In `"json"` mode: indented JSON of the raw `api.list_gated` result, expected shape `{"blockers": {<blocker_id>: {"gated": [{"id": ..., ...}, ...]}, ...}}`.
- In `"names-only"` mode: newline-joined sequence where each blocker ID is immediately followed by the IDs of beliefs it gates, blockers sorted lexicographically.

**Invariants / non-guarantees**
- The function is read-only w.r.t. the belief network.
- Blocker IDs are sorted; **gated IDs are not** — their relative order is whatever `api.list_gated` returned.
- **No deduplication**: a gated belief blocked by two blockers appears twice; an ID that is both a blocker and a gated node also appears twice.

## Parameters

| Name | Type | Default | Meaning / edge cases |
|---|---|---|---|
| `output_format` | `str` | `"json"` | `"names-only"` triggers the compact branch. Any other value (including `""`, `"JSON"`, `"markdown"`) is treated as JSON because the check is `== "names-only"`. |

## Return Value

- **`output_format == "names-only"`** → `"\n".join(ids)` where `ids` interleaves `[blocker, gated1, gated2, ..., blocker2, gated1, ...]` sorted by blocker ID. If `result["blockers"]` is empty, returns `""` (empty string).
- **Otherwise** → `json.dumps(result, indent=2)` — the full structured payload from the API, so callers can inspect blocker metadata (truth values, justification text, etc.).

Callers must be prepared for:
- An empty string in names-only mode (no gating).
- Repeated IDs (see dedup note above).
- A `KeyError`/`TypeError` if `api.list_gated` ever changes its return shape.

## Algorithm

1. Look up the resolved DB path via `_get_db()`. On first call this walks up from CWD looking for `reasons.db` and caches the result in module-global `_db`.
2. Call `api.list_gated(db_path=...)` — this performs the actual graph query (walk active outlist gates on OUT nodes) and returns a dict keyed by the blocker node.
3. **Names-only branch**:
   - Initialize `ids = []`.
   - Iterate `sorted(result["blockers"].items())` — sorts by blocker ID string.
   - Append the blocker ID, then iterate `info["gated"]` and append each `gated["id"]`.
   - Join with `"\n"`.
4. **Default branch**: pretty-print the whole result as indented JSON.

## Side Effects

- **Read-only** on the network itself — no writes to `reasons.db`.
- **Lazy global mutation**: the first invocation may populate the module-global `_db` inside `_get_db()`. This cached path is shared for all MCP tool calls in the process (see `main()` which also pre-populates it).
- **Filesystem I/O**: `_find_db()` calls `os.path.exists` and `os.getcwd()` while walking parents.

## Error Handling

- **No try/except** in this function. Any exception raised by `api.list_gated` (e.g., `sqlite3.Error`, `KeyError` on missing schema, `OSError` on a bad path) propagates to the MCP harness rather than being turned into a `{"error": ...}` payload. Note this differs from tools like `show`, `add`, `retract` in the same file which do catch and return error JSON.
- If `result` lacks the `"blockers"` key or a blocker value lacks `"gated"`, the names-only branch raises `KeyError`; if a gated entry lacks `"id"`, likewise.
- `json.dumps` can raise `TypeError` if the API ever returns non-serializable objects.

## Usage Patterns

- Registered as an MCP tool (`@mcp.tool()`), so it is invoked by an LLM client via the MCP protocol, not directly.
- Typical use: call with default `json` to inspect the full picture (which OUT beliefs are gated and by what), then call with `"names-only"` when you just need the IDs for a follow-up `retract` / `what_if` batch.
- **Caller obligation**: in names-only mode, do not assume each ID is unique or that the output is pairwise-grouped — you must re-query the JSON form (or `show`) to understand the blocker↔gated relationships if order/dedup matters.

## Dependencies

- `reasons.api.list_gated` — the actual graph query.
- Module-level `_get_db()` / `_find_db()` — DB path resolution with `REASONS_DB` env override and upward search.
- `json` — standard library, used for the JSON branch.
- `mcp.server.fastmcp.FastMCP` decorator (imported at module top) — this is what turns the function into a protocol-callable tool.

## Topics to Explore

- [function] `reasons/api.py:list_gated` — The underlying query; defines the exact shape of `result["blockers"]` and what "active outlist gate" means in the TMS.
- [file] `tests/test_mcp_server.py` — See how `list_gated` is exercised, especially any assertions about `names-only` ordering and duplicates.
- [function] `reasons/mcp_server.py:_get_db` — Understand the caching and discovery semantics that this tool depends on.
- [general] `outlist-gate-semantics` — How outlist conditions (`unless`) gate a justification and when a gated belief would flip IN.
- [function] `reasons/mcp_server.py:what_if` — Pair `list_gated` with `what_if` retraction simulations to verify a blocker is the true cause.

## Beliefs

- `list-gated-is-a-presentation-wrapper` — `list_gated` performs no graph logic itself; all gating computation is delegated to `api.list_gated`.
- `names-only-output-is-not-deduplicated` — A gated belief reachable through multiple blockers emits its ID once per blocker in names-only mode.
- `list-gated-does-not-swallow-exceptions` — Unlike other tools in this file, `list_gated` has no `try/except`; API errors propagate to the MCP harness.
- `names-only-sorts-blockers-not-gated` — Only blocker IDs are lexicographically sorted; gated IDs retain the API's return order.
- `output-format-falls-through-to-json` — Any `output_format` value other than exactly `"names-only"` yields the JSON form.
