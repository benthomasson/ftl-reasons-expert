---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Determine what the `if natural:` branch at `reasons/ask.py:532` does after tool-history handling.

# The `if natural:` branch after tool-history handling (`reasons/ask.py:531-532`)

**Short answer:** After a `search_beliefs` tool call's result has been recorded in `tool_history`, this branch sanitizes the *live* working context. In `natural` mode it runs `_strip_belief_metadata()` over the freshly retrieved search results stored in `beliefs_context`, removing belief IDs / truth values / justification scaffolding so that every subsequent prompt — and every fallback return — contains only plain-language belief text.

> Note on line numbers: the `natural`-occurrence and `def`-boundary searches both returned 0 matches, which is inconsistent with the visible code (tooling artifact). The numbering below is derived from the two region reads, which are mutually consistent: the `if natural:` guard sits at line 531 and the body — `beliefs_context = _strip_belief_metadata(beliefs_context)` — at line 532, matching the question's reference.

## Where it sits

The branch is inside the tool-use loop of the main ask flow (the enclosing function is almost certainly `ask` itself — the dual path at line 407 recurses into `ask` passing `natural=natural`, and the module docstring describes exactly this loop). Loop skeleton:

- **Line 492:** `for iteration in range(max_iters):` (`max_iters = MAX_ITERATIONS`, raised to ≥5 with MCP servers at line 488)
- **Lines 493–499:** build the prompt from `ctx = _full_context()` plus `tool_history`, threading `natural=natural` into `build_ask_prompt` / `build_final_prompt`
- **Line 505:** invoke the LLM; **line 513:** `extract_tool_call(response)` — a plain answer returns immediately (515–516)
- **Line 520:** the `search_beliefs` arm, where our branch lives

```python
520:        if tool_name == "search_beliefs":
521:            query = tool_call.get("query", "")
523:            result = api.search(query, db_path=db_path, format="markdown")
524:            history_result = _strip_belief_metadata(result) if natural and result else result
525:            tool_history.append({
526:                "tool_label": f'search_beliefs("{query}")',
527:                "result": history_result,
528:            })
529:            if result and result.strip() != "No results found.":
530:                beliefs_context = result
531:                if natural:
532:                    beliefs_context = _strip_belief_metadata(beliefs_context)
```

## What happens, step by step

1. **Tool-history handling (lines 524–528, already complete):** the result is appended to `tool_history`, with a natural-aware strip *already applied* to the stored copy (`history_result`).
2. **Guard (line 529):** the branch only matters when the search found something substantive — non-empty and not the literal `"No results found."`.
3. **Line 530:** the raw result **replaces** `beliefs_context` (it does not accumulate). The most recent successful search defines the "## Belief matches" section from here on.
4. **Lines 531–532:** if `natural` is true, `_strip_belief_metadata()` rewrites `beliefs_context` in place, dropping the TMS metadata (belief IDs, IN/OUT truth status, justification details) that `api.search(..., format="markdown")` emits.

## Why it matters downstream

The stripped `beliefs_context` has exactly two consumers, and both see the sanitized version:

- **Subsequent prompts.** `_full_context()` (lines 472–475) returns `(beliefs_context or "") + sources_suffix` and is called at the top of every iteration (line 493) and in the final-synthesis path (line 550). The next `build_ask_prompt`/`build_final_prompt` call — both already receive `natural=natural` — therefore gets an ID-free "Belief matches" section.
- **Fallback returns.** Every degraded exit passes context to `_beliefs_or_no_match(...)`: LLM timeout/error (lines 508, 511, 556, 559), a tool call on the final round (561), and loop exhaustion (line 564).

Together with the parallel strip on the `tool_history` copy (line 524), this guarantees that in natural mode the model never encounters a belief ID in **either** prompt channel. That *structurally* enforces the module-level rule `_CITE_RULE_NATURAL` ("Do not cite belief IDs. Answer in plain natural language.") — the model can't cite IDs that aren't in its context.

## The invariant it maintains

This branch is the in-loop half of a pattern applied everywhere `beliefs_context` is populated:

| Location | Strip |
|---|---|
| Simple path | Lines 438–439 |
| Pre-loop initial search | Lines 463–464 |
| In-loop `search_beliefs` update | Lines 531–532 |

**Invariant:** whenever `beliefs_context` is (re)filled from an FTS search and `natural` is on, it is stripped. Without line 532, a mid-loop search would reintroduce raw IDs into a natural-mode session.

## Edge cases and quirks

- **Empty/failed search:** if line 529 is false, `beliefs_context` keeps its *previous* value — stale-but-populated context survives, and the model learns of the miss only via `tool_history`.
- **MCP tools bypass it:** the `elif` arm (lines 533–544) only appends to `tool_history`; it never touches `beliefs_context`.
- **Redundant strip:** line 530 assigns the *raw* result, then line 532 strips it — recomputing `_strip_belief_metadata(result)` even though `history_result` already holds that exact value. `beliefs_context = history_result` would be equivalent.

## Gaps in the observations

- `_strip_belief_metadata`'s body was not captured. We infer it removes IDs/truth markers/justifications from the function name, the cite-rule constants, and the belief shape described in `ASK_PROMPT` ("ID, text, truth value (IN = held true, OUT = retracted)... justifications") — but the exact transformation is unverified.
- `_beliefs_or_no_match` and the prompt-builder bodies are inferred from call sites only.
- The enclosing `def` line wasn't captured (the boundary search returned no matches despite the file clearly containing functions).

## Topics to Explore

- [function] `reasons/ask.py:_strip_belief_metadata` — Defines exactly which TMS artifacts (belief IDs, IN/OUT markers, justification blocks) get removed; the entire natural-mode behavior at lines 524 and 532 hinges on this function.
- [function] `reasons/ask.py:build_ask_prompt` — Shows how `natural` swaps `_CITE_RULE` for `_CITE_RULE_NATURAL` and how `tool_history` entries are rendered into the `{tool_history}` slot of `ASK_PROMPT`.
- [function] `reasons/ask.py:_beliefs_or_no_match` — The terminal fallback on every timeout/error/exhaustion path (lines 508, 511, 556, 559, 564); determines what the user sees when synthesis fails.
- [function] `reasons/ask.py:ask` — The enclosing function's full signature; reveals how `natural` interacts with `simple`, `dual`, `no_synth`, and `mcp_servers` before the loop at line 492 is reached.
- [general] `natural-mode-leak-audit` — Trace every `natural` touchpoint (lines 438, 463, 524, 531) plus the MCP arm to confirm no path can leak belief IDs into a natural-mode answer.

## Beliefs

- `natural-mode-strips-beliefs-context-after-search` — After tool-history handling, a successful in-loop `search_beliefs` result replaces `beliefs_context` and, when `natural` is true, is passed through `_strip_belief_metadata` (reasons/ask.py:530-532).
- `natural-strip-requires-substantive-result` — The branch is gated by line 529: it runs only when the tool result is non-empty and not the literal "No results found."; otherwise `beliefs_context` retains its previous value.
- `natural-mode-strips-both-context-and-tool-history` — Lines 524 and 531-532 strip the same result for both channels, so in natural mode the LLM never sees belief IDs in either the live context or the accumulated tool history.
- `beliefs-context-feeds-prompts-and-fallbacks` — The (possibly stripped) `beliefs_context` reaches every later prompt via `_full_context()` (lines 493, 550) and every degraded exit via `_beliefs_or_no_match` (lines 508, 511, 556, 559, 564).
- `natural-strip-computes-strip-twice` — Because line 530 assigns the raw result and line 532 re-strips it, `_strip_belief_metadata(result)` is computed twice per successful natural-mode search; assigning `history_result` instead would be equivalent.
