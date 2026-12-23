---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# File: reasons/llm.py

# `reasons/llm.py` — The Shared LLM Gateway

## Purpose

This module is the **single funnel for every LLM call in the repo**. It's a leaf utility (no intra-repo imports) that hides three very different backends behind one function, `invoke_model(prompt, model, timeout) -> str`:

1. **CLI subprocess models** (`claude`, `gemini`, `ollama:`) — spawn a local CLI binary, pipe the prompt to stdin, read the response from stdout.
2. **LangChain API models** (`api:`, `vertex:`) — call Anthropic's API or Vertex AI Model Garden via LangChain adapters.
3. **OpenAI Responses API** (`openai:`) — direct `openai` client usage.

Everything downstream — `verify.py`, `review*.py`, `contradictions.py`, `repair*.py`, `report_*.py`, `propose_update.py`, `build_wiki.py`, `ask.py`, and the `cli`/`api`/`pg` front doors — depends on it, so its contract (`str` in, `str` out, exceptions as documented) is load-bearing for the whole project.

A secondary responsibility is **cost/token accounting**: a process-global accumulator (`_cost_tracker`) plus optional Langfuse tracing for the API path.

## Key Components

### Model routing table

`invoke_model` dispatches purely on the model-string prefix:

| Model string | Backend | Command / adapter |
|---|---|---|
| `claude` | subprocess | `claude -p --output-format json` |
| `claude:sonnet` | subprocess | `claude -p --model sonnet --output-format json` |
| `gemini` | subprocess | `gemini --skip-trust -o json -p ""` (empty `-p` so prompt comes via stdin) |
| `gemini:<m>` | subprocess | `gemini --skip-trust -m <m> -o json -p ""` |
| `ollama:gemma3:4b` | subprocess | `ollama run gemma3:4b` — note `split(":", 1)[1]` preserves the colon inside ollama tags |
| `openai:<m>` | OpenAI SDK | `client.responses.create(...)` in `_invoke_openai` |
| `api:<m>` | LangChain | `ChatAnthropic(model=<m>, ...)` in `_invoke_api` |
| `vertex:<m>` | LangChain | `ChatAnthropicVertex(model_name=<m>, project=..., location=...)` |

`MODEL_COMMANDS` holds only the two bare names; `resolve_model_cmd` builds the rest. It **explicitly rejects `openai:`** with a `ValueError` — a guard for direct callers, since `invoke_model` never routes `openai:` there.

### Cost tracking (global mutable state)

- `_cost_tracker` — dict with global totals (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`) and a `by_model` sub-dict.
- `_cost_lock` — `threading.Lock`; **every** read/write of the tracker goes through it.
- `reset_cost_tracker()` / `get_cost_summary()` (returns a `copy.deepcopy`, so callers can't mutate internals) / `format_cost_summary()` (human string, `""` when no calls) / `_record_cost()` (the single write path for per-call stats).

### Parsers and helpers

- `_parse_cli_json(output, model)` — unwraps CLI JSON envelopes. Gemini shape: text from `data["response"]`, tokens from `stats.models[*].tokens.{input,candidates}`, cost hard-coded `0.0`. Claude shape (the default branch): text from `data["result"]`, input tokens = `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`, cost from `total_cost_usd`.
- `_get_langfuse_handler()` — lazy singleton, checked once; returns `None` unless langfuse is installed *and* `LANGFUSE_PUBLIC_KEY` is set.
- `_invoke_api` / `_invoke_openai` — the two API backends.
- `invoke_model` — the facade and timer (uses `time.monotonic()`, records elapsed in a `finally`).

## Patterns

- **Optional-dependency feature flags**: four module-level `try/except ImportError` blocks set `_HAS_LANGCHAIN_ANTHROPIC`, `_HAS_LANGCHAIN_VERTEX`, `_HAS_LANGFUSE`, `_HAS_OPENAI`. Missing deps fail *lazily* at call time with actionable messages (`pip install 'ftl-reasons[api]'` etc.), so the core CLI path works with zero third-party installs.
- **Facade + prefix dispatch**: one public entry point, internal routing by string convention rather than a class hierarchy or plugin registry.
- **Lock-guarded accumulator**: thread-safe global stats, deep-copied on read.
- **Exception normalization**: API timeouts are re-raised as `subprocess.TimeoutExpired` so callers see one timeout type regardless of backend.
- **Lenient parsing**: `_parse_cli_json` falls back to raw stdout if JSON parsing fails — never raises for malformed output.
- **Environment sanitization**: `env = {k: v for ... if k != "CLAUDECODE"}` strips the variable that makes the `claude` CLI detect nested Claude Code execution.

## Dependencies

- **Stdlib**: `json`, `os`, `shutil`, `subprocess`, `threading`, plus lazily imported `copy` and `time` (inside functions, keeping module import cheap).
- **Optional**: `langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, `openai` — matching the `[api]`, `[vertex]`, `[openai]` extras referenced in the error messages (see `pyproject.toml`).
- **Imported by**: 14 modules in `reasons/`, plus `reasons_lib/llm.py` (likely a re-export shim for the parallel package) and `tests/test_llm.py`. Nothing in the repo imports *from* `llm.py`'s internals — everyone uses `invoke_model` and the cost-summary functions.

## Flow

CLI path (the default, `model="claude"`):

1. `resolve_model_cmd` builds the argv; `shutil.which(cmd[0])` fails fast with `FileNotFoundError`.
2. `subprocess.run(cmd, input=prompt, capture_output=True, text=True, timeout, env)` — prompt on stdin, response on stdout.
3. Non-zero exit → `RuntimeRuntime` with `result.stderr`.
4. Ollama only: strip the fragile `"Thinking...\n" / "...done thinking.\n"` wrapper (self-flagged as "Fragile" in a comment).
5. Otherwise `_parse_cli_json` extracts text and calls `_record_cost`.
6. `finally` adds elapsed to the global tracker — and to `by_model[model]` **only if that key already exists**.

API paths skip steps 1–5: `_invoke_api` constructs a fresh LangChain chat object per call, attaches the Langfuse callback if present, invokes, and flattens Anthropic's list-of-content-blocks response into a string. `_invoke_openai` walks `response.output` for `message` items and concatenates `part.text`, then records tokens with `cost_usd=0.0` (no pricing data).

## Invariants

- **Return contract**: `invoke_model` always returns plain response text (`str`); callers never see JSON envelopes or content-block lists.
- **Timeout default**: 300s everywhere, passed through to both `subprocess.run` and the API clients (`float(timeout)` for LangChain).
- **Ollama output is raw** — no JSON parsing, no cost recording, thinking-marker stripping is best-effort and version-dependent.
- **Cost stats only cover backends that report usage**: `calls`/tokens come exclusively from `_parse_cli_json` (claude/gemini) and `_invoke_openai`. **`ollama:`, `api:`, and `vertex:` calls record zero tokens and don't increment `calls`** — they only add to global `elapsed_seconds`. If you're auditing spend, this tracker undercounts API usage.
- **Per-model elapsed time is conditional**: it's only recorded when the model already has a `by_model` entry, i.e. only after a successful cost-recorded call. A failed `claude` call contributes global elapsed but creates no per-model row.
- **`resolve_model_cmd` is not for API models**: `api:`/`vertex:` fall through to the "Unknown model" `ValueError` if called directly — the dispatch in `invoke_model` is what protects them.
- **Langfuse tracing covers only the LangChain path** (`api:`/`vertex:`), not CLI or OpenAI.

## Error Handling

| Condition | Exception raised |
|---|---|
| CLI binary not in PATH | `FileNotFoundError` |
| CLI exits non-zero | `RuntimeError(f"{model} failed: {stderr}")` |
| Subprocess exceeds timeout | `subprocess.TimeoutExpired` |
| LangChain call times out (name/message contains "timeout") | `subprocess.TimeoutExpired` (normalized, chained via `from exc`) |
| LangChain call fails otherwise | `RuntimeError(f"{model} failed: {exc}")` |
| Optional dep missing | `ImportError` with `pip install 'ftl-reasons[...]'` hint |
| `GOOGLE_CLOUD_PROJECT` unset for `vertex:` | `RuntimeError` |
| Unknown model name in `resolve_model_cmd` | `ValueError` listing available patterns |
| CLI stdout isn't valid JSON | **Not an error** — raw stdout returned |

Note the deliberate asymmetry: infrastructure failures raise, but malformed model *output* degrades gracefully to raw text. Also, exceptions mid-call still run the `finally` timer, so wall-clock cost of failures lands in global `elapsed_seconds`.

---

## Topics to Explore

- [file] `tests/test_llm.py` — See how the subprocess and API paths are faked (PATH-stub CLIs vs. monkeypatching) and which cost-tracking gaps are intentional.
- [file] `reasons_lib/llm.py` — The parallel-package importer; clarifies the `reasons/` vs `reasons_lib/` split and whether this is a shim or a divergent copy.
- [file] `reasons/verify.py` — A representative consumer; shows how prompts are constructed and how the plain-text return contract is parsed downstream.
- [file] `reasons/cli.py` — Where model strings originate from user flags and where `format_cost_summary()` is surfaced at the end of a run.
- [general] `cli-json-contracts` — The claude CLI (`result`/`usage`/`total_cost_usd`) and gemini CLI (`response`/`stats.models`) output schemas this parser depends on; version drift here breaks cost tracking silently.

## Beliefs

- `invoke-model-dispatches-on-model-prefix` — `invoke_model` routes `api:`/`vertex:` to LangChain, `openai:` to the OpenAI Responses API, and all other model strings to a subprocess CLI.
- `cost-tracking-requires-usage-reporting` — `_cost_tracker["calls"]` and token totals only include claude/gemini CLI calls with parseable JSON usage and OpenAI calls; `ollama:`, `api:`, and `vertex:` invocations contribute only global elapsed time.
- `invoke-model-returns-plain-text` — The public contract is a plain response-text string; JSON envelopes from CLIs are unwrapped internally by `_parse_cli_json`, which falls back to raw output on parse failure.
- `api-timeout-normalized-to-subprocesstimeoutexpired` — Exceptions from LangChain whose class name or message contains "timeout" are re-raised as `subprocess.TimeoutExpired`, giving all backends a uniform timeout exception.
- `cli-subprocess-env-strips-claudecode` — CLI subprocesses run with the `CLAUDECODE` environment variable removed, preventing the claude CLI from detecting nested Claude Code execution.
