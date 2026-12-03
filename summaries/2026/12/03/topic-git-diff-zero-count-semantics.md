---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Explore how pure insertions/deletions use `-A,0` or `+C,0` and why zero-count hunks are handled specially.

# Pure Insertions/Deletions and Zero-Count Hunk Handling

## The problem domain

`reasons/check_stale.py` detects when stored beliefs may have become stale because the source file they reference changed. It does this by running `git diff --quiet` and, for changed files, parsing unified diff hunk headers to compute which line ranges on the **OLD** side of the diff were affected.

The key function is `parse_diff_hunks` at `reasons/check_stale.py:251`, used by the caller at `reasons/check_stale.py:277-285`.

## Anatomy of a unified diff hunk header

Unified diff hunk headers have the form:

```
@@ -old_start,old_count +new_start,new_count @@
```

The counts are **optional** and default to `1` when omitted. Critically:

| Hunk shape                     | Meaning                                              |
|--------------------------------|------------------------------------------------------|
| `@@ -A,N +C,M @@` with N>0, M>0 | Normal replacement: remove N lines, add M lines       |
| `@@ -A,0 +C,M @@`               | **Pure insertion**: insert M lines, change 0 old lines |
| `@@ -A,N +C,0 @@`               | **Pure deletion**: remove N old lines, add 0 new lines |
| `@@ -A +C @@` or `@@ -A,N +C @@` | Omitted count → count of 1 (normal hunk)              |

Notice the subtlety: **`-A,0` and `+C,0` are not the same thing**.
- `-A,0` (old count = 0) = pure insertion — no OLD lines are touched.
- `+C,0` (new count = 0) = pure deletion — N OLD lines disappear.

## What `parse_diff_hunks` does

From `reasons/check_stale.py:251-263`:

```python
def parse_diff_hunks(diff_output: str) -> list[tuple[int, int]]:
    """Parse unified diff hunk headers, return OLD-side (start, end) ranges.

    Skips hunks with count=0 (pure insertions that don't affect old lines).
    """
    hunks = []
    for m in re.finditer(r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@', diff_output, re.MULTILINE):
        ...
        hunks.append((start, start + count - 1))
    return hunks
```

The regex extracts only the **old start** and **old count**. The `+…` side is matched but discarded — this function is deliberately one-sided. Between lines 258–261 (not shown in the excerpt) it computes `start`/`count` and, per the docstring, **skips when `count == 0`**.

## Why `count == 0` hunks are skipped

The downstream check at `reasons/check_stale.py:284-285` is:

```python
for hunk_start, hunk_end in parse_diff_hunks(result.stdout):
    if hunk_end >= line_start and hunk_start <= line_end:
```

That is: does the belief's stored `[line_start, line_end]` overlap any changed OLD-line range?

Now consider a pure insertion hunk `@@ -89,0 +90,3 @@`:

- **Naïvely computing** `end = start + count - 1 = 89 + 0 - 1 = 88` gives the inverted range `(89, 88)`.
- The overlap test `hunk_end (88) >= line_start` would only fire for beliefs anchored at line ≤ 88 — but those beliefs don't include line 89 where the insertion happens. A belief anchored exactly at 89 would be falsely flagged if it were compared line-by-line; in the inverted-range form it simply never overlaps anything at all, and even if a belief spans lines 89+, the *content* of those old lines has not been modified.

The semantics are the real reason: **stored beliefs reference OLD-side line numbers** (as the docstring at `reasons/check_stale.py:272` says: "Uses the OLD side of the diff (stored lines reference the OLD content)"). A pure insertion at old position `A`:
- does **not** modify any existing old line;
- only shifts new-file line numbers *after* the insertion, which is irrelevant because the belief stores old-file coordinates.

Therefore a pure insertion cannot invalidate a belief, and including `(A, A-1)` in the hunk list would just be noise (a zero-length interval) that downstream code must special-case. Simplest fix: skip it here.

## What about `+C,0` (pure deletions)?

These come through the regex as `-A,N +C,0` with `N > 0`. The old-side count is nonzero, so the skip does **not** fire. That's correct — the N deleted lines *were* real old content, and a belief anchored in `[A, A+N-1]` genuinely points at content that no longer exists. Pure deletions **must** be reported as changed ranges, and they are.

So the asymmetry ("skip zero-count but not `+C,0`") falls directly out of the fact that this function reasons about the old side only.

## Test coverage

`tests/test_pin_sources.py:306-307` locks in this behavior:

```python
def test_zero_count_hunk_excluded(self):
    diff = "@@ -89,0 +90,3 @@\n"
```

The test name (`excluded`) matches the docstring at `reasons/check_stale.py:254` exactly, confirming the intent. It also confirms that the `+90,3` side is irrelevant to the output — only `-89,0` matters, and the resulting hunk list is empty.

## Why not use `-U0` output verbatim?

The caller already runs `git diff -U0` (`reasons/check_stale.py:277`), so context lines are already stripped — every hunk is maximally tight. This makes "pure insertion" hunks unambiguous: with `-U0`, a hunk whose old count is 0 is *always* a pure insertion, and one whose old count is N>0 is *always* real old content that changed or was removed. Without `-U0`, surrounding context lines would make old count nonzero even for insertions, defeating the zero-count guard.

## Summary

- **`-A,0` = pure insertion** → contributes nothing to the old side → skipped by `parse_diff_hunks` because beliefs reference old line numbers.
- **`+C,0` = pure deletion** → old count is nonzero → *not* skipped (deleted old lines really do affect beliefs).
- **`-U0`** makes this classification clean: no context padding, so count==0 ⇔ pure insertion.
- The consumer at `reasons/check_stale.py:284-285` then only has to do a simple interval-overlap test, with no inverted-range edge cases.

## Topics to Explore

- [file] `reasons/check_stale.py` — Read the full file, especially lines 251–290, to see the exact `count == 0` skip and how `parse_diff_hunks` feeds the caller's overlap loop.
- [function] `reasons/check_stale.py:parse_diff_hunks` — Reproduce the regex mentally on diffs like `@@ -1,0 +2,1 @@` (insert at start), `@@ -10,3 +10,0 @@` (deletion), and `@@ -5 +6 @@` (omitted counts) to see how each range is emitted.
- [file] `tests/test_pin_sources.py` — Read the surrounding tests near line 306 for other hunk-shape edge cases (default counts, multi-hunk diffs, deletions).
- [general] `unified-diff-hunk-semantics` — Background on the `@@ -A,B +C,D @@` grammar and how git chooses anchor points for pure insertions (after line `A` vs. before line `A+1`).
- [function] `reasons/check_stale.py:parse_diff_hunks` caller (lines ~272–290) — Look at how the returned old-side ranges are combined with `source_line_start/end` on a node to decide staleness, and whether the ranges are unioned or scanned individually.

## Beliefs

- `parse-diff-hunks-skips-old-count-zero` — `parse_diff_hunks` in `reasons/check_stale.py:251` discards hunks whose old-side count is 0 (pure insertions) before returning ranges.
- `stored-beliefs-reference-old-line-numbers` — The consumer at `reasons/check_stale.py:272-285` matches diffs against the OLD side because belief line ranges are recorded against pre-change content.
- `pure-insertions-do-not-invalidate-beliefs` — A `@@ -A,0 +C,M @@` hunk leaves every old line unchanged, so it cannot make any old-line-referencing belief stale and is excluded.
- `pure-deletions-are-retained-as-changed-ranges` — A `@@ -A,N +C,0 @@` hunk with N>0 survives parsing because its old-side count is nonzero, correctly reporting the N removed lines.
- `check-stale-uses-U0-diff` — The staleness check invokes `git diff -U0` (`reasons/check_stale.py:277`), which guarantees the zero-old-count ⇔ pure-insertion equivalence.
- `zero-count-hunk-is-tested` — `tests/test_pin_sources.py:306` (`test_zero_count_hunk_excluded`) asserts that `@@ -89,0 +90,3 @@` yields no changed ranges.
