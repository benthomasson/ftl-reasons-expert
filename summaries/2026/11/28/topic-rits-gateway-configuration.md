---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Since `rits` appears nowhere in code, find where `openai:rits/...` is supplied (env var, config, CLI flag) to know whether the gateway can expose a cost field.

## Where does `openai:rits/...` come from?

**Short answer: nowhere in this codebase.** The `rits` token is not an env var, config key, or CLI flag — it's a *submodel string* handed to the LLM dispatcher at call time. The search for `rits` only hit `culprits` (a substring match on `find_culprits`/`_find_culprits_internal` in `reasons/network.py`, `reasons/pg.py`, `reasons/api.py` and the related tests). There is no symbol, string literal, environment variable, or config entry named `rits`.

### Where `openai:...` is parsed

The `openai:` prefix is recognized in `reasons/llm.py`:

- `reasons/llm.py:192` — `resolve_model_cmd` rejects `openai:` from the CLI-command path (`raise ValueError(f"OpenAI models use the API directly: {model}")`).
- `reasons/llm.py:292-293` — the top-level dispatcher routes any `model.startswith("openai:")` to `_invoke_openai(prompt, model, timeout)`.
- `reasons/llm.py:249-257` — `_invoke_openai` splits on the first `:`:
  ```python
  openai_model = model.split(":", 1)[1]   # "rits/..." here
  client = _openai_mod.OpenAI()
  ```

So `openai:rits/xyz` means: **provider = openai, submodel name = `rits/xyz`**. Whatever `rits/xyz` refers to (a router, a custom gateway, a proxied model) is chosen by the *caller* that supplies the `model` argument — not by this repo.

### What is supplied by the environment (not `rits`)

Only the OpenAI auth/routing bits are implicit:
- `reasons/llm.py:257` — `_openai_mod.OpenAI()` is instantiated with no explicit `api_key`/`base_url`, so the OpenAI SDK reads `OPENAI_API_KEY` (and `OPENAI_BASE_URL` if set) from the environment. This is how an `openai:rits/...` string can be pointed at an internal router — but the token `rits` itself is not read from env.
- The only explicit env-var reads in `llm.py` are `LANGFUSE_PUBLIC_KEY` (line 164), `GOOGLE_CLOUD_PROJECT` (219), and `GOOGLE_CLOUD_REGION` (225) — none relevant to `rits`.

### What is missing to fully answer the question

1. **Where `model` is passed in.** `llm.py`'s public entrypoint takes `model: str`. The CLI/subcommand that defines `--model` (or the MCP tool handler in `reasons/mcp_server.py`, or the caller in the "gateway") is not in the observations. The `--model` argparse spec in `reasons/cli.py` was not captured (the excerpt stops at line 250).
2. **The full body of `_invoke_openai`** (lines ~249-327 were truncated at the docstring). This is required to know whether the OpenAI path calls `_record_cost(...)`, i.e. whether **cost can be exposed**.

### Impact on "can the gateway expose a cost field?"

Cost plumbing exists — `_cost_tracker` at `llm.py:59-66`, `_record_cost()` at `llm.py:103`, `get_cost_summary()` at `llm.py:80`, `format_cost_summary()` at `llm.py:87`. But in the visible code, `_record_cost` is only called from `_parse_cli_json` (around lines 141-152) — the **CLI** path (`claude`, `gemini`). The OpenAI path in `_invoke_openai` is truncated, so we cannot confirm whether it reads `response.usage` and records tokens/cost.

- If `_invoke_openai` calls `_record_cost(model, input_tokens, output_tokens, cost_usd)`, the gateway can surface cost via `get_cost_summary()`.
- If it does not, then `openai:rits/...` calls will be **invisible to `_cost_tracker`**, and a "cost" field would need new wiring inside `_invoke_openai` (and would need a pricing table for `rits/...` unless the router returns cost itself).

To decide, read `reasons/llm.py` lines 249-327 and grep for `_record_cost(` to see all call sites.

## Topics to Explore

- [file] `reasons/llm.py` — Lines 249-327 contain the truncated `_invoke_openai` body; check whether it calls `_record_cost(...)` and from which response fields (`response.usage.input_tokens`, `output_tokens`, any `cost` field the router returns).
- [function] `reasons/llm.py:_invoke_openai` — The only place an `openai:rits/...` model string is actually used; confirms whether `rits/...` is treated as a plain model name passed to the Responses API or a router endpoint.
- [file] `reasons/cli.py` — Search for `add_argument("--model"` / `"model"` to find the CLI entry point that supplies the `model` string; this is the most likely source of `openai:rits/...`.
- [file] `reasons/mcp_server.py` — If the "gateway" is the MCP server, the tool handlers here are alternative sources of the `model` argument and would be where a cost field is surfaced.
- [general] `openai-base-url-routing` — Check whether `OPENAI_BASE_URL` (or a custom base_url argument to `_openai_mod.OpenAI()`) is expected to redirect `rits/...` model names to an internal router; this determines whether a `cost` field can even be returned by the upstream.

## Beliefs

- `rits-prefix-is-a-submodel-not-a-config` — `rits` is never read from env/config; it appears only as the submodel portion of an `openai:<submodel>` string split at `reasons/llm.py:256`.
- `openai-models-bypass-resolve-model-cmd` — `resolve_model_cmd` (reasons/llm.py:192) explicitly raises for `openai:` and the dispatcher routes to `_invoke_openai` (line 292-293) instead.
- `openai-client-uses-sdk-env-auth` — `_openai_mod.OpenAI()` at `reasons/llm.py:257` is constructed with no arguments, so `OPENAI_API_KEY`/`OPENAI_BASE_URL` are the only env-var inputs on the OpenAI path.
- `cost-tracker-covers-cli-path-only-as-shown` — In the visible code, `_record_cost` is called only from `_parse_cli_json` (lines ~141-152); whether it also fires for `openai:` depends on the truncated `_invoke_openai` body.
- `cost-summary-is-the-export-surface` — `get_cost_summary()` (reasons/llm.py:80) is the only accessor for accumulated cost, so any gateway "cost" field must ultimately be derived from it.
