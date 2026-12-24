---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Clarify whether LangChain, Anthropic, Vertex, and subprocess failures are surfaced directly or wrapped by this module.

# Error Surfacing in `reasons/llm.py`: Wrapped, Not Raw

**Short answer:** this module does *not* surface provider failures directly. It normalizes everything into a small, backend-agnostic exception set — `subprocess.TimeoutExpired`, `RuntimeError`, `FileNotFoundError`, `ImportError`, and `ValueError` — so callers can handle CLI-subprocess and API-provider calls identically. Raw exceptions from LangChain, `langchain_anthropic`, or `langchain_google_vertexai` never escape `invoke_model` / `_invoke_api`.

(Note: `reasons_lib/llm.py` is a one-line re-export shim — `from reasons.llm import *` — so all behavior lives in `reasons/llm.py`.)

## The exception contract

| Failure mode | Raised type | Evidence |
|---|---|---|
| CLI binary not on PATH | `FileNotFoundError` ("not found in PATH") | `shutil.which` pre-check; `test_missing_binary_raises` |
| CLI exits nonzero | `RuntimeError` ("<model> failed") | `test_nonzero_exit_raises` (matches "claude failed", mock carries stderr) |
| CLI timeout | `subprocess.TimeoutExpired` — **native, unwrapped** | `reasons/llm.py:308` `subprocess.run`; docstring at line 290: "Raises subprocess.TimeoutExpired on timeout." |
| Unknown CLI model name | `ValueError` ("Unknown model") | `resolve_model_cmd`; `test_resolve_unknown_raises` |
| API/Vertex timeout | `subprocess.TimeoutExpired` — **wrapped** | `reasons/llm.py:243`: `raise subprocess.TimeoutExpired(model, timeout) from exc`; `test_timeout_reraises_as_timeout_expired` |
| API/Vertex other error | `RuntimeError` ("<model> failed") | `test_api_error_reraises_as_runtime_error` |
| Missing `langchain-anthropic` / `langchain-google-vertexai` | `ImportError` naming the package | `test_api_missing_dep_raises`, `test_vertex_missing_dep_raises` |
| `vertex:` without `GOOGLE_CLOUD_PROJECT` | `RuntimeError` (config pre-flight) | `test_vertex_missing_project_raises` |
| Unrecognized API prefix | `ValueError` ("Unknown API prefix") | `test_unknown_prefix_raises` (`openai:gpt-4`) |

## Breakdown by category

### 1. LangChain / Anthropic / Vertex imports — deferred, never fatal at import time
The top of `reasons/llm.py` wraps every optional import (`ChatAnthropic`, `ChatAnthropicVertex`, `LangfuseCallbackHandler`, `openai`) in `try/except ImportError`, setting `_HAS_LANGCHAIN_ANTHROPIC`, `_HAS_LANGCHAIN_VERTEX`, `_HAS_LANGFUSE`, `_HAS_OPENAI`. Importing the module always succeeds; the `ImportError` surfaces only at call time inside `_invoke_api`, with a message naming the missing distribution. This is a deliberate soft-dependency pattern.

### 2. Subprocess (CLI) path — timeouts native, everything else wrapped
- **Timeout** is the one failure surfaced *directly*: `subprocess.run` (line 308) raises `subprocess.TimeoutExpired` natively and it propagates unchanged. This is fine because it *defines* the canonical type the module standardizes on.
- **Nonzero exit** is wrapped into `RuntimeError` ("claude failed" per the test match). Since `subprocess.run` is called without `check=True`, this wrapping is the only thing turning exit codes into exceptions at all.
- **Missing binary** is pre-flighted via `shutil.which` → `FileNotFoundError` with a custom "not found in PATH" message.

### 3. API path (`api:` / `vertex:`) — fully wrapped
Runtime failures from `.invoke()` on `ChatAnthropic` / `ChatAnthropicVertex` are caught and re-raised:
- **Timeout-like** → `subprocess.TimeoutExpired`, original exception chained via `from exc` (line 243). Note the test feeds a *generic* `Exception("Request timed out timeout")` and expects `TimeoutExpired` — so detection is presumably **message-based string matching**, not exception typing. That's a fragile heuristic worth verifying in the source.
- **Everything else** → `RuntimeError` matching "`api:claude-sonnet-4-20250514 failed`" (the full prefixed model string is used in the message).
- **Missing config** → `RuntimeError` for unset `GOOGLE_CLOUD_PROJECT`, raised before any network call.

### 4. Why the wrapping matters
The uniform timeout type is load-bearing across the codebase: `reasons/ask.py` (lines 469, 522, 574), `reasons/cli.py` (line 1762), and `reasons/check_stale.py` (lines 444, 519, 551) all catch `subprocess.TimeoutExpired` and nothing else for timeouts. Without the wrap at `reasons/llm.py:243`, those handlers would silently miss API-path timeouts.

## Gaps in the observations

- Only lines 1–120 of 333 of `reasons/llm.py` were read. The bodies of `invoke_model` and `_invoke_api` — including the except-matching logic behind line 243 — are **inferred** from grep hits plus tests, not seen directly.
- `tests/test_classify_defeaters.py:54` patches `subprocess.run` with `side_effect=Exception("timeout")` — a *generic* exception, not `TimeoutExpired`. Without the assertion body, we can't tell whether `invoke_model` also wraps CLI-path exceptions or whether the caller handles generic exceptions.
- Only lines 1–300 of 470 of `tests/test_llm.py` were returned; `_parse_cli_json` is imported by the tests, so malformed-JSON-from-a-successful-run is a failure mode we can't confirm.
- The `find_provider_references` search returned 0 matches despite `reasons/llm.py` visibly containing `langchain_anthropic` / `ChatAnthropicVertex` — a search-tool artifact; the direct file reads are authoritative.
- Whether failed calls still record token/cost data via `_record_cost` is unknown.

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — Contains the actual wrapping logic (the `except` around `.invoke()`, timeout detection, `from exc` chaining) in the unread lines ~130–260; confirm whether timeouts are detected by message string-matching and what happens to the Langfuse callback on failure.
- [function] `reasons/llm.py:invoke_model` — The dispatch layer between CLI and API paths; verify the nonzero-exit `RuntimeError` construction, whether CLI-path exceptions are also wrapped (line 243's enclosing function), and whether `_record_cost` runs on failed calls.
- [file] `reasons/ask.py` — Downstream consumer catching `subprocess.TimeoutExpired` at lines 469, 522, 574; the clearest example of how the module's uniform contract is relied upon in practice.
- [function] `reasons/llm.py:_parse_cli_json` — Behavior when a successful CLI run emits malformed JSON; tests in `tests/test_llm.py` lines 300–470 likely cover this unread failure mode.
- [general] `optional-dependency-gating` — The `_HAS_*` flag pattern for langchain-anthropic, langchain-google-vertexai, langfuse, and openai; evaluate whether deferring `ImportError` to call time is the right failure-time trade-off for your callers.

## Beliefs

- `llm-module-defers-optional-import-failures` — `reasons/llm.py` absorbs ImportErrors for langchain-anthropic, langchain-google-vertexai, langfuse, and openai at import time via `_HAS_*` flags; the ImportError surfaces only when an `api:` or `vertex:` model is actually invoked.
- `invoke-api-wraps-timeouts-as-timeoutexpired` — `_invoke_api` re-raises provider exceptions that look like timeouts as `subprocess.TimeoutExpired`, chaining the original via `from exc` (`reasons/llm.py:243`).
- `invoke-api-wraps-provider-errors-as-runtimeerror` — Non-timeout failures from `ChatAnthropic`/`ChatAnthropicVertex` `.invoke()` surface as `RuntimeError` matching "`<model> failed`", never as raw provider exception types.
- `invoke-model-normalizes-timeouts-across-backends` — Both the CLI path (native from `subprocess.run`) and the API path (wrapped at line 243) surface timeouts as `subprocess.TimeoutExpired`, the only timeout type downstream callers in `reasons/ask.py`, `reasons/cli.py`, and `reasons/check_stale.py` catch.
- `vertex-invocation-requires-google-cloud-project` — Calling a `vertex:` model with `GOOGLE_CLOUD_PROJECT` unset raises `RuntimeError` before any network request is made.
