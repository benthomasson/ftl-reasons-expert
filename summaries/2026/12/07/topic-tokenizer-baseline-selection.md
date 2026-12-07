---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Decide whether the measured ratio should be reported against `cl100k_base`, `o200k_base`, or Anthropic's `count_tokens`, since `chars/token` is not tokenizer-independent and the choice determines which model's budget error you're actually quantifying.

# Decision: Which tokenizer should the measured `chars/token` ratio be reported against?

## What the codebase actually measures today

- **`reasons/compact.py`** is the only place with a true *token* budget. Its docstring at `compact.py:32` explicitly says `budget: Maximum token budget (chars/4 BPE approximation)`, and `estimate_tokens` (referenced at `compact.py:64`, `76-77`) is a chars/4 heuristic with **no tokenizer target**. So the "measured ratio" you'd benchmark against is really "how far off is chars/4 from reality?"
- **`reasons/derive.py:_build_beliefs_section`** is a *belief-count* budget (`max_beliefs`), not a token budget. The tests in `tests/test_derive_budget.py` count entries (`_count_agent_shown`, `_count_local_shown`), not tokens. So the ratio question does **not** apply to this path — only `compact.py` does.
- **`reasons/llm.py`** routes to multiple model families, but the default and dominant path is Anthropic:
  - `MODEL_COMMANDS` (`llm.py:60-63`) lists `claude` first.
  - `invoke_model` defaults to `model="claude"` (`llm.py:249`).
  - The API paths (`api:`, `vertex:`) both construct Anthropic clients (`llm.py:212`, `llm.py:226`).
  - OpenAI (`openai:`) and Gemini (`gemini`/`gemini:`) are opt-in alternatives.
- **Ground-truth token counts already exist** for the CLI path: `_parse_cli_json` (`llm.py:118-160`) records provider-reported `input_tokens`/`output_tokens` from `--output-format json` into `_cost_tracker`. Claude reports real Anthropic tokenizer counts; Gemini reports its own.

## The decision

**For the default/primary benchmark target, report against Anthropic's `count_tokens`. Use `o200k_base` only as a parallel column when `openai:*` models are in scope. Do not use `cl100k_base`.**

### Why Anthropic (`count_tokens`) is the primary reference
1. The `chars/4` heuristic in `compact.py` has no tokenizer target — the only sensible reference is *the tokenizer actually used by the models you run*. The default model is Claude (`llm.py:60`, `llm.py:249`), so the "budget error" you're quantifying is Anthropic's tokenizer vs chars/4.
2. The Anthropic SDK is already a supported dependency (`pyproject.toml:19`, `api = ["langchain-anthropic>=0.3"]`), so `count_tokens` is available without new installs.
3. The CLI JSON path (`_parse_cli_json`, `llm.py:118-160`) already reports Anthropic's true counts. Reporting `count_tokens` lets you cross-check the automated `_cost_tracker` against the offline benchmark — a consistency check the codebase doesn't currently have.
4. Belief IDs like `agent-a:belief-1` (from `derive.py:_detect_agents`, `derive.py:130-143`) are hyphenated/colon-delimited; these tokenize differently across families, so a generic "chars/token" number is only meaningful if pinned to one tokenizer.

### Why `o200k_base` is the secondary column
- `o200k_base` is the tokenizer for modern OpenAI models (GPT-4o/4.1/o-series), which is what `openai:*` in `_invoke_openai` (`llm.py:222-235`) would use.
- If you benchmark only against `cl100k_base` you'd be measuring a legacy tokenizer that the OpenAI default in this codebase wouldn't hit.
- **However**: `pyproject.toml` has **no `tiktoken` dependency**. Adding `o200k_base` or `cl100k_base` requires a new optional dev dependency. The decision is easy; getting `cl100k`/`o200k` counts requires new tooling.

### Why not `cl100k_base`
- It's the legacy tokenizer (GPT-3.5/4-0314). Nothing in `llm.py` routes to models using it — `openai:*` is documented as using the Responses API (`llm.py:224`), which uses newer tokenizers.
- Benchmarking against `cl100k_base` would quantify budget error for a model family this repo does not support, which is a wasted measurement.

### Caveat: Gemini path
Gemini (`gemini`/`gemini:` in `MODEL_COMMANDS`, and `resolve_model_cmd` at `llm.py:180-186`) uses a third, different tokenizer. Neither `count_tokens`, `cl100k_base`, nor `o200k_base` matches it. Either exclude Gemini from the ratio report, or add a per-provider breakdown — the `_parse_cli_json` gemini branch (`llm.py:131-141`) already aggregates provider-reported tokens, so the data is available.

## Gaps in the observations
- **No benchmark harness** appears in the search results. There is no existing file measuring `chars/token`, so the "measured ratio" is something you'd add; the observations only let us decide *what reference to hit*.
- **`tiktoken` is absent** from `pyproject.toml`; if `o200k_base` is required, add it as a test/dev optional-dep.
- The `storage.py` "tokenizer" hits (`storage.py:17`, `157`) are SQLite FTS5 tokenizer migrations (splits on hyphens), **not** an LLM tokenizer — do not confuse them with `count_tokens`/`tiktoken`.

## Topics to Explore

- [file] `reasons/compact.py` — The only place with a token budget; contains the `chars/4` approximation whose error you're quantifying
- [function] `reasons/llm.py:_parse_cli_json` — Extracts provider-reported `input_tokens`/`output_tokens` from CLI JSON; the ground-truth comparator for Anthropic's `count_tokens`
- [function] `reasons/llm.py:invoke_model` — Dispatches to claude/gemini/ollama/openai/api/vertex; shows which model families the ratio must cover
- [file] `pyproject.toml` — Enumerates optional deps; no `tiktoken` today, so adding `cl100k_base`/`o200k_base` requires a new extra
- [general] `tokenizer-benchmark-harness` — No benchmark exists in the codebase; you'll add one that runs `count_tokens` (and optionally `o200k_base`) over real prompts from `derive.py`/`compact.py`

## Beliefs

- `compact-uses-chars-per-4-approximation` — `compact.py:32` documents token budget as `chars/4 BPE approximation`, with no tokenizer-specific target
- `llm-default-is-anthropic-claude` — `invoke_model` defaults to `claude` (`llm.py:249`), and both `api:`/`vertex:` branches build Anthropic LangChain clients
- `cli-json-yields-ground-truth-tokens` — `_parse_cli_json` (`llm.py:118-160`) records provider-reported `input_tokens`/`output_tokens` into `_cost_tracker`
- `no-tiktoken-dependency` — `pyproject.toml` lists no `tiktoken`; `cl100k_base`/`o200k_base` are unavailable without adding an optional extra
- `storage-tokenizer-is-fts5-not-llm` — `storage.py:17,157` refer to SQLite FTS5 hyphen-splitting, unrelated to `count_tokens`/`tiktoken`
- `derive-budget-is-belief-count-not-tokens` — `_build_beliefs_section` (`derive.py:222`) budgets by `max_beliefs` count; the chars/token ratio only applies to `compact.py`
- `anthropic-count-tokens-matches-cli-usage` — For the default `claude` path, Anthropic's `count_tokens` should reconcile with the CLI-reported `usage.input_tokens` captured by `_parse_cli_json`
