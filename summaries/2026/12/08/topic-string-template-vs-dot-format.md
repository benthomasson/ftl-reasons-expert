---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Verify whether the project uses `string.Template.substitute` (which does **not** collapse `{{ }}`) or `str.format` (which does), since the double-brace convention is only meaningful under the latter.

## Verification

The project **does not use `string.Template.substitute`** in the observed codebase. The static observations show:

- `string_template_imports_and_constructor`: **0 matches** for `from string import Template`, `string.Template`, or `Template(...)`.
- `template_substitute_calls`: **0 matches** for `.substitute(`.
- `str_format_calls`: **24 matches** for `.format(` across `reasons/*.py`.

So the brace interpretation is governed by **`str.format`** and **f-strings**, not by `string.Template.substitute`. Under `str.format`, `{{` and `}}` are escape sequences that collapse to literal `{` and `}`. Under `string.Template.substitute`, braces are ordinary characters and would not collapse. Since there is no `Template` or `.substitute(` usage, the double-brace convention is meaningful here for `.format`/f-string escaping.

Concrete examples:

- `reasons/ask.py:104`, `:146`, `:168`, `:327`, `:333` call `.format(...)` on prompt constants.
- `reasons/repair.py:173` calls `EXTRACT_PROMPT.format(...)`, while `reasons/repair.py:63-65` contains double-braced JSON examples like `{{"matched_ids": [...]}}`. Those double braces are consistent with `.format` escaping.
- `reasons/verify.py:135` calls `VERIFY_PROMPT.format(beliefs=beliefs_text)`, while `reasons/verify.py:32-38` contains nested double-brace content inside the prompt template.
- `reasons/review.py:260` formats `REVIEW_PROMPT`, which contains `{{`/`}}` at lines `38-48`.
- `reasons/review_premises.py:123` formats `REVIEW_PREMISES_PROMPT`, which contains `{{`/`}}` at lines `39-45`.
- `reasons/review_justifications.py:103` formats `REVIEW_JUSTIFICATIONS_PROMPT`, containing `{{`/`}}` at lines `40-46`.
- `reasons/repair_premises.py:115` formats `REPAIR_PREMISES_PROMPT`, containing `{{`/`}}` at lines `30-35`.
- `reasons/propose_update.py:320` formats `PROPOSE_UPDATE_PROMPT`, containing `{{`/`}}` at lines `66-74`.

There are also double braces used in **f-strings**, not `.format`, for example:

- `reasons/ask.py:364-366` uses f-string brace escaping to emit JSON object literals.
- `reasons/derive.py:554-562` uses f-string brace escaping, including `{{{{` / `}}}}`, to produce literal braces in generated text/template instructions.

These f-string occurrences are a separate but related brace-escaping mechanism. They still do not imply `string.Template.substitute`.

There is also a useful test assertion:

- `tests/test_ask_mcp.py:102` asserts `'{{' not in prompt`, which is consistent with the expectation that prompt formatting has collapsed double braces into single braces before reaching the model.

Caveat: the grep patterns would not catch highly dynamic usage such as `getattr(string, "Template")` or aliased indirection, but nothing in the observations suggests that pattern. For direct/static usage, the conclusion is clear: **`str.format` is used; `string.Template.substitute` is not.**

## Topics to Explore

- [file] `reasons/repair.py` — Shows double-braced JSON prompt examples alongside `.format` calls, making it a good place to verify brace-collapsing behavior.
- [file] `reasons/derive.py` — Contains both `.format` usage and f-string brace escaping, useful for distinguishing the two mechanisms.
- [file] `tests/test_ask_mcp.py` — The `assert '{{' not in prompt` check confirms expected post-format prompt output.
- [general] `string-template-vs-str-format` — Search for aliased or dynamic `string.Template` usage to close the static-analysis caveat.
- [file] `reasons/llm.py` — Confirms the LLM invocation layer does not perform prompt templating; formatting happens in the reason modules.

## Beliefs

- `string-template-substitute-not-used` — No `from string import Template`, `string.Template`, `Template(...)`, or `.substitute(` matches exist in the observed codebase.
- `str-format-is-used-for-prompts` — There are 24 `.format(` calls across `reasons/*.py`, including `reasons/ask.py:104`, `reasons/repair.py:173`, and `reasons/verify.py:135`.
- `double-braces-collapse-under-str-format` — Prompt constants such as `reasons/repair.py:63-65` and `reasons/verify.py:32-38` contain `{{`/`}}` and are formatted via `.format` at `reasons/repair.py:173` and `reasons/verify.py:135`.
- `tests-assert-no-double-braces-after-formatting` — `tests/test_ask_mcp.py:102` asserts `'{{' not in prompt`, consistent with `.format`/f-string brace collapsing.
- `f-strings-also-use-double-brace-escaping` — `reasons/ask.py:364-366` and `reasons/derive.py:554-562` use `{{`/`}}` in f-strings to emit literal braces, independent of `string.Template`.
