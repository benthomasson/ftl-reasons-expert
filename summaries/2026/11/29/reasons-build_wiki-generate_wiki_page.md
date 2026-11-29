---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: generate_wiki_page in reasons/build_wiki.py

## Purpose

`generate_wiki_page` creates the markdown body for one wiki page by:

1. Formatting the selected belief nodes into a compact text block.
2. Injecting that text and the topic label into `WIKI_PAGE_PROMPT`.
3. Calling the project’s LLM wrapper, `invoke_model`, to synthesize a readable wiki article.

It exists so `build_wiki` can optionally replace the raw per-belief markdown rendering with an LLM-generated narrative for each topic group.

## Contract

### Preconditions

- `node_details` is expected to be a mapping from node ID to a `show_node`-style dict.
- For each node ID present in `node_details`, the detail dict must contain at least:
  - `"truth_value"`
  - `"text"`
- `node_ids` should be a sortable iterable of node IDs, normally strings.
- `topic` should be a display label suitable for inclusion in prose.
- `model` should be a model identifier accepted by `invoke_model`.
- `timeout` should be a timeout value accepted by `invoke_model`.
- `.llm.invoke_model` must be importable at call time.

### Postconditions

- Returns the result of `invoke_model(prompt, model=model, timeout=timeout)`.
- Does not write files, mutate `node_details`, or mutate the node detail dictionaries.
- May consume a one-shot iterator passed as `node_ids`, because `_format_beliefs_for_prompt` calls `sorted(node_ids)`.
- The returned value is expected by the caller to be markdown text, but this function does not validate or enforce that.

### Invariants

- Missing node details are silently skipped.
- The generated prompt includes only some belief metadata: status, text, antecedent dependencies, and dependents.
- It does not include duplicate/superseded/defeater metadata that `_format_node` uses for raw fallback pages.
- No exception handling is performed inside this function.

## Parameters

- `topic`
  - Human-readable topic or group label.
  - Used directly in `WIKI_PAGE_PROMPT.format(topic=topic, ...)`.
  - Empty strings or unusual characters are not rejected, though they may produce odd prompt text.

- `node_ids`
  - Iterable of belief/node IDs belonging to the topic group.
  - Sorted inside `_format_beliefs_for_prompt`.
  - Must contain sortable values; normally homogeneous strings.
  - Duplicate IDs are not filtered and would appear multiple times in the formatted prompt.

- `node_details`
  - Mapping `{node_id: detail_dict}`.
  - For each included node, `detail_dict` must provide `truth_value` and `text`.
  - Optional fields used:
    - `justifications`
    - `supporting_justification`
    - `dependents`
  - If a node ID is absent or maps to a falsy value, it is skipped.

- `model`
  - Forwarded directly to `invoke_model`.
  - The function itself does not check for empty string, `None`, or validity.
  - In `build_wiki`, this function is only called when `model` is truthy.

- `timeout`
  - Forwarded directly to `invoke_model`.
  - No validation or unit conversion is performed.

## Return Value

Returns whatever `invoke_model(...)` returns.

In normal usage, that should be a markdown string. `build_wiki` expects a string because it later does:

```python
page_lines.append(generated_content[label])
page_text = "\n".join(page_lines)
```

If `invoke_model` returns a non-string value, this function will not complain immediately, but `build_wiki` may fail later when joining page lines.

The function does not strip whitespace, validate markdown, or check that the LLM followed the prompt.

## Algorithm

1. Lazily import `invoke_model` from `.llm`:

   ```python
   from .llm import invoke_model
   ```

   This avoids importing the LLM module until a page is actually generated.

2. Format beliefs via `_format_beliefs_for_prompt(node_ids, node_details)`.

   That helper:
   - Iterates `nid` over `sorted(node_ids)`.
   - Looks up `detail = node_details.get(nid)`.
   - Skips any missing or falsy detail.
   - Emits:
     - `### {nid}`
     - `Status: {truth_value}`
     - `Text: {text}`
   - If `supporting_justification` is a valid index into `justifications`, uses only that justification’s antecedents as `"Depends on"`.
   - Otherwise unions antecedents from all justifications.
   - Adds `"Supports:"` from `detail["dependents"]`, if present.
   - Returns all formatted beliefs as one newline-joined string.

3. Build the full prompt:

   ```python
   prompt = WIKI_PAGE_PROMPT.format(topic=topic, beliefs=beliefs_text)
   ```

   The template includes instructions to write encyclopedic prose, organize with markdown headers, mention belief IDs, and avoid including a title.

4. Call the LLM:

   ```python
   return invoke_model(prompt, model=model, timeout=timeout)
   ```

## Side Effects

- Performs a lazy import of `reasons.llm`.
- Calls an external LLM through `invoke_model`, which may perform network I/O, consume tokens, log, retry, or raise.
- May consume a one-shot `node_ids` iterator because it sorts it.
- Reads nested structures from `node_details` but does not mutate them.
- Does not perform file I/O itself.
- No caching: repeated calls with identical inputs will call the LLM again.

## Error Handling

This function does not catch exceptions. Errors propagate to the caller.

Likely failure modes:

- `ImportError` / `ModuleNotFoundError` if `.llm` cannot be imported.
- `TypeError` if `node_ids` is `None` or contains non-sortable mixed types.
- `AttributeError` if `node_details` is not a mapping or a truthy detail value is not a dict.
- `KeyError` if a present detail dict lacks `"truth_value"` or `"text"`.
- `TypeError` if `supporting_justification` has an incompatible type, or if antecedent/dependent values are not mutually sortable.
- Exceptions from `invoke_model`: timeout, authentication, network, rate-limit, provider errors, etc.

In `build_wiki`, generation calls are wrapped in `try/except`:

- Sequential path catches exceptions and prints a warning to `stderr`.
- Parallel path catches exceptions from `future.result()` and prints a warning.
- Failed groups are omitted from `generated_content`, causing `build_wiki` to fall back to raw `_format_node` rendering.

However, `generate_wiki_page` itself has no fallback behavior.

## Usage Patterns

Typically called from `build_wiki` only when `model` is truthy:

- Sequentially when `parallel == 0`.
- Concurrently through `ThreadPoolExecutor` when `parallel > 0`.

Example caller shape:

```python
content = generate_wiki_page(
    label,
    nids,
    node_details,
    model,
    timeout,
)
```

Caller obligations:

- Provide complete enough `node_details` for the desired output.
- Pass a valid model and timeout if using an LLM.
- Handle or expect exceptions from the LLM layer.
- Treat the return value as markdown text.
- Be aware that generated content is later passed through `_linkify`, so belief IDs mentioned by the LLM may become markdown links.

In parallel mode, `generate_wiki_page` itself does not lock or synchronize. It reads shared `node_details`, but if `invoke_model` uses a non-thread-safe shared client, that is a concern for `invoke_model` and the caller.

## Dependencies

Internal dependencies:

- `_format_beliefs_for_prompt` — formats node details into prompt text.
- `WIKI_PAGE_PROMPT` — fixed prompt template.
- `.llm.invoke_model` — actual LLM invocation layer.

External dependencies:

- None directly beyond Python’s standard formatting and iteration behavior, but `invoke_model` likely depends on the configured LLM provider/client.

## Assumptions Not Enforced by the Type System

- `node_ids` is sortable and normally contains unique string IDs.
- `node_details` values are dict-like and contain the required keys.
- `supporting_justification` is either `None` or a valid integer-like index.
- `justifications`, `antecedents`, and `dependents` have the expected list/set/dict shapes.
- `model` is a valid model identifier when the function is called.
- `timeout` is compatible with `invoke_model`.
- `invoke_model` returns a string.
- The prompt size fits within the model context window; there is no truncation or token accounting here.
- The LLM output is acceptable without validation.

## Topics to Explore

- [file] `tests/test_build_wiki.py` — Shows expected behavior, fallback handling, and how LLM generation is mocked or tested.
- [function] `reasons/build_wiki.py:_format_beliefs_for_prompt` — Defines exactly which belief fields are exposed to the LLM and how dependencies are selected.
- [function] `reasons/llm.py:invoke_model` — Defines the actual LLM API contract, timeout behavior, return type, and exceptions propagated by this function.
- [file] `reasons/build_wiki.py` — `build_wiki` orchestrates sequential/parallel generation, fallback rendering, and final linkification.
- [general] `generated-page-fallback` — How failed or skipped LLM generation falls back to raw `_format_node` markdown.

## Beliefs

- `generate-wiki-page-delegates-to-invoke-model` — The function formats the prompt and returns `invoke_model(...)` directly without validating or post-processing the result.
- `generate-wiki-page-requires-truth-value-and-text` — `_format_beliefs_for_prompt` accesses `detail['truth_value']` and `detail['text']`, so present details missing either key raise `KeyError`.
- `generate-wiki-page-skips-missing-node-details` — Node IDs absent from `node_details`, or mapped to a falsy detail, are silently omitted from the formatted beliefs block.
- `generate-wiki-page-does-not-catch-llm-errors` — Exceptions from prompt formatting or `invoke_model` propagate; `build_wiki` catches them around generation and falls back to raw node rendering.
- `generate-wiki-page-prompt-omits-metadata` — The LLM prompt includes status, text, dependencies, and dependents, but not duplicate, superseded, or defeater metadata used by `_format_node`.
