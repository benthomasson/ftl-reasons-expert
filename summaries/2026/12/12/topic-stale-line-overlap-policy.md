---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Investigate why inclusive old-side overlap is the correct invalidation rule for stale annotations.

## Explanation

A pinned annotation is stored as `pinned_lines` (`"start-end"`, 1-based inclusive) plus `pinned_lines_hash`, produced by `hash_lines` in `reasons/check_stale.py` (line 63). The `check_stale` docstring is explicit: a pinned node is stale only when the text of those lines changed; if the same text moved, it is reported as `lines_moved`, not stale.

For git-aware checking, `check_stale` can avoid hashing whole files by reading diff hunks. `parse_diff_hunks_full` returns `(old_start, old_count, new_start, new_count)`, and `map_lines_through_hunks` decides whether a hunk "touches" the pinned range. Its docstring says a hunk touches a range when it changes or deletes one of its lines, or inserts lines between two of them; hunks above the range shift it.

For non-empty old-side hunks, the rule is:

```python
old_end = old_start + old_count - 1
if old_end >= line_start and old_start <= line_end:
    return None
```

That is **inclusive old-side overlap**. It is correct for three reasons:

1. **Old-side line numbers are the pinned annotation's coordinate system.**  
   `pinned_lines` refers to the file as it stood when pinned, and `pinned_sha` anchors that old version. New-side hunk numbers are shifted by earlier hunks, so using them directly would misclassify moved-but-unchanged annotations. `map_lines_through_hunks` explicitly maps old lines through hunks and returns `None` only when the old range is actually touched.

2. **Line ranges are 1-based and inclusive, including both endpoints.**  
   If a hunk changes or deletes `line_start` or `line_end`, the annotated text changed. An exclusive or half-open comparison would miss boundary edits. The test at `tests/test_check_stale_pinned_lines.py` line 537, `((2, 2, 2, 2), None), # change overlapping line 3`, demonstrates a hunk whose old-side range overlaps a pinned line at the boundary and is therefore invalidating. Similarly, `test_stale_after_edit_inside_lines` edits the last line of the pinned `3-4` range and expects `content_changed`.

3. **Hunks above shift; hunks below do nothing; only overlap invalidates content.**  
   `map_lines_through_hunks` adds an offset when `old_end < line_start`, so an insertion above a pinned range produces `lines_moved` rather than stale. `test_moved_after_insertion_above` expects `3-4 -> 5-6` and not stale. A hunk wholly after the range does not affect it. Only inclusive old-side overlap means the pinned text itself may have changed.

Pure insertions are a separate case. `parse_diff_hunks` skips `old_count == 0` because insertions do not modify existing old lines. `parse_diff_hunks_full` keeps them, and its docstring notes that for `old_count == 0`, `old_start` is "the old line the new lines follow." `map_lines_through_hunks` therefore uses:

```python
if line_start <= old_start < line_end:
    return None
```

This invalidates an insertion **between** two pinned lines because it breaks the contiguous pinned text. It does not invalidate an insertion immediately after `line_end`, which is why appends remain fresh. This matches `test_stale_after_insertion_inside_lines` and `test_fresh_after_append`.

One caveat: the returned excerpt of `reasons/check_stale.py` is only the first 500 of 765 lines, so `file_lines_changed_since` and `pin_lines` are not shown. However, the tests import and exercise `file_lines_changed_since`, and the visible `map_lines_through_hunks` logic plus `tests/test_check_stale_pinned_lines.py` line 537 confirm the intended rule.

## Topics to Explore

- [function] `reasons/check_stale.py:file_lines_changed_since` — Not fully shown in the excerpt; confirm how it invokes `git diff` and whether it uses `parse_diff_hunks_full`/`map_lines_through_hunks`.
- [function] `reasons/check_stale.py:locate_pinned_lines` — The final verifier that hashes the pinned text and searches for moved text; explains why the diff overlap rule is a gate, not the final verdict.
- [file] `tests/test_check_stale_pinned_lines.py` — Contains boundary and insertion tests such as line 537, `test_stale_after_edit_inside_lines`, and `test_stale_after_insertion_inside_lines`.
- [general] `unified-diff-hunk-semantics` — Understand `old_start`, `old_count`, zero-context diffs, and why `old_count == 0` means insertion after `old_start`.
- [function] `reasons/check_stale.py:parse_diff_hunks_full` — Shows how pure insertions are retained and how old-start semantics differ from non-empty hunks.

## Beliefs

- `pinned-lines-are-inclusive-ranges` — `hash_lines` hashes lines `line_start..line_end` using 1-based inclusive indexing in `reasons/check_stale.py`.
- `map-lines-through-hunks-invalidates-on-inclusive-old-side-overlap` — For `old_count > 0`, `map_lines_through_hunks` returns `None` when `old_end >= line_start and old_start <= line_end`.
- `parse-diff-hunks-full-preserves-pure-insertions` — It keeps `old_count == 0` hunks and defines `old_start` as the old line after which the new lines were inserted.
- `git-aware-check-uses-pinned-lines-hash` — In `check_stale`, when `git_aware` and `pinned_sha` are set and `pinned_lines_hash` exists, it calls `locate_pinned_lines` instead of first deciding by whole-file hash.
- `lines-moved-is-not-stale` — `check_stale` includes `lines_moved` results, but its docstring states those entries are not stale.
