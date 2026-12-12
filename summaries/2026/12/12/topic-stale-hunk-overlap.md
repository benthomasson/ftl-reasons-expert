---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: How the call site at `reasons/check_stale.py:284-285` uses old-side hunk ranges to mark pinned source lines stale.

## Short answer

The supplied observations do **not** actually show an old-side hunk-range call site at `reasons/check_stale.py:284-285`.

Mapping the provided `call_site_context`, which starts at line 240, gives:

- line 282: `elif not file_changed_since(path, pinned_sha):`
- line 284: blank
- line 285: `current_hash = hash_file(path)`

There is no `map_lines_through_hunks` call or hunk parsing at those lines in the provided snippet. The definitions of `file_lines_changed_since`, `map_lines_through_hunks`, `git_pinned_lines_hash`, and `file_changed_since` were also not included in the observations, so the exact old-side hunk-range logic cannot be verified.

## What the observed pinned-line staleness path does

For pinned nodes, `check_stale` uses line hashes, not hunk ranges, in the observed region:

1. At `reasons/check_stale.py:250`, it parses `pinned_lines`:
   ```python
   pinned = parse_pinned_lines(meta.get("pinned_lines"))
   ```
2. At line 251, it reads the stored lines hash:
   ```python
   lines_hash = meta.get("pinned_lines_hash") if pinned else None
   ```
3. In the git-aware branch, if the node has a lines hash, it calls:
   ```python
   verdict = locate_pinned_lines(path, *pinned, lines_hash)
   ```
   at line 256.
4. For an older pin without a lines hash, it reads the pinned text from `pinned_sha` via `git_pinned_lines_hash` at line 261, then calls `locate_pinned_lines` with that old hash at lines 262-263.
5. If the verdict is `fresh`, it bumps the pinned SHA and stores source hashes at lines 268-274.
6. If the verdict is `moved` or `changed`, it appends `_pinned_result(...)` at line 277 and continues.
7. If no line-hash verdict is available, the code falls through to the whole-file hash at line 285:
   ```python
   current_hash = hash_file(path)
   ```

The helper `_pinned_result` turns the line verdict into a stale result. For `status == "moved"` it emits:

- `reason: "lines_moved"`
- `old_lines`
- `new_lines`
- `matches`

Otherwise it emits `reason: "content_changed"`.

So in the observed code, pinned lines are marked stale or moved by comparing the text hash of the pinned range via `locate_pinned_lines`, not by directly applying old-side hunk ranges at lines 284-285.

## What the tests imply about hunk ranges

`tests/test_check_stale_pinned_lines.py` imports `file_lines_changed_since` and `map_lines_through_hunks`, and has tests such as:

- `test_insertion_inside_range_counts_as_change`
- `test_insertion_above_is_not_a_change`

Those tests imply that some function compares a pinned range like `3-4` against git diff hunks. An insertion inside the range counts as a change, while an insertion above it does not. That behavior is consistent with overlapping the pinned range against the old side of git diff hunks. However, the actual implementation of those functions is missing from the observations, so the precise mechanism cannot be confirmed.

## Topics to Explore

- [function] `reasons/check_stale.py:file_lines_changed_since` — The missing definition likely contains the old-side hunk-range overlap logic used by the tests.
- [function] `reasons/check_stale.py:map_lines_through_hunks` — The name suggests it maps line ranges through git diff hunks; inspect how zero-length insertion hunks are handled.
- [function] `reasons/check_stale.py:git_pinned_lines_hash` — Read this to confirm how pinned text is extracted from `pinned_sha` and whether any hunk mapping is involved.
- [file] `tests/test_check_stale_pinned_lines.py` — The tests define expected behavior for insertions above vs. inside pinned ranges.
- [general] `git-diff-hunk-overlap-semantics` — Understand how `@@ -old_start,old_count +new_start,new_count @@` ranges interact with pinned ranges, especially for insertions.

## Beliefs

- `pinned-lines-hash-is-primary-staleness-signal` — For pinned nodes with `pinned_lines_hash`, `check_stale` calls `locate_pinned_lines` before whole-file hashing.
- `git-aware-old-pin-falls-through-to-whole-file` — If `git_pinned_lines_hash` does not produce a fresh verdict, `check_stale` does not store a lines hash and falls through to `hash_file(path)`.
- `lines-moved-results-come-from-_pinned_result` — `_pinned_result` sets `reason: "lines_moved"` only when `verdict["status"] == "moved"`, including `old_lines`, `new_lines`, and `matches`.
- `file-lines-changed-since-test-shows-overlap-semantics` — Tests assert insertion inside pinned range 3-4 counts as a change while insertion above does not.
- `call-site-284-285-is-not-hunk-parsing-in-observations` — The observed line 285 is `current_hash = hash_file(path)`, not a call to a hunk-range function.
