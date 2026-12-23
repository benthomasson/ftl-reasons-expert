---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Diff: tests/test_ask.py (7eb03e1f)

**Step 1: Relevance check — RELEVANT.** The renamed test `test_unknown_tool_continues_loop` and its new assertions appear verbatim in the current `tests/test_ask.py`, and the corresponding source behavior is confirmed in `reasons/ask.py`: `extract_tool_call`'s docstring (line 116) documents implicit `search_beliefs` handling, the normalizing returns sit at lines 139–141, and the tool dispatch checks `tool_name == "search_beliefs"` at line 536.

**What this change reveals:**

The test rename captures a behavioral contract change in `ask()`'s tool loop. Previously, a parsed tool call with an unrecognized name (`{"tool": "unknown_tool", ...}`) caused the loop to return immediately, echoing the tool-call text into the output (the old test asserted `"unknown_tool" in result`). The commit message ties this to a "tool-leak pattern" responsible for ~13% of eval failures. After the change, an unrecognized tool name is skipped and the loop continues. Because the test's mock returns the same unknown tool call on *every* invocation, the test also pins down the loop's termination contract: the loop is bounded, and when the final (tool-definition-free) synthesis response is itself a tool call, `ask()` falls back via `_beliefs_or_no_match(ctx)` (ask.py lines 580–581), returning either the accumulated beliefs ("Alpha") or the no-match message — hence the lenient `or` assertion.

The wider commit (only the test hunk shown here) additionally establishes the retrieval-side design: FTS5 queries are now OR-combined with BM25 ranking rather than AND-matched, LIMIT raised 20→50 with a preserved relaxation-fallback budget, `extract_tool_call()` normalizes implicit `{"query": ...}` and tool-name-as-key `{"search_beliefs": ...}` formats, and the loop accumulates beliefs across search rounds. It also fixed `_invoke_api()` to join text blocks when ChatAnthropic returns list content.

## Beliefs

- `ask-loop-continues-on-unknown-tool` — A parsed tool call with an unrecognized tool name does not return from `ask()`'s tool loop; the loop continues to the next LLM call instead of exiting early (previously the raw response containing the tool name was returned).

- `ask-never-leaks-tool-calls` — `ask()` never returns tool-call JSON to the caller: when the final tool-free synthesis response is itself a tool call, it returns `_beliefs_or_no_match(ctx)` — the accumulated beliefs or a "No matching beliefs" message — instead (ask.py lines 580–581; tests also assert `"search_beliefs" not in result`).

- `extract-tool-call-normalizes-implicit-tool-formats` — `extract_tool_call()` normalizes `{"query": "..."}` (no "tool" key) and `{"search_beliefs": "..."}` (tool name as JSON key, seen in qwen4 output) into `{"tool": "search_beliefs", "query": ...}`, and also handles XML-wrapped tool calls and JSON with trailing text via `raw_decode` (ask.py lines 116, 139–141).

- `fts-search-uses-or-bm25-ranking` — `ask()`'s FTS5 belief search combines query terms with OR and ranks by BM25 instead of AND-matching, returns up to 50 results (raised from 20 so gold beliefs aren't cut off), and retains a bounded relaxation-fallback budget to prevent combinatorial explosion.

- `ask-loop-accumulates-beliefs-across-searches` — The ask tool loop appends each `search_beliefs` round's results to the context (tool history surfaced as "Additional search results" in `build_ask_prompt`) rather than replacing prior results, so subsequent searches build on earlier findings.

## Belief Maintenance Signals

No existing beliefs were found covering this area — `reasons_search` for "FTS search ask tool search_beliefs" and the broader "search" both returned no results, so no belief IDs can be referenced. However, the following *kinds* of beliefs, had they existed, would now be stale:

- Any belief describing `ask()`'s FTS search as AND-matching all query terms or capping results at 20 — the switch to OR+BM25 with LIMIT 50 changes both matching semantics and the result budget.
- Any belief describing an unknown tool name as terminating the ask loop and appearing in the output — the old test `test_unknown_tool_returns_response` (asserting `"unknown_tool" in result`) encoded exactly this contract, which `test_unknown_tool_continues_loop` now inverts.
- Any belief describing each search round as replacing prior results — the loop now accumulates beliefs across rounds.
