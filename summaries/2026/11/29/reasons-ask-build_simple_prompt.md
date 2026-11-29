---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: build_simple_prompt in reasons/ask.py

## Purpose

`build_simple_prompt` builds the LLM prompt for the **simple, single-pass synthesis path** in `ask()`. It exists to format `SIMPLE_ASK_PROMPT` with:

- the user’s question,
- the already-retrieved belief context,
- a citation rule selected by `natural`.

Unlike `build_ask_prompt` and `build_final_prompt`, this prompt has **no tool definitions and no tool-history section**. It is intended for one synthesis call where the model must answer only from the supplied beliefs.

## Contract

**Preconditions**

- `question` and `beliefs_context` are expected to be strings. The function does not enforce this.
- `beliefs_context` should already be suitable for prompting. In particular, if the caller wants natural-language context, it should have already called `_strip_belief_metadata` before calling this function.
- `natural` is treated as a truthy/falsy flag, not strictly as a `bool`.

**Postconditions**

- Returns a fully formatted prompt string based on `SIMPLE_ASK_PROMPT`.
- The returned prompt always includes the exact fallback instruction:
  `"I don't have enough beliefs in the network to answer this question."`
- The citation rule is:
  - `_CITE_RULE_NATURAL` when `natural` is truthy,
  - `_CITE_RULE` otherwise.
- The returned prompt contains no tool section and no tool-history section.

**Invariants / assumptions**

- `SIMPLE_ASK_PROMPT` contains the placeholders `{question}`, `{beliefs_context}`, and `{cite_rule}`.
- The function does not inspect or validate the contents of `beliefs_context`.
- The function does not strip belief IDs or metadata. `natural=True` only changes the prompt’s citation instruction.

## Parameters

### `question`

The user’s natural-language question.

Expected type: `str`.

Edge cases:

- `None` would be formatted as `"None"` rather than rejected.
- Braces in the question are safe because `.format()` inserts the value as data, not as a template.

### `beliefs_context`

The retrieved belief context to place under the `## Belief matches` section.

Expected type: `str`.

Important: this function assumes the context is already formatted appropriately. In `ask()`’s simple path, `_strip_belief_metadata` is called before `build_simple_prompt` when `natural=True`. This function itself does **not** do that stripping.

Edge cases:

- Empty string is accepted and formatted into the prompt.
- `None` would be formatted as `"None"`.
- The caller is responsible for avoiding empty-context prompting; `ask()` checks for that before calling this function.

### `natural=False`

Controls which citation rule is inserted.

- `False` / falsy: use `_CITE_RULE`, which says to cite belief IDs in `[brackets]`.
- `True` / truthy: use `_CITE_RULE_NATURAL`, which says not to cite belief IDs and to answer in plain natural language.

This flag does not transform the belief context. It only changes the citation instruction line.

## Return Value

Returns a `str`: the fully formatted prompt.

The caller passes this string to the LLM invocation layer, e.g. `invoke_model(prompt, ...)`.

The function does not return errors or sentinel values. Any failure would come from `.format()` if the template and supplied keys become inconsistent.

## Algorithm

1. Evaluate:

   ```python
   _CITE_RULE_NATURAL if natural else _CITE_RULE
   ```

   This uses Python truthiness, so any truthy value selects the natural citation rule.

2. Call:

   ```python
   SIMPLE_ASK_PROMPT.format(
       question=question,
       beliefs_context=beliefs_context,
       cite_rule=...,
   )
   ```

3. Return the resulting string.

`SIMPLE_ASK_PROMPT` inserts the values into the template’s instruction block, question section, and belief-matches section.

## Side Effects

None.

- No file I/O.
- No database access.
- No network calls.
- No mutation of arguments.
- No global state changes.
- It only reads module-level string constants and returns a new string.

## Error Handling

The function has no explicit error handling and no `try/except`.

Possible exceptions:

- `KeyError` if `SIMPLE_ASK_PROMPT` is changed to require a placeholder not supplied by the function.
- `IndexError` if the template gains positional placeholders but only keyword arguments are supplied.
- `ValueError` if the template string becomes malformed for `str.format`.
- Type-related formatting behavior is mostly forgiving because `.format()` converts inserted values via their formatting protocol.

In normal code, the template and constants match, so this function should not raise under expected usage.

## Usage Patterns

Typically called from `ask()` in the `simple=True` branch:

```python
prompt = build_simple_prompt(question, beliefs_context, natural=natural)
response = invoke_model(prompt, model=model, timeout=timeout)
```

Caller obligations:

- Ensure `beliefs_context` is non-empty before calling, because the LLM prompt otherwise tells the model to answer from an empty belief set.
- If using `natural=True`, strip structured belief metadata beforehand if desired. `build_simple_prompt` will only change the citation rule.
- Pass the returned prompt to an LLM invocation function; this function does not invoke the model itself.

This helper is not used by the multi-round tool-loop path. That path uses `build_ask_prompt` and `build_final_prompt`.

## Dependencies

Internal module-level constants:

- `SIMPLE_ASK_PROMPT`
- `_CITE_RULE`
- `_CITE_RULE_NATURAL`

Built-in Python behavior:

- `str.format`

The function has no imports of its own and does not depend directly on `api`, `invoke_model`, or any external package.

## Topics to Explore

- [file] `reasons/ask.py` — Contains `SIMPLE_ASK_PROMPT` and the citation-rule constants that define this function’s output.
- [function] `reasons/ask.py:_strip_belief_metadata` — Converts structured belief context to plain language before `build_simple_prompt` is called with `natural=True`.
- [function] `reasons/ask.py:ask` — Shows the simple single-pass call path and how empty belief contexts are handled before prompting.
- [file] `tests/test_ask.py` — Likely exercises simple-mode prompt/answer behavior and citation toggling.
- [general] `citation-mode-contract` — Explores how `natural=True/False` affects prompts across simple, final, and tool-loop synthesis paths.

## Beliefs

- `build-simple-prompt-uses-simple-ask-prompt` — `build_simple_prompt` returns `SIMPLE_ASK_PROMPT.format(...)`, so its output omits tool definitions and tool-history sections.
- `natural-flag-selects-citation-rule` — `natural=True` substitutes `_CITE_RULE_NATURAL`; otherwise it substitutes `_CITE_RULE`.
- `build-simple-prompt-does-not-strip-belief-metadata` — The function only formats the template; it does not modify `beliefs_context` based on `natural`.
- `build-simple-prompt-has-no-io-side-effects` — It performs no I/O, mutation, or external calls; it only builds and returns a string.
- `build-simple-prompt-does-not-validate-empty-context` — Empty or `None` context is formatted into the prompt; the caller `ask` checks emptiness before calling.
