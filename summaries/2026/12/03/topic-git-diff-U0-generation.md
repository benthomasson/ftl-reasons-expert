---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Run `git diff -U0` on controlled insertions and deletions to confirm hunk header behavior.

## Explanation

The stale-checking path in `reasons/check_stale.py` uses `git diff -U0` to find which *old* file lines changed:

- `reasons/check_stale.py:277` invokes:
  ```python
  ["git", "diff", "-U0", since_sha, "--", str(filepath.name)]
  ```
  The literal search for `"git diff"` returned no matches because the invocation is stored as a list, not a single string. That is a search artifact, not evidence that the command is unused.

- `reasons/check_stale.py:251` defines `parse_diff_hunks(diff_output)`. Its docstring says it returns OLD-side `(start, end)` ranges and skips hunks with `count=0` because pure insertions do not affect old lines.

- `reasons/check_stale.py:257` parses hunk headers with:
  ```python
  r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@'
  ```
  It captures only the old start and optional old count. The new-side range is ignored. A missing old count follows unified diff’s default of `1`.

- `reasons/check_stale.py:262` appends an inclusive old-side range:
  ```python
  hunks.append((start, start + count - 1))
  ```

- `reasons/check_stale.py:284-285` checks whether that old-side hunk range overlaps a stale annotation’s line range:
  ```python
  if hunk_end >= line_start and hunk_start <= line_end:
  ```

So `-U0` matters because it removes context lines. Without it, hunk headers would cover unchanged surrounding lines too, which could cause false-positive stale invalidation. With `-U0`, the old-side range describes only changed/deleted old lines.

### Controlled hunk-header behavior

| Change being tested | Typical `-U0` hunk header | Old-side meaning | Effect in `parse_diff_hunks` |
|---|---|---|---|
| Insert 3 lines after old line 89 | `@@ -89,0 +90,3 @@` | old count is `0` | skipped; no old lines affected. This form appears in `tests/test_pin_sources.py:307`. |
| Replace one old line 42 with two new lines | `@@ -42 +42,2 @@` | old count omitted, so treated as `1`; old range `(42, 42)` | returns `(42, 42)`. This form appears at `tests/test_pin_sources.py:303`. |
| Change old lines 89-93 into new lines 89-95 | `@@ -89,5 +89,7 @@ def some_function():` | old range `(89, 93)` | returns `(89, 93)`. This form appears at `tests/test_pin_sources.py:291`. |
| Delete old line 42 | Likely `@@ -42 +41,0 @@` | old count is `1`; new side has `0` lines | returns `(42, 42)`. The exact new-side start is ignored by this parser. |
| File-level diff header | `diff --git a/file.py b/file.py` | not a hunk header | ignored because the regex anchors on `@@`. This form appears at `tests/test_pin_sources.py:314`. |

The observations do **not** include captured stdout from actually running `git diff -U0`; they include the command and controlled test strings. To confirm the exact new-side start for pure deletions, you would run the command in a scratch repo. For `check_stale.py`, however, the new-side start does not matter because `parse_diff_hunks` only reads the old side.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains the `git diff -U0` invocation, hunk parser, and stale-line overlap logic.
- [function] `reasons/check_stale.py:parse_diff_hunks` — Converts unified diff hunk headers into old-side inclusive line ranges and skips zero-count insertions.
- [file] `tests/test_pin_sources.py` — Holds controlled diff strings around lines 291-314 that exercise omitted counts, zero-count insertions, and file-level diff headers.
- [general] `git-diff-U0-zero-count-semantics` — Explore how unified diff encodes pure insertions and pure deletions with zero-length old/new ranges.
- [general] `stale-line-overlap-policy` — Investigate why inclusive old-side overlap is the correct invalidation rule for stale annotations.

## Beliefs

- `check-stale-uses-git-diff-u0` — `reasons/check_stale.py:277` runs `git diff -U0 <since_sha> -- <file>` to compute changed old-line ranges.
- `parse-diff-hunks-returns-old-side-ranges` — `parse_diff_hunks` returns inclusive `(start, end)` ranges from the old side of hunk headers.
- `parse-diff-hunks-skips-pure-insertions` — Hunks with old-side count `0` are skipped because they do not affect existing old lines.
- `hunk-parser-ignores-new-side-range` — The regex at `reasons/check_stale.py:257` captures old start and optional old count but does not capture the new-side start or count.
- `stale-overlap-check-is-inclusive` — `reasons/check_stale.py:285` treats a stale annotation as affected when its line range inclusively intersects the hunk’s old-side range.
