---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: report_belief in reasons/report_belief.py

## `report_belief`

### Purpose
`report_belief` is the public entry point for generating a markdown belief-evidence report for one Truth Maintenance System belief node. It has two modes:

- **Default/structured mode** when `model` is falsey: returns deterministic markdown built by `_build_structured_report`.
- **LLM mode** when `model` is truthy: formats the belief data into prompt text, asks an LLM to synthesize a narrative report, then wraps that LLM output with a standard title/date/status header.

It exists to centralize the “which report backend should run?” decision and to ensure LLM-generated reports receive the same top-level metadata header.

### Contract
Preconditions are implicit; there are no type annotations or runtime validation.

- `node_detail` is expected to be a mapping, normally with keys such as `"text"`, `"truth_value"`, and optionally `"source"`.
- `explain_steps` is expected to be a sized iterable of mappings, usually a list. Each step may contain `"node"`, `"truth_value"`, `"reason"`, `"antecedents"`, `"label"`, and `"outlist"`.
- `premises_data` is expected to be a sized iterable of mappings. Each premise mapping **must** contain an `"id"` key because both report helpers access `pd["id"]`.
- `source_chunks` is expected to be a mapping from premise ID to a list of evidence chunk mappings. It is accessed via `.get(pid, [])`, so it must support `.get`; passing `None` will cause an error when premises are processed.
- `model` is an optional string. Any truthy value selects the LLM path. The default empty string selects structured mode.
- `timeout` is passed only to the LLM path.

On success, the function returns a markdown string. It does not intentionally mutate arguments. It does not validate or sanitize markdown, IDs, or evidence text. Exceptions from malformed data or the LLM call propagate to the caller.

#### Assumptions not enforced by type system
- `source_chunks` is not `None` and supports `.get()` and `in`.
- `premises_data` is sized because `len(premises_data)` is called.
- `explain_steps` and `premises_data` are iterable collections, not one-shot generators.
- All premise mappings contain `"id"`.
- LLM-format antecedents are strings because `", ".join(ants)` is used; non-string antecedents can raise `TypeError` in the LLM-formatting path.
- `generate_report` / `invoke_model` returns a string; the result is joined into the final markdown.
- `node_id` and inserted content are safe for markdown/backtick contexts; the function does not escape them.

### Parameters
- `node_id`: Identifier of the belief being reported. Inserted into the markdown title as `` `{node_id}` ``. If it contains backticks or markdown syntax, formatting can break.
- `node_detail`: Mapping describing the belief. Used for `truth_value`, `text`, and optional `source`. Missing `truth_value` defaults to `"UNKNOWN"`. Missing `text`/`source` are handled with `.get`.
- `explain_steps`: List of justification-chain steps. The structured path prints each step with a `+` marker when `truth_value == "IN"`, otherwise `-`. It also prints antecedents, label, and outlist when present.
- `premises_data`: List of root premises. The structured path prints each premise’s ID, status, text, optional source, and attached source chunks. Its length is used in the section header.
- `source_chunks`: Mapping from premise ID to evidence chunks. In structured mode, a present-but-empty chunk list produces `*No matching source chunks found.*`; an absent premise key produces no evidence line. Each chunk typically has `"filename"`, `"section"`, and `"text"`.
- `model`: Optional model identifier. Falsey means structured report. Truthy means LLM-synthesized report.
- `timeout`: Timeout value passed to `generate_report` / `invoke_model` in LLM mode. Ignored in structured mode.

### Return Value
Returns a markdown string on success.

In LLM mode, the returned string has this shape:

```markdown
# Belief Report: `<node_id>`

*Generated <YYYY-MM-DD> — status: <truth_value>*

<raw LLM-generated content>

```

The LLM content is appended verbatim without escaping or validation. The date is computed after the LLM call returns.

In structured mode, the return value is exactly what `_build_structured_report(...)` returns, including:
- Title and generated date/status line.
- `## Belief` section.
- Optional source line.
- `## Justification Chain` section.
- Root-premises section with evidence blocks in `<details>` elements.

The caller must handle exceptions; this function does not return error objects.

### Algorithm
1. Check `if model:`.
2. If truthy:
   - Call `_format_data_for_prompt(...)` to turn the belief, justification chain, root premises, and source chunks into structured prompt text.
   - Call `generate_report(data_text, model, timeout)`. That helper formats `REPORT_BELIEF_PROMPT` with the data and calls `reasons.llm.invoke_model`.
   - Build header lines:
     - `# Belief Report: `<node_id>``
     - blank line
     - generated date and status line
     - blank line
   - Append the raw LLM content and a trailing blank line.
   - Join all lines with `"\n"` and return.
3. If falsey:
   - Delegate directly to `_build_structured_report(...)` and return its markdown string.

The LLM path does **not** call `_build_structured_report`. It separately formats prompt data, so its intermediate representation differs from the deterministic report. For example, `_format_data_for_prompt` omits `step["outlist"]`, while `_build_structured_report` includes it.

### Side Effects
- Calls `date.today()` to produce the generated-date string.
- In LLM mode, performs an external LLM call through `generate_report` → `invoke_model`. This may involve network I/O, blocking, authentication, and timeout behavior.
- Does not write files or mutate input structures.
- `generate_report` imports `.llm` lazily inside the function, so the LLM module import happens at call time.

### Error Handling
There is no `try`/`except` here. Errors propagate.

Likely exceptions include:
- `AttributeError` if `node_detail`, `source_chunks`, a step, or a chunk is `None` or not mapping-like where `.get()` is called. Notably, `source_chunks.get(...)` is called before the later `source_chunks is not None` check, so passing `source_chunks=None` will fail when premises are processed.
- `KeyError` if any premise mapping lacks `"id"`.
- `TypeError` if `premises_data` is unsized, if iterables contain malformed elements, if antecedents are joined as strings in the LLM formatter and are not strings, or if `generate_report` returns a non-string that is later joined.
- LLM-related exceptions from `invoke_model`: timeout, network, auth, invalid model, provider errors, etc.

There is no automatic fallback from LLM mode to structured mode. If the caller wants fallback behavior, it must catch exceptions and retry with `model=""`.

### Usage Patterns
Typical calls:
- Deterministic report: `report_belief(node_id, node_detail, steps, premises, chunks)`
- LLM report: `report_belief(node_id, node_detail, steps, premises, chunks, model="...")`

Caller obligations:
- Gather and pass a `source_chunks` mapping, usually `{}` when no evidence exists.
- Pass lists for `explain_steps` and `premises_data`.
- Ensure every premise mapping has an `"id"`.
- Catch LLM exceptions if a reliable/fallback path is required.
- Treat returned markdown as trusted output; do not pass unsanitized content if it may be rendered in a sensitive context.

### Dependencies
- Standard library: `datetime.date`.
- Internal helpers in the same module:
  - `_format_data_for_prompt`
  - `_build_structured_report`
  - `generate_report`
- Module constant: `REPORT_BELIEF_PROMPT`.
- Lazy dependency inside `generate_report`: `from .llm import invoke_model`.
- Tests: `tests/test_report_belief.py`.

## Topics to Explore
- [file] `reasons/report_belief.py` — Contains the companion helpers that implement the actual structured and prompt-formatted report content.
- [function] `reasons/report_belief.py:_build_structured_report` — Shows exact deterministic markdown formatting for justification chains, root premises, and evidence blocks.
- [function] `reasons/report_belief.py:generate_report` — Builds the final LLM prompt and delegates to `invoke_model`; useful for understanding the LLM boundary.
- [general] `llm-invoke-contract` — How `invoke_model` handles model selection, timeout, retries, and provider exceptions.
- [file] `tests/test_report_belief.py` — Expected behavior for both structured and model-backed report generation.

## Beliefs
- `model-parameter-selects-llm-path` — A truthy `model` runs `_format_data_for_prompt`, calls `generate_report`, and wraps the result; a falsey `model` calls `_build_structured_report`.
- `source-chunks-is-required-mapping` — Both report paths call `source_chunks.get(pid, [])`, so `source_chunks` must support `.get`; `None` is not actually handled despite a later `is not None` check.
- `premise-id-key-is-required` — Both `_build_structured_report` and `_format_data_for_prompt` access `pd["id"]`, so every premise mapping must contain an `id` key.
- `structured-report-marks-non-in-with-minus` — In structured markdown, any `truth_value` other than exactly `"IN"` is rendered with the `"-"` marker.
- `prompt-format-omits-outlist` — `_format_data_for_prompt` does not include a step’s `outlist`, even though `_build_structured_report` does.
