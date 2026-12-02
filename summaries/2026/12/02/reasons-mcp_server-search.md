---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: search in reasons/mcp_server.py

# `search` — Belief Text Search MCP Tool

## Purpose

`search` is one of the **Tier‑1 core MCP tools** exposed by the `ftl-reasons` MCP server. It allows an MCP client (e.g., Claude Code) to search the belief network for nodes whose text matches the query, with optional *neighbor expansion* along justification chains (`depth`). It exists primarily as a thin, well-typed, well-documented wrapper around `api.search` so that the underlying API is discoverable/executable over the Model Context Protocol.

Because `@mcp.tool()` is applied, the function is not just called from Python — it is registered as a tool in the `FastMCP("reasons")` server instance and invoked over stdio.

---

## Contract

**Preconditions**
- The `mcp` package must be importable (enforced at module import time, not per call).
- A database must be resolvable. `_get_db()` is called lazily; if it fails, the failure surfaces from this call.
- `output_format` should be one of `"markdown"`, `"json"`, `"minimal"`, `"names-only"` — **not enforced by type or validation**.
- `depth >= 0`, `limit >= 0`, `offset >= 0` — **not enforced**.

**Postconditions**
- Returns a non-`None` `str` when `api.search` succeeds.
- Does not mutate the belief network (read-only tool).
- Does not augment or post-process output (unlike `list_beliefs`/`status`/`list_gated`, which special-case `"names-only"`).

**Invariants**
- The DB path resolution is cached in the module global `_db` after the first successful `_get_db()` call; subsequent calls reuse it. This means if `REASONS_DB` or the working directory changes mid-process, the cached path is not refreshed except through `main()`.

---

## Parameters

| Param | Type / default | Meaning | Edge cases |
|---|---|---|---|
| `query` | `str` | Search terms. Per docstring: "matches all terms in any order" — i.e., AND semantics across whitespace-separated terms. | Empty string behavior is delegated to `api.search`; not guarded here. |
| `output_format` | `str = "markdown"` | Passed through as `format=` to `api.search`. Docstring lists `"markdown"`, `"json"`, `"minimal"`, `"names-only"`. | Invalid strings are not validated here; **`api.search` must validate or fail**. Note the default differs from `show`/`explain`/`list_beliefs`/`status`, which default to JSON. |
| `depth` | `int = 1` | Number of hops to expand along justification chains from each match. | Negative values are not rejected. |
| `include_out` | `bool = False` | Whether retracted (OUT) beliefs appear in results. | Straight passthrough. |
| `limit` | `int = 0` | Maximum *matched* results. `0` means "no limit". | Converted with `limit or None` before being handed to `api.search`. This means **any falsy value (0) becomes `None`**, so `api.search` must treat `None` as "unlimited". Negative values are not normalized. |
| `offset` | `int = 0` | Number of matched results to skip (pagination). | **Not** converted with `or None`, so `0` is passed as `0`. Negative values not guarded. |

---

## Return Value

- A `str` produced directly by `api.search` (no `json.dumps`, no `"\n".join(...)`, no error wrapping).
- The format of that string is dictated by `output_format`. Callers must know what to expect for the format they requested.
- No error dict is returned here: unlike `show`, `explain`, `add`, etc., this function **does not convert exceptions into `{"error": ...}` JSON**. Any failure will propagate out of `search` and be handled by the MCP framework (which typically converts uncaught exceptions into MCP error responses).

---

## Algorithm

1. **Decorator**: `@mcp.tool()` registers `search` with the `FastMCP` instance at import time. The function's signature and docstring become the tool's schema/description.
2. **DB resolution**: `_get_db()` is invoked on each call. On the first call it:
   - Checks `REASONS_DB` env var → returns it if set.
   - Walks up from `os.getcwd()` looking for `reasons.db`.
   - Falls back to `api.DEFAULT_DB` if not found.
   - Caches the result in the module global `_db`.
3. **Delegation**: `api.search(query, db_path=<resolved>, format=output_format, depth=depth, include_out=include_out, limit=limit or None, offset=offset)`.
4. **Return**: The result of `api.search` is returned directly.

The effective per-call work is one call to `_get_db()` (cheap after the first) plus one call to `api.search`.

---

## Side Effects

- **Filesystem reads** during `_find_db()` (only on first call, or after `main()` resets `_db`).
- **Module-global mutation**: `_db` is written on first successful `_get_db()` call.
- **Database I/O** inside `api.search` (typically a read-only SQLite/PG query).
- **No mutations** to belief state, no writes to proposals, no LLM calls.

---

## Error Handling

- **No try/except** in this function — any exception from `_get_db()` or `api.search` propagates to the MCP dispatcher.
- Contrast with `show`, `explain`, `what_if`, `add`, `retract`, etc., which catch `KeyError`/`ValueError` and return JSON `{"error": ...}`. `search` **does not** follow that pattern because it has no natural "key not found" case — a search with no matches is a normal, successful empty result.
- Assumptions that could fail at runtime:
  - `api.search` may raise if `output_format` is invalid (unchecked).
  - A DB connection error, corrupt DB, or missing schema will surface as an exception, not an error dict.

---

## Usage Patterns

- Invoked by MCP clients over the tool protocol; the client sees the function signature and docstring.
- The typical call is `search(query="some terms")` to get markdown output, or `search(query="...", output_format="names-only", limit=10, offset=20)` to paginate IDs.
- Because `offset` is passed through unbounded and `limit or None` collapses `0 → None`, callers doing pagination should pass a positive `limit`; leaving `limit=0` with a nonzero `offset` means "unlimited results but skip N" — probably not what the caller wants.
- Delegation pattern means changes to `api.search`'s parameter names/semantics (especially the `limit`/`None` handling) silently affect this tool.

---

## Dependencies

- `mcp.server.fastmcp.FastMCP` — for `@mcp.tool()` registration. Import failure raises at module import with a helpful message ("Install with: pip install 'ftl-reasons[mcp]'").
- `reasons.api` — exposes `api.search` and `api.DEFAULT_DB`.
- Internal helpers in this file:
  - `_get_db()` — cached DB-path resolver.
  - `_find_db()` — the actual discovery logic (`REASONS_DB` env var → walk up for `reasons.db` → `api.DEFAULT_DB`).

## Assumptions Not Enforced by the Type System

- `output_format ∈ {"markdown","json","minimal","names-only"}`.
- `api.search` accepts `None` for `limit` as "no limit".
- `api.search` treats `offset=0` as a no-op.
- `depth` and `offset` are non-negative.
- `_db` global reflects the intended database for the process lifetime (won't re-discover if env/cwd changes).
- The docstring contract "matches all terms in any order" is implemented by `api.search`, not by this wrapper.

---

## Topics to Explore

- [function] `reasons/api.py:search` — The actual search implementation; verifies the AND-term semantics, `format` value handling, and how `limit=None` and `offset=0` are interpreted.
- [file] `tests/test_search_sources.py` — Exercises search behavior; useful to see the accepted `output_format` values and neighbor-expansion semantics in concrete cases.
- [file] `tests/test_mcp_server.py` — Documents the expected MCP wrapper behavior (e.g., which tools wrap errors into JSON vs. propagate).
- [function] `reasons/mcp_server.py:_get_db` — Lazy DB discovery and caching; explains why `_db` matters for testing and for the `main()` reset.
- [general] `mcp-tool-registration` — How `@mcp.tool()` turns a Python function into an MCP tool schema, including how docstrings and type hints map to the tool contract.

---

## Beliefs

- `search-converts-zero-limit-to-none` — `search` maps `limit=0` to `None` via `limit or None` before calling `api.search`, so `api.search` must accept `None` as "unlimited".
- `search-does-not-wrap-errors` — Unlike `show`/`explain`/`add`, `search` does not catch exceptions and never returns an `{"error": ...}` JSON payload.
- `search-delegates-to-api-search` — `search` is a thin wrapper that passes arguments straight through to `api.search`, performing no post-processing of the returned string.
- `search-supports-four-output-formats` — The docstring declares `output_format` may be `"markdown"`, `"json"`, `"minimal"`, or `"names-only"`, and the value is forwarded unvalidated.
- `search-requires-resolvable-db` — Every call invokes `_get_db()`, which either returns a cached path or performs env-var/filesystem discovery and may raise before `api.search` is reached.
- `search-is-registered-via-mcp-tool-decorator` — The `@mcp.tool()` decorator on `search` registers it with the module-level `FastMCP("reasons")` instance as a callable tool.
