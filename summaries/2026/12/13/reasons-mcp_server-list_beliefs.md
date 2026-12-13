---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Function: list_beliefs in reasons/mcp_server.py

## `list_beliefs` — `reasons/mcp_server.py`

### 1. Purpose

`list_beliefs` is a **Tier 1 core MCP tool** that exposes "list all beliefs in the TMS (truth-maintenance system) network, optionally filtered" to an MCP client (e.g. Claude Code). It is a thin, read-only adapter between the MCP protocol and `reasons.api.list_nodes`. Its only real value-add is (a) normalizing the "empty string / `0` means unset" convention of MCP tool arguments into `None` before hitting the API, and (b) offering a compact `names-only` output mode for tools that just want a list of IDs.

### 2. Contract

- **Preconditions**: A resolvable SQLite database must exist; it is discovered lazily by `_get_db()` (env var → cwd-upward walk → `api.DEFAULT_DB`). The `@mcp.tool()` decorator has already registered the function; the signature defines the JSON schema presented to the MCP client.
- **Postconditions**: Returns a `str`. In `json` mode this is a pretty-printed (`indent=2`) JSON serialization of whatever `api.list_nodes` returned. In `names-only` mode it is `"\n".join(...)` of `n["id"]` values (possibly `""` if the node list is empty).
- **Invariants**:
  - No writes to the database — this is purely a read.
  - `status=""` and `namespace=""` are always coerced to `None`; `limit=0` is coerced to `None`.
  - `offset` is passed through **uncoerced** (so `offset=0` reaches the API as `0`, not `None`).
  - `output_format` is never validated; anything other than the literal `"names-only"` yields JSON.

### 3. Parameters

| Param | Type | Default | Behavior / edge cases |
|---|---|---|---|
| `status` | `str` | `""` | `""` → `None` (`status or None`), meaning "all". `"IN"`/`"OUT"` pass through. No validation — any other string is forwarded to the API. |
| `premises_only` | `bool` | `False` | Forwarded verbatim. Falsy → `False`. |
| `namespace` | `str` | `""` | `""` → `None`. Any non-empty string is treated as a prefix by `api.list_nodes` (assumption, not enforced here). |
| `limit` | `int` | `0` | `0` → `None` (`limit or None` = unlimited). Negative ints are truthy so they pass through. |
| `offset` | `int` | `0` | **Not coerced.** `0` reaches the API as `0`. There is no parallel `offset or None` — asymmetric with `limit`. |
| `output_format` | `str` | `"json"` | Only the exact string `"names-only"` triggers the alternate path. Case-sensitive; `"Names-only"`, `"names"`, `"yaml"` all silently fall through to JSON. |

### 4. Return Value

- Always a `str` on the success path.
- **`names-only`**: newline-joined `id` fields from `result["nodes"]`. Empty node list ⇒ empty string `""`.
- **everything else**: `json.dumps(result, indent=2)` — a pretty-printed representation of the full result dict from `api.list_nodes`.
- Callers must handle the fact that the return type is a string, not a structure; the MCP client receives text. There is no top-level `error` wrapper here (unlike `add`, `show`, `retract`, etc.) — errors surface as Python exceptions, which the MCP framework converts to tool errors.

### 5. Algorithm (step-by-step)

1. Call `api.list_nodes(...)` with:
   - `status = status or None`
   - `premises_only` (verbatim)
   - `namespace = namespace or None`
   - `limit = limit or None`
   - `offset = offset` (verbatim)
   - `db_path = _get_db()` — evaluated once; may perform lazy DB discovery (see side effects).
2. Bind the return value to `result`.
3. If `output_format == "names-only"`: return a newline-joined string of `n["id"]` for every dict in `result["nodes"]`.
4. Otherwise: return `json.dumps(result, indent=2)`.

That's it — there is no pagination logic, no sorting, no caching; all of that belongs to `api.list_nodes`.

### 6. Side Effects

- **Global state mutation via `_get_db()`**: on the first call in the process (or after `main()` has already set it, typically not), `_get_db()` populates the module-level `_db` global by walking the filesystem. After that, it is a pure read.
- **Database read**: one SQL query via `api.list_nodes`.
- **No writes**, no files created, no logging.
- **MCP registration**: occurs at import time via the `@mcp.tool()` decorator — not on each call, but relevant context for the symbol.

### 7. Error Handling

- **No local try/except.** Unlike `add`, `retract`, `show`, or the proposal tools, `list_beliefs` does **not** wrap the API call. Any exception raised by `api.list_nodes` (e.g. `sqlite3.OperationalError`, `KeyError`, `ValueError`) propagates up to the MCP framework, which surfaces it as a tool-level error to the client.
- **Assumed result shape**: the function assumes `result` is a `dict` with a `"nodes"` key whose elements are dicts with an `"id"` key. If `api.list_nodes` changes its return shape (or if a node lacks `"id"`), this raises `KeyError`/`TypeError` — none of that is checked or documented here.
- **Silent `output_format` fallthrough**: an unrecognized format string is *not* an error; it silently produces JSON. Callers relying on `"names-only"` semantics must pass the exact literal.

### 8. Usage Patterns

- Typically invoked with defaults to get a full JSON dump of the network.
- When an LLM needs to iterate node IDs (e.g. feed into another tool), it calls with `output_format="names-only"` and receives a newline-delimited list — compact, token-efficient.
- Filtering by `status="IN"` or `status="OUT"` is common; `premises_only=True` narrows to base assumptions.
- **Caller obligations**: (a) do not assume `output_format` is validated — use only `"json"` or `"names-only"`; (b) if you need `limit`-style behavior, remember `0` means unlimited, not zero results; (c) parse the JSON yourself if you want structured data.

### 9. Dependencies

- **`reasons.api.list_nodes`** — the actual query implementation, including its understanding of `status`, `namespace` prefix semantics, `limit`/`offset` handling.
- **`_get_db`** (same module) — lazy DB path resolution (`REASONS_DB` env var → upward `reasons.db` search → `api.DEFAULT_DB`), memoized in the module-level `_db`.
- **`json`** (stdlib) — serialization.
- **`mcp.server.fastmcp.FastMCP`** — provides `@mcp.tool()` decorator and the stdio server.
- Consumed by `tests/test_mcp_server.py` (and indirectly by `tests/test_import_agent.py`).

### Assumptions not enforced by the type system

- `api.list_nodes` returns `{"nodes": [{"id": ...}, ...]}` — no schema in the type.
- `status` is semantically restricted to `""`, `"IN"`, `"OUT"` — no `Literal`/enum.
- `namespace` uses **prefix** matching semantics — not enforced here.
- `limit or None` treats any falsy int (`0`) as "unlimited" — this is a convention, not documented at the call site.
- `offset` is deliberately *not* coerced, so `offset=0` is forwarded as `0`. The asymmetry with `limit` is intentional (SQL `OFFSET 0` is fine) but invisible to the reader.
- Unknown `output_format` values are treated as `"json"` — no exception, no warning.

## Topics to Explore

- [function] `reasons/api.py:list_nodes` — Underlying query: exact semantics of `status`, `namespace`, `limit`/`offset`, ordering, and result shape that `list_beliefs` silently depends on.
- [function] `reasons/mcp_server.py:_get_db` — Lazy DB path resolution and memoization; the only stateful behavior in `list_beliefs`'s call chain.
- [file] `tests/test_mcp_server.py` — How `list_beliefs` is exercised: expected shapes for `names-only`, filter combinations, and whether unknown `output_format` values are tested.
- [function] `reasons/mcp_server.py:status` — Nearly identical pattern (`names-only` vs JSON); a good diff-reference for shape assumptions and error-handling inconsistency.
- [general] `fastmcp-tool-schema` — How FastMCP turns a Python signature into an MCP tool schema, including how defaults surface to clients, which affects what an LLM caller sees for `list_beliefs`.

## Beliefs

- `list-beliefs-delegates-to-api-list-nodes` — `list_beliefs` performs no query logic of its own; all filtering, ordering, and paging is delegated to `api.list_nodes`.
- `list-beliefs-uses-lazy-db-resolution` — The DB path comes from `_get_db()`, which memoizes the first discovery in the module-level `_db` global.
- `empty-status-and-namespace-coerce-to-none` — `status=""` and `namespace=""` are converted to `None` via `or None`, as is `limit=0`, but `offset=0` is forwarded unchanged.
- `output-format-only-branches-on-names-only` — Only the exact string `"names-only"` changes the output shape; any other value silently returns JSON.
- `list-beliefs-has-no-local-error-handling` — Unlike most sibling tools, this function has no `try/except`, so exceptions from `api.list_nodes` propagate to the MCP framework.
