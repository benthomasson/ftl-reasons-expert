---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Compare all prompt constants that call `.format(...)` to see the project-wide convention for escaped JSON braces.

## Direct Answer: The Premise Doesn't Hold

The stated task — "Compare all prompt constants that call `.format(...)`" — cannot be executed as framed because **the observations show zero `.format(` call sites** anywhere in the surveyed code:

- `locate_format_calls_in_reasons` (pattern `\.format\(`) → **0 matches**
- `locate_format_calls_in_reasons_lib` (pattern `\.format\(`) → **0 matches**

Meanwhile, the same 22 prompt constants listed under `locate_prompt_and_template_constants` **do contain escaped double braces** (`find_escaped_double_braces` → 72 matches). So there is a **disconnect** between the escape convention used inside the prompt constants and the absence of any `.format()` consumer in the codebase. That discrepancy is the real finding.

## Three Distinct Uses of `{{` / `}}`

Sorting the 72 escaped-brace matches by surrounding syntax reveals three different conventions, not one:

### 1. Python f-string literal-brace escapes (not template escaping)

- `reasons/ask.py:364` — `f'{{\"tool\": \"{tool[\"name\"]}\", {example}}}'`
- `reasons/ask.py:366` — `f'{{\"tool\": \"{tool[\"name\"]}\"}}'`
- `reasons/derive.py:554–556` — `f"Available: {{beliefs_section}}, {{derived_section}}, ..."`
- `reasons/derive.py:562` — `f"Use {{{{ and }}}} to include literal braces in the template."`

Here `{{` / `}}` are Python's own f-string escapes. They render to single `{` / `}` at runtime; they have **nothing to do with `.format()`**.

### 2. Escaped JSON inside prompt string literals (`.format()`-style)

These are the interesting ones: they appear inside triple-quoted prompt constants, not f-strings, and use double braces around real JSON:

- `reasons/repair.py:63` — `{{"matched_ids": [...], "rationale": "..."}}`
- `reasons/repair.py:65` — `{{"matched_ids": [], "rationale": "..."}}`
- `reasons/repair.py:106` — `{{"pattern": ..., "rationale": ...}}`
- `reasons/repair.py:125` — `{{"softened_text": ..., "rationale": ...}}`
- `reasons/repair_premises.py:30,35` — `{{` / `}}`
- `reasons/review.py:38,48` — `{{` / `}}`
- `reasons/review_justifications.py:40,46` — `{{` / `}}`
- `reasons/review_premises.py:39,45` — `{{` / `}}`
- `reasons/verify.py:32–38` — nested `{{ "belief-id": {{ ... }} }}`

This is textbook `str.format()` escaping. It implies a downstream `.format(**kwargs)` — but that call does not exist in `reasons/` or `reasons_lib/`.

### 3. Unescaped JSON inside prompts (no escaping at all)

- `reasons/ask.py:53` — `{"tool": "search_beliefs", "query": "search terms"}`
- `reasons/ask.py:353` — `'{"tool": "search_beliefs", "query": "search terms"}'`

If `ASK_PROMPT` were passed through `.format()`, these single braces would raise `KeyError: 'tool'`. Their presence means `ASK_PROMPT` is **not** `.format()`-rendered (or its JSON is injected post-format).

## Per-File Convention Comparison

| File | Prompt constants | Brace style | Implied renderer |
|---|---|---|---|
| `reasons/ask.py` | `ASK_PROMPT`, `FINAL_ASK_PROMPT`, `SIMPLE_ASK_PROMPT`, `FTS_RAG_PROMPT`, `MERGE_PROMPT` | single `{...}` (line 53), f-string `{{...}}` (364, 366) | no `.format()`; f-string only for tool-schema lines |
| `reasons/repair.py` | `EXTRACT_PROMPT`, `MATCH_PROMPT`, `TRIAGE_PROMPT`, `SOFTEN_PROMPT` | `{{...}}` inside triple-quoted string | `.format()`-style, consumer absent locally |
| `reasons/repair_premises.py`, `reasons/review.py`, `reasons/review_justifications.py`, `reasons/review_premises.py`, `reasons/verify.py` | corresponding prompts | `{{` / `}}` on their own lines | `.format()`-style |
| `reasons/propose_update.py:66,74` | `PROPOSE_UPDATE_PROMPT` | `{{` / `}}` | `.format()`-style |
| `reasons/derive.py:554–562` | (f-string, not a prompt constant assignment listed) | `{{{{ ... }}}}` f-string | produces `{{ ... }}` as documentation text |

So the "project-wide convention" is actually **not uniform**. Files that carry template placeholders needing `.format()` use `{{ ... }}`. Files that inline example JSON into the LLM's instructions (like `ASK_PROMPT`) use single braces. `derive.py` uses quadruple braces to *describe* the convention to the model itself.

## The Unresolved Consumer

The escaped braces in `reasons/repair.py`, `reasons/verify.py`, etc. only make sense if something collapses them. The `.format(` search reports **0 matches in `reasons/`**, including `reasons/api.py`. Two possibilities the observations do not resolve:

1. The `.format(` pattern missed the consumer — e.g., `.format_map(`, `str.format(template, **kw)`, `template.format  (...)` with intervening whitespace, or a helper that receives a bound `formatter = template.format` method (which never contains `.format(` at the call site).
2. The consumer lives outside `reasons/` and `reasons_lib/` (e.g., a LangGraph node, a `prompts/` module not surveyed, or an external caller that uses these constants as `.format()` templates).
3. The escaped braces are **vestigial** from a prior `.format()`-based implementation.

The one positive signal that a render step exists: `tests/test_ask_mcp.py:102` asserts `assert '{{' not in prompt`. That test only passes if some pipeline stage collapses `{{ ... }}` into `{ ... }` before the prompt leaves the process — which is exactly what `.format()` does. So a formatting step **does** exist; it just isn't visible as `.format(` in the two directories that were searched.

## What's Missing

To answer the original question definitively, the investigation still needs:

- A search for `\.format_map\(`, `str\.format\(`, and `\.format\s+\(` (whitespace-tolerant) across `reasons/`.
- Any `render_prompt`, `render_template`, `format_prompt`, or `Template(...).substitute` helpers.
- The call site of `ASK_PROMPT` in `reasons/api.py` and its surrounding function, to see how placeholders are substituted.
- The callee that produces the `prompt` referenced at `tests/test_ask_mcp.py:102`.

## Topics to Explore

- [function] `reasons/api.py:analyze_belief` (or the function that consumes `ASK_PROMPT`) — Confirm whether `ASK_PROMPT`/`REVIEW_PROMPT`/etc. are passed through `.format()`, `.format_map()`, or a custom renderer, and at which call site.
- [file] `reasons/repair.py` — Read `EXTRACT_PROMPT` (line 19), `MATCH_PROMPT` (41), `TRIAGE_PROMPT` (67), and `SOFTEN_PROMPT` (108) together with the code that invokes them to see whether `{{ }}` collapses at runtime.
- [file] `tests/test_ask_mcp.py` — Inspect line 102's `assert '{{' not in prompt`; the preceding lines reveal *which* rendering function produced `prompt` and thus where the escape-collapsing lives.
- [general] `prompt-rendering-pipeline` — Trace a single prompt constant (e.g., `VERIFY_PROMPT`) from definition to the LLM request to confirm where `{{`/`}}` becomes `{`/`}`.
- [general] `string-template-vs-dot-format` — Verify whether the project uses `string.Template.substitute` (which does **not** collapse `{{ }}`) or `str.format` (which does), since the double-brace convention is only meaningful under the latter.

## Beliefs

- `no-dot-format-calls-in-reasons-package` — The substring `.format(` appears zero times in both `reasons/` and `reasons_lib/`, despite prompt constants in `reasons/repair.py` using `.format()`-style `{{ }}` escapes.
- `ask-prompt-uses-unescaped-json-braces` — `reasons/ask.py:53` embeds `{"tool": "search_beliefs", ...}` with single braces inside a prompt, meaning `ASK_PROMPT` is not passed through `str.format()` (or its JSON is injected post-format).
- `repair-prompts-use-dot-format-escapes` — `MATCH_PROMPT`, `TRIAGE_PROMPT`, and `SOFTEN_PROMPT` in `reasons/repair.py` (lines 63, 65, 106, 125) wrap sample JSON in `{{ ... }}`, implying a downstream format-style renderer.
- `derive-prompt-uses-fstring-quadruple-braces` — `reasons/derive.py:562` uses `{{{{`/`}}}}` inside an f-string to emit `{{ }}` as literal documentation text, showing f-string escaping is distinct from template escaping.
- `ask-mcp-test-requires-no-residual-double-braces` — `tests/test_ask_mcp.py:102` asserts `'{{' not in prompt`, so the ask-prompt pipeline must include a brace-collapsing renderer even though no `.format(` call is visible in `reasons/`.
