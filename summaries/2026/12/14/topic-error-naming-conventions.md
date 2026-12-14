---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Try patterns like `fail`, `exception`, `not_found`, `handle_` to confirm whether the "error action" exists under a different name

# Does an "error action" exist under a different name?

## Short answer

No. Neither `fail`, `exception`, `not_found`, nor `handle_` surfaces as a tool, action, or method in the MCP server. What the codebase calls "error handling" is **an inline per-tool convention**, not a named action: each guarded `@mcp.tool()` catches exceptions and returns `json.dumps({"error": "..."})`.

## What the pattern searches actually returned

| Search | Result | Reading |
|---|---|---|
| `error[_ -]?action|error action|error-action` | 0 matches | The literal concept "error action" does not exist anywhere. |
| Error-like **function definitions** | 109 matches, all in `reasons/llm.py`, `reasons/embeddings.py`, `tests/` — **none in `reasons/mcp_server.py`** | No function in the MCP server is named with `error`/`fail`/`exception`/`not_found`/`handle`. |
| `fail|exception|not_found|handle_` scoped to `reasons/mcp_server.py` | 0 matches | None of those literal strings appear in the server source. |
| `@(mcp|server|app)\.tool|def [a-zA-Z_]+\(` | **0 matches** | ⚠️ This is implausible — the direct file read shows ~20 `@mcp.tool()` decorators and many `def` lines. The grep was mis-scoped or the pattern/search backend failed. |
| `error|fail|exception|not_found|handle_` scoped to `tests/test_mcp_server.py` | **0 matches** | ⚠️ Also implausible — the test file contains `"error"` JSON keys and `_returns_error` test names. Same backend problem. |

**Takeaway:** two of the five pattern searches produced false negatives. Do not treat "0 matches" as evidence of absence for `reasons/mcp_server.py`. The reliable evidence is the direct file read.

## What actually exists instead

`reasons/mcp_server.py` (lines ~55–500, 600 total) defines twenty-odd `@mcp.tool()` functions — `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `compact`, `propose_update`, `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `list_proposals`, `show_proposal`, `accept_proposal`. Every one is an **action verb**; none is an error noun.

Errors are handled by a repeated idiom:

```python
# e.g. show, explain, retract, assert_belief, what_if, trace, show_proposal
try:
    return json.dumps(api.show_node(node_id, db_path=_get_db()), indent=2)
except KeyError:
    return json.dumps({"error": f"Node '{node_id}' not found"})
```

```python
# e.g. add, add_justification, nogood, propose_*
try:
    ...
except (ValueError, KeyError) as e:
    return json.dumps({"error": str(e)})
```

So "the error action" is really **the JSON key `"error"` inside a returned string** — the tool never raises; it returns a dict-shaped error. That is the API contract tests assert against.

## False positives worth naming

- `reasons/llm.py:157` — `def _get_langfuse_handler():` matched on `handle`, but it is a Langfuse telemetry handler, not an error action.
- `reasons/embeddings.py:205` — `def dimension_error(...) -> EmbeddingError` is a constructor helper for embedding validation.
- `reasons/embeddings.py:254` — `def fidelity_error_message(check: dict) -> str` formats an embedding fidelity failure message.

None of these live in the MCP surface or act as a "tool."

## Closest semantic analogues inside the MCP surface

- **`failure_mode` parameter** on `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood` (e.g. "outdated", "incorrect") — the only thing named like an "error" in a tool signature. It labels *why* a belief is being changed, not an error branch.
- **`what_if(action=...)`** accepts only `"retract"`, `"assert"`, or `"supersede"` — no `"error"`.

## What's missing

- Lines **501–600** of `reasons/mcp_server.py` were not returned. Tests reference `mcp_server.status()`, `list_gated()`, `export_markdown()`, `topics()` (see `tests/test_mcp_server.py` around lines 220–270), so more tools exist there. The `search_error_like_function_definitions` pattern still found none matching `error|fail|exception|not_found|handle` in that file, so an "error tool" hidden in the tail is unlikely but not strictly excluded.
- Two pattern searches clearly misfired (`@mcp.tool` and `error` in tests both returned 0 despite obvious matches). Re-run the grep directly against the file with an anchored tool (`grep -nE "def .*(error|fail|exception|not_found|handle)" reasons/mcp_server.py`) to be certain.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read lines 500–600 to confirm whether `status`, `list_gated`, `export_markdown`, and `topics` follow the same `{"error": ...}` convention or raise instead.
- [function] `reasons/mcp_server.py:what_if` — The only multi-action tool; confirm `action="error"` is not handled in an `else` branch.
- [file] `tests/test_mcp_server.py` — The test names (`test_*_returns_error`, `test_*_not_found`) are the de-facto spec of the error channel; grep them to enumerate which tools are guarded.
- [general] `error-json-contract` — Verify whether MCP clients (Claude Code) treat a `{"error": ...}` return as success or failure, since no exception propagates.
- [function] `reasons/embeddings.py:dimension_error` — Compare the "real error object" pattern used in embeddings with the JSON-string pattern used in the MCP server.

## Beliefs

- `no-error-tool-in-mcp-server` — No `@mcp.tool()` function in `reasons/mcp_server.py` is named with `error`, `fail`, `exception`, `not_found`, or `handle`; all tool names are action verbs.
- `mcp-tools-return-error-json-key` — Guarded tools return `json.dumps({"error": ...})` and never raise; the JSON key `"error"` is the MCP error channel.
- `keyerror-maps-to-node-not-found` — `show`, `explain`, `retract`, `assert_belief`, `what_if`, `trace`, and `show_proposal` catch `KeyError` and return `{"error": "Node '<id>' not found"}`.
- `search-list-compact-are-unguarded` — `search`, `list_beliefs`, `list_proposals`, and `compact` do not wrap their `api` calls in `try/except`, so exceptions propagate.
- `proposal-tools-accept-failure-mode` — `propose_retract`, `propose_supersede`, `propose_add`, and `propose_nogood` accept a `failure_mode` string, the closest thing to an "error" concept in a tool signature.
