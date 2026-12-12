---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: TestInvokeApi in tests/test_llm.py

# `TestInvokeApi` — Behavioral Contract Tests for `_invoke_api`

## Purpose

`TestInvokeApi` is a `pytest` test class that locks down the dispatch and error-handling behavior of `reasons.llm._invoke_api`, the internal function that routes a prompt to a LangChain chat model when the model string uses an `api:` or `vertex:` prefix. (CLI-backed models like `claude`, `gemini`, and `ollama` are handled elsewhere in `invoke_model`.)

The class exists to verify that:

- `api:<model>` constructs `ChatAnthropic` with the right kwargs and forwards the prompt through `model.invoke(...)`.
- `vertex:<model>` constructs `ChatAnthropicVertex` with `model_name`, `project`, `location`, and `request_timeout`, including a default region fallback.
- Missing optional dependencies, missing GCP configuration, and bad prefixes produce specific, documented exceptions (so callers can distinguish them).
- Timeouts and generic backend failures are **re-raised into the same exception types** the subprocess-based path already uses (`subprocess.TimeoutExpired` and `RuntimeError`), so the caller doesn't have to branch on whether `api:`/`vertex:` or a CLI model was used.

It is a "characterization test" class: it doesn't test LangChain itself, it pins the seam between `reasons.llm` and its LangChain adapters.

## Contract

**Preconditions the class asserts the implementation honors** (in dispatch order, inferred from which patches each test needs):

1. The `api:` vs `vertex:` prefix is checked first (or at least before dep/langfuse checks) — `test_unknown_prefix_raises` patches nothing and expects `ValueError`.
2. `_HAS_LANGCHAIN_ANTHROPIC` / `_HAS_LANGCHAIN_VERTEX` are checked next — the "missing dep" tests do **not** patch `_langfuse_checked`, so the `ImportError` must fire before Langfuse resolution.
3. For `vertex:`, `GOOGLE_CLOUD_PROJECT` is checked next — `test_vertex_missing_project_raises` also skips the Langfuse patches.
4. Only after those gates does `_get_langfuse_handler()` run; the success tests patch `_langfuse_checked=True` and `_langfuse_handler=None` to short-circuit it.

**Postconditions verified per successful call:**

- `ChatAnthropic` is constructed with `model=<model-without-prefix>` and `timeout=<float>`. Note the test expects `timeout=120.0`, not `120` — the implementation must coerce to float.
- `ChatAnthropicVertex` is constructed with `model_name=...`, `project=...`, `location=...`, and `request_timeout=<float>` (again `60.0`, not `60`). Note the exact kwarg name difference: `request_timeout` (not `timeout`) for Vertex.
- `model.invoke(prompt, config=...)` is called **once**, with the original prompt string unchanged.
- The return value is `response.content` (the test sets `mock_response.content = "test response"` and asserts `result == "test response"`).

**Invariants:**

- Vertex default region is `us-east5` when `GOOGLE_CLOUD_REGION` is unset.
- `config` defaults to `{}` when no Langfuse handler exists (verified by `mock_model.invoke.assert_called_once_with("hello", config={})`).
- When a Langfuse handler is present, `config == {"callbacks": [handler]}` (covered in the adjacent `TestLangfuseHandler.test_langfuse_callback_passed_to_invoke`).

## Parameters (of the exercised seam)

`TestInvokeApi` itself is a plain class — no constructor, no fixtures. The parameters being characterized belong to `_invoke_api`:

- **`prompt: str`** — forwarded verbatim to `model.invoke`. Tests use `"hello"`; nothing in the suite exercises an empty string, but the implementation should treat it as opaque.
- **`model_id: str`** — the full `"prefix:model"` string. Tests cover `"api:claude-sonnet-4-20250514"`, `"vertex:claude-sonnet-4-20250514"`, and negative case `"openai:gpt-4"`. Prefix must be split on the first `:`.
- **`timeout: int | float | None`** — passed through as a float. Tests use `120`, `60`, and (implicitly `None`) in `test_vertex_default_region`. When omitted, `ChatAnthropicVertex` still gets `request_timeout` — the mock accepts any default, so callers should not rely on the absence of a timeout kwarg.

## Return Value

Returns `model.invoke(...).content` — a `str` in the mocked tests. Real callers must accept whatever LangChain's `AIMessage.content` is (string in the LangChain Anthropic adapters for text-only prompts, but could be a list of content blocks in multimodal cases). The test only pins string content.

## Algorithm (as exercised)

For a successful `api:` call (`test_api_invokes_chat_anthropic`):

1. Parse `"api:claude-sonnet-4-20250514"` → prefix `"api"`, model `"claude-sonnet-4-20250514"`.
2. Confirm `_HAS_LANGCHAIN_ANTHROPIC` (patched to `True`).
3. Resolve Langfuse handler (`_get_langfuse_handler` returns `None` due to patches).
4. `ChatAnthropic(model="claude-sonnet-4-20250514", timeout=120.0)` — patched to return `mock_model`.
5. `mock_model.invoke("hello", config={})` → `mock_response`.
6. Return `mock_response.content`.

For a successful `vertex:` call (`test_vertex_invokes_chat_anthropic_vertex`):

1. Parse prefix `"vertex"`, model `"claude-sonnet-4-20250514"`.
2. Confirm `_HAS_LANGCHAIN_VERTEX`.
3. Read `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_REGION` from `os.environ` (both set via `patch.dict`).
4. Resolve Langfuse handler → `None`.
5. `ChatAnthropicVertex(model_name=..., project="my-proj", location="us-west1", request_timeout=60.0)`.
6. `mock_model.invoke("hello", config={})` → return `.content`.

`test_vertex_default_region` covers the fallback path:

- Outer `patch.dict(..., clear=False)` ensures `GOOGLE_CLOUD_PROJECT` is present but **does not** remove `GOOGLE_CLOUD_REGION` — so if the developer's real environment set the region, the test would be contaminated.
- The nested `os_env = dict(**os.environ)` + `pop("GOOGLE_CLOUD_REGION")` + `patch.dict("os.environ", os_env, clear=True)` builds a clean env with the region explicitly absent.
- Asserts the default `location == "us-east5"` after construction.

## Side Effects

The class itself is pure — it uses `unittest.mock.patch` to isolate everything. But the **implementation it tests** has these side effects (which the tests deliberately neutralize):

- Reads `os.environ` for `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_REGION` (Vertex path only).
- May invoke `_get_langfuse_handler()`, which can lazily construct a Langfuse callback handler and call `_get_langfuse_handler()` may have a singleton flag (`_langfuse_checked`) — patched in every success test.
- Performs a network call via `model.invoke(...)` at real runtime; mocked here.
- Does not mutate the global cost tracker (`_record_cost` is a CLI-path concern; API/Vertex paths do not appear to record costs in this suite).

## Error Handling

Each negative test pins a specific exception type + message fragment:

| Condition | Exception | Message fragment | Test |
|---|---|---|---|
| `_HAS_LANGCHAIN_ANTHROPIC` is False | `ImportError` | `"langchain-anthropic"` | `test_api_missing_dep_raises` |
| `_HAS_LANGCHAIN_VERTEX` is False | `ImportError` | `"langchain-google-vertexai"` | `test_vertex_missing_dep_raises` |
| Vertex path, `GOOGLE_CLOUD_PROJECT` unset | `RuntimeError` | `"GOOGLE_CLOUD_PROJECT"` | `test_vertex_missing_project_raises` |
| `invoke` raises an exception whose `str(...)` contains `"timeout"` | `subprocess.TimeoutExpired` | — | `test_timeout_reraises_as_timeout_expired` |
| `invoke` raises any other exception | `RuntimeError` | contains `"api:claude-sonnet-4-20250514 failed"` | `test_api_error_reraises_as_runtime_error` |
| Unknown prefix | `ValueError` | `"Unknown API prefix"` | `test_unknown_prefix_raises` |

**Key assumption not enforced by types:** the timeout classification is **string-based** — the implementation distinguishes timeouts from other errors by inspecting `str(e).lower()` for the word `"timeout"` (this is implied because `test_timeout_reraises_as_timeout_expired` uses a plain `Exception("Request timed out timeout")`). A backend raising `TimeoutError` with a different message, or a non-timeout error whose message contains the word "timeout" incidentally, will be misclassified. That is a fragility the tests do not expose.

## Usage Patterns

- Run via `pytest tests/test_llm.py::TestInvokeApi -v`.
- Because the class relies on `patch.object(llm_module, ...)`, it only works if the imports are exposed as module attributes (`llm_module._HAS_LANGCHAIN_ANTHROPIC`, `llm_module.ChatAnthropic`, etc.). If the implementation switched to a try/except `import` that didn't bind `ChatAnthropic` at all when the dep was missing, the success tests would break with `AttributeError` from `patch.object`.
- No fixtures, no `setup_method`/`teardown_method` — state isolation depends entirely on the `with patch(...)` context managers restoring module attributes. In contrast, `TestLangfuseHandler` uses `setup_method` to reset module state; `TestInvokeApi` deliberately doesn't rely on the module's global flags being pristine, because every test that reaches the invoke path patches `_langfuse_checked=True`.
- Callers of `_invoke_api` in production (via `invoke_model`) can therefore expect `subprocess.TimeoutExpired` and `RuntimeError` from both the CLI path and the API path — the reason all of this exception translation exists.

## Dependencies

- **`pytest`** — for test discovery and `pytest.raises`.
- **`unittest.mock`** — `MagicMock`, `patch`, `patch.dict`, `patch.object`.
- **`subprocess`** — referenced only for `subprocess.TimeoutExpired`.
- **`os`** — for environment manipulation in the Vertex-default-region test.
- **`reasons.llm`** — imported as `llm_module`, providing the attributes under test: `_invoke_api`, `_HAS_LANGCHAIN_ANTHROPIC`, `_HAS_LANGCHAIN_VERTEX`, `ChatAnthropic`, `ChatAnthropicVertex`, `_langfuse_checked`, `_langfuse_handler`.
- **LangChain (indirect)** — `langchain_anthropic.ChatAnthropic` and `langchain_google_vertexai.ChatAnthropicVertex`, always mocked.

---

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — The function under test; confirm the exact kwarg names (`timeout` vs `request_timeout`) and the string-based timeout sniffing that `test_timeout_reraises_as_timeout_expired` implies.
- [function] `reasons/llm.py:invoke_model` — The public entry point that dispatches `api:`/`vertex:` prefixes into `_invoke_api` with `timeout=300` by default (see `TestInvokeModelApiDispatch`), and CLI models into the subprocess path.
- [function] `reasons/llm.py:_get_langfuse_handler` — Why `TestInvokeApi` has to patch `_langfuse_checked`/`_langfuse_handler`, and how the singleton caching interacts with the test suite's isolation strategy.
- [general] `error-normalization-strategy` — How the `api:`/`vertex:` paths map heterogeneous backend exceptions into `subprocess.TimeoutExpired` / `RuntimeError` so callers don't branch on transport.
- [file] `tests/test_llm.py` — Sibling test classes (`TestLangfuseHandler`, `TestInvokeModelApiDispatch`) that fill in the callback-config and default-timeout behaviors not covered by `TestInvokeApi`.

## Beliefs

- `_invoke-api-requires-dep-flag` — `_invoke_api` requires `_HAS_LANGCHAIN_ANTHROPIC` or `_HAS_LANGCHAIN_VERTEX` to be true; otherwise it raises `ImportError` before any other work.
- `_invoke-api-produces-subprocess-timeout-expired` — A backend exception whose message contains `"timeout"` is re-raised as `subprocess.TimeoutExpired`, not as `RuntimeError`.
- `vertex-path-requires-google-cloud-project` — The Vertex branch raises `RuntimeError` mentioning `GOOGLE_CLOUD_PROJECT` when that env var is unset, before constructing `ChatAnthropicVertex`.
- `vertex-default-location-is-us-east5` — Absent `GOOGLE_CLOUD_REGION`, `_invoke_api` passes `location="us-east5"` to `ChatAnthropicVertex`.
- `invoke-api-uses-float-timeouts` — Timeouts are coerced to floats before being passed downstream (`timeout=120.0`, `request_timeout=60.0`).
- `invoke-api-omits-callbacks-key-when-langfuse-absent` — When no Langfuse handler is available, `config={}` is passed to `model.invoke`, not `config={"callbacks": []}`.
- `invoke-api-prefix-check-precedes-langfuse-check` — The unknown-prefix `ValueError` and dependency `ImportError` are raised before `_get_langfuse_handler()` is consulted (inferred from the negative tests not patching Langfuse state).
