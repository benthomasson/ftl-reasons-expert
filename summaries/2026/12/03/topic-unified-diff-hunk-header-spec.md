---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Compare this narrow parser against the broader unified-diff spec, especially new-side counts and context headings.

## Narrow parser vs unified-diff spec

The only diff parser visible in the observations is `parse_diff_hunks` in `reasons/check_stale.py:251`. It is not a general unified-diff parser. It is a narrow hunk-header scanner used to extract **old-side line ranges** for stale detection.

Its core regex is at `reasons/check_stale.py:257`:

```python
r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@'
```

That tells most of the story:

- It captures the **old start** as group 1.
- It captures the **old count** as group 2, optionally.
- It consumes the **new start and new count**, but does not capture them.
- It stops matching at the closing `@@`, so it tolerates trailing context headings but ignores them.
- It appends `(start, start + count - 1)` at `reasons/check_stale.py:262`, producing old-side intervals only.

The docstring at `reasons/check_stale.py:252` confirms this intent: “Parse unified diff hunk headers, return OLD-side (start, end) ranges.” It also says it skips hunks with `count=0` because pure insertions do not affect old lines (`reasons/check_stale.py:254`).

### New-side counts

A broader unified-diff parser would capture the full hunk header shape:

```text
@@ -old_start,old_count +new_start,new_count @@ optional section heading
```

The narrow parser consumes `+new_start,new_count` in the regex but discards both values. That is acceptable for `check_stale.py`, because the call site at `reasons/check_stale.py:284-285` only checks whether an old-side hunk range overlaps a pinned source-line range:

```python
if hunk_end >= line_start and hunk_start <= line_end:
```

So the narrow parser cannot:

- map old lines to new lines,
- apply a patch,
- validate hunk body line counts,
- distinguish a pure deletion because `new_count == 0`,
- use new-side counts for any post-change position logic.

It only handles pure insertion via `old_count == 0`, which is tested at `tests/test_pin_sources.py:307` with `@@ -89,0 +90,3 @@` and expected to return `[]`.

### Context / section headings

Unified-diff hunk headers may include arbitrary trailing text after the second `@@`, commonly a function or section heading:

```text
@@ -89,5 +89,7 @@ def some_function():
```

The narrow regex does not capture that text. Because it is not end-anchored after `@@`, it will still match the header and simply ignore the trailing heading. The test at `tests/test_pin_sources.py:291` confirms this: a header with `def some_function():` still yields `[(89, 93)]`.

So the parser is permissive about context headings but provides no access to them. If you needed section-aware diagnostics, function attribution, or better stale messages, you would need to capture text after the closing `@@`.

### Omitted counts

The unified-diff spec allows omitted counts to default to `1`. The narrow parser’s old-count group is optional: `(?:,(\d+))?`. The test at `tests/test_pin_sources.py:303` confirms that `@@ -42 +42,2 @@` is expected to produce `[(42, 42)]`, which is consistent with defaulting the old count to `1`.

### What is missing from the observations

The full body of `parse_diff_hunks` between lines 258 and 261 is not shown, so the exact default-count assignment and skip logic are inferred from the docstring and tests. However, the tests in `tests/test_pin_sources.py:289-315` cover omitted counts, zero old counts, multiple hunks, empty diffs, and context headings.

### Bottom line

`parse_diff_hunks` is intentionally narrower than the unified-diff spec. For stale detection, that narrowness is appropriate: it only needs old-side hunk ranges. It should not be reused as a general patch parser, because it ignores new-side counts and context headings, and it does not parse hunk bodies or file headers.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks` — Inspect the full implementation to confirm default-count handling and zero-count skip logic.
- [file] `tests/test_pin_sources.py` — `TestParseDiffHunks` shows expected behavior for omitted counts, zero counts, multiple hunks, and context headings.
- [general] `stale-hunk-overlap` — How the call site at `reasons/check_stale.py:284-285` uses old-side hunk ranges to mark pinned source lines stale.
- [general] `unified-diff-new-side-mapping` — What `new_start` and `new_count` would be needed for patch application or old-to-new line mapping.
- [general] `hunk-context-headings` — How section/function text after the closing `@@` could be captured for richer stale diagnostics.

## Beliefs

- `parse-diff-hunks-returns-old-side-ranges` — `parse_diff_hunks` returns only old-side `(start, end)` intervals, as stated at `reasons/check_stale.py:252` and appended at line 262.
- `parse-diff-hunks-ignores-new-side-counts` — The regex at `reasons/check_stale.py:257` consumes but does not capture `+new_start` or `new_count`.
- `parse-diff-hunks-tolerates-context-headings` — The regex is not end-anchored after `@@`, so `@@ -89,5 +89,7 @@ def some_function():` matches and is tested at `tests/test_pin_sources.py:291`.
- `parse-diff-hunks-skips-old-count-zero` — A hunk with old count `0` is skipped per the docstring at `reasons/check_stale.py:254` and the test at `tests/test_pin_sources.py:307`.
- `parse-diff-hunks-defaults-omitted-old-count-to-one` — The test at `tests/test_pin_sources.py:303` expects `@@ -42 +42,2 @@` to produce `(42, 42)`.
