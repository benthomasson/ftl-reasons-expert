---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Define a stable error schema for API/MCP responses, such as `error_type`, `code`, `message`, and safe `details`.

# Defining a Stable Error Schema for API/MCP Responses

## What the code actually does today

### API layer (`reasons/api.py`) is exception-based

The module docstring claims *"All functions return dicts suitable for JSON serialization"*, but the success path is dicts and the failure path is **raised exceptions**:

- `init_db` raises `FileExistsError` when the DB already exists (`reasons/api.py`, inside `init_db`).
- `add_node` raises `NotImplementedError` for `any_mode` with PostgreSQL, and `ValueError`/`KeyError` further down for duplicates / unknown antecedents.
- `retract_node`, `show_node`, `explain_node`, `trace_assumptions` raise `KeyError` for missing nodes.
- `tests/test_api.py` codifies this contract: `TestInitDb.test_refuses_existing` asserts `pytest.raises(FileExistsError)`, `TestShowNode.test_show_missing_raises` asserts `pytest.raises(KeyError)`, `TestAddNode.test_add_duplicate_raises` asserts `pytest.raises(ValueError)`, `TestRetractNode.test_retract_missing_raises` asserts `pytest.raises(KeyError)`.

There is **no** shared error-helper module: `locate_error_helpers_and_api_responses` (pattern `def .*error|class .*Error|HTTPException|JSONResponse|error_response|raise .*Error`) returned 0 matches, even though `raise FileExistsError` and `raise NotImplementedError` appear in the dump. That zero-result is a tooling inconsistency, not proof that no helpers exist — but **no `HTTPException`, `JSONResponse`, `error_response`, or `ApiError` class is visible** anywhere in the observations.

### MCP layer (`reasons/mcp_server.py`) hand-rolls error dicts

Every FastMCP tool wraps its body in a `try/except` and returns `json.dumps({"error": str(e)})`:

- `show` — `except KeyError: return json.dumps({"error": f"Node '{node_id}' not found"})`
- `explain` — same pattern
- `add` — `except (ValueError, KeyError) as e: return json.dumps({"error": str(e)})`
- `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace` — all identical shape
- `propose_update` — `except (KeyError, ValueError, RuntimeError, OSError) as e: return json.dumps({"error": str(e)})`, a notably broad catch that can leak filesystem paths from `OSError`.

The result is a **one-field envelope**: `{"error": "<raw str(e)>"}`. No category, no stable machine code, no structured details.

### `error_type` in the codebase is *domain data*, not transport

The matches for `error_type` are all about **premise-review classification**:

- `reasons/review_premises.py:43` initializes `"error_type": null` in a review-result schema, and lines 51–55 constrain it to `"misread_source"`, `"overgeneralized"`, `"fabricated"`, `"inaccurate"`.
- `reasons/repair_premises.py:62–64` reads `error_type` and renders it in a repair prompt.
- `reasons/api.py:5144` stores it under `metadata["premise_review_result"]`.
- `reasons/cli.py:2990,3016` surfaces it in CLI reason strings.
- `tests/test_repair_premises.py` asserts against `"misread_source"` / `"fabricated"`.

So `error_type` already has a **fully-occupied meaning** in this codebase. Any new transport-level `error_type` must be a distinct namespace (or renamed) or you will collide with `premise_review_result.error_type`.

### MCP tests establish the current (weak) contract

`tests/test_mcp_server.py` checks only:

```python
result = json.loads(mcp_server.show("nonexistent"))
assert "error" in result
```

e.g. `TestShowTool.test_show_missing_returns_error`, `TestExplainTool.test_explain_missing_returns_error`, `TestRetractTool.test_retract_missing_returns_error`, `TestAssertBeliefTool.test_assert_missing_returns_error`, `TestWhatIfTool.test_what_if_missing_returns_error`, `TestNogoodTool.test_nogood_missing_returns_error`, `TestTraceTool.test_trace_missing_returns_error`, `TestProposeNogoodTool.test_propose_nogood_too_few`. The `"error"` key must be preserved for backward compatibility.

### Protocol-level errors aren't used

The MCP tools return JSON **strings**. FastMCP surfaces these as successful tool outputs, not as protocol errors (`isError` / JSON-RPC error). A caller that only inspects the MCP envelope will see success. `check_mcp_client_error_parsing` returned 0 matches — no MCP client in this repo is parsing structured error fields.

---

## Proposed stable schema

Adopt a **flat, backward-compatible** envelope so existing `"error" in result` tests keep passing while adding machine-readable fields:

```json
{
  "error":    "Node 'foo' not found",
  "error_type": "not_found",
  "code":       "NODE_NOT_FOUND",
  "details":    { "node_id": "foo" }
}
```

Field contract:

| Field | Purpose | Rules |
|---|---|---|
| `error_type` | Stable coarse category | Fixed enum: `not_found`, `validation`, `conflict`, `unsupported`, `storage`, `upstream`, `internal` |
| `code` | Stable fine-grained code | SCREAMING_SNAKE; the *only* field clients should switch on |
| `message` (or legacy `error`) | Human-readable | Safe to show; no paths, no reprs, no SQL |
| `details` | Safe structured context | Allow-listed keys only (`node_id`, `field`, `expected`, `hint`); never `str(e)` verbatim for `OSError`/`sqlite3.Error` |

Keep a duplicate `error` key equal to `message` for one release cycle, then deprecate.

### Exception → code mapping

Wrap the existing exception behavior (don't remove it — `tests/test_api.py` depends on it) inside a translator used by MCP:

| Caught | `error_type` | `code` |
|---|---|---|
| `KeyError` | `not_found` | `NODE_NOT_FOUND` |
| `FileExistsError` | `conflict` | `DB_ALREADY_EXISTS` |
| `ValueError` | `validation` | `INVALID_ARGUMENT` |
| `NotImplementedError` | `unsupported` | `UNSUPPORTED_FEATURE` |
| `RuntimeError` | `internal` | `INTERNAL_ERROR` |
| `OSError` | `storage` | `STORAGE_IO_ERROR` |
| `sqlite3.Error` | `storage` | `STORAGE_ERROR` |

### `details` safety rules

1. Allow-list keys at the translation boundary; drop everything else.
2. For `OSError`/`sqlite3.Error`, replace the raw message with a generic sentence and put the *original* text only behind a debug flag (or omit entirely).
3. No stack traces, no `repr(e)`, no DB path, no `pg_conninfo`.
4. Include a `hint` for actionable failures (`"Retry with a valid node_id"`).

### Where to implement

1. **New module `reasons/errors.py`** exporting `ErrorCode` (enum), `ApiError` (dataclass), `from_exception(exc) -> dict`, and `error_response(...) -> dict`.
2. **MCP decorator** in `reasons/mcp_server.py` to replace the 10+ copy-pasted `try/except: {"error": str(e)}` blocks — e.g. `@mcp.tool()` + a `@_safe_tool` wrapper that calls `from_exception`.
3. **Optional API surface** — keep functions raising (idiomatic Python, matches tests), but also expose a `try_*(...)` sibling or an `as_response=True` kwarg that returns the envelope. Alternatively an HTTP transport (if one is added later) converts exceptions in one place.
4. **MCP protocol semantics** — for catalog-lookup failures (unknown tool, bad params) use FastMCP's `ToolError` so clients see `isError: true`; for recoverable domain errors (unknown node) keep returning the JSON envelope. Document the distinction so clients don't treat both as "tool crashed."

### Testing updates

- Tighten `tests/test_mcp_server.py` — every `assert "error" in result` should also `assert result["code"]` and `assert result["error_type"]`, and `details` should never contain substrings matching absolute paths or `"Traceback"`.
- Add a golden-schema test that iterates every `@mcp.tool()` and asserts failing calls conform to the schema.
- Add a redaction test: force `OSError("/secret/path")` and assert `"/secret/path"` does not appear in output.

---

## What is missing from the observations

- The remaining ~280 lines of `reasons/mcp_server.py` (proposal accept/reject/tag paths) — those likely have the same `{"error": str(e)}` pattern and would need the same treatment.
- Whether any HTTP/JSON-RPC transport exists (none is visible; `_pg_dispatch` is internal, not HTTP).
- Confirmation that `reasons/errors.py` (or equivalent) truly does not exist — pattern searches returned zero for both `def .*error` and `error|isError` despite obvious matches in the read content, so those search tools are unreliable in this dataset.
- Whether any external MCP client already depends on the exact `{"error": "..."}` shape beyond this repo's tests.

---

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read lines 320–600 to inventory every remaining `except → {"error": ...}` site (proposal accept/reject/tag tools) so the decorator refactor covers them all.
- [function] `reasons/api.py:init_db` — Representative exception contract (`FileExistsError`, `NotImplementedError`) that the `from_exception` mapping must preserve for `tests/test_api.py`.
- [file] `tests/test_mcp_server.py` — The `assert "error" in result` assertions that currently pin the weak contract; these need to be tightened to `code`/`error_type`.
- [general] `mcp-protocol-isError-vs-payload` — Distinguishing FastMCP's `ToolError` (protocol failure) from a JSON envelope returned as a successful tool result.
- [general] `details-redaction-policy` — Designing the allow-list for `details` so `OSError`/`sqlite3.Error` messages never leak filesystem paths or connection strings.

## Beliefs

- `api-raises-exceptions-instead-of-returning-errors` — `reasons/api.py` signals failures via `FileExistsError`, `KeyError`, `ValueError`, `NotImplementedError`, and `OSError`, as asserted by `tests/test_api.py`.
- `mcp-tools-return-ad-hoc-error-dicts` — Every `@mcp.tool()` in `reasons/mcp_server.py` catches exceptions and returns `json.dumps({"error": str(e)})` with no `code`, `error_type`, or `details` fields.
- `error-type-is-domain-not-transport` — `error_type` in this codebase classifies premise-review results (`misread_source`, `overgeneralized`, `fabricated`, `inaccurate`), not API/MCP failures.
- `mcp-error-dicts-preserve-error-key` — Existing MCP tests only assert `"error" in result`, so any new schema must keep the top-level `error` key for backward compatibility.
- `mcp-tools-do-not-raise-protocol-errors` — MCP tools return plain JSON strings even on failure, so FastMCP's `isError`/JSON-RPC error mechanism is never triggered.
