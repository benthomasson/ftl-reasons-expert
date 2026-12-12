---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Explore how unified diff encodes pure insertions and pure deletions with zero-length old/new ranges.

## How unified diff encodes zero-length ranges

A unified diff hunk header has this shape:

```text
@@ -old_start[,old_count] +new_start[,new_count] @@
```

The optional count defaults to `1`, and each side’s range is inclusive when the count is positive. When a count is `0`, that side contributes no lines to the hunk: the start value becomes a positional insertion/deletion point rather than the first line of a real range.

### Pure insertion

A pure insertion has a zero-length old-side range and a non-empty new-side range:

```text
@@ -89,0 +90,3 @@
```

Meaning:

- `-89,0`: the old side has zero lines starting at old position 89. In unified-diff convention, this is the line after which the insertion occurs / the line before the insertion point.
- `+90,3`: the new side has three lines, `90..92`.

The tests confirm how this codebase handles that case. `tests/test_pin_sources.py:307` defines:

```python
diff = "@@ -89,0 +90,3 @@\n"
assert parse_diff_hunks(diff) == []
```

That is expected because `parse_diff_hunks` at `reasons/check_stale.py:448` returns old-side ranges only, and its docstring at `reasons/check_stale.py:451` says it skips hunks with `old_count=0` because pure insertions do not affect old lines.

`parse_diff_hunks_full` at `reasons/check_stale.py:463` keeps them. Its docstring at `reasons/check_stale.py:466` explicitly says pure insertions with `old_count 0` are kept, and its regex at `reasons/check_stale.py:470` captures all four values:

```python
r'^@@ -(\d+)(?:,(\d+))? \+(\d+)(?:,(\d+))? @@'
```

So `@@ -89,0 +90,3 @@` can be represented as `(old_start=89, old_count=0, new_start=90, new_count=3)`. The old range has zero length, but its position still matters for deciding whether an insertion lands between two lines of a tracked range.

### Pure deletion

By the same grammar, a pure deletion has a non-empty old-side range and a zero-length new-side range:

```text
@@ -90,3 +89,0 @@
```

Meaning:

- `-90,3`: old lines `90..92` are removed.
- `+89,0`: the new side has zero lines at position 89; conventionally this is the line before the deletion point in the new file.

`parse_diff_hunks` would include `(90, 92)` because the old side has real lines. `parse_diff_hunks_full` would preserve `(90, 3, 89, 0)` because its regex captures the new-side count even when it is zero.

The observations include a pure-insertion test but not an explicit pure-deletion test like `+...,0`. The pure-deletion behavior is inferred from the full-parser regex at `reasons/check_stale.py:470`, the full-parser docstring at `reasons/check_stale.py:466`, and standard unified-diff semantics. The exact parser function bodies are not included in the observations.

### Why inclusive old ranges matter

`parse_diff_hunks` converts old-side hunk headers into inclusive `(start, end)` tuples. The tests at `tests/test_pin_sources.py:291-300` confirm this:

```python
diff = "@@ -89,5 +89,7 @@ def some_function():\n"
assert parse_diff_hunks(diff) == [(89, 93)]
```

Because `old_start=89`, `old_count=5`, the inclusive old range is `89..93`.

The tests also confirm omitted counts default to one. At `tests/test_pin_sources.py:303-304`:

```python
diff = "@@ -42 +42,2 @@\n"
assert parse_diff_hunks(diff) == [(42, 42)]
```

So `-42` is treated like `-42,1`.

Finally, the full parser is used by downstream range logic: `reasons/check_stale.py:527` passes `parse_diff_hunks_full(diff)` plus a `line_start` and `line_end` into a range-touch check. The docstring around `reasons/check_stale.py:483-484` explains the consequence: a hunk touches a range when it changes or deletes one of its lines, or inserts lines between two of them; hunks above the range shift it. That is exactly why zero-length insertion ranges must be preserved by the full parser even though they are skipped by the old-side-only parser.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks_full` — See how the full parser materializes `(old_start, old_count, new_start, new_count)` and how zero-count tuples flow into range logic.
- [function] `reasons/check_stale.py:parse_diff_hunks` — Confirm the exact end-range calculation and the skip behavior for `old_count=0`.
- [file] `tests/test_pin_sources.py` — Read the parser tests around lines 291-315 for omitted counts, inclusive ranges, and pure insertions.
- [file] `reasons/check_stale.py` — Inspect the consumer around line 527 and the range-touch docstring around lines 483-484.
- [general] `unified-diff-zero-count-semantics` — Compare edge cases such as insertion at start of file (`-0,0`), deletion of all lines (`+0,0`), and insertion/deletion at end of file.

## Beliefs

- `parse-diff-hunks-returns-inclusive-old-ranges` — `parse_diff_hunks` returns inclusive old-side tuples, so `@@ -89,5 +89,7 @@` yields `(89, 93)` in `tests/test_pin_sources.py:291-292`.
- `parse-diff-hunks-skips-zero-old-count` — `parse_diff_hunks` returns no range for `@@ -89,0 +90,3 @@`, as asserted at `tests/test_pin_sources.py:307-308`.
- `unified-diff-omitted-count-defaults-to-one` — An omitted hunk range count is treated as one; `@@ -42 +42,2 @@` yields `(42, 42)` in `tests/test_pin_sources.py:303-304`.
- `parse-diff-hunks-full-preserves-zero-counts` — `parse_diff_hunks_full` uses a regex that captures both old and new counts, including zero, at `reasons/check_stale.py:470`.
- `pure-insertion-header-has-zero-old-count` — A pure insertion is encoded as `@@ -old_start,0 +new_start,new_count @@`, with `@@ -89,0 +90,3 @@` as the observed example.
