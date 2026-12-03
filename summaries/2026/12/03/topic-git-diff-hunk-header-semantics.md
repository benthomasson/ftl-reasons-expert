---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The unified diff spec for `-A,B +C,D` counts, especially what a zero count means for the anchor side.

## Unified diff hunk counts

A unified diff hunk header has the form:

```diff
@@ -A,B +C,D @@
```

- `-A,B` describes the **old/original** file side.
- `+C,D` describes the **new/modified** file side.
- `B` and `D` are **counts**, not end line numbers. They count the number of lines from that file represented in the hunk, including context lines and changed lines.
- If the count is omitted, it defaults to `1`. So `@@ -42 +42,2 @@` means old side has one line at old line `42`.
- For a nonzero count, the inclusive range is `A .. A+B-1` for the old side and `C .. C+D-1` for the new side.

The special case is a **zero count**. A zero count means that side contributes **no lines** to the hunk. The start number is then an anchor/boundary, not an included line:

- `-A,0` means there are no old lines here; content is being inserted after old line `A`. Equivalently, the insertion point is between old line `A` and old line `A+1`. If `A == 0`, insertion is before old line 1.
- `+C,0` means there are no new lines here; content is being deleted after new line `C`. If `C == 0`, deletion is at the beginning of the new file.

So `@@ -89,0 +90,3 @@` does **not** mean old line 89 was touched. It means old side has zero lines, anchored after old line 89, and the new side adds 3 lines starting at new line 90.

## How this codebase handles it

`parse_diff_hunks` in `reasons/check_stale.py:251` parses only the old side of hunk headers. The regex at `reasons/check_stale.py:257` is:

```python
r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@'
```

It captures the old start and optional old count, but only syntactically matches the new-side start/count. The docstring at `reasons/check_stale.py:254` says it skips hunks with count `0`, describing them as pure insertions that do not affect old lines. The tests confirm this behavior:

- `tests/test_pin_sources.py:291-292`: `@@ -89,5 +89,7 @@` returns `[(89, 93)]`, because the old range is `89..93`.
- `tests/test_pin_sources.py:303-304`: `@@ -42 +42,2 @@` returns `[(42, 42)]`, because the omitted old count defaults to `1`.
- `tests/test_pin_sources.py:307-308`: `@@ -89,0 +90,3 @@` returns `[]`, because old count `0` means there are no old-side lines to return. The parser does not treat the anchor `89` as a one-line range.

For nonzero counts, `reasons/check_stale.py:262` computes the inclusive end as `start + count - 1`. Those ranges are later used at `reasons/check_stale.py:284-285` to test overlap with stale line ranges.

If you needed to apply patches or reason about new-side anchors, this parser would be insufficient because it ignores the new-side start/count values.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks` — Confirm how old-side counts are parsed, defaulted, and skipped when zero.
- [file] `tests/test_pin_sources.py` — Read `TestParseDiffHunks` for concrete expectations around omitted and zero counts.
- [file] `reasons/check_stale.py` — See how parsed hunk ranges are intersected with stale line ranges at lines 284-285.
- [general] `unified-diff-zero-count-anchors` — Compare this implementation with GNU diff semantics for insertions/deletions at file boundaries.

## Beliefs

- `parse-diff-hunks-returns-old-side-ranges` — `parse_diff_hunks` returns inclusive old-side `(start, end)` tuples and ignores new-side ranges.
- `zero-old-count-is-skipped` — A hunk with `-A,0` produces no returned range, as shown by `@@ -89,0 +90,3 @@` returning `[]`.
- `omitted-count-defaults-to-one` — The optional old count in the hunk regex is treated as `1`, as tested by `@@ -42 +42,2 @@` yielding `(42, 42)`.
- `hunk-end-is-inclusive` — For nonzero counts the returned end is `start + count - 1`.
- `new-side-counts-are-only-syntactically-matched` — The regex matches new start/count text but does not capture or use those values.
