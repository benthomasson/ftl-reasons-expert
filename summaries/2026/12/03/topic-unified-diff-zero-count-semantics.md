---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Study how unified-diff parsers represent empty old/new ranges and boundary line numbers.

# Study: Empty Ranges and Boundary Line Numbers in Unified-Diff Parsing

## The Only Parser

The codebase has **exactly one** unified-diff parser: `parse_diff_hunks` in `reasons/check_stale.py:251-263`. The exploration for symbols like `parse_patch` / `parse_unified_diff` returned zero definitions, and the only `def .*diff` match is this function plus the unrelated `_compute_sync_diff` in `reasons/api.py:3764` (which computes a sync state, not a patch). So all questions about "empty ranges" and "boundary line numbers" reduce to how this one function behaves.

## The Regex and What It Captures

```python
# reasons/check_stale.py:257
for m in re.finditer(r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@', diff_output, re.MULTILINE):
```

The regex has two capture groups, both on the **old side only**:
- `(\d+)` → `old_start`
- `(?:,(\d+))?` → `old_count` *if present*, otherwise defaults to `1` (see line 259, not shown in snippets but implied by the test `assert parse_diff_hunks(diff) == [(42, 42)]` at `tests/test_pin_sources.py:304` against a bare `@@ -42 +42 @@` header).

The new side (`\+\d+(?:,\d+)?`) is matched but **non-capturing** — the parser never extracts, stores, or returns new-side line numbers.

The returned value is `hunks.append((start, start + count - 1))` at line 262 — an **inclusive** `(start, end)` tuple per old-side range.

## Empty Ranges (count = 0)

The docstring is explicit:

```python
# reasons/check_stale.py:254
"""Skips hunks with count=0 (pure insertions that don't affect old lines)."""
```

Concretely, a header like `@@ -0,0 +1,5 @@` (inserting five lines into an empty file) or `@@ -89,0 +90,2 @@` (inserting after old line 89) produces `count=0`. The guard on line 260 (the `if count: ...` path around `append`) skips these, so **the parser has no way to represent an empty old range in its output** — the range simply doesn't appear in the list. Test `tests/test_pin_sources.py:308` and `:315` assert `parse_diff_hunks(...) == []` for diffs whose only hunks are pure-insertion or empty.

The rationale is visible in the consumer at `reasons/check_stale.py:284-285`:

```python
for hunk_start, hunk_end in parse_diff_hunks(result.stdout):
    if hunk_end >= line_start and hunk_start <= line_end:
        # this pinned range overlaps a change → mark stale
```

The function exists solely to answer "did any **old** lines in the range `[line_start, line_end]` change?" A pure insertion touches zero old lines, so omitting the hunk is semantically correct *for this use case*.

## Boundary Line Numbers

Three boundary conventions in unified headers get different treatment:

| Header | Old start/count | Output | Note |
|---|---|---|---|
| `@@ -89,5 +89,6 @@` | 89, 5 | `(89, 93)` | Straightforward range; test at `test_pin_sources.py:292` |
| `@@ -42 +42 @@` | 42, 1 (default) | `(42, 42)` | Implicit count defaults to 1; test at `test_pin_sources.py:304` |
| `@@ -0,0 +1,5 @@` | 0, 0 | *(skipped)* | Insertion at file start |
| `@@ -N,0 +M,K @@` (N>0) | N, 0 | *(skipped)* | Insertion *after* old line N; boundary line N is not marked affected |

So the parser **does not model boundary line numbers** as data. `-0,0` and `-N,0` both collapse to "no range," and the `N` in `-N,0` (which is the line an insertion is conceptually anchored to) is discarded. This is the key limitation: if a caller ever needed "which old line was line-insertion anchored to?" (e.g., to compute line-number shifts for pins below the insertion point), the data is not there.

## What Is Missing From the Observations

The snippets do not show:

- The exact body of lines 258-260 of `parse_diff_hunks` — the count-default logic and the `if count:` guard are inferred from the docstring and tests, not directly read.
- Any second parser for new-side ranges (e.g., in `reasons/api.py` or a vendored module). The symbol searches returned nothing, but only for the specific symbol names probed.
- How downstream code handles line-number *shifts* caused by insertions (relevant because boundary anchors are discarded).

If those matter, they need to be read directly.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks` — Read the full body (lines 251-263) to confirm the default-count and skip logic inferred from tests
- [file] `tests/test_pin_sources.py` — The `TestParseDiffHunks` class at line 289 is the de-facto specification; check whether an `@@ -N,0 +M,K @@` case with `N>0` is tested
- [function] `reasons/check_stale.py:_parse_diff_hunks caller` — How stale detection at lines 284-285 consumes the ranges, and whether it handles boundary anchors around pinned ranges
- [general] `unified-diff-boundary-conventions` — The spec rule that empty old ranges use the line-after-which-insertion-happens as their start, and why that matters for downstream line-number tracking
- [file] `reasons/api.py` — Verify `_compute_sync_diff` (line 3764) is unrelated to patch parsing and doesn't hide a second unified-diff consumer

## Beliefs

- `parse-diff-hunks-returns-old-side-only` — `parse_diff_hunks` captures and returns exclusively the OLD-side `(start, end)` range; the new-side `+start,count` portion of the hunk header is matched but non-capturing (`reasons/check_stale.py:257`).
- `zero-count-hunks-are-skipped` — Hunks with `old_count == 0` (pure insertions) are intentionally omitted from the returned list, so an empty old range is represented by absence rather than by a sentinel value (`reasons/check_stale.py:254`).
- `implicit-count-defaults-to-one` — When the hunk header omits the count (e.g. `@@ -42 +42 @@`), the parser treats `old_count` as `1`, yielding `(42, 42)` (`tests/test_pin_sources.py:304`).
- `ranges-are-inclusive` — Returned tuples are inclusive of both endpoints, since the end is computed as `start + count - 1` (`reasons/check_stale.py:262`).
- `boundary-anchor-line-is-discarded` — For an insertion header `@@ -N,0 +M,K @@`, the anchor line `N` is not preserved anywhere in the output because the hunk is skipped entirely; the parser has no representation for "insertion after old line N."
- `parse-diff-hunks-consumer-checks-overlap` — The sole known consumer tests range overlap via `hunk_end >= line_start and hunk_start <= line_end`, so a skipped insertion hunk never marks any pinned range stale (`reasons/check_stale.py:284-285`).
