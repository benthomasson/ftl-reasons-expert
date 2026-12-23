---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Search the repository for retry/backoff decorators or helper utilities applied to LLM or MCP calls.

# Search Result: No Retry/Backoff Utilities Exist

**Bottom line:** this repository contains *no* retry or backoff logic for LLM or MCP calls — no decorators, no helper functions, no sleep-based delays, and no retry library in the dependency manifest. Every LLM/MCP invocation is a single-shot attempt, and transient failures propagate straight through to the caller.

## The Evidence

Three independent searches all came up empty:

| Search | Pattern / Target | Result |
|---|---|---|
| Retry keywords | `retry\|backoff\|tenacity\|max_attempts\|attempt` | **0 matches** |
| Delay/sleep patterns | `time\.sleep\|asyncio\.sleep\|2 \*\*\|delay` | **0 matches** |
| Dependency manifest | `pyproject.toml` | No retry library anywhere |

Two details make the first grep particularly convincing:

- It includes the very broad term `attempt`, so even a hand-rolled loop using an `attempt` counter — the most common DIY retry idiom — would have been caught. Zero matches means the word doesn't even appear in comments or docstrings within the searched scope.
- The second grep rules out the classic exponential-backoff idiom `time.sleep(2 ** attempt)`, async equivalents, and any variable/comment mentioning `delay`.

Finally, `pyproject.toml` confirms there's nothing on the classpath that could provide retries: the core package declares `dependencies = []` (~line 12), and none of the optional extras — `test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm` (lines ~14–24) — pull in `tenacity`, `backoff`, `stamina`, or similar.

## Where the LLM/MCP Calls Actually Live

Two of the files examined are decoys. `reasons_lib/llm.py` and `reasons_lib/mcp_client.py` are each 3-line backwards-compatibility shims: a docstring plus `from reasons.llm import *` / `from reasons.mcp_client import *`. All real logic lives in the `reasons` package.

`reasons/llm.py` (333 lines, of which only lines 1–60 were observed) supports two invocation styles, neither wrapped in retry:

- **CLI subprocesses** — `MODEL_COMMANDS` (lines ~49–52) maps `"claude"` → `["claude", "-p", "--output-format", "json"]` and `"gemini"` → `["gemini", "--skip-trust", "-o", "json", "-p", ""]`, executed via the `subprocess` import (with `shutil`, presumably `shutil.which` to locate binaries). Per the docstring, prompts are piped to stdin and responses read from stdout.
- **API providers** — LangChain adapters (`ChatAnthropic`, `ChatAnthropicVertex`), the OpenAI SDK, and optional Langfuse tracing, each imported behind `try/except ImportError` with a `_HAS_*` flag — mirroring the optional-extras structure in `pyproject.toml`.

The only concurrency-adjacent infrastructure is **cost accounting, not fault tolerance**: `_cost_lock = threading.Lock()` (~line 57) guards a module-level `_cost_tracker` dict (~line 59) with a `"calls"` counter and a `get_cost_summary()` accessor.

## What the Observations Don't Prove

- Only the first 60 of 333 lines of `reasons/llm.py` were read. The greps strongly suggest nothing retry-related hides in lines 60–333, but a retry loop written *without* any searched keyword — a bare `while` loop with an unnamed counter, or recursion inside an `except` block — would evade both patterns. (Also, `2 \*\*` only matches the spaced form; `2**n` would slip through.) Reading the actual subprocess-invocation function would close this gap.
- `reasons/mcp_client.py` — the real module behind the shim — was never opened.
- **Implicit SDK retries**: the Anthropic and OpenAI clients that LangChain wraps retry transient HTTP errors by default (`max_retries` constructor parameter). If defaults are active, *API-based* models get some retry below the application layer — invisible to a repo grep — but the *CLI-based* models (raw subprocesses) get nothing unless the CLIs retry themselves. The observed code never configures `max_retries`, so this would be unconfigured default behavior, not repo logic.
- The observations don't state the grep scope (all files vs. `*.py` only), so non-Python config can't be fully ruled out — though nothing in the observed `pyproject.toml` hints at it.

## Practical Implication

A rate-limit response, network blip, or CLI crash surfaces directly to the caller. Since the cost tracker's threading lock implies concurrent LLM calls are anticipated, this is worth flagging: parallel LLM calls with zero backoff are a classic recipe for tripping provider rate limits.

---

## Topics to Explore

- [file] `reasons/llm.py` — Lines 60–333 weren't inspected; read the subprocess invocation and LangChain call sites to confirm how failures surface and close the "keyword-free retry loop" gap.
- [file] `reasons/mcp_client.py` — The real MCP client behind the `reasons_lib` shim; verify how transport and tool-call errors propagate with no retry layer.
- [general] `sdk-default-retries` — LangChain's ChatAnthropic and the OpenAI SDK retry transient errors internally by default; determine whether those defaults are active since the repo never sets `max_retries`.
- [general] `failure-propagation` — With no retry layer, trace what a non-zero exit from the `claude`/`gemini` CLI or an API exception does downstream (raise vs. error dict vs. `None`).
- [file] `pyproject.toml` — The dependency manifest (empty core deps, no retry library in any extra) is the constraint to keep in mind if you decide to introduce tenacity or a hand-rolled decorator.

## Beliefs

- `llm-mcp-calls-lack-retry-backoff` — Repo-wide greps for retry keywords (`retry|backoff|tenacity|max_attempts|attempt`) and delay patterns (`time.sleep|asyncio.sleep|2 **|delay`) both return zero matches, so no LLM or MCP call is wrapped in retry or backoff logic.
- `pyproject-declares-no-retry-dependency` — `pyproject.toml` has an empty core `dependencies` list and no optional extra includes a retry library such as tenacity or backoff.
- `reasons-lib-shims-re-export-reasons-package` — `reasons_lib/llm.py` and `reasons_lib/mcp_client.py` contain only a docstring and a wildcard re-export from `reasons.llm` and `reasons.mcp_client` respectively, so all LLM/MCP logic lives in the `reasons` package.
- `llm-module-invokes-models-via-subprocess` — `reasons/llm.py` runs the `claude` and `gemini` models as CLI subprocesses defined in `MODEL_COMMANDS`, in addition to LangChain-based API providers.
- `cost-tracker-guarded-by-thread-lock` — `reasons/llm.py` guards its module-level `_cost_tracker` with `_cost_lock = threading.Lock()`, indicating concurrent LLM calls are anticipated despite the absence of rate-limit backoff.
