---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Decide whether `_invoke_api` should flatten `thinking`/`tool_use`/`text` blocks or refuse them, and how `vertex:` should mirror the same policy

## Decision

`_invoke_api` should **not return `response.content` raw** and should **not flatten every block into visible text**. The safe policy is:

1. **`str` content** — return unchanged. This preserves the existing contract and tests.
2. **`text` blocks** — flatten/concatenate them into the returned string.
3. **`thinking` blocks** — drop/skip them. They are internal reasoning, not the answer.
4. **`tool_use` / `tool_result` blocks** — refuse with a clear `RuntimeError`. This function has no tool-execution loop, no `tools` argument, and callers expect answer text.
5. **Unknown block types** — refuse with a clear `RuntimeError` naming the model and block type.

Currently `_invoke_api` defines its contract as “Returns response text” at `reasons/llm.py:202`, but it ends with `return response.content` at `reasons/llm.py:246`. If LangChain returns a list of content blocks, this function returns a list, not text. That violates the contract used by `invoke_model`, which dispatches `api:` and `vertex:` models through `_invoke_api` at `reasons/llm.py:289-290`.

### Why drop `thinking` instead of flattening it?

The codebase already treats thinking as non-answer output in the Ollama path: `invoke_model` strips Ollama thinking markers at `reasons/llm.py:313-317`, and `tests/test_llm.py:95-101` asserts that the returned answer excludes the thinking section. For structured API responses, `thinking` blocks are the same idea: internal reasoning, not final response text. Flattening them would leak chain-of-thought and change user-visible output.

The test `test_claude_does_not_strip_thinking` at `tests/test_llm.py:119-125` is about literal `"Thinking...\n...done thinking."` text inside a Claude CLI JSON `result` string, not structured `thinking` content blocks from the API. It does not justify returning structured thinking blocks from `_invoke_api`.

### Why refuse `tool_use` instead of flattening it?

`_invoke_api` does not pass tools and does not implement a tool-call loop. It builds `ChatAnthropic` or `ChatAnthropicVertex`, calls `llm.invoke(...)` once, and returns the result. A `tool_use` block means the model is asking for a tool execution that this layer cannot satisfy. Flattening it to JSON-ish text would hide a protocol error and return something that is not the model’s final answer.

The existing error wrapping in `_invoke_api` already prefers explicit failure for unsupported API behavior: after `llm.invoke`, exceptions are converted to `subprocess.TimeoutExpired` or `RuntimeError` at `reasons/llm.py:238-244`. Refusing `tool_use` fits that pattern.

### How `vertex:` should mirror the policy

`api:` and `vertex:` already share the same post-invocation path in `_invoke_api`:

- `api:` builds `ChatAnthropic` around `reasons/llm.py:206-212`.
- `vertex:` builds `ChatAnthropicVertex` around `reasons/llm.py:213-229`.
- Both converge on `response = llm.invoke(prompt, config=config)` around `reasons/llm.py:238-239`.
- Both currently return `response.content` at `reasons/llm.py:246`.

So the policy should be implemented as a shared normalization step immediately after `llm.invoke(...)` and before `return`, not as separate `api:`/`vertex:` branches. A helper like `_normalize_response_content(response.content, model)` should be called once for both providers. `vertex:` must not get a different policy.

Add tests for both prefixes using list-shaped content, for example:

- `api:` content: `[{"type": "thinking", ...}, {"type": "text", "text": "answer"}]` → `"answer"`
- `vertex:` content: same shape → `"answer"`
- `api:`/`vertex:` content containing `tool_use` → raises `RuntimeError`

The current tests only set `mock_response.content` to a string: `tests/test_llm.py:192-207` for `api:` and `tests/test_llm.py:209-229` for `vertex:`. They do not cover list-shaped content blocks.

### What is missing from the observations

There are no tests showing the actual `ChatAnthropic` / `ChatAnthropicVertex` response shape for thinking or tool use. There is also no caller that supplies tools. That means the code cannot rely on current tests to define block behavior. The recommendation above is therefore fail-closed: flatten only the answer text and refuse unsupported structured blocks.

## Topics to Explore

- [file] `reasons/llm.py` — Compare `_invoke_api` with `_invoke_openai`; the OpenAI path already flattens `part.text` at `reasons/llm.py:263-268` and is a useful precedent.
- [function] `reasons/llm.py:_invoke_api` — Add or inspect a shared content-normalization helper that applies equally to `api:` and `vertex:`.
- [file] `tests/test_llm.py` — Add list-content tests for `api:` and `vertex:` around `tests/test_llm.py:192-229`.
- [general] `langchain-anthropic-content-blocks` — Research the actual response block shapes for `ChatAnthropic` and `ChatAnthropicVertex`, especially `thinking`, `redacted_thinking`, `text`, and `tool_use`.
- [general] `invoke-model-callers` — Search callers of `invoke_model` to confirm they assume a `str` return and would break on raw content-block lists.

## Beliefs

- `_invoke-api-returns-response-content-raw` — `_invoke_api` currently returns `response.content` directly at `reasons/llm.py:246` without normalizing list-shaped content blocks.
- `api-and-vertex-share-invoke-path` — Both `api:` and `vertex:` prefixes converge on the same `llm.invoke` and return path in `_invoke_api` at `reasons/llm.py:202-246`, so any content policy must apply to both.
- `invoke-model-requires-text-return` — `invoke_model` documents and dispatches API models as returning response text at `reasons/llm.py:289-290`, and existing tests expect string results at `tests/test_llm.py:192-207` and `tests/test_llm.py:209-229`.
- `ollama-path-strips-thinking` — The Ollama CLI path strips `"Thinking...\n"` through `"...done thinking.\n"` before returning at `reasons/llm.py:313-317`, with coverage at `tests/test_llm.py:95-101`.
- `invoke-api-has-no-tool-loop` — `_invoke_api` does not pass tools or execute `tool_use` blocks; it only performs one `llm.invoke` call and returns the content at `reasons/llm.py:202-246`.
