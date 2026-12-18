---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Describes how the optional Langfuse handler is passed into `_invoke_api()` via the `callbacks` config.

## How the optional Langfuse handler reaches the API invocation

`_invoke_api()` itself does **not** accept a `callbacks` argument. Instead, it resolves the optional Langfuse handler internally and injects it into the LangChain invocation config.

1. **The handler is optional at import time.**  
   `reasons/llm.py:35-39` tries to import `LangfuseCallbackHandler` from `langfuse.langchain`. If that import fails, it sets `LangfuseCallbackHandler = None` and `_HAS_LANGFUSE = False`.

2. **The handler is resolved by `_get_langfuse_handler()`.**  
   At `reasons/llm.py:157-167`, the function:
   - caches the result using module-level `_langfuse_handler` and `_langfuse_checked` (`llm.py:54-55`, `158-160`)
   - returns `None` if Langfuse was not importable (`llm.py:162-163`)
   - returns `None` if `LANGFUSE_PUBLIC_KEY` is not set (`llm.py:164-165`)
   - otherwise creates and caches `LangfuseCallbackHandler()` (`llm.py:166-167`)

3. **`_invoke_api()` calls `_get_langfuse_handler()` and conditionally adds it to `config`.**  
   In `reasons/llm.py:202`, `_invoke_api` builds the provider-specific LangChain model. Then around `llm.py:234-236` it does:

   ```python
   handler = _get_langfuse_handler()
   if handler:
       config["callbacks"] = [handler]
   ```

   So when Langfuse is available and configured, `config` gets a `callbacks` key containing a one-element list: `[handler]`. If no handler is available, `config` remains empty and no Langfuse tracing is attached.

4. **The config is passed into LangChain’s `invoke()`.**  
   `_invoke_api()` then calls `llm.invoke(prompt, config=config)`. LangChain reads `config["callbacks"]` and invokes the Langfuse callback handler during the model call.

5. **Tests confirm the exact shape.**  
   `tests/test_llm.py:330-334` calls `_invoke_api(...)` and asserts:

   ```python
   assert call_config["callbacks"] == [mock_handler]
   ```

   This confirms the handler is passed as a list under the `callbacks` key of the LangChain config.

In short: `_invoke_api()` does not receive the Langfuse handler as a function argument. It resolves the optional handler via `_get_langfuse_handler()`, conditionally inserts it into `config["callbacks"]`, and passes that config to `llm.invoke()`.

## Topics to Explore

- [function] `reasons/llm.py:_get_langfuse_handler` — Controls optional import, environment-variable gating, and process-wide caching of the Langfuse callback handler.
- [function] `reasons/llm.py:_invoke_api` — Selects the LangChain provider adapter and injects the Langfuse callback config into `llm.invoke()`.
- [file] `tests/test_llm.py` — Contains assertions around `_invoke_api`, the `callbacks` config, and Langfuse handler behavior.
- [general] `langchain-runnable-config-callbacks` — Explains how LangChain consumes `config["callbacks"]` during `invoke()`.
- [general] `langfuse-environment-configuration` — Documents which environment variables are required for Langfuse tracing to activate.

## Beliefs

- `langfuse-handler-is-optional-by-import-and-env` — `_get_langfuse_handler()` returns `None` when the Langfuse import fails or `LANGFUSE_PUBLIC_KEY` is unset (`reasons/llm.py:162-165`).
- `_invoke_api-injects-callbacks-only-when-handler-exists` — `_invoke_api()` sets `config["callbacks"] = [handler]` only inside `if handler:` (`reasons/llm.py:234-236`).
- `langfuse-handler-is-cached-process-wide` — `_langfuse_handler` and `_langfuse_checked` are module globals, so `_get_langfuse_handler()` returns the cached result after the first check (`reasons/llm.py:54-55`, `158-160`).
- `_invoke_api-signature-has-no-callbacks-parameter` — The Langfuse handler is resolved inside `_invoke_api()`, not accepted as an `_invoke_api()` argument (`reasons/llm.py:202`, `234`).
- `callbacks-config-is-a-single-handler-list` — The LangChain config receives `["callbacks"] = [handler]`, as asserted in `tests/test_llm.py:334`.
