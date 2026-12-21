---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Find the authoritative constant definition and any prompt-formatting usage.

# Prompt Constants: Authoritative Definitions and Formatting Usage

## The short version

This codebase cleanly separates **prompt authorship** from **prompt transport**, and the observations confirm the split:

- **Transport** lives in `reasons/llm.py` (327 lines). `reasons_lib/llm.py` is *not* a second implementation — it's a 3-line backwards-compatibility shim whose docstring literally says *"use `from reasons.llm` instead"* and whose only statement is `from reasons.llm import *`. So **`reasons/llm.py` is the authoritative LLM module**. Its one notable uppercase module constant is `MODEL_COMMANDS` (CLI argv prefixes for `"claude"` and `"gemini"`), alongside a thread-safe cost tracker (`_cost_tracker`, `reset_cost_tracker()`, `get_cost_summary()`, `format_cost_summary()`). It defines **zero** prompt templates.
- **Prompt authorship** is distributed. All 15 `*_PROMPT` constants are defined at module scope in the domain modules under `reasons/`, and each one is formatted via `str.format()` at call sites **in the same file that defines it**. There is no central prompt registry, and no constant is defined twice — so each definition site in the table below is the single authoritative source. If you arrived here chasing a specific symbol, match it against the table; every constant resolves to exactly one line.

## Constant-by-constant map

| Constant | Authoritative definition | Formatting call site(s) | Notes |
|---|---|---|---|
| `ASK_PROMPT` | `reasons/ask.py:21` | `ask.py:146` | `return ...format(...)` style |
| `FINAL_ASK_PROMPT` | `reasons/ask.py:56` | `ask.py:168` | defined before `SIMPLE_ASK_PROMPT`, formatted last |
| `SIMPLE_ASK_PROMPT` | `reasons/ask.py:80` | `ask.py:104` | |
| `FTS_RAG_PROMPT` | `reasons/ask.py:268` | `ask.py:327` | `.format(context=context, question=question)` |
| `MERGE_PROMPT` | `reasons/ask.py:294` | `ask.py:333` | kwargs truncated in the capture |
| `CONTRADICTION_PROMPT` | `reasons/contradictions.py:15` | `contradictions.py:168` **and** `:244` | both `.format(beliefs=beliefs_text)` — one template, two code paths |
| `DERIVE_PROMPT` | `reasons/derive.py:21` | `derive.py:539` | **fallback, not a direct format**: `template = prompt_template or DERIVE_PROMPT` |
| `PROPOSE_UPDATE_PROMPT` | `reasons/propose_update.py:30` | `propose_update.py:320` | `.format(beliefs=beliefs_text)` |
| `EXTRACT_PROMPT` | `reasons/repair.py:19` | `repair.py:173` | |
| `MATCH_PROMPT` | `reasons/repair.py:41` | `repair.py:195` | |
| `TRIAGE_PROMPT` | `reasons/repair.py:67` | `repair.py:250` | |
| `SOFTEN_PROMPT` | `reasons/repair.py:108` | `repair.py:262` | |
| `REPAIR_PREMISES_PROMPT` | `reasons/repair_premises.py:14` | `repair_premises.py:115` | `.format(premises=prompt_text)` |
| `REPORT_BELIEF_PROMPT` | `reasons/report_belief.py:6` | `report_belief.py:175` | `.format(data=data_text)` |
| `REPORT_GATED_PROMPT` | `reasons/report_gated.py:11` | **none among the listed matches** | see truncation caveat below |

## Formatting idioms

Two call-site shapes appear:

1. **Assign-then-send** (most modules): `prompt = X_PROMPT.format(...)` — build the string, then hand it to the `reasons/llm.py` transport (`contradictions.py:168/244`, `repair.py:173/195/250/262`, `repair_premises.py:115`, `report_belief.py:175`, `ask.py:327/333`).
2. **Return-formatted** (`ask.py` helpers): `return X_PROMPT.format(...)` directly (`ask.py:104`, `:146`, `:168`).

Two structural outliers are worth calling out:

- **`derive.py:539` is the only injection point** in the entire sweep: `template = prompt_template or DERIVE_PROMPT` means a caller-supplied template can replace the module default. Everywhere else, the constant is hardwired into its `.format()` call.
- **`contradictions.py` shares one template across two paths** (`:168` and `:244`), both with `beliefs=beliefs_text`.

Partial placeholder contracts are inferable from the visible kwargs: `FTS_RAG_PROMPT` takes `{context}`/`{question}`; `CONTRADICTION_PROMPT` and `PROPOSE_UPDATE_PROMPT` take `{beliefs}`; `REPAIR_PREMISES_PROMPT` takes `{premises}`; `REPORT_BELIEF_PROMPT` takes `{data}`.

## Caveats — where the tool results are misleading

Three of the observations need correction or hedging:

1. **`module_constants_in_reasons_llm` returned 0 matches, but that's a false negative.** The pattern `^[A-Z][A-Z0-9_]+\s*=` should match `MODEL_COMMANDS = {`, which is plainly visible in the file read — the `^` anchor almost certainly wasn't applied per-line (no MULTILINE mode), so it only tested the first line of the file. Trust the file read, not this result.
2. **`find_prompt_formatting_call_sites` (`.format\(`) returned 0 matches, which contradicts observation 1** (e.g., `ask.py:104` is literally `return SIMPLE_ASK_PROMPT.format(`). Its scope isn't stated: if it was scoped to the two llm modules, the negative result is meaningful — *the transport layer never formats prompts, it only ships them* — but as a repo-wide search it simply failed. Use the PROMPT sweep as the source of truth for formatting sites.
3. **The repo-wide PROMPT search was truncated: `total_count: 48` but only 30 matches listed.** The unlisted 18 could contain `REPORT_GATED_PROMPT`'s consumer, references in other files (tests, CLI, imports), or additional usage sites. So "no format site for `REPORT_GATED_PROMPT`" is *not established* — it's just absent from the shown slice.

Similarly minor: the import scan of `reasons/llm.py` reports no from-imports, but the file read shows four try/except-guarded imports (`langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, `openai`) — the scanner skipped guarded imports.

## What the observations don't cover

- **Template bodies** — only the opening `"""` line of each constant was captured; the actual `{...}` placeholders can't be verified against the format kwargs yet.
- **`reasons/llm.py` lines 100–327** — the invocation functions that receive these formatted prompts (including the `'claude:<model>'`, `'ollama:<model>'`, `'api:<model>'`, `'vertex:<model>'` parsing promised in the docstring) are below the read window.
- **Kwargs of the multi-line `.format()` calls** at `ask.py:104/146/168/333` and `repair.py:173/195/250/262` were truncated mid-call.
- **The consumer of `REPORT_GATED_PROMPT`** — unknown given the truncation noted above.

## Topics to Explore

- [file] `reasons/ask.py` — The prompt-densest module (5 constants, 5 format sites, lines 21–333); trace how `SIMPLE_ASK_PROMPT`, `ASK_PROMPT`, and `FINAL_ASK_PROMPT` relate as a pipeline, and how FTS-RAG feeds `MERGE_PROMPT`.
- [file] `reasons/derive.py` — Line 539's `prompt_template or DERIVE_PROMPT` is the only injectable template in the sweep; find the enclosing function's signature and which callers pass a custom template.
- [file] `reasons/report_gated.py` — `REPORT_GATED_PROMPT` is defined at line 11 but no format site appeared among the 30 listed matches; locate its consumer (likely among the 18 truncated matches of the 48-match search).
- [function] `reasons/llm.py:get_cost_summary` — Every prompt invocation feeds the process-wide `_cost_tracker` (guarded by `_cost_lock`); this and `format_cost_summary` are how prompt usage is metered per model.
- [general] `prompt-placeholder-contracts` — Cross-check each `.format()` kwarg (`beliefs`, `premises`, `data`, `context`, `question`) against the actual `{...}` placeholders in the template bodies to catch mismatch bugs before runtime.

## Beliefs

- `reasons-lib-llm-reexports-reasons-llm` — `reasons_lib/llm.py` is a 3-line shim whose only statement is `from reasons.llm import *`, making `reasons/llm.py` the authoritative LLM module.
- `llm-modules-contain-no-prompt-constants` — Neither `reasons/llm.py` nor its shim defines a `*_PROMPT` template; all 15 prompt constants live in the domain modules (`ask`, `contradictions`, `derive`, `propose_update`, `repair`, `repair_premises`, `report_belief`, `report_gated`).
- `reasons-llm-implements-prompt-transport` — `reasons/llm.py` ships fully-formed prompt strings to CLI subprocesses (via `MODEL_COMMANDS`) or API providers and accumulates token/cost stats in `_cost_tracker`; prompt construction happens in its callers.
- `caller-template-replaces-derive-prompt` — At `reasons/derive.py:539`, a caller-supplied `prompt_template` takes precedence, with `DERIVE_PROMPT` as the fallback — the only observed prompt constant not hardwired into its call site.
- `contradiction-prompt-has-two-format-sites` — `CONTRADICTION_PROMPT` is `.format()`-ed at both `reasons/contradictions.py:168` and `:244` with the same `beliefs=beliefs_text` kwarg, so two distinct code paths share one template.
