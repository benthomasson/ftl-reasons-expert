---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: whether each of `claude`/`gemini`/`ollama` CLIs and the LangChain/OpenAI adapters support `response_format`/`stop` flags; without this, the comparison is asymmetric in cost.

## Summary

In the current codebase, **none of the provider paths expose or forward `response_format` or `stop`**. This is an application-level limitation, not proof about the native CLIs/SDKs.

Evidence:

- `response_format` search: **0 matches**.
- `response_format|stop|add_argument` search: **0 matches**.
- `invoke_model(prompt, model="claude", timeout=300)` has no `response_format` or `stop` parameter: `reasons/llm.py:275`.
- CLI command construction does not add those flags: `reasons/llm.py:50-51`, `reasons/llm.py:183-191`.
- LangChain adapter construction only passes `model`/timeout and calls `llm.invoke(prompt, config=config)`: `reasons/llm.py:203-247`.
- OpenAI adapter calls `client.responses.create(model=..., input=..., timeout=...)`: `reasons/llm.py:249-273`.

So any cost comparison using this wrapper is **not controlled for `response_format` or `stop`**, because the wrapper cannot request either consistently across providers.

## Provider-by-provider

| Provider/path | `response_format` wired? | `stop` wired? | Evidence |
|---|---:|---:|---|
| Claude CLI | No | No | `MODEL_COMMANDS["claude"] = ["claude", "-p", "--output-format", "json"]` at `reasons/llm.py:50`; submodel command at `reasons/llm.py:183-185`. |
| Gemini CLI | No | No | `MODEL_COMMANDS["gemini"] = ["gemini", "--skip-trust", "-o", "json", "-p", ""]` at `reasons/llm.py:51`; submodel command at `reasons/llm.py:186-188`. |
| Ollama CLI | No | No | `resolve_model_cmd("ollama:...")` returns `["ollama", "run", ollama_model]` at `reasons/llm.py:189-191`. |
| LangChain `ChatAnthropic` / `ChatAnthropicVertex` | No | No | `_invoke_api` constructs adapters with model/timeout only and calls `llm.invoke(prompt, config=config)` at `reasons/llm.py:203-247`. |
| OpenAI Responses adapter | No | No | `_invoke_openai` calls `client.responses.create(model=openai_model, input=prompt, timeout=timeout)` at `reasons/llm.py:249-273`. |

Important distinction: Claude’s `--output-format json` and Gemini’s `-o json` are **CLI output envelope formats**, not provider-level structured-output controls. They let `_parse_cli_json` extract `result`/`response` and token/cost data, but they do not constrain the model answer schema and are not equivalent to `response_format`.

## Cost asymmetry beyond missing flags

The cost comparison is asymmetric for additional reasons in this code:

- Claude CLI JSON usage/cost is parsed and recorded via `_parse_cli_json` and `_record_cost`: `reasons/llm.py:112-155`.
- Gemini CLI tokens are parsed, but USD cost is recorded as `0.0`: `reasons/llm.py:136-148`.
- Ollama bypasses `_parse_cli_json` and returns raw output before cost parsing: `reasons/llm.py:318-319`.
- LangChain `_invoke_api` does **not** call `_record_cost` at all: `reasons/llm.py:203-247`.
- OpenAI `_invoke_openai` records tokens, but records cost as `0.0`: `reasons/llm.py:269-272`.

So even if `response_format`/`stop` were available at the provider level, the current wrapper also does not normalize token/cost accounting across CLI and API paths.

## What is missing from the observations

The observations do **not** establish whether the native `claude`, `gemini`, or `ollama` executables support `response_format`/`stop`-equivalent flags themselves. To determine native CLI support, we would need captured `--help` outputs or documentation for the installed versions.

Similarly, the observations do not show whether the installed `langchain-anthropic`, `langchain-google-vertexai`, or `openai` SDK versions support specific structured-output/stop parameters. We only know this code does not pass them.

## Topics to Explore

- [file] `reasons/llm.py` — Central adapter layer; see `invoke_model`, `resolve_model_cmd`, `_invoke_api`, and `_invoke_openai` for the full provider dispatch surface.
- [function] `reasons/llm.py:resolve_model_cmd` — Exactly constructs CLI argv for Claude, Gemini, and Ollama; currently omits all response-control flags.
- [function] `reasons/llm.py:_invoke_api` — LangChain adapter path; only passes prompt plus Langfuse callback config and does not record cost.
- [function] `reasons/llm.py:_invoke_openai` — OpenAI Responses API path; calls only model/input/timeout and does not expose structured output or stop.
- [general] `cli-help-outputs` — Capture `claude --help`, `gemini --help`, and `ollama run --help` for installed versions to determine native flag support.

## Beliefs

- `invoke-model-does-not-expose-response-format-or-stop` — `invoke_model(prompt, model, timeout)` has no parameters for `response_format` or `stop`.
- `resolve-model-cmd-omits-response-controls` — CLI commands for Claude, Gemini, and Ollama contain no `response_format` or `stop` flags.
- `langchain-invoke-passes-only-prompt-and-callback-config` — `_invoke_api` calls `llm.invoke(prompt, config=config)` where `config` only carries Langfuse callbacks.
- `openai-responses-create-omits-response-controls` — `_invoke_openai` calls `responses.create(model, input, timeout)` only.
- `cost-tracking-is-provider-asymmetric` — Claude CLI records USD cost, Gemini records tokens with `0.0` cost, Ollama skips cost parsing, LangChain API calls do not call `_record_cost`, and OpenAI records tokens with `0.0` cost.
