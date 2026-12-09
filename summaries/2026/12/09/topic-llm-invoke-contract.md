---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: How `invoke_model` handles model selection, timeout, retries, and provider exceptions.

## How `invoke_model` handles model selection, timeout, retries, and provider exceptions

### Summary

`invoke_model` is defined at `reasons/llm.py:275` as:

```python
def invoke_model(prompt: str, model: str = "claude", timeout: int = 300) -> str:
```

The provided observations show that model selection is string-based and splits into two main paths:

1. **CLI-backed models** resolved by `resolve_model_cmd` and executed with `subprocess.run`.
2. **API-backed models** with `api:` or `vertex:` prefixes dispatched to `_invoke_api`.

The `timeout` value is threaded through to either `subprocess.run(..., timeout=timeout)` or `_invoke_api(prompt, model, timeout)`.

**Retries are not visible in the provided observations.** The actual body of `invoke_model` starts at line 275, but only lines 0–200 of `reasons/llm.py` were returned. The full retry/provider-exception behavior cannot be confirmed from the source snippet alone. The tests also assert single calls in the tested paths, but not necessarily all error paths.

---

### Model selection

`invoke_model` accepts `model="claude"` by default.

The observed tests in `tests/test_llm.py` show two dispatch paths:

- `api:<model>` and `vertex:<model>` are routed to `_invoke_api(...)`.
  - `TestInvokeModelApiDispatch.test_api_prefix_dispatches` verifies:
    ```python
    invoke_model("hello", model="api:claude-sonnet-4-20250514")
    ```
    calls `_invoke_api("hello", "api:claude-sonnet-4-20250514", 300)`.
  - `TestInvokeModelApiDispatch.test_vertex_prefix_dispatches` verifies:
    ```python
    invoke_model("hello", model="vertex:claude-sonnet-4-20250514", timeout=60)
    ```
    calls `_invoke_api("hello", "vertex:claude-sonnet-4-20250514", 60)`.

- CLI-backed models still use the subprocess path.
  - `TestInvokeModelApiDispatch.test_claude_still_uses_subprocess` confirms `model="claude"` continues to use the CLI path.

CLI model resolution is implemented by `resolve_model_cmd` in `reasons/llm.py`:

- Named models use `MODEL_COMMANDS`:
  - `claude` → `["claude", "-p", "--output-format", "json"]`
  - `gemini` → `["gemini", "--skip-trust", "-o", "json", "-p", ""]`
- Prefix-based models:
  - `claude:<model>` → Claude CLI with `--model <model>`
  - `gemini:<model>` → Gemini CLI with `-m <model>`
  - `ollama:<model>` → `["ollama", "run", "<model>"]`
- `openai:<model>` raises:
  ```python
  ValueError(f"OpenAI models use the API directly: {model}")
  ```
- Unknown models raise:
  ```python
  ValueError(f"Unknown model: {model}. Available: ...")
  ```
- `api:<model>` and `vertex:<model>` are explicitly not handled by `resolve_model_cmd`; tests assert they raise `ValueError` if passed there.

After resolving a CLI command, `invoke_model` checks whether the binary exists. `TestInvokeModel.test_missing_binary_raises` shows that a missing binary raises:

```python
FileNotFoundError("not found in PATH")
```

The subprocess path also strips the `CLAUDECODE` environment variable before execution, as verified by `test_strips_claudecode_env`.

---

### Timeout handling

The default timeout is `300` seconds via the `invoke_model` signature.

Observed timeout propagation:

- **CLI path:** `timeout` is passed directly to `subprocess.run(..., timeout=timeout)`.
  - `TestInvokeModel.test_invokes_subprocess` asserts:
    ```python
    args[1]["timeout"] == 60
    ```
    when calling `invoke_model("hello", model="claude", timeout=60)`.

- **API path:** `timeout` is passed to `_invoke_api(prompt, model, timeout)`.
  - Tests assert `_invoke_api(..., 300)` for the default and `_invoke_api(..., 60)` for an explicit timeout.
  - `TestInvokeApi.test_api_invokes_chat_anthropic` shows that inside `_invoke_api`, the timeout is passed to `ChatAnthropic` as a float:
    ```python
    ChatAnthropic(model="claude-sonnet-4-20250514", timeout=120.0)
    ```

So `invoke_model` itself does not appear to transform or clamp the timeout; it simply forwards it to the selected backend.

---

### Retries

**No retry logic is visible in the provided observations.**

Evidence:

- The search result for `retry|timeout|Timeout|Provider|provider|Exception|except` returned no matches, although that search result appears unreliable because visible source text contains `timeout`.
- `TestInvokeModel.test_invokes_subprocess` asserts:
  ```python
  mock_run.assert_called_once()
  ```
  for the successful CLI path.
- API dispatch tests assert `_invoke_api` is called once.

Those tests only prove there is no retry in those specific success-path scenarios. They do not prove there is no retry inside `_invoke_api` or inside an error path of `invoke_model`.

The full `invoke_model` implementation is not shown: it begins at `reasons/llm.py:275`, but `read_reasons_llm` only returned lines 0–200. Therefore the definitive retry behavior requires reading the remainder of `reasons/llm.py`.

---

### Provider and process exceptions

Observed CLI exception behavior:

- Missing executable:
  - `TestInvokeModel.test_missing_binary_raises` expects `FileNotFoundError` matching `"not found in PATH"`.
- Non-zero CLI exit:
  - `TestInvokeModel.test_nonzero_exit_raises` expects:
    ```python
    RuntimeError("claude failed")
    ```
    with the test matching `"claude failed"`.
- JSON parsing:
  - `_parse_cli_json` catches `json.JSONDecodeError` and `ValueError` and falls back to returning the raw output:
    ```python
    except (json.JSONDecodeError, ValueError):
        return output
    ```
  - This is output parsing fallback, not provider-exception handling.
- Timeout exception:
  - The code passes `timeout` to `subprocess.run`. Python’s `subprocess.run` raises `subprocess.TimeoutExpired` when the timeout expires, but the provided observations do not show whether `invoke_model` catches or wraps it.

Observed API/provider behavior:

- `reasons/llm.py` defines optional imports for:
  - `ChatAnthropic`
  - `ChatAnthropicVertex`
  - `LangfuseCallbackHandler`
  - `openai`
- Those imports are guarded with `_HAS_*` flags.
- `_invoke_api` behavior is only partially visible through tests. For example, `TestInvokeApi.test_api_invokes_chat_anthropic` mocks `ChatAnthropic` and asserts:
  - `ChatAnthropic(model=..., timeout=120.0)` is constructed.
  - `mock_model.invoke("hello", config={})` is called.

There is **no observed `try/except` around provider invocation**, and no observed wrapping of LangChain, Anthropic, Vertex, or network exceptions. Based on the available evidence, provider exceptions likely propagate, but this cannot be stated definitively without reading the body of `_invoke_api`.

---

### What is missing

To fully answer retries and provider exceptions, the following are needed:

- `reasons/llm.py` lines ~200–327, which contain the rest of the module, including the body of `invoke_model` and likely `_invoke_api`.
- `tests/test_llm.py` lines beyond the first 200 returned, especially the remaining `TestInvokeApi` tests.
- Any tests around:
  - `subprocess.TimeoutExpired`
  - provider-side exceptions
  - missing optional dependencies
  - API retry or fallback behavior

The current observations are enough to explain model selection and timeout forwarding, but not enough to conclusively describe retry policy or API provider exception handling.

---

## Topics to Explore

- [file] `reasons/llm.py` — Read lines 200–327 to see the full `invoke_model` and `_invoke_api` bodies, including timeout and exception behavior.
- [function] `reasons/llm.py:_invoke_api` — Determines how API and Vertex providers are constructed, how Langfuse is configured, and whether provider exceptions are caught or propagated.
- [file] `tests/test_llm.py` — Inspect the remaining tests for API failures, missing dependencies, timeout behavior, and any retry expectations.
- [general] `provider-exception-policy` — Clarify whether LangChain, Anthropic, Vertex, and subprocess failures are surfaced directly or wrapped by this module.
- [function] `reasons/llm.py:resolve_model_cmd` — Review the exact model-string routing contract, including which prefixes are rejected and why.

---

## Beliefs

- `invoke-model-default-timeout-is-300` — `invoke_model` defaults to `model="claude"` and `timeout=300` at `reasons/llm.py:275`.
- `invoke-model-dispatches-api-prefixes-to-invoke-api` — `api:<model>` and `vertex:<model>` are routed to `_invoke_api(prompt, model, timeout)` rather than `resolve_model_cmd`.
- `invoke-model-passes-timeout-to-subprocess-run` — CLI invocation supplies the timeout to `subprocess.run(..., timeout=timeout)`; tests assert a 60-second call.
- `invoke-model-raises-on-missing-cli-binary` — Missing CLI binaries raise `FileNotFoundError`, and non-zero CLI exits raise `RuntimeError` in the tested CLI path.
- `no-retry-logic-observed` — The provided observations show no retry loop or provider-exception handler around `invoke_model`; tests assert single `subprocess.run` and `_invoke_api` calls in the tested paths.
