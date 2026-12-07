---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explores how `natural=True/False` affects prompts across simple, final, and tool-loop synthesis paths.

`natural` is not a separate synthesis path. It is a boolean that changes **what the prompt says** and **what belief text is fed into the prompt** before any of the three synthesis paths runs.

The two core mechanisms are:

1. **Citation-rule substitution**
   - `_CITE_RULE_NATURAL = "- Do not cite belief IDs. Answer in plain natural language."` at `reasons/ask.py:19`
   - The default rule is `_CITE_RULE`, which asks the model to cite belief IDs in brackets.
   - Every prompt builder formats its `{cite_rule}` placeholder with one of those two strings:
     - `build_simple_prompt` at `reasons/ask.py:102`, substitution at `reasons/ask.py:107`
     - `build_ask_prompt` at `reasons/ask.py:130`, substitution at `reasons/ask.py:150`
     - `build_final_prompt` at `reasons/ask.py:156`, substitution at `reasons/ask.py:172`

2. **Belief-context sanitization**
   - `_strip_belief_metadata` at `reasons/ask.py:184` removes structured TMS presentation details: `###` headers, `**Status:**`, `**Source:**`, `**Depends on:**`, `**Justification:**`, related-node metadata, metadata bullet lines, and `---` separators.
   - The `ask()` docstring at `reasons/ask.py:392-393` says `natural` “strip[s] belief IDs, status markers, and justification metadata from context, presenting beliefs as plain natural language.”
   - In `ask()`, matches at `reasons/ask.py:439`, `464`, and `525` show `_strip_belief_metadata` being applied conditionally when `natural` is true. The exact surrounding branch bodies are only partially visible, but the intent is clear: clean the initial belief context and tool-result context before prompt construction.

## Effect by synthesis path

| Path | Builder / prompt | What `natural=True` changes |
|---|---|---|
| Simple single-pass synthesis | `build_simple_prompt` at `reasons/ask.py:102`, using `SIMPLE_ASK_PROMPT` | Uses `_CITE_RULE_NATURAL` at `reasons/ask.py:107`; the simple prompt has no tool definitions. The call site at `reasons/ask.py:450` passes `natural=natural`. If `natural=True`, the belief context is stripped earlier by the guarded `_strip_belief_metadata` logic around `reasons/ask.py:439-450`. |
| Final synthesis | `build_final_prompt` at `reasons/ask.py:156`, using `FINAL_ASK_PROMPT` | Uses `_CITE_RULE_NATURAL` at `reasons/ask.py:172`; final prompt has no tool definition. Call sites at `reasons/ask.py:496` and `reasons/ask.py:552` pass `natural=natural`. If tool history is included, it has already been sanitized when `natural=True` via `reasons/ask.py:525`. |
| Tool-loop synthesis | `build_ask_prompt` at `reasons/ask.py:130`, using `ASK_PROMPT` | Uses `_CITE_RULE_NATURAL` at `reasons/ask.py:150`. This is the full prompt with `{tools_section}` and `{mcp_instructions}`. `natural` does **not** remove the tool section; the model can still request `search_beliefs`. However, tool results appended to history are stripped first: `history_result = _strip_belief_metadata(result) if natural and result else result` at `reasons/ask.py:525`. The builder call at `reasons/ask.py:498` passes `natural=natural`. |

### Simple path

`SIMPLE_ASK_PROMPT` is deliberately tool-free: the builder docstring at `reasons/ask.py:103` calls it “simple single-pass synthesis — no tool definitions.” So `natural=True` here is mostly:

- swap the citation instruction to “Do not cite belief IDs. Answer in plain natural language.”
- ensure the belief context shown under “Belief matches” has already been stripped of TMS metadata.

`tests/test_ask.py:425-428` explicitly checks that `build_simple_prompt(..., natural=True)` contains `"plain natural language"`.

### Final path

`FINAL_ASK_PROMPT` is also tool-free; the builder docstring at `reasons/ask.py:157` says “no tool definition.” It still supports `tool_history`, but the prompt’s rules are final-answer rules. `natural=True` swaps the citation rule and, because tool history is passed through the same sanitization logic at `reasons/ask.py:525`, the “Additional search results” section contains plain text rather than structured belief metadata.

### Tool-loop path

`ASK_PROMPT` includes:

- `{tools_section}`, defaulting to `_DEFAULT_TOOLS_SECTION` with the `search_beliefs` tool JSON
- `{mcp_instructions}`
- `{tool_history}`

`natural` does **not** alter tools or MCP instructions. It only swaps `{cite_rule}` and causes tool results to be stripped before they are embedded into the next prompt. That matters because the loop may run multiple rounds; with `natural=True`, each additional search result should appear without `**Status:**`, `**Source:**`, IDs, and justification metadata.

`tests/test_ask.py:392-404` covers this: it asserts that `**Status:**` and `**Source:**` do not leak into a natural prompt, then calls `ask("retraction", db_path=db_path, natural=True)`.

## Caveat

The provided `read_ask_module` snippet returns only through line 350. The `ask()` function starts at `reasons/ask.py:383`, but its full body is only visible through search hits. So the prompt-builder behavior is clear, and the guarded stripping at `reasons/ask.py:439`, `464`, `525`, and `532` is visible, but the exact body of the `if natural:` branch at `reasons/ask.py:532` is not shown. That branch may perform additional post-processing, but it cannot be fully characterized from the observations.

## Topics to Explore

- [file] `reasons/ask.py` — Read the full `ask()` flow from line 383 to the end, especially branches at `439`, `464`, `496`, `498`, `525`, `532`, and `552`.
- [function] `reasons/ask.py:_strip_belief_metadata` — Inspect exactly which line patterns are removed and whether any structured metadata can leak through.
- [function] `reasons/ask.py:build_ask_prompt` — Trace how `tools_section`, `mcp_instructions`, and `tool_history` compose with the `natural` citation rule.
- [file] `tests/test_ask.py` — Review natural-mode tests around `392-428` to see expected prompt-level behavior for simple and tool-loop paths.
- [general] `natural-mode-postprocessing` — Determine what the `if natural:` branch at `reasons/ask.py:532` does after tool-history handling.

## Beliefs

- `natural-flag-selects-cite-rule` — In all three prompt builders, `natural=True` substitutes `_CITE_RULE_NATURAL` for `_CITE_RULE` in the `{cite_rule}` placeholder.
- `natural-flag-strips-belief-metadata-before-prompting` — When `natural=True`, `ask()` applies `_strip_belief_metadata` to belief context and tool results before building prompts.
- `tool-loop-prompt-enables-search-tool` — `build_ask_prompt` uses `ASK_PROMPT` with `tools_section` and `mcp_instructions`, allowing search-tool calls during synthesis.
- `simple-and-final-prompts-disable-tools` — `build_simple_prompt` and `build_final_prompt` use prompt templates without tool definitions.
- `natural-flag-does-not-change-tool-definitions` — In the tool-loop path, `natural` changes the citation rule and result sanitization, but does not remove or alter the `search_beliefs` tool section.
