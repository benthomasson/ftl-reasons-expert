---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Re-run the `timeout|deadline` and `dual` searches with verified tooling, since the provided search results contradict the direct file read.

# Re-running the `timeout|deadline` and `dual` searches — verdict and findings

**Short version:** the "contradiction" between the earlier search results and the direct file reads was a tooling artifact with three distinct causes — read windows that stopped short of the matches, substring false positives, and case sensitivity. The verified re-run dissolves all of them. What it establishes: `timeout` is a single parameter with a uniform 300-second default that funnels through `reasons/llm.py:_invoke_api` and is normalized to one exception type; `dual` is a small, completely-mappable feature confined to `ask()`, its CLI flag, and its tests. One honest caveat: the `timeout|deadline` search reports 263 matches but samples only 30, so absence claims from it are not licensed. The `dual` searches are complete enumerations and do support definitive statements.

## Why the original results contradicted the file read

1. **Read windows vs. match locations.** The direct read of `reasons/llm.py` returned lines 0–200 of 327. Every `timeout` hit in that file — `llm.py:202, 212, 228, 242–243` — falls *after* the window. The read showed a file with no timeout logic; the grep showed a file built around it. Both were correct; the slices just didn't overlap. Rule of thumb: when a grep and a read disagree, compare match line numbers against the read window before distrusting either tool.
2. **Substring false positives.** Two of the 16 case-sensitive `dual` hits match only because "indi**vidual**" contains "dual": `reasons/network.py:778` ("...the summary replaces the individual nodes it covers") and `tests/test_remove_justification.py:1` ("...removing individual justifications by index"). A word-boundary search (`\bdual\b`) removes both.
3. **Case sensitivity.** The case-sensitive search found 16 hits; the case-insensitive pass (`dual|Dual|DUAL`) found 22 and is a strict superset. The diff is exactly six real feature hits the first search missed: the five `"Dual path: ..."` stderr progress messages (`ask.py:407, 411, 418, 421, 425`) and `class TestAskDual` (`tests/test_ask.py:769`). Feature audits need both passes, diffed.
4. **Truncation.** The `timeout|deadline` result reports `total_count: 263` but lists 30 matches (~11%). The dual results list every match. Treat these two searches very differently when making claims.

## Verified finding 1: `timeout|deadline` — one parameter, one funnel, one error type

- **Uniform 300s default at every entry point.** `_invoke_claude` (`ask.py:176`), `_fts_rag_answer` (`ask.py:322`), `_merge_answers` (`ask.py:331`), `ask` (`ask.py:383`), `detect_contradictions` (`contradictions.py:122`), the second contradictions entry point (`contradictions.py:184`), and `_invoke_api` (`llm.py:202`) all declare `timeout=300`.
- **Single funnel.** Callers pass it straight through as `invoke_model(prompt, model=model, timeout=timeout)` — `ask.py:328, 336, 453, 506, 554` and `contradictions.py:171, 247`. The chain terminates in `llm.py:_invoke_api` (line 202), which maps the single `timeout` onto provider-specific knobs: `ChatAnthropic(model=name, timeout=float(timeout))` (`llm.py:212`) and `request_timeout=float(timeout)` (`llm.py:228`).
- **Normalized error semantics.** `llm.py:242–243` re-raises any API exception whose class name or message contains "timeout" as `subprocess.TimeoutExpired(model, timeout)`. Callers report it uniformly — `"LLM timed out after {timeout}s"` at three separate call sites (`ask.py:455, 508, 556`). The API path deliberately mimics CLI-subprocess timeout semantics so callers can't tell which backend timed out.
- **A second, unrelated timeout class.** `reasons/hf.py:77/117` use `urlopen(req, timeout=30)` and `hf.py:157` uses `timeout=60` — HTTP fetch timeouts, 5–10× shorter and a different concern that merely shares the keyword. A verified search keeps these classes separate.
- **`deadline` is unresolved.** The pattern was the alternation `timeout|deadline`, but all 30 sampled hits match on "timeout" only. At ~11% sampling, that neither proves nor disproves `deadline` appears anywhere. A dedicated `\bdeadline\b` pass is needed if it matters.

## Verified finding 2: `dual` — a complete map of a small feature

| Match class | Hits | Location |
|---|---|---|
| Implementation | 10 | `ask.py:384–425` |
| CLI wiring | 2 | `cli.py:1572`, `cli.py:4015` |
| Tests | 8 | `test_ask.py:769–837` (`TestAskDual`) |
| Substring false positives | 2 | `network.py:778`, `test_remove_justification.py:1` |
| **Total (case-insensitive)** | **22** | |

- **Signature & semantics.** `ask(..., dual=False, ...)` (`ask.py:383–384`); docstring: "run TMS and FTS RAG in separate calls, then merge the two" (`ask.py:394`).
- **Guard.** `if dual and not sources_db: raise ValueError("--dual requires --full-sources")` (`ask.py:403–404`).
- **Flow.** Under `if dual and sources_db:` (`ask.py:406`): a recursive `ask()` for the TMS answer (`ask.py:408`, `timeout=timeout` re-passed), `_fts_rag_answer` for the FTS RAG answer (`ask.py:413`), single-answer fallbacks when either leg is empty (`ask.py:418, 421`), and the merge (`ask.py:425–427`) via `_merge_answers` (`ask.py:331`) when both are non-empty.
- **CLI.** `p.add_argument("--dual", action="store_true", ...)` (`cli.py:4015`) feeds `dual=args.dual` (`cli.py:1572`).
- **Contract tests.** `test_dual_calls_three_times` (`test_ask.py:792`), `test_dual_without_sources_db_raises` (`:813`), `test_dual_propagates_natural` (`:820`).

This is where the two searches intersect: every leg of the dual path carries the caller's `timeout` (`ask.py:408, 413, 427`), so a dual query can block for roughly 3× the timeout budget — three sequential 300s LLM calls in the worst case.

## Reconciliation with the direct reads

- **`reasons/llm.py`** — Read window 0–200 of 327; grep hits start at 202. No genuine contradiction — empty overlap. To verify, read `llm.py:195–250` specifically rather than re-reading from line 0.
- **`reasons/derive.py`** — Read window 0–200 of 697 (~29%). No `timeout`, `deadline`, or `dual` in the visible window, and the complete dual enumeration confirms derive.py contains no case-insensitive "dual" *anywhere*. But the timeout search is sampled, so "derive.py has no timeout threading" is **not** established. Telling detail: derive.py imports `subprocess` and `from . import api` yet uses neither in the visible window — its LLM invocation (and any timeout handling) almost certainly lives in lines 200–697, likely via `reasons/api.py`, which has been neither read nor searched.
- **`reasons_lib/derive.py`** — A 3-line re-export shim (`from reasons.derive import *`). It contains neither term as text, so any earlier search claiming hits there was simply wrong.

## What the observations still can't answer

- Whether `deadline` occurs anywhere in the repo.
- `reasons/derive.py` lines 200–697: does derive thread `timeout` into its LLM calls?
- `reasons/api.py`: unread and unsearched despite being derive.py's probable LLM funnel.
- What `ask.py`'s three `invoke_model` sites (453, 506, 554) correspond to — plausibly the answer, synthesis, and natural-language stages, but the observations don't show their enclosing functions.
- Whether `reasons/cli.py` registers a `--timeout` flag for `ask` (it wires `--dual` at 4015, but no cli.py timeout match appears in the 30-line sample).

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — The convergence point for all timeout handling (lines 202–243, just past the earlier read window); read it to see provider adapter selection, the `timeout`/`request_timeout` mapping, and the `subprocess.TimeoutExpired` normalization in full.
- [function] `reasons/ask.py:ask` — The `dual` orchestration (lines 383–427): recursive TMS call, `_fts_rag_answer`, empty-answer fallbacks, and the merge, plus the three `invoke_model` sites at 453/506/554 whose roles are still unlabeled.
- [file] `reasons/derive.py` — 497 of 697 lines are unread; its unused-in-window `subprocess` and `api` imports point to LLM invocation and possibly timeout threading in lines 200–697.
- [file] `reasons/api.py` — Neither read nor searched, yet imported by derive.py; may be the actual LLM funnel for derive-style commands, parallel to ask.py's `invoke_model` path.
- [general] `search-verification-hygiene` — Practices that would have prevented the original contradiction: word boundaries (`\bdual\b`), paired case-sensitive/insensitive passes, per-file counts, full match enumeration, and cross-checking match line numbers against read windows.

## Beliefs

- `llm-timeout-defaults-to-300-seconds` — Every observed LLM entry point (`ask.py:176/322/331/383`, `contradictions.py:122/184`, `llm.py:202`) declares `timeout=300` as its default.
- `dual-requires-sources-db` — `ask(dual=True)` without `sources_db` raises `ValueError("--dual requires --full-sources")` (`ask.py:403–404`), pinned by `test_dual_without_sources_db_raises` (`test_ask.py:813–818`).
- `dual-merge-path-makes-three-llm-calls` — When both legs are non-empty, dual mode issues three sequential LLM calls (TMS answer, FTS RAG answer, merge), each carrying the caller's `timeout` (`ask.py:408/413/427`), asserted by `test_dual_calls_three_times` (`test_ask.py:792`).
- `api-timeouts-normalized-to-subprocess-timeoutexpired` — `llm.py:242–243` re-raises any API exception whose name or message contains "timeout" as `subprocess.TimeoutExpired(model, timeout)`, which callers report as "LLM timed out after {timeout}s" (`ask.py:455/508/556`).
- `dual-string-appears-in-exactly-five-files` — Per the complete 22-match enumeration, the string `dual` (any case) appears only in `reasons/ask.py` (10), `reasons/cli.py` (2), and `tests/test_ask.py` (8), plus two "individual" substring false positives (`network.py:778`, `test_remove_justification.py:1`).
