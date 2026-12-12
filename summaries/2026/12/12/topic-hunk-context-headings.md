---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: How section/function text after the closing `@@` could be captured for richer stale diagnostics.

## How to capture section/function text after `@@`

Git hunk headers look like this:

```text
@@ -old_start,old_count +new_start,new_count @@ optional section/function context
```

The two hunk-header regexes in `reasons/check_stale.py` currently stop at the closing `@@`:

- `reasons/check_stale.py:454`
  ```python
  r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@'
  ```
- `reasons/check_stale.py:470`
  ```python
  r'^@@ -(\d+)(?:,(\d+))? \+(\d+)(?:,(\d+))? @@'
  ```

Because the regex ends at `@@`, any trailing text such as `def some_function():` is not captured. That text is already present in the test fixtures, for example `tests/test_pin_sources.py:291`:

```text
@@ -89,5 +89,7 @@ def some_function():
```

To use it for richer stale diagnostics, capture the remainder of the hunk-header line and propagate it into the hunk/result data.

### Recommended regex shape

Prefer a single compiled hunk-header regex with named groups, and use a positive lookahead so the match still ends at the closing `@@`. This matters if existing code uses `Match.end()` as the start of the hunk body or as a boundary between headers.

```python
HUNK_HEADER_RE = re.compile(
    r'^@@ -(?P<old_start>\d+)(?:,(?P<old_count>\d+))? '
    r'\+(?P<new_start>\d+)(?:,(?P<new_count>\d+))? '
    r'@@(?=(?: (?P<section>.*))?$)',
    re.MULTILINE,
)
```

Then normalize it:

```python
section = (m.group("section") or "").strip() or None
```

This still matches headers with no trailing section, such as `tests/test_pin_sources.py:303`:

```text
@@ -42 +42,2 @@
```

For those, `section` is `None`.

### Why use a lookahead instead of consuming the section?

A consuming regex would also work:

```python
r'^@@ ... @@(?: (?P<section>.*))?$'
```

But that moves `Match.end()` to the end of the hunk-header line. If the code around `reasons/check_stale.py:454` or `:470` uses `m.end()` to locate the start of the hunk body, this would change behavior. The lookahead form captures the section without changing the existing header span.

### Where to thread the captured value

1. In the hunk parser around `reasons/check_stale.py:454` and `:470`, store the section on each parsed hunk, e.g.:
   ```python
   {"old_start": ..., "old_count": ..., "section": section}
   ```
   Prefer a dict or named tuple rather than adding a bare positional tuple field, to avoid breaking existing unpacking.

2. Pass the section through the line-mapping helpers. `tests/test_check_stale_pinned_lines.py` imports `map_lines_through_hunks` and `file_lines_changed_since`, so those are likely the callers/paths that parse hunks and produce line-change information.

3. Add the section to stale diagnostic result dicts built by `check_stale` at `reasons/check_stale.py:185`, especially where `_pinned_result(...)` is called. The `_pinned_result` body is not included in the observed excerpt, but that is the natural place to add a field like `"section"` or `"hunk_section"` when the value is non-empty.

4. Only emit the field when there is useful text, so diagnostics do not gain noisy `"section": None` entries.

### Important limitation

The `@@` section text is only available on code paths that parse a Git diff. The hash-based stale path in `check_stale` uses `hash_file` / `hash_lines` and does not inherently have a hunk header. So this enrichment applies to git-aware/diff-derived diagnostics, not every stale result. For hash-only results, you would need a separate context heuristic or no section field at all.

The observations do not include the function bodies around `reasons/check_stale.py:454` and `:470`, nor `_pinned_result`, so the exact insertion points and existing return shapes are not fully visible from the excerpt.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — Main stale-check entry point that produces result dicts and calls `_pinned_result`.
- [function] `reasons/check_stale.py:_pinned_result` — Likely place to add a structured section/context field to pinned-line diagnostics.
- [file] `tests/test_pin_sources.py` — Contains hunk headers with trailing `def some_function():` and headers without section text.
- [file] `tests/test_check_stale_pinned_lines.py` — Exercises `map_lines_through_hunks` and `file_lines_changed_since`, the likely consumers of parsed hunk metadata.
- [general] `git-xfuncname-context` — Git’s hunk section text is heuristic context, not guaranteed to be a real function name.

## Beliefs

- `hunk-header-regex-captures-only-ranges` — The regexes at `reasons/check_stale.py:454` and `:470` stop at the closing `@@` and do not capture trailing section text.
- `hunk-header-section-is-optional` — Git hunk headers may omit trailing context, as shown by the bare headers in `tests/test_pin_sources.py:303` and `:307`.
- `lookahead-capture-preserves-header-span` — A positive lookahead after `@@` can capture section text while keeping `Match.end()` at the closing `@@`.
- `check-stale-results-have-reason-field` — Stale diagnostics include a `reason` value such as `content_changed`, `lines_moved`, `source_deleted`, or `truncated_hash`.
- `pinned-line-verdicts-use-pinned-lines-hash` — `check_stale` uses `pinned_lines` and `pinned_lines_hash` to generate pinned-line diagnostics through `_pinned_result`.
