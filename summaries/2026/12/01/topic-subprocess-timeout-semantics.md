---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Ensure `subprocess.TimeoutExpired` behavior remains stable for both CLI and API timeout paths.

## Timeout stability: CLI vs API paths

The code appears to treat `subprocess.TimeoutExpired` as the **single timeout exception contract** for LLM operations, regardless of whether the timeout came from an HTTP/API call or from a subprocess invocation.

### 1. The API path normalizes timeouts to `subprocess.TimeoutExpired`

`reasons/llm.py:243` explicitly raises:

```python
raise subprocess.TimeoutExpired(model, timeout) from exc
```

This is the key compatibility point. Instead of letting a provider-specific timeout exception escape, the API timeout path converts the underlying exception (`exc`) into `subprocess.TimeoutExpired(model, timeout)`.

`reasons/llm.py:284` documents the same contract:

```text
Raises subprocess.TimeoutExpired on timeout.
```

So callers can catch one exception type for both API-backed and subprocess-backed LLM calls.

### 2. The subprocess/CLI path gets `TimeoutExpired` natively from `subprocess.run`

`reasons/llm.py:302` invokes:

```python
result = subprocess.run(
```

Since this is a stdlib subprocess call, if a timeout is passed to `subprocess.run`, Python raises `subprocess.TimeoutExpired` directly. That means the CLI/provider subprocess path and the API path converge on the same exception type.

### 3. Domain callers catch `subprocess.TimeoutExpired`

The exception is handled in several domain-level workflows:

- `reasons/ask.py:454`
- `reasons/ask.py:507`
- `reasons/ask.py:555`
- `reasons/check_stale.py:247`
- `reasons/check_stale.py:288`

These `except subprocess.TimeoutExpired:` handlers indicate that timeout failures are expected and handled inside the ask/check-stale flows rather than escaping as raw tracebacks.

The observations do not include the handler bodies, so the exact fallback behavior is not visible here. But the presence of multiple catch sites confirms the intended contract: timeouts from either LLM path should be catchable as `subprocess.TimeoutExpired`.

### 4. The CLI boundary also catches `subprocess.TimeoutExpired`

`reasons/cli.py:1584` contains:

```python
except subprocess.TimeoutExpired:
```

This is the CLI-level safety net. In the `cmd_classify_defeaters` function shown in `reasons/cli.py`, the CLI accepts `args.timeout` and forwards it into the API:

```python
result = api.classify_defeat_reason_types(
    ...
    timeout=args.timeout,
    ...
)
```

So the timeout value flows from CLI argument → API call → LLM layer. If either the API path raises the normalized `subprocess.TimeoutExpired` from `reasons/llm.py:243`, or the subprocess path raises it natively from `reasons/llm.py:302`, the CLI can catch it at `reasons/cli.py:1584` and report it cleanly.

### 5. Tests pin the exception contract

`tests/test_llm.py:260` asserts:

```python
with pytest.raises(subprocess.TimeoutExpired):
```

and `tests/test_ask.py` contains several timeout simulations:

- `tests/test_ask.py:198`
- `tests/test_ask.py:219`
- `tests/test_ask.py:236`
- `tests/test_ask.py:298`
- `tests/test_ask.py:330`
- `tests/test_ask.py:457`

These tests are regression guards. If someone changes the API timeout path to raise `TimeoutError`, `requests.Timeout`, or another provider-specific exception, `tests/test_llm.py:260` should fail. If ask-timeout handling changes, the `tests/test_ask.py` cases should catch it.

### What “remains stable” means here

For this behavior to remain stable:

1. The API timeout path must continue to raise `subprocess.TimeoutExpired` at `reasons/llm.py:243`.
2. The subprocess path at `reasons/llm.py:302` must continue using a timeout in a way that lets stdlib raise `subprocess.TimeoutExpired`.
3. Intermediate API functions must not swallow the exception or convert it into a different exception type.
4. CLI boundaries such as `reasons/cli.py:1584` must continue catching `subprocess.TimeoutExpired` before broader exception handlers.
5. Tests in `tests/test_llm.py` and `tests/test_ask.py` must continue exercising both simulated API timeout conversion and subprocess timeout propagation.

### What is missing from the observations

- The exact body of `reasons/cli.py:1584` is not shown, so the user-facing message/exit behavior is not visible.
- The bodies of the `reasons/ask.py` and `reasons/check_stale.py` timeout handlers are not shown.
- The API snippet does not include `api.classify_defeat_reason_types`, so it is not possible to confirm exactly how `timeout=args.timeout` is passed through the API layer.
- The searches for CLI/API timeout references returned empty results, which appears inconsistent with the visible `args.timeout` and `timeout=args.timeout` code. That search result should be treated as unreliable.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect lines 220–310 to confirm exactly which path is the API timeout path and which is the subprocess path.
- [function] `reasons/api.py:classify_defeat_reason_types` — Verify how the `timeout` parameter is forwarded and whether it preserves `subprocess.TimeoutExpired`.
- [function] `reasons/cli.py:cmd_classify_defeaters` — Check CLI argument forwarding and the catch behavior around `reasons/cli.py:1584`.
- [file] `reasons/ask.py` — Review handlers at lines 454, 507, and 555 to see how ask-timeout failures are converted into results or fallbacks.
- [file] `reasons/check_stale.py` — Review handlers at lines 247 and 288 alongside the `subprocess.run` calls at lines 208, 226, 238, and 276.

## Beliefs

- `timeout-normalization-raises-subprocess-timeoutexpired` — `reasons/llm.py:243` explicitly raises `subprocess.TimeoutExpired(model, timeout)` from an underlying exception, normalizing API timeout behavior.
- `cli-subprocess-run-provides-native-timeoutexpired` — `reasons/llm.py:302` uses `subprocess.run`, so subprocess timeouts naturally surface as stdlib `subprocess.TimeoutExpired`.
- `timeoutexpired-is-caught-in-ask-and-check-stale` — `reasons/ask.py` and `reasons/check_stale.py` contain `except subprocess.TimeoutExpired` handlers for timeout-producing workflows.
- `cli-catches-timeoutexpired-at-boundary` — `reasons/cli.py:1584` catches `subprocess.TimeoutExpired` at the CLI boundary.
- `tests-pin-timeoutexpired-contract` — `tests/test_llm.py:260` and multiple `tests/test_ask.py` cases assert or simulate `subprocess.TimeoutExpired`, guarding the exception contract.
