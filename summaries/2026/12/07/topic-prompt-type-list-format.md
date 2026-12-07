---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Determine whether the prompt lists type identifiers with backticks, bullets, commas, or another delimiter suitable for exact parsing.

## Answer

No — within the observed code, no LLM prompt lists type identifiers with backticks, bullets, commas, or any other exact-parseable type list.

Key evidence:

- `find_prompt_type_lists` returned `total_count: 0`, so there are no observed matches for phrases like `Allowed types`, `Valid types`, or `one of` in prompts.
- `find_backtick_delimiters` returned `total_count: 0`, so there is no observed backtick-delimited identifier list.
- A direct read of `reasons/ask.py` shows prompt constants such as `ASK_PROMPT`, `FINAL_ASK_PROMPT`, `SIMPLE_ASK_PROMPT`, `FTS_RAG_PROMPT`, and `MERGE_PROMPT`. These prompts contain rules and a JSON-line tool-call format like `{"tool": "search_beliefs", "query": "search terms"}`, but they do not enumerate `source_type` values or other type identifiers. The exact-parse mechanism there is newline-delimited JSON for tool calls, handled by `extract_tool_call`, not a type list.
- `reasons/llm.py` is the LLM invocation/plumbing layer; it does not define prompt type lists.
- The `source_type` field is validated in `reasons/api.py:370`: `if source_type and source_type not in SOURCE_TYPES:`. That is runtime API validation, not prompt text.
- `tests/test_source_type.py` has `TestAddNodeSourceType.test_all_valid_types`, which enumerates valid values as a Python list: `["code", "document", "self-description", "derived"]`. This is test code, not a prompt delimiter.
- The only exact source-type serialization delimiter observed is Markdown metadata:
  - `reasons/export_markdown.py:70` writes `- Source type: {node.metadata['source_type']}`
  - `reasons/import_beliefs.py:115` parses by stripping the exact prefix `"- Source type: "`
  - `reasons/derive.py:663` sets `source_type="derived"` programmatically.

One caveat: `find_prompt_constants` reported `total_count: 0` even though `read_ask_prompts` clearly shows `ASK_PROMPT` and other prompt constants in `reasons/ask.py`. That search result appears unreliable. The direct file read is stronger evidence here. If a prompt elsewhere injects `SOURCE_TYPES` into a list, it is not present in the provided observations; to be exhaustive, inspect the definition of `SOURCE_TYPES` and every prompt-formatting call site.

Conclusion: if you need exact parsing, do not parse type identifiers from an LLM prompt based on this code. Use the Markdown `- Source type: <value>` line for import/export, and use `SOURCE_TYPES` — validated at `reasons/api.py:370` — as the authoritative allowed-value set.

## Topics to Explore

- [file] `reasons/ask.py` — Inspect all prompt constants to confirm no type enum is injected into prompt text.
- [function] `reasons/api.py:add_node` — See how `source_type` is validated against `SOURCE_TYPES` at lines 370–372.
- [file] `reasons/import_beliefs.py` — Understand the exact `- Source type: ` parse at line 115 and the surrounding Markdown claim parser.
- [file] `tests/test_source_type.py` — Check canonical valid values and round-trip export/import tests.
- [general] `SOURCE_TYPES-definition` — Find the authoritative constant definition and any prompt-formatting usage.

## Beliefs

- `ask-prompts-do-not-enumerate-source-types` — The prompt constants in `reasons/ask.py` contain no `source_type` enum or backtick-delimited type list.
- `source-type-validation-uses-source-types` — `reasons/api.py:370` rejects non-empty `source_type` values not contained in `SOURCE_TYPES`.
- `markdown-export-uses-source-type-prefix` — `reasons/export_markdown.py:70` writes source type as `- Source type: {value}`.
- `import-beliefs-parses-source-type-prefix` — `reasons/import_beliefs.py:115` extracts source type by removing the exact prefix `- Source type: `.
- `derived-nodes-set-source-type-derived` — `reasons/derive.py:663` sets `source_type="derived"` on derived nodes.
