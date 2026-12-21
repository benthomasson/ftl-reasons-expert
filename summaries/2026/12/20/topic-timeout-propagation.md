---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Trace how `--timeout` flows from the argparse value into the LLM client (per-call), and whether any layer reinterprets it as a budget across calls.

# Tracing `--timeout`: Argparse → LLM Client, and the Budget Question

## TL;DR

The trace splits into a **verified half** and an **unverified half**:

- **Downstream (verified from `tests/test_llm.py`):** `invoke_model(prompt, model, timeout=300)` routes the timeout either to `subprocess.run(..., timeout=...)` for CLI-backed models (`claude`, `gemini`, `ollama:*`), or to `_invoke_api(...)` → `ChatAnthropic(model=..., timeout=float(...))` for `api:`/`vertex:` models. It is strictly **per-call** — every invocation receives the full, undiminished value.
- **Upstream (unverified):** the argparse leg cannot be traced from these observations. The grep for `--timeout` returned **zero matches**, but that's an artifact of scope, not proof of absence (see below).
- **Budget question:** **No layer reinterprets timeout as a cross-call budget.** The only "budget" logic found is `reasons.derive._build_beliefs_section`'s `max_beliefs` — a *count of belief nodes rendered into a prompt* — which is about prompt content, not time.

## Why the greps returned zero: the shim trap

All three files read under `reasons_lib/` — `reasons_lib/cli.py`, `reasons_lib/llm.py`, `reasons_lib/derive.py` — are **3-line backwards-compatibility shims**, each just a docstring plus `from reasons.cli import *` (line 2 of each). A shim contains no logic, so any code-level grep scoped to `reasons_lib/` returns zero by construction. The tell: `all_timeout_touchpoints_in_lib` found 0 matches for `timeout` even though the word appears dozens of times in `tests/test_llm.py` alone. The real implementations live in `reasons/cli.py`, `reasons/llm.py`, and `reasons/derive.py` — and only the tests were read.

So: **we cannot confirm from these observations whether a `--timeout` flag exists**, what its default is, or whether every call site passes `timeout=args.timeout` versus relying on the library default. That leg requires reading `reasons/cli.py`.

## The verified half: `invoke_model` → client

### Entry point: `reasons/llm.py:invoke_model`

Reconstructed contract from `tests/test_llm.py` (imports at ~lines 10–21):

1. **Default timeout is 300.** `TestInvokeModelApiDispatch.test_api_prefix_dispatches` (~lines 159–163) calls `invoke_model("hello", model="api:claude-sonnet-4-20250514")` with *no* timeout and asserts `_invoke_api` receives it positionally: `mock.assert_called_once_with("hello", "api:claude-sonnet-4-20250514", 300)`.
2. **Dispatch happens before command resolution.** `resolve_model_cmd("api:...")` raises `ValueError: Unknown model` (`TestResolveModelCmdApiModels`, ~lines 142–148), yet `invoke_model` handles `api:`/`vertex:` fine — so `invoke_model` checks the prefix first and only then falls through to `resolve_model_cmd` (~lines 24–56) → `shutil.which` check (raises `FileNotFoundError`, ~lines 61–64) → `subprocess.run`.

### Path A: CLI-backed models — subprocess timeout

`TestInvokeModel.test_invokes_subprocess` (~lines 66–77):

```python
invoke_model("hello", model="claude", timeout=60)
...
assert args[1]["timeout"] == 60   # subprocess.run keyword argument
```

The timeout lands as the `timeout=` kwarg of a **single `subprocess.run` per invocation** — Python's per-process wall-clock kill. No handle survives between calls from which elapsed time could be subtracted. (Same `run()` call also passes a sanitized `env` with `CLAUDECODE` stripped, per `test_strips_claudecode_env`, ~lines 128–137.)

### Path B: API-backed models — client-construction timeout

`TestInvokeApi.test_api_invokes_chat_anthropic` (~lines 182–196):

```python
_invoke_api("hello", "api:claude-sonnet-4-20250514", timeout=120)
...
MockChat.assert_called_once_with(model="claude-sonnet-4-20250514", timeout=120.0)
mock_model.invoke.assert_called_once_with("hello", config={})
```

Three transformations on this path: the `api:`/`vertex:` prefix is **stripped**; the timeout is **coerced to float** and passed to the `ChatAnthropic` **constructor** (i.e., timeout is a property of the client object, baked in at construction); and `.invoke()` runs with an **empty `config={}`** — the timeout is *not* in the per-call LangChain RunnableConfig. (That `config` dict is where the Langfuse handler goes when present — `_get_langfuse_handler` is imported at ~line 12 — so config carries observability callbacks, never timeout.)

The constructor being called *inside* a single `_invoke_api` call preserves per-call semantics — but the test can't rule out a module-level cached client being reused across calls, which would silently pin the first call's timeout. Verify in `reasons/llm.py`.

```
invoke_model(prompt, model, timeout=300)              ← default: 300s
        │
        ├─ "api:"/"vertex:" ─► _invoke_api(prompt, model, timeout)
        │                         └─► ChatAnthropic(model=prefix-stripped, timeout=float(timeout))
        │                                 └─► .invoke(prompt, config={})
        └─ otherwise ─► resolve_model_cmd(model) → cmd
                            └─► shutil.which(cmd[0])
                                  └─► subprocess.run(cmd, input=prompt, timeout=timeout, env=...)
```

## Is it reinterpreted as a budget across calls? **No.**

1. **Per-call plumbing end-to-end.** Each call binds the full timeout to one subprocess or one client invocation; nothing observed divides it, decrements it, or carries a deadline forward.
2. **The word "budget" means something else here.** `tests/test_derive_budget.py` (issue #23) documents the only budget logic found: `_build_beliefs_section(nodes, derived, agents, max_beliefs=...)` with `agent_budget = max(5, int(max_beliefs * n_agent / total))` and `remaining = max(5, max_beliefs - count)` (docstring, ~lines 3–8). This caps **how many belief nodes are rendered into the prompt** (with a floor of 5 for local beliefs) and lives in `reasons/derive.py` alongside `build_prompt` (~line 11) — entirely upstream of, and orthogonal to, the timeout. Don't let the shared word conflate them.
3. **The actual cross-call accumulator tracks cost, not time.** The module-level state `reasons.llm` keeps between calls is the cost tracker — `reset_cost_tracker`, `get_cost_summary`, `format_cost_summary`, `_record_cost` (~lines 15–19) — fed by `total_cost_usd` from the CLI JSON output (~line 67). If a cross-call time budget existed, this is where it would live; it doesn't.

**Practical implication:** a command making N sequential LLM calls has worst-case wall time ≈ **N × timeout** (plus any retries). `--timeout 300` bounds *each call*, not the command. A whole-command deadline would have to be enforced at the CLI layer (e.g., recomputing `deadline - now` before each call) — nothing in these observations does that.

## Topics to Explore

- [file] `reasons/cli.py` — The real argparse module (the `reasons_lib/cli.py` read was only a shim). Confirm whether `--timeout` exists, its default/help text, and how `args.timeout` is threaded into each command's `invoke_model` call sites.
- [function] `reasons/llm.py:invoke_model` — Read the implementation to confirm the 300 default, the dispatch order (prefix check before `resolve_model_cmd`), and whether `subprocess.TimeoutExpired` / API timeouts raise or are retried.
- [function] `reasons/llm.py:_invoke_api` — Determine whether `ChatAnthropic` is constructed fresh per call or cached at module level; caching would pin the first call's timeout and break per-call semantics.
- [function] `reasons/derive.py:_build_beliefs_section` — The "budget" logic (`max_beliefs`, `remaining = max(5, max_beliefs - count)`); confirm it's purely prompt-content sizing and see how its output feeds `build_prompt` → `invoke_model`.
- [general] `retry-and-wall-clock-amplification` — Search for retry loops around `invoke_model`; per-call timeouts plus retries multiply worst-case runtime, which matters if anyone assumes `--timeout` bounds a whole command.

## Beliefs

- `invoke-model-default-timeout-is-300` — `invoke_model` forwards a default timeout of 300 to `_invoke_api` when none is supplied (proven by `mock.assert_called_once_with("hello", "api:claude-sonnet-4-20250514", 300)` in `tests/test_llm.py`).
- `cli-model-timeout-maps-to-subprocess-run-kwarg` — For `claude`/`gemini`/`ollama:*` models, the timeout is passed as the `timeout=` kwarg of a single `subprocess.run` call, one subprocess per invocation.
- `api-model-timeout-maps-to-chat-anthropic-constructor` — For `api:`/`vertex:` models, `_invoke_api` strips the prefix, coerces the timeout to a float, and sets it on the `ChatAnthropic` constructor; `.invoke()` runs with `config={}`, so the timeout never appears in the per-call config.
- `timeout-is-per-call-not-cross-call-budget` — No observed layer accumulates, divides, or deadlines the timeout across calls; N sequential LLM calls have worst-case wall time ≈ N × timeout.
- `beliefs-budget-is-prompt-count-not-time` — The "budget" in `reasons.derive` (`max_beliefs`, `remaining = max(5, max_beliefs - count)`) caps how many belief nodes are rendered into a prompt and has no interaction with the LLM timeout path.
