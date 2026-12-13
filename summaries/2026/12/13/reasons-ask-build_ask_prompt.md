---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Function: build_ask_prompt in reasons/ask.py

# `build_ask_prompt` — `reasons/ask.py`

## Purpose

`build_ask_prompt` is the prompt-assembly helper for the *interactive* (tool-loop) round of `ask()`. It takes the raw query, the current belief context, any accumulated tool-call history from prior rounds, plus optional MCP additions, and produces a single fully-rendered string from the module-level `ASK_PROMPT` template. It exists so that `ask()`'s loop body can remain focused on the LLM/tool orchestration rather than string interpolation, and so the exact prompt shape is defined in one place (`ASK_PROMPT`) with a matching helper for each iteration kind (`build_ask_prompt` for mid-loop rounds, `build_final_prompt` for the terminal round that forbids tool calls, and `build_simple_prompt` for the single-pass path).

The distinguishing characteristic versus the siblings: `build_ask_prompt` is the *only* one that supplies `tools_section` and `mcp_instructions` to the template, i.e. it is the prompt variant that tells the model which tools it may request.

## Contract

**Preconditions**
- `question` is a string containing the user question.
- `beliefs_context` is a markdown-formatted string of belief matches (or an empty string when there are none). Nothing forces this — see *Assumptions* below.
- `tool_history`, if not `None`, is an iterable of `dict`-like entries, each with a `tool_label` and a `result` key.
- `tools_section`, if supplied, is the fully-rendered tools block (typically the output of `_build_tools_section`). It is *not* validated.
- `mcp_instructions`, if supplied, is a string that is compatible with being wrapped in "## Data Source Instructions".

**Postconditions**
- Returns a new `str` produced by `ASK_PROMPT.format(...)`.
- No input argument is mutated (the local binding `mcp_instructions` is reassigned, but that is a rebind, not a mutation).
- The returned string contains exactly one `## Question`, `## Belief matches`, optional `## Data Source Instructions`, and optional `## Additional search results` block, positioned according to the `ASK_PROMPT` template.

**Invariants**
- The set of placeholders that `ASK_PROMPT` contains (`question`, `beliefs_context`, `tool_history`, `cite_rule`, `tools_section`, `mcp_instructions`) is exactly the set of keyword arguments passed to `.format`. Adding/removing placeholders from the template without updating the call site will raise `KeyError` at render time — this is the only compile-time-ish coupling.
- `_CITE_RULE` vs `_CITE_RULE_NATURAL` is chosen purely by `natural`, never by the shape of `beliefs_context` itself.

## Parameters

| Name | Expected type | Behaviour / edge cases |
|---|---|---|
| `question` | `str` | Inserted verbatim into `## Question`. `.format` will stringify non-`None` values (e.g. a non-`str` becomes `str(x)`). `None` would render as the literal text `None`. |
| `beliefs_context` | `str` | Inserted verbatim into `## Belief matches`. Callers guard against `None` / `"No results found."` upstream (`_full_context`, `_beliefs_or_no_match`, `simple` branch guard), but the function itself does not — a `None` here produces `"None"` in the prompt. |
| `tool_history` | `list[dict] \| None` | Falsy → no history section appended (`history_section = ""`). Truthy → each entry is formatted as `### Tool call: {entry['tool_label']}\n\n{entry['result']}`; entries joined by `\n\n---\n\n`; the entire block prefixed with `\n\n## Additional search results\n\n`. Never deduplicated, so repeated identical searches will appear multiple times in the prompt. |
| `natural` | `bool` | Selects `_CITE_RULE_NATURAL` (no belief-ID citations) when `True`, otherwise `_CITE_RULE` (cite `[id]`). The `natural` flag also governs whether `_strip_belief_metadata` was applied to `beliefs_context` upstream, but *this function does not care* — it only swaps the citation rule bullet. |
| `tools_section` | `str \| None` | Used as-is if truthy. Falsy (`None` or `""`) → falls back to `_DEFAULT_TOOLS_SECTION` (a single `search_beliefs` example). Note `_build_tools_section` always returns at least the base tool line, so the fallback is effectively "no MCP configured". |
| `mcp_instructions` | `str` | If truthy, replaced by `"\n## Data Source Instructions\n\n" + mcp_instructions + "\n"`. If empty/`None`, passed through unchanged (empty string → blank in prompt, `None` → `None` literal — callers pass `""`). |

**Assumptions not enforced by the type system**
- `tool_history` entries look like the dicts that `ask()` appends: `{"tool_label": "...", "result": "..."}`. Any missing key raises `KeyError` at render time.
- Any braces `{`/`}` in `beliefs_context`, `question`, `tools_section`, `mcp_instructions`, or tool results do *not* trigger a second formatting pass — `str.format` processes only the template, so caller-provided braces are output literally. This is safe but easy to forget if someone later "improves" the code to `prompt.format(question=question.format(...))`.
- `beliefs_context` and `question` are already the strings you want to see. No escaping, no trimming.

## Return Value

A single `str` — the fully rendered `ASK_PROMPT`. Structure of the output (post-format), in order:

1. System framing paragraph (belief network / TMS description).
2. `{tools_section}` — either the caller's MCP-augmented tools block or `_DEFAULT_TOOLS_SECTION`.
3. `Rules:` bullet list including `{cite_rule}` (one of two bullet texts), the tool-use rule, the grounding rule, and the "I don't have enough beliefs…" sentinel.
4. `{mcp_instructions}` — empty string by default; when supplied, becomes `\n## Data Source Instructions\n\n<…>\n`.
5. `## Question` block.
6. `## Belief matches` block.
7. `{tool_history}` — empty when no history; otherwise the `## Additional search results` block.

The result is fed directly to `invoke_model(prompt, model=..., timeout=...)` by the caller, so any deviation from this structure (missing `## Question`, etc.) will silently degrade the LLM's answer, not raise.

## Algorithm

1. **History rendering.** Guard `if tool_history:` (truthiness — empty list skipped). For each entry: build a two-part string using the `tool_label` and `result` keys. Join the block with `\n\n---\n\n` and prefix with `\n\n## Additional search results\n\n`. Assign to `history_section`; leave it as `""` otherwise.
2. **MCP instruction wrapping.** `if mcp_instructions:` (truthiness — `""` skipped, `None` skipped). Rebind the local to `\n## Data Source Instructions\n\n{mcp_instructions}\n`. This gives the section a blank-line separator both before and after so it fits cleanly between the rules and the question.
3. **Format and return.** Call `ASK_PROMPT.format(...)` with the six keyword arguments. Three expressions are computed inline:
   - `_CITE_RULE_NATURAL if natural else _CITE_RULE`
   - `tools_section or _DEFAULT_TOOLS_SECTION`
   - `mcp_instructions` (possibly wrapped)

Complexity: `O(|tool_history|)` string building; everything else is a single `str.format`.

## Side Effects

None. Pure function.

- No I/O (no `print`, no `stderr`).
- No mutation of `tool_history`, `beliefs_context`, or the module-level constants.
- Rebinding the `mcp_instructions` parameter is only a local `STORE_FAST`.
- Safe to call from tests without faking `sys.stderr` or LLM invocation — the `tests/test_ask.py` and `tests/test_ask_mcp.py` suites rely on this.

## Error Handling

No explicit error handling — failures propagate to the caller.

- `KeyError` if a `tool_history` entry lacks `tool_label` or `result`. Not caught anywhere inside `build_ask_prompt`.
- `TypeError`/`AttributeError` if `tool_history` is a non-iterable truthy object, or if an entry is not subscriptable.
- `KeyError` if `ASK_PROMPT` is edited to include a placeholder that this call site does not pass (or vice versa: `.format` raises `KeyError` for missing placeholders, and `IndexError` for stray positional `{}`).
- `ValueError` if `ASK_PROMPT` contains an unmatched bare `{` or `}` (a `str.format` parse error).
- `None` values are *not* errors — they are stringified into the prompt. `beliefs_context=None` yields a prompt with the literal text `None` under `## Belief matches`, which the LLM will usually treat as "no beliefs" but is silent corruption rather than a crash.

`ask()` wraps the whole loop body in `try/except subprocess.TimeoutExpired` and `except Exception` around `invoke_model`, but **not** around `build_ask_prompt`. So a `KeyError` from a malformed history entry escapes `ask()` entirely. In practice `ask()` controls the shape of `tool_history` (see below), so this is internal-contract only.

## Usage Patterns

There is exactly one caller: the `for iteration in range(max_iters)` loop inside `ask()`.

```python
if iteration == max_iters - 1:
    prompt = build_final_prompt(question, ctx, tool_history, natural=natural)
else:
    prompt = build_ask_prompt(question, ctx, tool_history, natural=natural,
                              tools_section=tools_section,
                              mcp_instructions=mcp_instructions)
```

Key obligations the caller meets:

- `ctx = _full_context()` combines `beliefs_context` (possibly `None`-guarded to `""`) with `sources_suffix` (FTS5 source documents). This means `beliefs_context` passed here may contain both belief-network markdown *and* a `## Source Documents` section appended under it.
- `tool_history` starts as `[]` and is appended to in each round with entries shaped exactly `{"tool_label": ..., "result": ...}`. This is the only producer of that shape, so the `KeyError` risk above is theoretical unless someone else calls the function.
- `natural=True` is passed through on every round; the module also strips metadata from belief results before append if `natural` is set (`history_result = _strip_belief_metadata(result) if natural and result else result`), so the citation-vs-natural story stays consistent across rounds.
- `tools_section`/`mcp_instructions` are `None`/`""` unless `mcp_servers` was provided, in which case `_build_tools_section` and `_build_mcp_instructions` produce the overrides.
- The terminal round intentionally uses `build_final_prompt` (no `tools_section`/`mcp_instructions`), and the returned prompt is reused for a "no more tool calls allowed" synthesis.

## Dependencies

- **Module-level constants** in `reasons/ask.py`: `ASK_PROMPT`, `_CITE_RULE`, `_CITE_RULE_NATURAL`, `_DEFAULT_TOOLS_SECTION`. Coupling is via `.format` placeholder names — see *Error Handling*.
- **Python stdlib**: `str.format` (implicitly via `ASK_PROMPT.format`). No imports are needed by this function itself.
- **Nominal (not code-level) dependency** on `_build_tools_section` / `_build_mcp_instructions` for the shape of `tools_section` and `mcp_instructions`. The function does no validation of either.
- **Upstream callers** (`_full_context`, `_strip_belief_metadata`, `api.search`) determine the content of `beliefs_context` and `tool_history` entries; this function treats them as opaque strings.

---

## Topics to Explore

- [function] `reasons/ask.py:build_final_prompt` — Sibling used on the last iteration; drops tools and MCP instructions, which pairs with the terminal synthesis path in `ask()`.
- [function] `reasons/ask.py:_build_tools_section` — Produces the `tools_section` argument; documents the exact JSON-line format the LLM must emit for tool calls to be parsed by `extract_tool_call`.
- [function] `reasons/ask.py:_build_mcp_instructions` — Produces `mcp_instructions`; its `\n\n`-joined output is what the wrapper `"\n## Data Source Instructions\n\n{}\n"` in `build_ask_prompt` is designed to contain.
- [file] `tests/test_ask_mcp.py` — Exercises the MCP branch end-to-end; useful for seeing which `tools_section`/`mcp_instructions` shapes are actually validated.
- [general] `prompt-template-coupling` — The one place where adding a placeholder to `ASK_PROMPT` will silently `KeyError` the whole `ask()` loop; a useful spot to consider a template schema check.

## Beliefs

- `build-ask-prompt-requires-tool-history-entries-with-tool-label-and-result` — Each truthy entry in `tool_history` is subscripted as `entry['tool_label']` and `entry['result']`; missing keys raise `KeyError`.
- `build-ask-prompt-selects-cite-rule-by-natural-flag` — `_CITE_RULE_NATURAL` is used when `natural=True`, `_CITE_RULE` otherwise.
- `build-ask-prompt-defaults-tools-section-when-falsy` — `tools_section or _DEFAULT_TOOLS_SECTION` means both `None` and `""` fall back to the default single-tool description.
- `build-ask-prompt-formats-ask-prompt-template-exactly-six-times` — The returned string is always the result of `ASK_PROMPT.format(...)` with the six arguments `question`, `beliefs_context`, `tool_history`, `cite_rule`, `tools_section`, `mcp_instructions`.
- `build-ask-prompt-has-no-side-effects` — The function performs no I/O, no global mutation, and no in-place modification of its arguments; it is safe for unit tests to call directly.
