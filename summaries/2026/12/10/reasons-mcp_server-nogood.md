---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: nogood in reasons/mcp_server.py

# `nogood` — MCP Tool for Recording Contradictions

## Purpose

`nogood` is a thin **MCP (Model Context Protocol) tool** that exposes the TMS's dependency-directed backtracking to LLM clients over stdio. It declares that a set of beliefs form a contradiction ("nogood") and asks the underlying API to resolve it by retracting the weakest premise in the resulting justification chains. It is the "immediate" counterpart to the "propose-then-review" `propose_nogood` tool — the difference is that `nogood` mutates the network right away, while `propose_nogood` only stages a pending proposal.

## Contract

- **Preconditions**
  - The FastMCP module has loaded, so `@mcp.tool()` has registered the tool with the "reasons" server.
  - The database path resolved by `_get_db()` points to a reachable SQLite file (or `api.DEFAULT_DB` is usable).
  - `node_ids` refers to beliefs that exist in the network. The docstring implies a contradiction, so 2+ IDs are semantically required, but **nothing in the signature enforces ≥ 2**.
- **Postconditions**
  - On success, the tool returns a JSON string describing the effect of `api.add_nogood` (typically a dict with nogood ID and the retraction/backtracking outcome — actual shape is defined by `api.add_nogood`, not here).
  - On `KeyError`, returns a JSON string `{"error": "..."}`.
  - The function **never raises `KeyError`** to the MCP layer.
- **Invariants**
  - Return type is always `str` (never `None`).
  - The `node_ids` list is passed **unchanged** to `api.add_nogood` — this function adds no normalization, deduplication, sorting, or length checks.

## Parameters

| Name | Type | Meaning | Edge cases |
|------|------|---------|------------|
| `node_ids` | `list[str]` | Belief IDs that together form a contradiction | No validation of length, duplicates, existence, or namespace. Empty list or single ID is only caught (if at all) by `api.add_nogood`. Non-existent IDs typically surface as `KeyError` → error JSON. |

## Return Value

- **Success**: `json.dumps(api.add_nogood(...), indent=2)` — a **pretty-printed JSON string**. The caller (an MCP client, usually an LLM) must `json.loads` it to consume structured data.
- **Handled `KeyError`**: `json.dumps({"error": str(e)}, indent=2)`. Note: `str(KeyError("missing-id"))` yields `"'missing-id'"` **with quotes** — less polished than the `f"Node '{node_id}' not found"` messages used by `show`, `explain`, `retract`, etc.
- **Unhandled exceptions**: Anything besides `KeyError` (e.g., `ValueError`, `sqlite3.Error`, `TypeError` from `json.dumps` on a non-serializable result) propagates to FastMCP, which converts it into an MCP-level tool error.

## Algorithm

1. **Registration (import time):** `@mcp.tool()` registers the function on the `FastMCP("reasons")` instance. The docstring becomes the tool description; the `node_ids: list[str]` annotation becomes the JSON schema (a required array property).
2. **Invocation:** FastMCP validates the incoming argument against that schema and calls `nogood(node_ids)`.
3. **DB resolution:** `_get_db()` is called. If the module-level `_db` is `None` (e.g., before `main()` ran — though `main()` normally pre-populates it), it calls `_find_db()`:
   - Return `REASONS_DB` if set.
   - Otherwise walk up from `os.getcwd()` looking for `reasons.db`, returning the first hit.
   - Otherwise fall back to `api.DEFAULT_DB`.
   - Cache the result in the module global `_db`.
4. **Delegation:** Call `api.add_nogood(node_ids, db_path=<resolved path>)`. This is where the actual TMS work happens (insert a nogood record, run dependency-directed backtracking, retract the weakest premise, cascade OUT to dependents).
5. **Serialization:** Wrap the API's return value in `json.dumps(..., indent=2)` and return the string.
6. **Error wrapping:** If step 4 raises `KeyError` (most likely an unknown belief ID), catch it and return `{"error": str(e)}` as JSON.

## Side Effects

- **At import:** The tool is registered with the MCP server.
- **On invocation:**
  - `_get_db()` may set the module-level `_db` global (lazy discovery).
  - `api.add_nogood` **mutates the database**: inserts a nogood row, performs backtracking, flips dependent beliefs from IN to OUT, and persists the result.
  - No stdout/stderr writing; the tool chain is otherwise quiet.

## Error Handling

- **`KeyError` is swallowed** and re-emitted as a JSON error payload.
- **All other exceptions propagate.** This is a notable asymmetry with sibling tools:
  - `add`, `add_justification`, `propose_*`, `accept/reject/withdraw` catch `(ValueError, KeyError)`.
  - `nogood` catches **only** `KeyError`. So a `ValueError` from `api.add_nogood` (e.g., insufficient node IDs, self-referential nogood, malformed input) is **not** converted to a friendly `{"error": ...}` response — it will surface as an MCP tool invocation error.
- `json.dumps` itself can raise `TypeError` if `api.add_nogood` returns a non-JSON-serializable object; that would also propagate.

## Usage Patterns

- Called by an MCP client (e.g., Claude Code) after it has discovered a set of beliefs that cannot simultaneously be true.
- Typical call: `nogood(node_ids=["belief-a", "belief-b"])` — the caller is expected to pass IDs that **exist** and represent an actual contradiction.
- Callers must:
  - Parse the returned string as JSON to see whether it's an error (`"error"` key) or a success payload.
  - Be aware that the network state has already changed on success — this is not a dry run. For dry-run / review semantics, use `propose_nogood` followed by `accept_proposal`.
  - Handle the possibility of an MCP-layer exception if invalid argument shapes reach `api.add_nogood` and it raises `ValueError`.

## Dependencies

- **`json`** (stdlib) — serialization.
- **`reasons.api`** — provides `add_nogood` and `DEFAULT_DB`.
- **`mcp.server.fastmcp.FastMCP`** — decorator registration; import failure is caught at module level with a helpful `ImportError`.
- **`_get_db()` / `_find_db()`** — local lazy DB path resolution.
- **`os`** (used by `_find_db`) — env var lookup and filesystem walking.

## Assumptions Not Enforced by Types

- `node_ids` length ≥ 2 is only a docstring promise; `list[str]` allows empty and single-element lists.
- All strings in `node_ids` are assumed to reference existing nodes — the type system says "list of strings," not "list of node IDs in this DB."
- The function assumes `api.add_nogood` raises only `KeyError` for user-level errors; if it also raises `ValueError`, that path is uncovered here.
- The function assumes `api.add_nogood` returns a JSON-serializable object.
- `_get_db()` assumes a resolvable DB path exists; it will happily return `api.DEFAULT_DB` even if no `reasons.db` is present on disk — creation/initialization is the API's responsibility.

---

## Topics to Explore

- [function] `reasons/api.py:add_nogood` — The actual TMS record-and-backtrack implementation that this tool delegates to; the JSON payload shape originates here.
- [file] `tests/test_backtracking.py` — Validates dependency-directed backtracking behavior triggered by `nogood`.
- [file] `tests/test_contradictions.py` — Covers how contradictions (nogoods) are detected and resolved end-to-end.
- [function] `reasons/mcp_server.py:propose_nogood` — The proposal-based, non-mutating sibling; compare its `(KeyError, ValueError)` handling against `nogood`'s `KeyError`-only handling.
- [general] `error-handling-strategy` — Why some MCP tools catch `(ValueError, KeyError)` while `nogood` catches only `KeyError`; informs how callers should interpret tool failures.

## Beliefs

- `nogood-tool-swallows-keyerror` — The `nogood` MCP tool catches `KeyError` and returns `{"error": str(e)}` as a pretty-printed JSON string rather than propagating it to the MCP layer.
- `nogood-requires-add-nogood` — `nogood` is a thin MCP wrapper; all contradiction recording and backtracking logic lives in `api.add_nogood`.
- `nogood-does-not-catch-valueerror` — Unlike adjacent tools such as `propose_nogood` and `add_justification`, `nogood` catches only `KeyError`, so `ValueError` from the API propagates to the MCP framework.
- `nogood-uses-lazy-db-resolution` — The tool resolves the database path through `_get_db()`, which honors `REASONS_DB`, otherwise walks up from cwd for `reasons.db`, otherwise falls back to `api.DEFAULT_DB`, caching the result in the module global `_db`.
- `nogood-has-no-length-validation` — The `node_ids: list[str]` parameter accepts any list length; a minimum of two IDs is documented but not enforced by the function or its type.
