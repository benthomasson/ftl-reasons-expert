---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Find which modules call `invoke` and whether they fan out across threads, to quantify realistic contention

## Findings: Where `invoke` is called and how threading affects contention

### 1. Only one production call site for `.invoke()`

Of the 9 matches for `\binvoke\b`, exactly **one** is a real call:

- `reasons/llm.py:239` — `response = llm.invoke(prompt, config=config)`

This lives inside `_invoke_api()`, which is reached only when `model.startswith("api:")` or `model.startswith("vertex:")`. The other 8 matches are all LangChain mock assertions in `tests/test_llm.py` (`mock_model.invoke.return_value = ...`, `mock_model.invoke.assert_called_once_with(...)`, etc.), not module-level call sites.

`find_invoke_symbol_definition` returns 0, which confirms `invoke` is not defined in this repo — it is a method on `ChatAnthropic` / `ChatAnthropicVertex` (LangChain adapters). The re-export shim `reasons_lib/llm.py` simply does `from reasons.llm import *`, so it adds no additional producers.

### 2. Indirect call graph to `.invoke()`

The call chain that can reach line 239 is:

```
<some module>
  → reasons.llm.invoke_model()          # reasons/llm.py:~270
    → _invoke_api()                     # reasons/llm.py:~200
      → llm.invoke(prompt, config=config)  # reasons/llm.py:239
```

Notably, `_invoke_openai()` uses `client.responses.create(...)` and the CLI paths use `subprocess` — **neither goes through `.invoke()`**. So the realistic contention surface is bounded to the `api:` / `vertex:` subsets of `invoke_model()` calls.

### 3. Where thread fan-out actually exists

Six concurrency primitives are present, none of them inside `reasons/llm.py`:

| File | Line | Mechanism |
|---|---|---|
| `reasons/mcp_client.py` | 50 | `threading.Thread(...)` — background loop, not obviously LLM-related |
| `reasons/repair_premises.py` | 151 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/review_justifications.py` | 153 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/review_premises.py` | 172 | `ThreadPoolExecutor(max_workers=parallel)` |
| `reasons/build_wiki.py` | 595 | `ThreadPoolExecutor(max_workers=parallel)` |

So fan-out is concentrated in the *repair* / *review* / *build_wiki* modules, each of which spawns a pool sized by a `parallel` parameter. If any of those pool tasks call `invoke_model(..., model="api:..."|"vertex:...")`, they will land on `_invoke_api` concurrently.

### 4. What contention would actually look like

Assuming the four ThreadPoolExecutors dispatch tasks that call `invoke_model("api:...")` or `invoke_model("vertex:...")`:

- **`_invoke_api` has no shared client** — a fresh `ChatAnthropic(...)` / `ChatAnthropicVertex(...)` is constructed per call (lines ~208 and ~222). There is no shared connection pool at the Python-object level; HTTP connection reuse is whatever the underlying `httpx`/`requests` library does. Virtually no contention from the invoke itself.
- **`_g et_langfuse_handler()` is a non-thread-safe check-then-act** (lines ~165–174: `if _langfuse_checked: return _langfuse_handler; _langfuse_checked = True; ...`). Under concurrent first calls two threads can both construct a handler; and once created the same handler object is injected via `config["callbacks"] = [handler]` into every concurrent `llm.invoke(...)` call. That is the only meaningful shared state on the hot path.
- **`_record_cost` / `get_cost_summary` / `reset_cost_tracker`** are guarded by `_cost_lock`. Notably, `_invoke_api` does **not** call `_record_cost` (it returns `response.content` directly), so `api:`/`vertex:` calls do not hit that lock at all. The lock only matters for CLI/`openai:` paths.
- **`_cost_tracker` and `_langfuse_handler` are the only process-global mutable state** the invoke path touches. With N ≈ `parallel` concurrent callers, lock hold times on `_record_cost` are microseconds (dict arithmetic) and irrelevant compared to multi-second LLM network calls.

**Bottom line on contention:** realistic contention on `.invoke()` is essentially zero at the client layer (per-call instantiation, network-bound). The only historical hot spot is the unsynchronized Langfuse handler initialization, which is a startup race rather than steady-state contention. To *quantify* it further you would need to see the worker functions in `repair_premises.py`, `review_justifications.py`, `review_premises.py`, and `build_wiki.py` — those are not in the observations.

### 5. What is missing to be certain

- The bodies of the functions submitted to each `ThreadPoolExecutor.submit(...)` (do they call `invoke_model`?).
- Whether the `parallel` CLI parameter (default value / typical usage) is typically > 1 in practice.
- The truncated tail of `invoke_model` in `reasons/llm.py` (lines 300–327) — the CLI subprocess execution block.
- The thread body in `reasons/mcp_client.py:50` — is it an event-loop thread that can also dispatch LLM calls?

## Topics to Explore

- [file] `reasons/repair_premises.py` — Confirm whether the `ThreadPoolExecutor` worker at line 151 calls `invoke_model` (and with which model prefix).
- [function] `reasons/llm.py:_invoke_api` — Inspect the direct `.invoke()` call site, cost-recording gap, and per-call client construction.
- [function] `reasons/llm.py:_get_langfuse_handler` — Analyze the unsynchronized `_langfuse_checked` flag and shared callback handler under concurrency.
- [file] `reasons/mcp_client.py` — Determine what the `threading.Thread` at line 50 runs and whether it can dispatch LLM calls.
- [general] `api-vs-cli-routing` — Map which `model` prefixes route to `.invoke()` vs. subprocess vs. OpenAI SDK, since this bounds contention.

## Beliefs

- `invoke-has-single-production-call-site` — The only production call to `.invoke(...)` is at `reasons/llm.py:239` inside `_invoke_api`; the other 8 matches are test mocks.
- `invoke-is-a-langchain-method` — `invoke` is not defined in the repo (`find_invoke_symbol_definition` returns 0); it comes from `ChatAnthropic`/`ChatAnthropicVertex`.
- `api-and-vertex-route-through-invoke` — Only `api:` and `vertex:` model prefixes reach `.invoke()`; CLI, `ollama:`, and `openai:` prefixes use subprocess or the OpenAI SDK instead.
- `langfuse-handler-init-is-not-thread-safe` — `_get_langfuse_handler` uses an unsynchronized `_langfuse_checked` flag, allowing concurrent first-call races.
- `cost-tracking-uses-lock-but-not-on-invoke-path` — `_record_cost`, `get_cost_summary`, and `reset_cost_tracker` serialize on `_cost_lock`, but `_invoke_api` skips cost recording entirely.
- `thread-pools-exist-in-four-repair-review-build-modules` — Six `ThreadPoolExecutor`/`threading.Thread` sites are in `repair_premises.py`, `review_justifications.py`, `review_premises.py`, `build_wiki.py`, and `mcp_client.py`, none in `reasons/llm.py`.
