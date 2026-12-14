---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Function: _format_antecedents in reasons/repair.py

## `_format_antecedents` in `reasons/repair.py`

### Purpose

`_format_antecedents` builds the evidence section used by the `soften` repair path. When an invalid belief is triaged as `soften`, `repair_beliefs` needs a human-readable list of that belief’s antecedents to pass into `SOFTEN_PROMPT`. This helper converts the belief’s TMS justifications into lines like:

```text
- premise-id: premise text
```

It exists to keep prompt-formatting logic isolated and to provide a fallback string when no antecedent text can be resolved.

### Contract

Preconditions, loosely enforced by convention only:

- `node` is a mapping representing the belief being repaired.
- `nodes` is a mapping from belief/premise IDs to node mappings.
- If `node["justifications"]` exists, it should be an iterable of mapping-like justification objects.
- If a justification has `"antecedents"`, it should be an iterable of IDs.
- Each resolved antecedent node in `nodes` is expected to be a mapping with an optional `"text"` field.

Postconditions:

- Returns a string.
- Does not mutate `node` or `nodes`.
- For every antecedent ID found across all justifications, if `nodes.get(ant_id)` is truthy, appends one line:
  `- {ant_id}: {ant.get("text", "")}`
- If no such lines are produced, returns the literal `"(no antecedents)"`.
- Preserves traversal order: justification order, then antecedent order.
- Does not deduplicate antecedent IDs.
- Does not filter by truth value, validity, or type of antecedent.
- Only formats direct antecedents; it does not recurse or include transitive dependencies.

### Parameters

- `node`: the current belief node. Expected to be a dict-like object. The relevant key is `"justifications"`. The belief’s own `"text"` is not used here.
  - Missing `"justifications"` is treated as `[]`.
  - `"justifications": None` is not handled and will raise `TypeError`.
  - A non-iterable `"justifications"` value will raise `TypeError`.

- `nodes`: full mapping from node ID to node dict. Used to resolve each antecedent ID to its text.
  - Missing IDs are skipped silently.
  - Present but falsey values, such as `{}`, are also skipped because the check is `if ant:`.
  - Present truthy non-mapping values will fail when `ant.get(...)` is called.
  - If `nodes` is `None` or not mapping-like, `nodes.get(...)` raises `AttributeError`.

Edge cases:

- An antecedent node with `"text": ""` still produces a line ending with a blank value: `- id: `.
- An antecedent node missing `"text"` produces `- id: ` because of `.get("text", "")`.
- An antecedent node with `"text": None` produces `- id: None` because the value is interpolated directly.
- Duplicate antecedent IDs across justifications are repeated in the output.
- Missing antecedent IDs are omitted; if all are missing, the fallback is returned.

### Return Value

Returns either:

- A newline-joined string of antecedent lines:
  ```text
  - id1: text one
  - id2: text two
  ```
- Or exactly `"(no antecedents)"` when `lines` is empty.

The caller passes this string into `soften_belief(...)` as the `antecedents_text` argument, which is interpolated into `SOFTEN_PROMPT`.

### Algorithm

1. Initialize `lines = []`.
2. Iterate over `node.get("justifications", [])`.
3. For each justification, iterate over `j.get("antecedents", [])`.
4. Look up the antecedent node with `nodes.get(ant_id)`.
5. If the lookup returns a truthy value, append:
   `f"- {ant_id}: {ant.get('text', '')}"`
6. After all justifications and antecedents are processed, return:
   - `"\n".join(lines)` if `lines` is non-empty.
   - `"(no antecedents)"` otherwise.

### Side Effects

None. The function is read-only:

- No mutation of `node` or `nodes`.
- No printing.
- No file/database/network I/O.
- No API calls.
- No LLM calls.

### Error Handling

There is no explicit error handling. The function relies on `.get(...)` defaults for missing keys and silently skips unresolved antecedent IDs.

Exceptions can propagate for malformed data:

- `AttributeError` if `node`, a justification, `nodes`, or a truthy antecedent value is not mapping-like.
- `TypeError` if `"justifications"` or `"antecedents"` exists but is `None` or otherwise non-iterable.
- `nodes.get(...)` raises if `nodes` does not support `.get`.

In the normal caller, `_format_antecedents` is invoked inside the per-belief `try` block in `repair_beliefs`, so an exception will be caught and recorded in `result["error"]` rather than crashing the whole repair batch.

Missing antecedent IDs are not errors. They are intentionally or accidentally swallowed by the `if ant:` guard.

### Usage Patterns

The only in-file caller is the `soften` branch of `repair_beliefs`:

```python
ant_text = _format_antecedents(node, nodes)
soften_result = soften_belief(
    node.get("text", ""), ant_text,
    model=model, timeout=timeout,
)
```

Caller obligations:

- Pass the full `nodes` mapping, or at least all nodes referenced by `node`’s antecedents. If `nodes` is incomplete, evidence is silently omitted and the soften prompt may ask the LLM to weaken the belief using incomplete evidence.
- Expect duplicates if an antecedent appears in multiple justifications.
- Treat the fallback string `"(no antecedents)"` as meaningful prompt content, not as an empty evidence list.

Because the function is private, external callers should generally not depend on it except in tests.

### Dependencies

This function uses only Python built-ins. It depends on the runtime shape of the belief network:

- `node["justifications"]`
- `justification["antecedents"]`
- `nodes[antecedent_id]["text"]`

It is part of the `soften` repair flow and indirectly feeds `SOFTEN_PROMPT` through `soften_belief`.

### Assumptions Not Enforced by Types

- `nodes` maps IDs to node dicts, not to raw text strings.
- `justifications` and `antecedents` are iterable when present.
- Missing keys are safe, but present keys with `None` are not.
- An antecedent “exists” if `nodes.get(ant_id)` is truthy, so an empty dict is treated as absent.
- Repeated antecedent IDs are acceptable and intentionally or unintentionally duplicated in the prompt.
- Antecedent text is assumed to be string-like, but `None` would be rendered as `"None"`.

## Topics to Explore

- [file] `tests/test_repair.py` — Covers repair-pattern behavior and may reveal expected soften formatting and edge cases.
- [function] `reasons/repair.py:soften_belief` — Consumes the formatted antecedents and shows how the evidence block is used in `SOFTEN_PROMPT`.
- [function] `reasons/review.py:format_belief_for_review` — Produces related prompt context and reveals the expected node/justification schema.
- [general] `belief-network-node-schema` — Clarifies the shapes of `nodes`, `justifications`, `antecedents`, and `text` used by both review and repair flows.
- [function] `reasons/api.py:supersede_with_text` — Applies the softened text downstream, showing the full effect of the soften repair path.

## Beliefs

- `format-antecedents-returns-fallback-without-resolved-antecedents` — `_format_antecedents` returns the literal `"(no antecedents)"` when no antecedent ID resolves to a truthy node.
- `format-antecedents-skips-missing-node-ids` — Antecedent IDs absent from the `nodes` mapping are silently omitted rather than raising.
- `format-antecedents-flattens-justifications-without-deduplication` — It emits one line per antecedent occurrence across all justifications in iteration order, preserving duplicates.
- `format-antecedents-is-read-only` — The function mutates neither `node` nor `nodes` and performs no I/O or external calls.
- `soften-repair-uses-format-antecedents` — In `repair_beliefs`, the `soften` pattern calls `_format_antecedents` and passes its result to `soften_belief` as `antecedents_text`.
