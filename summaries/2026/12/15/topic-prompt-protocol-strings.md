---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: How other exact-match instruction strings (e.g. tool-call JSON format) are factored across templates, to apply a consistent pattern.

## Current factoring

Short answer: exact-match instructions are **mostly inline literal prose**, not centralized templates. The supplied searches found no matches for `TEMPLATE|template|PROMPT|prompt` and no matches for `instruction|INSTRUCTION|system_prompt|SYSTEM_PROMPT`, so from these observations there is no shared prompt-template/instruction helper layer. `reasons/llm.py` is only the model transport/cost layer, and `reasons_lib/llm.py` just re-exports it.

The pattern is therefore convention-based:

- Each reason module embeds its own exact-output instruction in the prompt text.
- The module that builds the prompt also usually owns the expected output shape.
- There is no visible shared constant such as `JSON_ARRAY_INSTRUCTION` or helper such as `format_json_instruction(...)`.

Examples of duplicated inline instructions:

- `reasons/ask.py:36`, `:65`, `:89` repeat `respond EXACTLY with:` across three prompt variants.
- `reasons/contradictions.py:28` uses `output EXACTLY this format:`.
- `reasons/derive.py:72` uses `output EXACTLY this format:`.
- `reasons/repair.py:62` uses `Respond with ONLY a JSON object in this exact format:`.
- `reasons/repair.py:105` and `:124` repeat `Respond with ONLY a JSON object:`.
- `reasons/propose_update.py:62`, `reasons/review.py:34`, `reasons/review_justifications.py:36`, `reasons/review_premises.py:35`, and `reasons/repair_premises.py:26` independently use the same `Return ONLY a JSON array...` pattern.
- `reasons/verify.py:28` uses `Return ONLY a JSON object mapping...`, while `:36` and `:43` add exact-quote/verbatim requirements.
- `reasons/review.py:71`, `:100`, and `:112` use variants of `exactly one of`.
- `reasons/api.py:4763` also has an inline `Return ONLY a JSON array...` instruction.

So the current code has a repeated prose pattern, not a shared factoring mechanism.

## Tool-call JSON as the strongest existing pattern

The tool-call format is the clearest example of factoring by **parser function**, not by shared prompt template.

`reasons/ask.py` defines:

```python
def extract_tool_call(text):
```

at `reasons/ask.py:111`. Its docstring begins at `:112`, and `:114` says it “Scans each line for valid JSON with a `"tool"` key.” At the call site:

- `reasons/ask.py:514` calls `tool_call = extract_tool_call(response)`.
- `:516` checks for `None`.
- `:519` reads `tool_call.get("tool")`.
- `:522` reads `tool_call.get("query", "")`.
- `:536` builds `args = {k: v for k, v in tool_call.items() if k != "tool"}`.
- `:561` checks whether the response still contains a tool call.

The parser contract is covered in `tests/test_ask.py`:

- `:42` `test_valid_tool_call`
- `:47` `test_no_tool_call`
- `:62` `test_first_tool_call_wins`
- `:69` and `:73` cover additional no/empty cases
- `:254` `test_tool_call_then_answer`
- `:275` `test_final_tool_call_triggers_extra_synthesis`
- `:338` `test_extra_synthesis_tool_call_returns_beliefs`
- `:372` `test_sources_survive_tool_call`

This is the pattern to mirror: one explicit extraction function, a documented accepted shape, and tests for valid, missing, first-match-wins, and empty-input behavior. The prompt-side tool-call format is likely in one of the `build_*_prompt` functions referenced by `tests/test_ask.py:12`, but the actual prompt text is not included in the observations.

## How other exact-match strings are factored

They generally are **not factored across modules**. Instead, each module repeats the instruction close to where it builds the prompt or expects the response:

- `reasons/contradictions.py:28` defines an exact format, and `:39` requires exact belief IDs.
- `reasons/derive.py:72` defines an exact output format.
- `reasons/repair.py:62`, `:105`, and `:124` each restate the JSON-object response requirement.
- `reasons/review.py:34` asks for a JSON array; `:71`, `:100`, and `:112` separately constrain categorical answers to exactly one allowed value.
- `reasons/verify.py:28` asks for a JSON object; `:36` shows an exact quote field; `:43` requires the quote to be copied verbatim.
- `reasons/api.py:4763` asks for a JSON array of negative belief IDs.

The observations do not show equivalent reusable parser helpers for those modules. They only show the instruction strings and, for tool calls, the `extract_tool_call` parser. There may be private parsing code elsewhere, but it is not visible in the provided data.

## Consistent pattern to apply

If you want to make exact-match output handling consistent, follow the `extract_tool_call` model but factor the shared invariant pieces:

1. Keep model invocation in `reasons/llm.py`; do not mix prompt instructions into transport.
2. Put shared output-format helpers in a prompt/instruction module, for example helpers that generate `Return ONLY a JSON array...` and `Return ONLY a JSON object...` text from a schema/example.
3. Centralize canonical enum lists for `exactly one of` instructions so `reasons/review.py:71`, `:100`, and `:112` cannot drift.
4. Add reusable extraction helpers analogous to `extract_tool_call`, such as `extract_json_object` and `extract_json_array`, using line scanning plus `json.loads` and first-valid-match semantics.
5. Test the extraction contract the way `tests/test_ask.py:42-73` does: valid payload, no payload, first-match-wins, empty input, and malformed JSON.
6. Keep operation-specific prompt context local, but share the exact-format phrase and example payload shape.

## What the observations do not show

The observations do not include the full bodies of `build_ask_prompt`, `build_final_prompt`, `build_simple_prompt`, or the prompt builders in `contradictions.py`, `derive.py`, `repair.py`, `review.py`, and `verify.py`. They also do not show whether those modules have private parsing helpers. So we can say the visible exact-match strings are inline and duplicated, but we cannot prove there is no private helper elsewhere.

## Topics to Explore

- [file] `reasons/ask.py` — Inspect `build_ask_prompt`, `build_final_prompt`, `build_simple_prompt`, and `extract_tool_call` together to see the full prompt-to-parser contract.
- [function] `reasons/ask.py:extract_tool_call` — Understand line scanning, first-valid-JSON behavior, missing-tool handling, and argument extraction.
- [file] `reasons/repair.py` — Compare the three JSON-object exact-match instructions at lines 62, 105, and 124 and see how each response is parsed.
- [file] `reasons/review.py` — Check whether the repeated `exactly one of` instructions are backed by a canonical enum list or duplicated literals.
- [general] `structured-output-parser-helper` — Determine whether reusable JSON array/object extraction helpers exist outside the observed matches.

## Beliefs

- `exact-match-instructions-are-inline` — Exact-match prompt instructions are inline string literals in each reason module, such as `reasons/ask.py:36`, `reasons/contradictions.py:28`, and `reasons/repair.py:62`, rather than centralized through a prompt/template helper.
- `ask-tool-call-requires-json-tool-key` — `reasons/ask.py:extract_tool_call` scans response lines for valid JSON containing a `"tool"` key and treats remaining keys as arguments (`reasons/ask.py:111-114`, `514-536`).
- `llm-py-is-transport-only` — `reasons/llm.py` handles model invocation and cost tracking but does not define prompt templates or exact-match instruction helpers.
- `json-output-instructions-are-duplicated` — The `Return ONLY a JSON array...` instruction appears independently in `propose_update.py:62`, `review.py:34`, `review_justifications.py:36`, `review_premises.py:35`, and `repair_premises.py:26`.
- `tool-call-parser-has-tests` — `extract_tool_call` behavior is covered by tests for valid calls, no calls, first-call-wins, and empty input (`tests/test_ask.py:42-73`), plus integration tests for tool-call flows (`tests/test_ask.py:254-383`).
