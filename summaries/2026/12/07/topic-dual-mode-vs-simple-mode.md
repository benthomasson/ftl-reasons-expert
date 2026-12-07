---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Compare how many LLM calls each mode makes, and under which inputs dual mode short-circuits versus runs all three.

## Call-count comparison

| Mode / condition | LLM calls | Evidence |
|---|---:|---|
| Simple mode, `simple=True, dual=False` | 1 | `reasons/ask.py` defines `SIMPLE_ASK_PROMPT` / `build_simple_prompt()` as a single-pass synthesis prompt with no tool section. `ask()` exposes `simple` at `reasons/ask.py:384`. |
| Normal mode, `simple=False, dual=False` | Variable: at least 1, more if the model requests tools | The module docstring says `ask` “optionally synthesizes an answer via an LLM with a tool loop.” `ASK_PROMPT` allows JSON tool calls, and `FINAL_ASK_PROMPT` is a no-tool final synthesis prompt. The exact number depends on how many `search_beliefs` rounds the model requests. |
| Dual mode, invalid config: `dual=True` and falsey `sources_db` | 0 | `reasons/ask.py:403-404` raises `ValueError("--dual requires --full-sources")` before entering the dual branch. `tests/test_ask.py:813-818` verifies this behavior. |
| Dual mode, valid config: `dual=True` and truthy `sources_db` | 3 in the observed tested path (`simple=True`) | `reasons/ask.py:394` documents dual as “run TMS and FTS RAG in separate calls, then merge the two.” `tests/test_ask.py:792` is named `test_dual_calls_three_times`, and the call at `tests/test_ask.py:808` passes `simple=True, dual=True`. |

## Dual short-circuit vs. three-call behavior

From the observations, the only explicit short-circuit in dual mode is configuration validation:

- `dual=True` with no/falsey `sources_db` short-circuits immediately with `ValueError("--dual requires --full-sources")` at `reasons/ask.py:403-404`. This means **zero LLM calls**.
- `dual=True` with a truthy `sources_db` enters the branch at `reasons/ask.py:406` and, per the docstring at `reasons/ask.py:394`, runs the two retrieval paths separately and then merges them.
- The test `test_dual_calls_three_times` at `tests/test_ask.py:792` confirms three LLM invocations for the tested dual path. The test call at `tests/test_ask.py:808` uses `simple=True, dual=True`, so `simple=True` does **not** reduce dual mode to a single call; dual mode still performs the three-call TMS + FTS + merge sequence in that test.
- `natural=True` does not appear to affect call count. `test_dual_propagates_natural` at `tests/test_ask.py:820` checks prompt propagation, not an extra call.

Important limitation: the provided `reasons/ask.py` excerpt stops at line 200, while the dual branch begins around line 406. Also, the repository search for `short-circuit` returned zero matches. Therefore, the observations do **not** show any data-dependent short-circuit such as “if one RAG side returns no results, skip the merge call.” To verify that, we would need the full body of `ask()` after `reasons/ask.py:406` and the complete dual tests around `tests/test_ask.py:792-839`.

Also note: the `--any` / `any_mode` tests refer to TMS justification expansion in `reasons/api.py`, not to `ask()` LLM call counts.

## Topics to Explore

- [file] `reasons/ask.py` — Contains the `ask()` mode dispatch, including the `dual` branch at line 406 and the simple/normal prompt selection logic.
- [function] `reasons/ask.py:ask` — The function that decides between simple, normal tool-loop, and dual execution paths.
- [file] `tests/test_ask.py` — Has the three-call dual test, the missing-`sources_db` validation test, and natural-language propagation test.
- [general] `tool-loop-call-count` — Explores how many LLM calls normal non-simple mode makes when the model emits `search_beliefs` tool requests.
- [file] `reasons/cli.py` — Shows the `--dual` CLI flag at line 3819 and how `args.dual` is passed into `ask()` at line 1446.

## Beliefs

- `dual-requires-sources-db` — `ask(..., dual=True)` raises `ValueError("--dual requires --full-sources")` when `sources_db` is falsey, before any LLM call.
- `dual-runs-three-llm-calls-in-tested-simple-path` — `test_dual_calls_three_times` calls `ask` with `simple=True, dual=True` and expects three model invocations.
- `simple-mode-uses-single-pass-prompt` — Simple mode is built from `SIMPLE_ASK_PROMPT`, which contains no tool-call section and represents one synthesis pass.
- `normal-mode-has-variable-call-count` — Non-simple, non-dual asks use `ASK_PROMPT` and can make additional LLM calls when the model requests tool searches.
- `short-circuit-search-found-no-matches` — The observed search for explicit “short-circuit” terminology returned zero matches, so no named short-circuit besides the `sources_db` guard is visible in the provided data.
