---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Trade-offs between merging two retrievers via LLM vs. concatenating or picking one.

## Trade-offs between merging via LLM vs. concatenating or picking one

The `ask()` function in `reasons/ask.py` is the single entry point for all three strategies, and the choice is driven by two flags (`dual`, `sources_db`) plus fallback logic. That's useful because the trade-offs are literal code branches rather than abstract design claims.

### The three strategies, concretely

**1. Concatenate (default when `sources_db` is given, `dual=False`)**
- In the simple path, belief context and source chunks are joined into one string before a single LLM call: `beliefs_context + "\n\n## Source Documents\n\n" + sources_context` (`reasons/ask.py:456-459`).
- In the non-simple tool-loop path, `sources_suffix` is stored once and re-attached every iteration through the `_full_context()` closure (`reasons/ask.py:442-452`), which `test_sources_survive_tool_call` in `tests/test_ask.py` specifically asserts (source text must not be lost after a `search_beliefs` tool call).
- One LLM call (or one tool-loop), one prompt, one synthesis.

**2. Merge via LLM (`dual=True`, requires `sources_db`)**
- Delegates to two *independent* synthesis runs, then a third `_merge_answers` call (`reasons/ask.py:402-427`, helper at `reasons/ask.py:331`).
- The `MERGE_PROMPT` (`reasons/ask.py:289-320`) gives the model explicit merge instructions: combine both, prefer "the more specific/detailed version" on overlap, preserve both `[belief-id]` and `[filename]` citations, and **"note the disagreement"** on contradiction.
- Cost is explicitly documented in the docstring: 3 LLM calls with `simple=True`, up to 5 with `simple=False` (3 TMS rounds + FTS + merge), "Timeout applies per call" (`reasons/ask.py:394-398`).

**3. Pick one**
- `no_synth=True` returns raw FTS output from `api.search` (`reasons/ask.py:409`), skipping synthesis entirely, and is covered by `TestAskNoSynth` in `tests/test_ask.py`.
- More interestingly, *dual mode degrades to pick-one* via short-circuits at `reasons/ask.py:415-423`:
  - `tms_empty and not fts_empty` → return the FTS answer directly.
  - `fts_empty and not tms_empty` → return the TMS answer directly.
  - Both empty → `NO_BELIEFS_MSG`.
- Only when both succeeded does the code pay for the merge call.

### The trade-offs those branches encode

| Dimension | Concatenate | Merge (dual) | Pick one |
|---|---|---|---|
| LLM calls | 1 (+ tool loop) | 3–5 | 0–1 |
| Latency ceiling | ~1× `timeout` | ~`n_calls` × `timeout` (line 398) | ≤1× |
| Cost | Low | High (extra synthesis + merge prompt over two full answers) | Minimal |
| Cross-retriever reconciliation | Implicit — model sees both in one context | **Explicit** — dedicated prompt line on contradictions | None |
| Attention / context pressure | Belief metadata (`**Status:**`, justifications) sits next to raw chunk text — the shared prompt has to juggle two citation styles | Each sub-answer is scoped to its own retrieval style; the merge prompt only sees clean answer text | N/A |
| Failure isolation | One bad model response loses both signals | Each side has its own empty/timeout handling before merge | N/A (fail closed) |
| Citation fidelity | Mixed `[belief-id]` + `[filename]` in one answer without merge instructions to sort them | Preserved by explicit rule in `MERGE_PROMPT` | Whichever retriever is picked |
| Sensitivity to only-one-retriever-hit | Model may still be pulled by the empty side | Neutralized — early exit at lines 415-423 | Natural |

### The core design tension the code is expressing

- **Concatenation is cheap but lets the model do the merging implicitly.** It's placed in the same prompt as the tool-loop machinery (`_full_context` at `reasons/ask.py:452`), so the model has to reconcile structured beliefs with unstructured chunks *while also* deciding whether to make a tool call. That's a heavy simultaneous responsibility.
- **LLM merge is principled but expensive.** `_merge_answers` isolates the reconciliation step from retrieval entirely — the merge model sees only two synthesized answers, not raw metadata. That's why `MERGE_PROMPT` can say "do not add information that neither answer contains" and "use the more specific/detailed version" with a reasonable chance of the model obeying. But you pay 2× the answer-synthesis cost plus a merge call, and per-call timeouts multiply.
- **Pick-one is the fallback the code actually leans on.** The dual branch is really "try both, but only merge if both produced something." So even the dual path is a pick-one strategy in the common case where one retriever (usually FTS if the belief network is thin, or vice versa) comes up empty.

### What's conspicuously *not* in the code

- There's no routing logic that picks between strategies based on question type — the caller chooses via flags (`dual`, `simple`).
- No cost ceiling or automatic fallback from dual → concatenate when a budget is exceeded; the only automatic downgrade is empty-answer short-circuiting (`reasons/ask.py:415-423`).
- `MERGE_PROMPT` uses `{answer_tms}` / `{answer_fts}` placeholders directly — there's no truncation guard if either answer is enormous.
- The visible `tests/test_ask.py` slice (first 500 of 840 lines) doesn't include a dual-mode test; the truncation cuts off before covering `_merge_answers`. So the merge path's behavior is specified by the code and prompt, not (in this observation) by tests.

## Topics to Explore

- [function] `reasons/ask.py:_merge_answers` — The isolated reconciliation step; check whether any callers besides `ask(dual=True)` use it and how failures are surfaced.
- [file] `tests/test_ask.py` — The remaining ~340 lines likely contain dual-mode tests and merge-prompt assertions; worth confirming expected behavior for contradictions and citation preservation.
- [file] `reasons/llm.py` — `invoke_model` cost-tracking (`_record_cost`, `get_cost_summary`) quantifies the "3–5 calls vs. 1 call" trade-off at runtime; useful for measuring merge cost.
- [general] `dual-mode-latency-budget` — No config exposes a total timeout across the 3–5 calls in dual mode; worthwhile to check whether callers (CLI `--dual` at `reasons/cli.py:3754`) wrap it with an outer deadline.
- [function] `reasons/ask.py:ask` — The early-exit logic at lines 415-423 is the actual "pick one" implementation; understanding its empty-string contracts (`NO_BELIEFS_MSG`, `"No relevant documents found for this question."`) matters for anyone extending the retriever set.

## Beliefs

- `dual-requires-sources-db` — `ask(dual=True)` raises `ValueError("--dual requires --full-sources")` when `sources_db` is not supplied (`reasons/ask.py:403-404`).
- `dual-produces-three-to-five-llm-calls` — Dual mode makes 3 LLM calls with `simple=True` and up to 5 with `simple=False`, as documented in `ask`'s docstring (`reasons/ask.py:394-398`).
- `dual-has-empty-answer-early-exit` — When only one retriever yields a non-empty answer, `ask` returns that answer directly and skips `_merge_answers` (`reasons/ask.py:415-419`).
- `concatenate-preserves-sources-across-tool-iterations` — The `_full_context()` closure re-attaches `sources_suffix` on every iteration of the non-simple tool loop (`reasons/ask.py:442-452`), asserted by `test_sources_survive_tool_call` in `tests/test_ask.py`.
- `merge-prompt-implements-contradiction-reporting` — `MERGE_PROMPT` instructs the model to "note the disagreement" when the two answers contradict and to preserve both `[belief-id]` and `[filename]` citations (`reasons/ask.py:289-320`).
- `no-synth-is-a-pick-one-path` — With `no_synth=True`, `ask` returns `api.search(...)` output directly without invoking the LLM (`reasons/ask.py:409-411`).
