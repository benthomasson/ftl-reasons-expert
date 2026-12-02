---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: topics in reasons/mcp_server.py

## `topics` in `reasons/mcp_server.py`

### 1. Purpose

`topics` is a thin **MCP tool wrapper** around `reasons.api.topics()`. Its job is to take a simple primitive argument (`limit`) from an MCP client, resolve the correct `reasons.db` path, delegate the real work to the `api` layer, and hand back the result as a pretty-printed JSON string so it can be returned verbatim through the MCP protocol over stdio.

It exists so that a rich-domain operation ("cluster belief identifiers into topics") can be surfaced as a single tool call in Claude Code / any MCP client without the client needing to know about the database layout or the `api` module. It is the last block of the "Data management / Tier 4" section and, functionally, an **ersatz export** tool — grouping beliefs by topic/prefix for human consumption.

Note: the symbol as shown has no decorator, but in the full file it is decorated with `@mcp.tool()`, which is what actually registers it with the `FastMCP("reasons")` server instance.

### 2. Contract

- **Preconditions**
  - An underlying SQLite database must be resolvable: either `REASONS_DB` is set, a `reasons.db` exists in some ancestor of the cwd, or `api.DEFAULT_DB` points to something readable. This is *not* checked here — the failure surfaces inside `api.topics`.
  - `limit` is expected to be a positive integer. The type system only enforces "is an `int`"; semantics for `0` or negatives are unspecified at this layer.
- **Postconditions**
  - On success, returns a `str` that is valid JSON (2-space indented) representing whatever `api.topics(...)` produced.
- **Invariants**
  - The database path is resolved lazily and cached in the module-level `_db` global via `_get_db()`. Every tool call in this process shares that one resolved path (until `main()` reassigns it).
  - The function is **read-only** with respect to the DB — no writes, no state mutation beyond the lazy `_db` cache.

### 3. Parameters

| Name | Type | Default | Meaning | Edge cases |
|------|------|---------|---------|------------|
| `limit` | `int` | `20` | Maximum number of topic clusters to return. | Not validated here. `0`, negative, or huge values are passed straight through to `api.topics`; behavior is defined by the API layer, not this wrapper. Floats/strings would be rejected by the type system at the MCP boundary (FastMCP coerces/validates), but a direct Python call could pass anything and would fail inside `api.topics` or `json.dumps`. |

The wrapper does **not** normalize `limit` (unlike `search`, `list_beliefs` which do `limit or None`). The default of 20 matters: it means the client must opt in to a larger response rather than risk unbounded output.

### 4. Return Value

- Returns a `str` containing JSON. Presumed shape (based on sibling tools and the docstring): a structure of topic clusters keyed by some identifier, sorted by frequency/coverage. The exact schema is owned by `reasons.api.topics`.
- The caller (the MCP client) receives this string as the tool result. The client is responsible for `json.loads`-ing it if it wants structured access.
- Because the wrapper does not convert exceptions to `{"error": ...}`, the only guaranteed return is the success path; failure returns nothing and raises.

### 5. Algorithm

1. **Evaluate `_get_db()`** (evaluated as the keyword-argument value, before the call):
   - If module global `_db` is already set, return it.
   - Else call `_find_db()`:
     - If `REASONS_DB` env var is set, return it.
     - Otherwise walk from `os.getcwd()` upward, returning the first existing `reasons.db`.
     - If none found to the filesystem root, return `api.DEFAULT_DB`.
   - Cache the result in `_db` and return it.
2. **Call `api.topics(limit=limit, db_path=<resolved path>)`** — the actual clustering logic lives here (not shown).
3. **Serialize** the returned Python object with `json.dumps(..., indent=2)`.
4. **Return** the resulting string to the MCP framework, which transmits it to the client.

### 6. Side Effects

- **Lazy global mutation**: `_get_db()` may assign `_db` (module-level state). This is a one-time, process-global cache; subsequent calls skip discovery.
- **Filesystem reads**: `_find_db` calls `os.environ.get` and `os.path.exists` while walking up the cwd. This is I/O but no writes.
- **Database read**: `api.topics` is expected to open/read the SQLite DB. No writes are performed by this wrapper.
- **No return-value mutation of inputs**: `limit` is passed through unchanged.

### 7. Error Handling

This function is deliberately minimal — **there is no `try/except`**, in contrast to nearly every mutating tool in this file (`show`, `explain`, `add`, `retract`, `assert_belief`, `what_if`, proposals, etc.), which all wrap exceptions into `json.dumps({"error": str(e)})`.

Consequences:
- Any exception raised by `_get_db` / `_find_db` (e.g. `OSError` on `os.getcwd`, permission errors) propagates.
- Any exception raised by `api.topics` (e.g. `sqlite3.OperationalError` if DB missing/corrupt, `KeyError`, `ValueError`) propagates to the `FastMCP` runtime, which converts it into an MCP error response / error propagation to the client. The client does **not** get a structured `{"error": ...}` payload.
- `json.dumps` will raise `TypeError` if `api.topics` returns a non-serializable object (e.g. a `set` or a custom object). The wrapper assumes the API returns plain dicts/lists/numbers.

The outstanding implied requirement is therefore: `api.topics` must always return JSON-serializable data for the wrapper to succeed.

### 8. Usage Patterns

- Invoked through the MCP protocol as the tool name `topics` (registered via `@mcp.tool()`). A client sends something like `{"limit": 10}`.
- Safe to call repeatedly and concurrently from the client's perspective because it is **read-only**; only the first call pays the DB-discovery cost.
- Typical intent: "Give me a high-level topic map of this belief network" — a discovery/overview call, usually followed by `search`, `show`, or `list_beliefs` scoped to a chosen topic.
- Caller obligations:
  - Parse the returned JSON string.
  - Be prepared for a raw MCP error (exception) rather than a `{ "error": ... }` payload when the DB is unavailable or malformed.
  - Pick a sensible `limit`; the default of 20 is a soft guardrail, not a hard cap — the API decides how `limit` is interpreted.

### 9. Dependencies

- **`json`** (stdlib) — serialization with `indent=2`.
- **`reasons.api`** — specifically `api.topics(limit=..., db_path=...)` (implementation) and `api.DEFAULT_DB` (fallback path used by `_find_db`).
- **`_get_db` / `_find_db`** — local helpers in this module, controlling DB path resolution (`REASONS_DB` env var → upward walk → default).
- **`mcp.server.fastmcp.FastMCP`** — the `mcp` instance whose `.tool()` decorator registers this function as an MCP tool exposed over stdio.
- **Implicit filesystem/SQLite dependency** — a `reasons.db` file.

### Assumptions not enforced by the type system

- `limit` is semantically positive; `0` or negative are not validated here, and behavior depends on `api.topics`.
- `api.topics` returns a JSON-serializable Python object (no `set`, `datetime`, custom classes).
- `api.topics` is genuinely read-only and side-effect-free.
- The resolved `db_path` actually exists and contains a valid schema; no liveness check is done.
- Module-global `_db` mutation is safe without locking — presumably because the MCP server is single-threaded per stdio session, but that is not enforced in code.

---

## Topics to Explore

- [function] `reasons/api.py:topics` — The real topic-clustering logic: how identifier prefixes are grouped, how `limit` is applied, and what the returned schema looks like.
- [file] `tests/test_topics.py` — Behavioural contract of the underlying `api.topics` (schema, ordering, edge cases for `limit`).
- [file] `tests/test_mcp_server.py` — How MCP tools (including `topics`) are exercised; shows whether error propagation is asserted.
- [function] `reasons/mcp_server.py:_get_db` — Lazy DB-path resolution and its caching semantics shared by all tools.
- [general] `mcp-tool-registration` — How `@mcp.tool()` exposes functions over stdio and how tool errors are serialized to the MCP client.

## Beliefs

- `topics-tool-wraps-api-topics-function` — The `topics` MCP tool is a thin wrapper that delegates entirely to `reasons.api.topics`.
- `topics-tool-returns-json-string` — `topics` always returns a `str` produced by `json.dumps(..., indent=2)` on success, never a Python object.
- `topics-tool-lacks-error-handling` — Unlike most other tools in the module, `topics` has no `try/except` and lets exceptions propagate instead of returning `{"error": ...}`.
- `topics-tool-relies-on-lazy-db-resolution` — The DB path is resolved through the module-level `_get_db()` cache, which is populated once per process.
- `topics-tool-has-default-limit-of-20` — The default `limit` is `20`, and the wrapper does not normalize or validate it.
