---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: add_justification in reasons/mcp_server.py

# `add_justification` — `reasons/mcp_server.py`

## Purpose

This is an **MCP tool wrapper** around `reasons.api.add_justification`. It exposes a TMS (Truth Maintenance System) primitive to MCP-speaking clients (Claude Code, etc.) so they can attach a *second* (or Nth) justification to an already-existing belief. In a justification-based TMS, a belief's truth value is derived from the union of its justifications: adding a new supporting argument can flip an `OUT` belief back to `IN` if the new justification is currently satisfied (all `sl` antecedents `IN`, all `unless` out-list nodes `OUT`). Without this tool, an `OUT` belief could only be revived via `assert_belief`, which is a blunt override rather than a logically-grounded derivation.

The function itself has almost no logic — the "meat" lives in `api.add_justification`. What it adds is:
1. Registration as an MCP tool via `@mcp.tool()` (schema derived from signature + docstring).
2. DB path resolution via `_get_db()`.
3. JSON serialization.
4. Narrow error translation into `{"error": ...}` JSON envelopes.

## Contract

**Preconditions** (not enforced by the type system):
- `node_id` must identify an **existing** belief in the DB.
- Every ID inside `sl` and `unless` must reference existing nodes (otherwise the API layer raises `KeyError`/`ValueError`).
- `sl` and `unless` are comma-separated strings; the API layer must parse these — this wrapper does not split, strip, or validate them.
- The resolved DB path must be writable.
- A justification with an empty `sl` and empty `unless` is *semantically* questionable (no antecedents and no outlist = arguably always-true) — the wrapper does not prevent this.

**Postconditions** (on success):
- A new justification row/tuple is attached to the node in the TMS.
- Truth values are recomputed; if the node was `OUT` and the new justification is satisfied, it becomes `IN`, and the change propagates to dependents (the standard TMS propagation cascade).
- The `api.add_justification` result dict (typically node info + propagation summary) is serialized to JSON.

**Invariants**:
- The function never raises for `ValueError`/`KeyError` — those become JSON error responses.
- Other exception classes **are not** caught (see Error Handling).

## Parameters

| Param | Type | Meaning | Notes / Edge cases |
|---|---|---|---|
| `node_id` | `str` | The belief to attach a justification to | Must exist; unknown ID surfaces as `KeyError` → `{"error": ...}` |
| `sl` | `str` | Comma-separated **antecedent** node IDs (support list). All must be `IN` for the justification to be satisfied. | Passed through as a raw string; parsing happens downstream. Empty string means "no antecedents." |
| `unless` | `str` | Comma-separated **out-list** node IDs. All must be `OUT` for the justification to be satisfied (classic Doyle-style justification: `antecedents ∧ ¬outlist`). | Same: raw string, downstream-parsed. Empty means no blockers. |
| `label` | `str` | Optional human-readable label stored on the justification | Empty string means "no label" — something the API layer handles |

## Return Value

Always returns a **string** containing JSON:

- **Success**: `json.dumps(result, indent=2)` where `result` is whatever `api.add_justification` returns (typically a dict describing the updated node and any truth-value cascade).
- **Failure** (ValueError or KeyError): `json.dumps({"error": str(e)})` — a compact error envelope without indentation.

Callers (MCP clients) must parse the string as JSON. They cannot distinguish "success" from "error" other than by checking for the presence of an `error` key — the function does **not** change exit status or raise. Downstream, clients should treat `{"error": ...}` as a failed tool invocation.

## Algorithm

Step by step:

1. **Resolve DB path.** `_get_db()` is called inline. On the first invocation it walks up the cwd looking for `reasons.db` (or uses `REASONS_DB` env var, else `api.DEFAULT_DB`); the result is cached in the module global `_db`.
2. **Delegate.** `api.add_justification(node_id, sl=sl, unless=unless, label=label, db_path=<path>)` is invoked. All parsing, validation, DB mutation, and truth-value propagation happen here.
3. **Serialize.** The return value is dumped with `indent=2` and returned to the MCP framework, which forwards it as the tool response text.
4. **On `ValueError` or `KeyError`.** The exception is swallowed and `{"error": str(e)}` is returned as the tool response.

## Side Effects

- **Database mutation**: adds a justification to the TMS graph; may flip the node's truth value and cascade to dependents. This is a persistent write to the SQLite file at the resolved `db_path`.
- **Lazy global caching**: `_get_db()` may set the module-level `_db` global on first call.
- **MCP tool registration**: the `@mcp.tool()` decorator registers this function as a callable tool on the `mcp = FastMCP("reasons")` instance at import time; the signature and docstring become the tool's input schema and description.
- **No stdout/stderr I/O** from this function itself — output goes back through the MCP transport.

## Error Handling

- `ValueError`, `KeyError` → caught; returns `{"error": "<message>"}`. Typical sources: unknown `node_id`, unknown antecedent in `sl`, invalid `unless` entry, or malformed comma-separated input detected downstream.
- **All other exceptions propagate**: `sqlite3.Error`, `OSError` (DB file unwritable), `RuntimeError`, `TypeError`, etc. will crash this tool invocation and be reported by the MCP framework as a tool error, not the JSON envelope.
- Note the **asymmetry** vs. other tools in this file: `show`/`explain`/`trace` catch only `KeyError`; `add` catches both. `add_justification` matches `add`, but this means a busy/contended DB raises through.

Assumption not enforced by types: the strings `sl`/`unless` are valid; the wrapper performs **no** input sanitization.

## Usage Patterns

- Invoked by an LLM/MCP client (e.g., Claude Code after `claude mcp add reasons -- reasons-mcp`) as a tool call.
- Typical workflow: a belief was retracted (`OUT`); a new argument emerges; call `add_justification` with the new `sl` antecedents. If they are all `IN` and the `unless` nodes are `OUT`, the belief is automatically reinstated (`IN`) with dependents restored.
- Callers must **pre-validate** that antecedent IDs exist (via `show` or `search`) if they want friendly errors; otherwise they'll receive a `{"error": "..."}` envelope.
- Callers should **not** rely on propagation results being absent — for auditing, the returned JSON typically contains what changed.

## Dependencies

- `reasons.api` — specifically `api.add_justification` (the implementation) and `api.DEFAULT_DB` (used by `_find_db`).
- `json` — stdlib serialization.
- `mcp.server.fastmcp.FastMCP` — required for the `@mcp.tool()` decorator; module import fails fast if missing (see top-of-file `ImportError`).
- `reasons.mcp_server._get_db` — local helper for lazy DB resolution.

## Topics to Explore

- [function] `reasons/api.py:add_justification` — The actual TMS logic: parses `sl`/`unless`, validates antecedents, inserts the justification, and runs propagation
- [file] `tests/test_add_justification.py` — Behavioral spec for edge cases (empty sl, unknown antecedents, restoration of OUT beliefs)
- [file] `tests/test_defeat_justification.py` — How a justification becomes "defeated" when a `unless` node flips IN
- [function] `reasons/mcp_server.py:_get_db` — Lazy path resolution; explains why this wrapper always works without an explicit `db_path`
- [file] `tests/test_mcp_server.py` — Verifies the JSON-envelope contract (success dict vs. `{"error": ...}`) for MCP tools

## Beliefs

- `add-justification-delegates-to-api-add-justification` — The MCP tool is a thin wrapper; all parsing, validation, and propagation live in `reasons.api.add_justification`
- `add-justification-returns-error-dict-on-value-or-key-error` — `ValueError` and `KeyError` are caught and converted to a JSON `{"error": ...}` envelope rather than being re-raised
- `add-justification-does-not-catch-generic-exceptions` — `sqlite3.Error`, `OSError`, `RuntimeError`, and other non-`ValueError`/`KeyError` exceptions propagate out of the tool
- `add-justification-can-restore-out-belief-to-in` — Per the docstring, adding a satisfied justification can flip an `OUT` belief back to `IN` via the TMS
- `add-justification-passes-comma-separated-strings-verbatim` — The `sl`/`unless` parameters are forwarded to the API as raw strings without splitting, stripping, or validation in this wrapper
