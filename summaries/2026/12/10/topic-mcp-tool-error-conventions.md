---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Why most tools return `{"error": ...}` while `compact` lets exceptions escape.

## Why most tools return `{"error": ...}` while `compact` lets exceptions escape

Short answer: **`compact` is not a tool.** It's a plain library function in `reasons/compact.py` that receives an already-constructed `Network` object. The `{"error": ...}` convention lives at the MCP protocol boundary in `reasons/mcp_server.py`, where a Python exception must be turned into a serializable tool result for an LLM client. `compact` sits inside the process, so there is no boundary to serialize across — and almost nothing in it can raise a user-handleable error in the first place.

The three concrete reasons:

### 1. Boundary asymmetry: MCP tools cross a protocol; `compact` does not

`reasons/mcp_server.py` defines tools decorated with `@mcp.tool()` (e.g. `show` ≈ lines 79–90, `explain` ≈ 93–104, `add` ≈ 132–148, `retract` ≈ 151–163, `assert_belief` ≈ 166–177, `what_if` ≈ 180–207). Every one of these is invoked by an out-of-process MCP client (Claude Code via `reasons-mcp`, per `pyproject.toml [project.scripts]`). If such a tool raises, FastMCP converts the exception into a protocol-level error rather than a normal tool result — the agent sees a hard failure, not a recoverable observation. Wrapping `KeyError` into `json.dumps({"error": f"Node '{node_id}' not found"})` keeps the tool's return type a plain `str` and lets the model *read* the failure and try a different ID.

`compact` in `reasons/compact.py` is not decorated with `@mcp.tool()`, is not listed in `[project.scripts]` (only `reasons` and `reasons-mcp` are), and is not imported by `mcp_server.py`. It's called from ordinary Python code that already holds a `Network`. There's no serialization contract, so the Python default — let exceptions propagate to the caller — is correct.

### 2. Failure modes: the API layer raises `KeyError`; `compact` never performs a failing lookup

The tool wrappers catch exactly the exceptions that `reasons.api` raises:

- `show`, `explain`, `retract`, `assert_belief`, `what_if` catch `KeyError` (missing node).
- `add` catches `(ValueError, KeyError)` (bad ID / duplicate / validation).

Those match the tests in `tests/test_mcp_server.py`: `test_show_missing_returns_error`, `test_explain_missing_returns_error`, `test_retract_missing_returns_error`, `test_assert_missing_returns_error`, `test_what_if_missing_returns_error` all assert `"error" in result`.

By contrast, `compact(network, budget, truncate)` only iterates `network.nodes.values()` and `network.nogoods`, sorts, and formats strings. There is no ID lookup, no DB access, and no validation surface. The "error paths" (empty network, over-budget truncation) are already handled by emitting `0 nodes tracked` or `... (N more IN nodes omitted)` lines — that's the expected output, not an exception. So there is literally nothing for a `try/except` to do.

### 3. `search` and `list_beliefs` prove the rule

Note that **not all** MCP tools catch errors. `search` (≈ lines 55–76) and `list_beliefs` (≈ 107–129) call `api.search` / `api.list_nodes` directly with no `try/except`. That's because those API functions don't raise on bad input — they return empty result sets. The `{"error": ...}` pattern is therefore not "the MCP style"; it is a targeted translation of `KeyError`/`ValueError` from `api` at the one layer where a Python exception would otherwise become an opaque protocol failure.

`compact` follows the same logic as `search`: it can't raise, so it doesn't catch. The distinction isn't "tool vs non-tool" for `search`, but for `compact` it *is*.

### Caveats about the observations

- Only the first 200 of 600 lines of `reasons/mcp_server.py` are shown, so later tools (`add_justification`, `remove_justification`, etc.) are not visible — but `tests/test_mcp_server.py::TestAddJustificationTool` suggests they follow the same wrap-and-return-dict pattern.
- `error_return_patterns` (`return \{"error"`) and `compact_usages` (`compact`) both returned `total_count: 0`, which contradicts the visible code (there are at least six `return json.dumps({"error": ...})` sites in the first 200 lines, and `reasons/compact.py` obviously contains `compact`). The grep patterns were likely mis-escaped or scoped to the wrong files — so the search summaries are unreliable, and the direct file dumps should be trusted instead.
- The rest of `reasons/cli.py` (lines 200–4468) isn't shown; the CLI has a *third* error convention — `print(..., file=sys.stderr); sys.exit(1)` (see `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_retract`) — which reinforces the point that error shaping is boundary-specific.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read lines 200–600 to confirm `add_justification`, `remove_justification`, `supersede`, and `main()` follow the same error-dict contract, and see how `main()` boots FastMCP.
- [general] `fastmcp-error-semantics` — Understand exactly how FastMCP turns an uncaught exception into a protocol error vs a tool result, which is the real reason for the `{"error": ...}` convention.
- [file] `tests/test_compact.py` — Note the absence of any error-path tests; every test asserts output content, confirming `compact` has no documented failure modes to serialize.
- [general] `compact-callers` — Re-run the `compact` usage search (it returned 0 matches, which is almost certainly wrong); the caller is the actual boundary that decides whether `compact`'s exceptions need catching.
- [function] `reasons/compact.py:compact` — Trace the truncation logic (`_over_budget`, `_add_line`) to see how "errors" are expressed as inline `... omitted` lines rather than exceptions.

## Beliefs

- `mcp-tools-serialize-keyerror` — MCP tool wrappers in `reasons/mcp_server.py` convert `KeyError` from `api` into `json.dumps({"error": ...})` for missing-node lookups (`show`, `explain`, `retract`, `assert_belief`, `what_if`).
- `compact-is-not-an-mcp-tool` — `compact` in `reasons/compact.py` is a plain function with no `@mcp.tool()` decorator and no entry in `pyproject.toml [project.scripts]`.
- `compact-takes-network-not-db-path` — `compact(network: Network, ...)` operates on an in-memory `Network` and never performs an ID lookup that could raise `KeyError`.
- `search-and-list-beliefs-do-not-catch` — `search` and `list_beliefs` in `reasons/mcp_server.py` call `api.search`/`api.list_nodes` without `try/except` because those APIs don't raise on empty matches.
- `mcp-error-dict-is-tested-contract` — `tests/test_mcp_server.py` explicitly asserts `"error" in result` for missing-node calls to `show`, `explain`, `retract`, `assert_belief`, and `what_if`, locking in the error-dict contract.
