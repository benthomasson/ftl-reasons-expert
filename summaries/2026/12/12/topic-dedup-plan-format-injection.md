---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Investigates raw-text escaping and parse ambiguity when belief text contains plan-like Markdown.

## Summary

The observed code contains a Markdown round-trip boundary:

- Export: `reasons/export_markdown.py:7` defines `export_markdown(network, repos=None) -> str`, which serializes a reasons network into `beliefs.md`-style Markdown.
- Import: `reasons/import_agent.py:95` defines `_normalize_markdown(beliefs_text, only_in=False)`, which converts Markdown beliefs into normalized claim dicts. `_normalize_nogoods_markdown` at `reasons/import_agent.py:167` does the analogous parse for nogoods.
- The Markdown structure is significant. `tests/test_export_markdown.py` asserts claim headings such as `### a [IN] OBSERVATION` and metadata bullets such as `- Source:`, `- Depends on:`, and `- Defeated by:`. `tests/test_import_agent.py` uses the same shape in `SAMPLE_BELIEFS`, e.g. `### alpha-fact [IN] OBSERVATION`.

That makes raw belief text a potential parse boundary. If a belief body contains plan-like Markdown such as:

```markdown
## Plan
### step [IN] OBSERVATION
- Depends on: something
```

then a line-oriented importer could confuse belief content with:

- a new claim heading,
- a metadata/justification bullet,
- a section boundary,
- or a code-fence boundary.

The observations do **not** show an explicit `escape`/`unescape` helper in the visible import/export code. The search pattern included `escape`/`unescape`/`code fence`, but only a truncated match list is shown, and the total count is 322. So we cannot conclude there is no escaping elsewhere. What we can say is that the visible import/export surface is Markdown-structure-sensitive, and `raw_justifications` is not an escaping mechanism: `reasons/import_agent.py:89-90` documents it as normalized justification records of shape `{type, antecedents, outlist, label}`. It is internal semantic data, not an escaped copy of the belief text.

There is also a secondary risk outside import/export: `reasons/ask.py:434`, `462`, and `524` call `api.search(..., format="markdown")`, and `reasons/derive.py:184` / `reasons/derive.py:351` build prompt sections (`_build_beliefs_section`, `_build_derived_section`). Raw belief text containing Markdown headings or plan-like sections may also blur prompt section boundaries, even if database import/export is correct.

## What is missing

The observations are not sufficient to fully prove or disprove the bug:

- The body of `_normalize_markdown` is not shown beyond its docstring and `raw_justs` construction around `reasons/import_agent.py:111-126` and `144-162`.
- The body of `export_markdown` is not shown beyond its docstring and generated comment at `reasons/export_markdown.py:8-33`.
- The shown tests do not include a belief whose body contains `##`, `###`, `- Depends on:`, `- Source:`, or fenced code.
- The full escaping-reference search results are truncated, so a helper could exist outside the shown excerpt.

The likely investigation target is therefore: verify whether `export_markdown` escapes, indents, or fences belief bodies, and whether `_normalize_markdown` preserves such content as body text instead of treating it as claim structure.

## Topics to Explore

- [function] `reasons/import_agent.py:_normalize_markdown` — Inspect the exact heading/bullet parsing rules and whether body lines can start new claims or metadata.
- [function] `reasons/export_markdown.py:export_markdown` — Check whether belief text is escaped, indented, fenced, or written verbatim under claim headings.
- [file] `tests/test_import_agent.py` — Add or inspect round-trip tests where belief text contains plan-like Markdown headings and metadata bullets.
- [file] `tests/test_export_markdown.py` — Verify current output-format assumptions and whether any tests cover escaping or code fences.
- [general] `markdown-round-trip-ambiguity` — Trace export→import with belief bodies containing `## Plan`, `### ...`, `- Depends on:`, and fenced code blocks.

## Beliefs

- `export-markdown-produces-markdown-claim-structure` — `export_markdown` emits claim headings such as `### a [IN] OBSERVATION` and metadata bullets such as `- Depends on:`, as asserted in `tests/test_export_markdown.py`.
- `import-agent-implements-markdown-normalization` — `reasons/import_agent.py:95` `_normalize_markdown` converts Markdown beliefs into normalized claim dicts, including `raw_justifications`.
- `raw-justifications-is-normalized-not-escaped-text` — `reasons/import_agent.py:89-90` documents `raw_justifications` as `{type, antecedents, outlist, label}` records, not an escaped belief-text representation.
- `markdown-heading-format-is-a-parse-boundary` — Both the exporter tests and importer fixture use `### <id> [<status>] <type>` as the claim boundary, making heading-like lines in belief text ambiguous.
- `shown-tests-lack-plan-like-markdown-round-trip-coverage` — The visible `tests/test_export_markdown.py` and `tests/test_import_agent.py` content does not show belief bodies containing plan-like Markdown that would exercise escaping or parser disambiguation.
