---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: compact in reasons/mcp_server.py

## `compact` — MCP tool wrapper for `api.compact`

### 1. Purpose

`compact` is an MCP tool that exposes the library-level `reasons.api.compact()` function over the MCP stdio protocol. It lets a client (e.g., Claude Code) ask for a **token-budgeted textual summary of the entire belief network**, without pulling the whole DB into context. It sits in the "Tier 2: Reasoning" section of the server — read-oriented, no mutation of beliefs.

Essentially it is a thin adapter: it fixes the DB path (via `_get_db()`) and renames the parameter (`output_format` → `format`) before calling into `api`.

### 2. Contract

- **Preconditions**: The database path resolved by `_get_db()` must be a valid, readable belief-network DB. This is **not verified here** — the wrapper assumes `api.compact` will surface any DB-level failure.
- **Postconditions**: Returns a `str` summary from `api.compact`, purportedly bounded by `budget` tokens. The exact unit of "token" and how truncation is performed are defined by `api.compact`, not this wrapper.
- **Invariants**:
  - No mutation of the belief network (no writes/retractions).
  - `_db` global is resolved lazily and cached for the process lifetime — subsequent calls reuse the same path.

### 3. Parameters

| Name | Type | Default | Meaning / edge cases |
|---|---|---|---|
| `budget` | `int` | `500` | Maximum token budget. Zero or negative values are **not validated** here; behavior depends entirely on `api.compact`. Very small budgets may yield near-empty summaries. |
| `include_out` | `bool` | `False` | If `True`, OUT (retracted) beliefs are included in the summary. Default excludes them, matching the rest of the server's "IN-only unless asked" convention. |
| `output_format` | `str` | `"default"` | Documented as `"default"` or `"names-only"`. **No validation** — any other string is silently forwarded to `api.compact` as `format=`. The docstring claims 900x compression for `names-only`, but this is not enforced or measured here. |

Note the parameter naming asymmetry: the MCP-facing name is `output_format`, but `api.compact` receives it as `format=`.

### 4. Return Value

Returns whatever `api.compact()` returns — a `str`. It is **not** JSON-wrapped by this wrapper (unlike peer tools like `show`, `list_beliefs`, `status`, which `json.dumps`). The caller receives a raw summary string.

### 5. Algorithm

1. `_get_db()` is called. On first invocation in the process it:
   - Checks `REASONS_DB` env var.
   - If absent, walks up from `os.getcwd()` looking for `reasons.db`.
   - Falls back to `api.DEFAULT_DB`.
   - Caches the result in the module-global `_db`.
2. Delegates to `api.compact(budget=budget, include_out=include_out, format=output_format, db_path=<resolved path>)`.
3. Returns the result unchanged.

There is no post-processing, clamping, or re-formatting.

### 6. Side Effects

- **Module-global mutation**: first call to `_get_db()` writes the module-level `_db`.
- **Filesystem I/O**: `_find_db()` performs `os.path.exists` checks walking up from cwd; `api.compact` reads the SQLite/DB file.
- **Environment read**: `REASONS_DB`.
- **Import-time registration**: the `@mcp.tool()` decorator registers this function as an MCP tool when the module is imported. This is the actual "publication" mechanism.
- No database writes.

### 7. Error Handling

**None.** The function has no `try/except`. In contrast to neighbors (`add`, `retract`, `show`, `propose_*`, etc.) which catch exceptions and return `json.dumps({"error": ...})`, `compact` lets any exception escape to the MCP framework. Likely exceptions from `api.compact`:

- `FileNotFoundError` — resolved DB path doesn't exist.
- `sqlite3.Error` / DB-level errors — corrupt or unreadable DB.
- `ValueError` / `KeyError` — invalid `format` value, if `api.compact` validates it.
- `TypeError` — if an unexpected type reaches `api.compact`.

Callers familiar with the rest of this server should note this **error-handling inconsistency**: `compact` is one of the few tools that will surface a raw exception over MCP rather than an `{"error": ...}` payload.

### 8. Usage Patterns

- Called remotely through MCP (`reasons-mcp` stdio server) by Claude Code or similar clients.
- Typical invocations:
  - `compact()` — default 500-token, IN-only, default format.
  - `compact(budget=2000, include_out=True)` — larger context, include retracted.
  - `compact(output_format="names-only")` — bare ID listing for maximum compression.
- **Caller obligations**: (a) treat the result as a plain string (not JSON); (b) don't pass arbitrary `output_format` values expecting graceful fallback — behavior is delegated; (c) be prepared for exceptions if the DB is missing/misconfigured, since there is no `{"error": ...}` envelope.
- Because `_db` is cached globally, changing cwd or `REASONS_DB` after the first MCP tool call will **not** affect subsequent calls in the same process.

### 9. Dependencies

- `mcp.server.fastmcp.FastMCP` — the `mcp` extra, imported at module load; raises a helpful `ImportError` if missing.
- `reasons.api` — provides `compact`, `DEFAULT_DB`, and the DB schema/behavior.
- `os` — for `REASONS_DB` and directory walking.
- Local helpers: `_find_db`, `_get_db`.
- Module-level singleton `mcp = FastMCP("reasons")` — actual tool registration target.

### Assumptions not enforced by types

- `output_format` is one of `{"default", "names-only"}` — the type is just `str`.
- `budget` is positive and meaningful; no lower/upper bound check.
- The DB path from `_get_db()` actually points at a valid belief-network DB.
- `api.compact` will raise (rather than return an error string) on failure — so the MCP client must handle exceptions, not strings, for error conditions.

## Topics to Explore

- [function] `reasons/api.py:compact` — The real budget/truncation logic and what "900x compression" actually means for `names-only`.
- [function] `reasons/mcp_server.py:_get_db` — Lazy global caching and the walk-up-from-cwd discovery rules.
- [file] `tests/test_compact.py` — Concrete expectations for budget behavior, format handling, and `include_out`.
- [general] `mcp-tool-error-conventions` — Why most tools return `{"error": ...}` while `compact` lets exceptions escape.
- [file] `tests/test_mcp_server.py` — How MCP tool registration and invocation are exercised in tests.

## Beliefs

- `compact-delegates-to-api-compact` — `compact` performs no computation itself; it forwards all arguments (with `output_format` renamed to `format`) to `api.compact`.
- `compact-has-no-error-handling` — Unlike sibling tools, `compact` has no `try/except` and lets exceptions propagate rather than returning a JSON error envelope.
- `compact-resolves-db-lazily-via-get-db` — The DB path is obtained from `_get_db()`, which caches `_db` at module scope on first use.
- `compact-returns-raw-string` — The return value is the raw `str` from `api.compact`, not JSON-serialized like most other MCP tools.
- `compact-output-format-is-unvalidated` — `output_format` is typed as `str` but accepted only as `"default"` or `"names-only"` by contract; the wrapper performs no validation.
