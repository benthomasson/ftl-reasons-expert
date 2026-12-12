---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Background on the `@@ -A,B +C,D @@` grammar and how git chooses anchor points for pure insertions (after line `A` vs. before line `A+1`).

## Hunk header grammar

A unified-diff hunk header has the form:

```text
@@ -A,B +C,D @@
```

- `A` — 1-based start line on the **old** side.
- `B` — number of old lines in the hunk.
- `C` — 1-based start line on the **new** side.
- `D` — number of new lines in the hunk.
- An omitted count means `1`: `@@ -42 +42,2 @@` has old count `1` and new count `2`.
- A count of `0` means that side has an empty range. For insertions, the old side is empty: `-A,0`.
- `A = 0` is allowed when the old side is empty and the insertion is before the first line.

The repository’s parser shows this directly:

- `reasons/check_stale.py:parse_diff_hunks` uses the regex at line 454: `^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@`. Its docstring/comment says it skips hunks with `count == 0` because pure insertions “don’t affect old lines” (`reasons/check_stale.py:451`).
- `reasons/check_stale.py:parse_diff_hunks_full` uses the regex at line 470 and keeps all four values. Its comment at lines 466–467 is the key convention: for pure insertions, `old_count == 0`, and **`old_start` is the old line that the new lines follow**.
- Anything after the closing `@@`, such as `@@ -89,5 +89,7 @@ def some_function():`, is section/function context and not part of the numeric coordinates. See `tests/test_pin_sources.py:291`.

## Pure insertions and Git’s anchor convention

A pure insertion has:

```text
@@ -A,0 +C,D @@
```

with `D > 0`.

Git anchors the insertion to the **old line before the inserted block**:

- `@@ -89,0 +90,3 @@` means “insert 3 lines after old line 89”, equivalently “before old line 90”.
- `@@ -0,0 +1,2 @@` means “insert 2 lines before old line 1”, i.e. after conceptual line 0.

So for `A >= 1`, “after line `A`” and “before line `A+1`” describe the same gap. The code uses the “after line `A`” representation: `old_start` is `A`. This matters for pinned ranges.

`reasons/check_stale.py:map_lines_through_hunks` encodes the interpretation at lines 487–497:

```python
if old_count == 0:
    if line_start <= old_start < line_end:
        return None
    if old_start < line_start:
        offset += new_count
    continue
```

For a pinned old range `[line_start, line_end]`, a pure insertion at `old_start = A` is:

- **above the range** if `A < line_start`; it shifts the range down by `new_count`.
- **inside the range** if `line_start <= A < line_end`; the pinned text is no longer a contiguous slice, so `map_lines_through_hunks` returns `None`.
- **at or below the last pinned line** if `A >= line_end`; it does not shift the range.

The tests make the boundary cases explicit. In `tests/test_check_stale_pinned_lines.py:531-534`, for pinned lines `3-4`:

```text
((0, 0, 1, 2), (5, 6))      # insertion at the top
((2, 0, 3, 1), (4, 5))      # insertion just above [after old line 2]
((3, 0, 4, 1), None)        # insertion between 3 and 4 [after old line 3]
((4, 0, 5, 1), (3, 4))      # insertion just below [after old line 4]
```

So `A=2` is before old line 3 and shifts `3-4` to `4-5`. `A=3` is before old line 4, i.e. between the pinned lines, so the range is touched. `A=4` is after old line 4, i.e. below the pinned range, so `3-4` stays `3-4`.

This convention also explains why `parse_diff_hunks` skips `count == 0`: it returns affected **old-side** ranges, and a pure insertion does not replace or delete old lines. But line mapping needs the full parser because an insertion above a pinned range must shift its old line numbers.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks_full` — See how all four hunk-header coordinates are parsed, including zero-count old ranges.
- [function] `reasons/check_stale.py:map_lines_through_hunks` — Trace the offset and overlap logic that turns `old_start` into “above”, “inside”, or “below” for a pinned range.
- [file] `tests/test_check_stale_pinned_lines.py` — Read the boundary tests around lines 252–262 and 526–534 for concrete insertion-anchor examples.
- [general] `unified-diff-zero-count-conventions` — Compare how other diff tools represent pure insertions and deletions with zero-length ranges.
- [file] `reasons/check_stale.py` — Review the surrounding git-aware pinning code to see why old-line mapping is needed for `pinned_lines`.

## Beliefs

- `pure-insertions-use-old-start-as-preceding-line` — For `old_count == 0`, `parse_diff_hunks_full` records `old_start` as the old line that the inserted lines follow.
- `map-lines-treats-insertion-between-pinned-lines-as-change` — In `map_lines_through_hunks`, a pure insertion with `line_start <= old_start < line_end` returns `None`.
- `insertion-after-last-pinned-line-does-not-shift-range` — For a pin `[line_start, line_end]`, a pure insertion at `old_start == line_end` leaves the pinned endpoints unchanged.
- `omitted-hunk-count-defaults-to-one` — Both `parse_diff_hunks` and `parse_diff_hunks_full` treat an omitted old or new hunk count as `1`.
- `parse-diff-hunks-skips-pure-insertions` — `parse_diff_hunks` skips hunks whose old-side count is zero.
