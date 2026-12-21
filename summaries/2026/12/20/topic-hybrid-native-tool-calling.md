---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: What it would take to add `.bind_tools()` for `api:`/`openai:` while keeping CLI backends on the text protocol.

# Adding `.bind_tools()` for `api:`/`openai:` While CLI Stays on the Text Protocol

## The current contract

`reasons/llm.py` is the single choke point for all LLM calls, and its docstring states the dual-protocol design explicitly (llm.py:7–8): *"CLI-based models pipe prompts to stdin and read responses from stdout. API-based models use LangChain adapters with optional Langfuse tracing."*

Both protocols converge on **one return type**: `invoke_model(...) -> str`.

- **CLI path**: `resolve_model_cmd` builds argv from `MODEL_COMMANDS` (llm.py:49–52) for `claude`/`gemini`/`ollama:*`, runs the subprocess, and `_parse_cli_json` unwraps the JSON envelope to a string (plus cost stats).
- **API path**: `invoke_model` routes `api:`/`vertex:` prefixes to `_invoke_api` **before** CLI resolution — `resolve_model_cmd` raises "Unknown model" for those prefixes (`test_api_prefix_not_in_resolve`), yet dispatch works (`test_api_prefix_dispatches`). `_invoke_api` constructs a **fresh** `ChatAnthropic` (llm.py:21) or `ChatAnthropicVertex` (llm.py:28) per call and returns `response.content` — pinned by `test_api_invokes_chat_anthropic`, which asserts `result == "test response"` where that's `mock_response.content`.

A grep for `bind_tools` returns **zero matches** — none of this exists yet.

## Why `.bind_tools()` is a protocol fork, not a flag

`bind_tools` changes the contract in both directions:

- **Request side**: tool schemas must ride in the provider call. Both `ChatAnthropic` and `ChatAnthropicVertex` inherit LangChain's `BaseChatModel.bind_tools()`, so this is expressible today.
- **Response side**: the reply may carry `AIMessage.tool_calls` instead of text — **not representable** in the current `str` return. The CLI protocol can't express it either (stdin text in, stdout text out), which is exactly why CLI must stay excluded.

Two structural facts from the tests shape the design:

1. `_invoke_api` has a pinned positional signature `(prompt, model, timeout)` — `test_api_prefix_dispatches` asserts it's called with exactly `("hello", "api:claude-sonnet-4-20250514", 300)`. So tools must be a **new parameter**, and the dispatch test must be updated in the same change if `tools` is forwarded unconditionally.
2. Models are constructed **per call**, not cached — so binding is per-call. That's fine: LangChain's `.bind_tools()` returns a new runnable rather than mutating, so `model = model.bind_tools(tools)` slots cleanly before `.invoke(prompt, config=...)`, and the Langfuse handler still rides in `config={"callbacks": [handler]}` (`test_langfuse_callback_passed_to_invoke`).

## The work items

### 1. Extend `_invoke_api` (around llm.py:209, where the provider branch lives)

Add `tools=None`. When tools are present: bind, and return the full `AIMessage` (or a normalized `{text, tool_calls}` dict) instead of `response.content`. When absent: **byte-for-byte current behavior**, so `test_api_invokes_chat_anthropic` and the Langfuse test keep passing. Keep the error translation wrapping the bound invoke — `test_timeout_reraises_as_timeout_expired` (`subprocess.TimeoutExpired`) and `test_api_error_reraises_as_runtime_error` (`RuntimeError` naming the model spec) are what make API failures interchangeable with CLI failures for callers.

### 2. Wire `openai:` (currently a hard error)

`test_unknown_prefix_raises` pins the present state: `_invoke_api("hello", "openai:gpt-4")` → `ValueError` "Unknown API prefix" — even though the raw `openai` SDK is already optionally imported at **llm.py:42** (`_openai_mod`/`_HAS_OPENAI`), apparently as groundwork. Two routes:

- **LangChain route (recommended)**: add a fourth optional-import block mirroring llm.py:21–39 (`from langchain_openai import ChatOpenAI` / `_HAS_LANGCHAIN_OPENAI`) and an `openai:` branch in `_invoke_api`. You get `bind_tools` and normalized `tool_calls` for free, and the ImportError message pattern at llm.py:209/216 gets a third variant. Pin the timeout kwarg in tests like the existing `MockChat.assert_called_once_with(model=..., timeout=120.0)`.
- **Raw SDK route**: use the already-imported `_openai_mod` and hand-assemble `tools=[{"type": "function", ...}]` payloads. No new dependency, but you own request/response translation for a third provider and the tool-call shape diverges from the other two.

Either way, `test_unknown_prefix_raises` flips from "raises" to "dispatches."

### 3. Enforce the CLI boundary in `invoke_model`

Add a `tools` kwarg that forwards to `_invoke_api` **only** for `api:`/`vertex:`/`openai:` prefixes, and **raises `ValueError`** for `claude`/`gemini`/`ollama:*` — an explicit rejection, not a silent ignore, so the protocol boundary is machine-checkable. Nothing else in the CLI path changes: `MODEL_COMMANDS`, the `shutil.which` check, `CLAUDECODE` env stripping, ollama thinking-marker stripping, and `_parse_cli_json` cost parsing all stay untouched. Update the module docstring (llm.py:1–12) to state the fork.

### 4. The tool loop lives above `invoke_model`

`bind_tools` only *sends* schemas. Executing tool calls and feeding `ToolMessage` results back is a multi-turn loop, and `invoke_model` is stateless — the loop state must be a message list carried by the caller (`HumanMessage → AIMessage(tool_calls) → execute → ToolMessage → ...`). So `_invoke_api`'s prompt must also accept `list[BaseMessage]`. The natural home is the consumer — likely `reasons/ask.py`, which today implements a *markdown* tool protocol, parsing `**Status:**`/`**Depends on:**` fields out of LLM text at **reasons/ask.py:191–207**.

### 5. Tool schema source

`reasons/mcp_client.py` (only the `reasons_lib` shim was observed) is presumably the tool provider. MCP tools are JSON-schema objects; `bind_tools` accepts LangChain `BaseTool`s, Pydantic classes, or provider-format dicts — so a small converter is needed.

### 6. Cost tracking

CLI costs flow exclusively through the JSON envelope in `_parse_cli_json` (`TestParseCliJson` covers both claude and gemini shapes). Whether `_invoke_api` already records cost via `_record_cost` (imported in the test header) can't be confirmed from the observations — llm.py past line 100 wasn't read. With a loop, each round trip accrues usage (`response.usage_metadata` in LangChain), so recording must be per-invoke.

## What the observations don't show

- **llm.py lines 100–327**: the actual bodies of `invoke_model`, `_invoke_api`, `resolve_model_cmd`, `_record_cost`. Everything above about `_invoke_api`'s internals is inferred from tests — in particular, how the prefix dispatch is implemented and whether `_openai_mod` is referenced anywhere.
- **The real `reasons/ask.py`** (hits through line 416): the integration surface for any tool loop.
- **The real `reasons/mcp_client.py`**: the tool schema shapes are unknown.
- **tests/test_llm.py lines 400–470** and any other `invoke_model` call sites: how many consumers assume the `str` contract.

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — The single site where LangChain models are constructed and invoked; `bind_tools` attaches here, and its unseen body (past line ~100) determines whether API-path cost recording already exists.
- [function] `reasons/llm.py:invoke_model` — The prefix dispatcher that must learn a `tools` kwarg and enforce the CLI text-protocol boundary; only its test behavior was observed, not its implementation.
- [file] `reasons/ask.py` — The downstream consumer that parses LLM text into structured markdown fields (lines 191–207); the natural home for a tool-execution loop and the code most at risk if the `str` contract changes.
- [file] `reasons/mcp_client.py` — The tool provider whose MCP JSON schemas need conversion to `bind_tools`-compatible format; only the `reasons_lib` shim was observed.
- [general] `langchain-bind-tools-portability` — How `.bind_tools()` and `AIMessage.tool_calls` normalize across `ChatAnthropic`, `ChatAnthropicVertex`, and `ChatOpenAI`, which determines whether one tool loop can serve all three API prefixes.

## Beliefs

- `invoke-model-returns-str` — `invoke_model` returns a plain string for every backend: the API path unwraps `response.content` and the CLI path unwraps the JSON envelope via `_parse_cli_json`; no code path returns structured tool output today.
- `api-dispatch-bypasses-resolve-model-cmd` — `invoke_model` routes `api:`/`vertex:` models to `_invoke_api` before CLI resolution; `resolve_model_cmd` raises "Unknown model" for those prefixes, proving the dispatch is prefix-based in `invoke_model`, not in the resolver.
- `openai-prefix-raises-unknown-api-prefix` — `_invoke_api("hello", "openai:gpt-4")` raises `ValueError` matching "Unknown API prefix", even though the raw `openai` SDK is optionally imported at `reasons/llm.py:42`.
- `api-model-constructed-per-call` — `_invoke_api` builds a fresh `ChatAnthropic`/`ChatAnthropicVertex` on every invocation (pinned by `assert_called_once_with(model=..., timeout=...)`), so tool binding must be per-call rather than attached to a cached client.
- `api-errors-normalized-to-cli-errors` — `_invoke_api` re-raises provider timeouts as `subprocess.TimeoutExpired` and other failures as `RuntimeError` naming the model spec, keeping API errors interchangeable with CLI subprocess errors for callers.
