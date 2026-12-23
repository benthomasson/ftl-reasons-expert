---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Function: list_proposals in reasons/mcp_server.py

# `list_proposals` — `reasons/mcp_server.py`

## 1. Purpose

`list_proposals` is a read-only MCP tool (registered via `@mcp.tool()`) in the **Tier 3: Proposals** group. It lets an LLM client query the proposals table — the staging area for proposed changes (retractions, supersedures, additions, nogoods) that have *not yet been applied* to the belief network.

Whereas Tier 1 tools like `retract` mutate the network immediately, the proposal tools implement a review workflow: propose → list → inspect → accept/reject/withdraw. This function is the "query the review queue" step. Its default of `proposal_status="pending"` reflects that: with no arguments, it answers "what's waiting for review?"

## 2. Contract

**Preconditions**
- The `mcp` package is installed (guarded at module import).
- A database path must be resolvable via `_get_db()`: `REASONS_DB` env var → walk up from cwd for `reasons.db` → `api.DEFAULT_DB` fallback. In the normal server lifecycle, `main()` pre-resolves this; via direct calls (e.g., tests), resolution is lazy and cached.
- `api.list_proposals` must accept the kwargs `status`, `target_id`, `proposer`, `tag`, `db_path` and return a JSON-serializable object.

**Postconditions**
- Returns a valid JSON string (pretty-printed, `indent=2`).
- The database is not modified — no proposal state changes, no truth-value changes.

**Invariants**
- Pure query: same DB state + same args → same output. No memoization of *results* (only the DB *path* is cached).

## 3. Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `proposal_status` | `str` | `"pending"` | Filter by status: `pending`, `accepted`, `rejected`, `withdrawn`, `stale`, or `""` for all |
| `target_id` | `str` | `""` | Filter by target belief ID |
| `proposer` | `str` | `""` | Filter by proposer identity |
| `tag` | `str` | `""` | Filter by tag |

Key edge cases and gotchas:

- **The `or None` conversion**: each filter goes through `x or None`, so `""` becomes `None` ("no filter") before hitting the API. This is the module-wide convention for making empty-string defaults mean "wildcard".
- **`proposal_status` is the outlier**: it's the only parameter with a non-empty default. Calling with no arguments shows *only pending* proposals; to see everything, the caller must explicitly pass `proposal_status=""`. An LLM client that doesn't read the docstring carefully may not realize an explicit empty string is required.
- **Status values are not validated here** — the allowed set is documented in the docstring only. An invalid status presumably yields an empty list (or whatever the API layer does); nothing in this function rejects it.
- **Whitespace-only strings** (`" "`) are truthy, so they pass through as literal filter values rather than being normalized to `None` — a classic `or None` idiom gap.
- **`tag` is a single string**, while the proposal-creating tools (`propose_retract`, etc.) accept `tags: list[str]`. A proposal carrying multiple tags is presumably matched if it has the given tag, but that semantics lives in the API layer.
- **No pagination**: unlike `list_beliefs` (which has `limit`/`offset`), this returns everything matching the filters.

## 4. Return Value

A pretty-printed JSON string produced by `json.dumps(result, indent=2)`. The exact shape (`{"proposals": [...]}` or a bare list, field names per proposal) is defined by `api.list_proposals` and not visible here — the caller must consult that to interpret results.

Two things the caller must handle:

- There is **no `{"error": ...}` envelope**. Success and failure are distinguishable only at the MCP protocol level (see §7).
- If `api.list_proposals` returned something non-serializable, `json.dumps` would raise `TypeError` — an assumption the type system does not enforce (the annotation is just `-> str`).

## 5. Algorithm

1. **Resolve DB path**: `_get_db()` returns the memoized `_db`, or lazily runs `_find_db()` on first call (env var → cwd walk-up → `api.DEFAULT_DB`).
2. **Normalize filters**: each of the four string params is converted to `None` if empty, itself otherwise. Note the rename: the MCP-facing `proposal_status` is passed to the API as `status` — likely to keep the auto-generated tool schema unambiguous for the LLM.
3. **Query**: delegate to `api.list_proposals(status=..., target_id=..., proposer=..., tag=..., db_path=...)`.
4. **Serialize**: `json.dumps(..., indent=2)` and return.

That's the entire function — it's a thin adapter whose value is (a) MCP registration with a docstring-driven schema, (b) the empty-string→`None` convention, and (c) JSON serialization.

## 6. Side Effects

- **No database writes** — strictly read-only at the application level.
- **Module state mutation**: the first call may set the global `_db` (DB path memoization). This is the only state change.
- **I/O**: SQLite reads via the API layer; the response travels over stdio via the MCP framework.
- **Registration side effect at import time**: the `@mcp.tool()` decorator adds this function to the FastMCP tool registry when the module loads.

## 7. Error Handling

**There is no try/except here — and that's a deliberate pattern, not an oversight.** Compare the surrounding code: entity-addressed tools (`show`, `show_proposal`, `accept_proposal`) catch `KeyError`/`ValueError` and return `{"error": str(e)}` JSON. Collection/query tools (`list_beliefs`, `status`, `list_gated`, `topics`, `list_proposals`) have none, because "list" can't hit a missing-entity case for valid inputs.

Consequences:

- Exceptions from `api.list_proposals` (e.g., `sqlite3.Error` on a missing/corrupt DB) **propagate to the FastMCP framework**, which converts them into a protocol-level tool error (typically `isError: true` with the message) — *not* the structured `{"error": ...}` JSON the sibling tools produce. Error-shape inconsistency across the tool surface is a real consequence of this design.
- Nothing is swallowed locally; nothing is retried.

## 8. Usage Patterns

- **Primary consumer is an LLM client** over stdio (`claude mcp add reasons -- reasons-mcp`). Arguments come from the model, guided by the docstring's `Args:` block (which FastMCP lifts into the tool schema).
- **Canonical review loop**: `list_proposals()` (see what's pending) → `show_proposal(id)` (inspect snapshot/impact) → `accept_proposal` / `reject_proposal` / `withdraw_proposal`.
- **Caller obligations**: pass `proposal_status=""` explicitly to escape the pending-only default; know that filters are applied by the API layer (exact-match vs. substring semantics are unknown from this file); handle unbounded result sets since there's no limit.
- **Direct in-process calls** work too (the decorator registers but doesn't hide the function) — this is presumably how `tests/test_mcp_server.py` exercises it, with `REASONS_DB` pointed at a fixture DB.

## 9. Dependencies

- `json` (stdlib) — serialization.
- `reasons.api.list_proposals` — the real implementation (query building, result shape).
- `_get_db()` / `_find_db()` / module global `_db` — DB path resolution; transitively `os.environ` (`REASONS_DB`) and `api.DEFAULT_DB`.
- `mcp.server.fastmcp.FastMCP` — tool registration and the `mcp` singleton; the module fails fast at import if the package is absent.
- Transitively `sqlite3` via the API layer.

**Assumptions not enforced by types**: parameters are annotated `str` but nothing prevents an MCP client from sending a non-string (behavior depends entirely on the API layer's tolerance); status values are docstring-constrained only; the API result is assumed JSON-serializable; `""` means "wildcard" by convention; whitespace strings are not normalized.

---

## Topics to Explore

- [function] `reasons/api.py:list_proposals` — Defines the actual query semantics (exact vs. substring matching, status validation) and the result shape this tool serializes.
- [function] `reasons/mcp_server.py:accept_proposal` — The downstream consumer of pending proposals; shows drift re-validation and how proposals become `stale`.
- [general] `proposal-lifecycle` — The status state machine (`pending` → `accepted`/`rejected`/`withdrawn`/`stale`) and what transitions each tool permits.
- [file] `tests/test_mcp_server.py` — Shows how MCP tools are exercised in-process and how the test fixture pins the DB path via `REASONS_DB`.
- [function] `reasons/mcp_server.py:_find_db` — The DB discovery walk-up logic and its precedence rules (env var > cwd walk > default).

## Beliefs

- `list-proposals-is-read-only` — `list_proposals` never writes to the database; it mutates no proposal state and no belief truth values.
- `list-proposals-defaults-to-pending` — With no arguments, the tool lists only `pending` proposals; listing all statuses requires explicitly passing `proposal_status=""`.
- `empty-filter-string-maps-to-none` — All four filter parameters are converted from `""` to `None` via the `or None` idiom before being passed to `api.list_proposals`, with whitespace-only strings passing through unnormalized.
- `list-proposals-propagates-exceptions` — Unlike entity-addressed tools in this module, `list_proposals` has no try/except, so API-layer exceptions surface as MCP tool errors rather than `{"error": ...}` JSON.
- `proposal-status-maps-to-status` — The MCP-facing parameter `proposal_status` is renamed to `status` when delegated to `api.list_proposals`.
- `list-proposals-has-no-pagination` — `list_proposals` offers no `limit`/`offset` parameters, unlike the sibling `list_beliefs` tool.
