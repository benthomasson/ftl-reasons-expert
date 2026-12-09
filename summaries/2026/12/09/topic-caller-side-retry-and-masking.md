---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Trace call sites of `invoke_model()` and `McpBridge` to determine whether higher-level code retries or masks failures.

Short answer: from the observed code, neither `invoke_model()` nor `McpBridge` retries internally. `invoke_model()` generally propagates failures as exceptions, except that its CLI JSON parser masks JSON parse failures by returning raw output. The listed `invoke_model()` call sites do not retry on the call line; they either `return` the result or assign it. However, the observations do not include the enclosing function bodies or the production MCP dispatch code, so higher-level retry/fallback behavior cannot be fully ruled out.

Also note: `list_invoke_model_occurrences` reports `total_count: 40`, but the provided `matches` array contains 30 entries. There are 10 unlisted `invoke_model(` occurrences, so the call-site trace is incomplete.

## `invoke_model()` definition and failure semantics

Definition: `reasons/llm.py:275`

- `invoke_model()` does not contain a retry loop. It dispatches to API-backed models or CLI-backed models and raises on failure.
- CLI failures:
  - Missing binary raises `FileNotFoundError`.
  - Non-zero CLI exit raises `RuntimeError`.
  - Subprocess timeout raises `subprocess.TimeoutExpired`.
- API-backed paths in `_invoke_api()` normalize provider exceptions:
  - timeout-like exceptions become `subprocess.TimeoutExpired`
  - other exceptions become `RuntimeError`
- `_parse_cli_json()` intentionally masks JSON parse failures: if parsing fails or parsed output is not a dict, it returns raw CLI output instead of raising.
- The `finally` block only records elapsed time; it does not suppress exceptions.
- `reasons_lib/llm.py` is only a re-export (`from reasons.llm import *`) and adds no retry or masking behavior.

## Listed production `invoke_model()` call sites

The listed production call sites fall into two patterns:

| Pattern | Sites |
|---|---|
| Direct return | `reasons/ask.py:178`, `reasons/ask.py:328`, `reasons/ask.py:336`, `reasons/report_belief.py:176`, `reasons/report_gated.py:158`, `reasons/build_wiki.py:342` |
| Assignment then later use | `reasons/ask.py:453`, `reasons/ask.py:506`, `reasons/ask.py:554`, `reasons/contradictions.py:171`, `reasons/contradictions.py:247`, `reasons/propose_update.py:323`, `reasons/repair.py:177`, `reasons/repair.py:199`, `reasons/repair.py:256`, `reasons/repair.py:266`, `reasons/repair_premises.py:118`, `reasons/review.py:125`, `reasons/review.py:263`, `reasons/review_justifications.py:104`, `reasons/review_premises.py:124`, `reasons/verify.py:136`, `reasons/api.py:4838`, `reasons/cli.py:1758`, `reasons/pg.py:1142` |

Tests call `invoke_model()` directly at `tests/test_llm.py:64`, `:71`, `:84`, and `:90`.

At the observed call lines:

- No retry loop appears.
- No `try/except` appears on the same line.
- `return invoke_model(...)` sites pass failures outward unless the enclosing function catches them.
- Assignment sites store the result and then use it; any retry or fallback would have to be in surrounding code not shown in the observations.
- `reasons/ask.py:328` and `:336` apply `.strip()` only after `invoke_model()` succeeds.
- `reasons/api.py:4838` and `reasons/pg.py:1142` call `invoke_model(prompt, model=model)` without an explicit timeout, relying on the default `300` seconds.

So: the call sites themselves do not retry or mask. Whether the enclosing functions mask is undetermined from the provided data.

## `McpBridge` definition and behavior

Definition: `reasons/mcp_client.py:29`

Occurrences:

- Imported and constructed in CLI: `reasons/cli.py:1556`, `reasons/cli.py:1558`
- Mentioned only in a docstring in `reasons/ask.py:399`
- Replaced by a test substitute at `tests/test_ask_mcp.py:22`
- Re-exported by `reasons_lib/mcp_client.py`, which only does `from reasons.mcp_client import *`

`McpBridge` does not retry:

- `connect()` starts a background thread and waits up to 30 seconds for readiness. If not ready, it raises `TimeoutError`. If `_error` was set, it re-raises that error.
- `_session_lifecycle()` catches startup/session exceptions into `_error` and sets `_ready`, allowing `connect()` to surface startup failures.
- `call_tool()` schedules the async tool call and calls `future.result(timeout=60)`. It does not catch or retry. Tool failures and timeouts propagate to the caller.
- `__enter__` calls `connect()` and `__exit__` calls `close()`; `__exit__` returns `None`, so it does not suppress exceptions from the `with` block.
- Potential nuance: exceptions after `connect()` has already returned are stored in `_error` but are not automatically re-raised by `connect()`.

The missing piece is the actual production MCP dispatch logic. `reasons/ask.py:399` only shows a docstring reference to `mcp_servers`; the observations do not show where `call_tool()` is invoked or whether that caller catches/retries MCP failures. Likewise, `reasons/cli.py:1556-1558` shows construction, but not whether the CLI connects with a `with` block, catches exceptions, retries, or silently skips failed MCP servers.

## Overall determination

- `invoke_model()` itself does not retry. It raises on most modeled failure paths, but `_parse_cli_json()` masks JSON parsing failures by returning raw output.
- The listed `invoke_model()` call sites do not retry or mask on the call line. They are direct returns or assignments.
- `McpBridge` itself does not retry. Startup failures are raised through `connect()`, and tool-call failures propagate through `future.result(timeout=60)`.
- Higher-level retry/masking cannot be conclusively determined because the enclosing function bodies and production MCP `call_tool()` call sites are not included.
- The `invoke_model()` occurrence list is incomplete: `total_count: 40` versus 30 listed matches.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect around lines 1556-1558 to see whether `McpBridge` construction/connection is wrapped in retry or exception handling.
- [file] `reasons/ask.py` — Find the production MCP dispatch path using `mcp_servers` and `call_tool`, including any fallback or failure-masking behavior.
- [general] `invoke-model-call-site-bodies` — Read the enclosing functions around each listed `invoke_model()` call to check for `try/except`, retry loops, or default returns.
- [file] `reasons/llm.py` — Verify `_parse_cli_json()` masking behavior and `_invoke_api()` exception normalization in context.
- [general] `retry-decorators` — Search the repository for retry/backoff decorators or helper utilities applied to LLM or MCP calls.

## Beliefs

- `invoke-model-raises-on-cli-failures` — `invoke_model` raises `FileNotFoundError` for missing CLI binaries and `RuntimeError` for non-zero CLI exits; subprocess timeouts raise `subprocess.TimeoutExpired`.
- `invoke-model-masks-json-parse-errors` — `_parse_cli_json` returns raw CLI output when JSON decoding fails or parsed data is not a dict.
- `mcpbridge-connect-raises-startup-errors` — `McpBridge.connect` raises `TimeoutError` after 30 seconds or re-raises an error captured before readiness.
- `mcpbridge-call-tool-has-no-retry` — `McpBridge.call_tool` calls `future.result(timeout=60)` without catching or retrying, so tool failures propagate.
- `invoke-model-call-lines-are-direct` — The listed production `invoke_model` call sites return or assign the result directly, with no visible retry/except on the call line.
