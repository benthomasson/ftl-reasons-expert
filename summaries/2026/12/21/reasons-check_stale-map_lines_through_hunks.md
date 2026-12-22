---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: map_lines_through_hunks in reasons/check_stale.py

# `map_lines_through_hunks`

```python
def map_lines_through_hunks(
    hunks: list[tuple[int, int, int, int]], line_start: int, line_end: int,
) -> tuple[int, int] | None:
```

## Purpose

This function answers the question: *"A node was pinned to lines `line_start..line_end` of a file at some past git SHA. Given the diff hunks between that SHA and the current working tree, where do those lines live now — and did anything happen to them?"*

It exists to power the module's `lines_moved` feature (see the module docstring): a pinned node whose text is intact but which shifted position should be reported as **moved**, not **stale**. Rather than re-hashing every window of the file like the content-based `locate_pinned_lines` does (O(lines × width) SHA-256 computations), this function does pure diff arithmetic in O(number of hunks) — one `git diff -U0` call plus trivial math.

It is the diff-based counterpart to `locate_pinned_lines`, and is deliberately more conservative: any hunk that overlaps or splits the pinned range yields `None` ("changed"), even if the content-based scan might have found the text elsewhere.

## Contract

**Preconditions** (none enforced by the type system — all are assumptions):

1. `hunks` are 4-tuples `(old_start, old_count, new_start, new_count)` exactly as produced by `parse_diff_hunks_full` — i.e., parsed from `git diff -U0` output, where "old" is the file at `since_sha` and "new" is the working tree.
2. **Zero context**: hunks from a `-U0` diff contain *only* changed lines, so "hunk's old range overlaps the pinned range" ⇒ some pinned line was deleted or modified. If hunks came from a context diff (default `-U3`), the overlap test would produce false `None` results. This is the most important hidden assumption.
3. **Git's zero-count convention**: for a pure insertion (`old_count == 0`), git emits `old_start` as the old line *after which* the new lines are inserted (`@@ -0,0 +1 @@` = top of file; `@@ -5,0 +6 @@` = between old lines 5 and 6). The internal-insertion test encodes this convention.
4. Hunks are non-overlapping in the old file (well-formed diffs always are). Omitted counts in `@@` headers mean 1 (handled by the parser).
5. `line_start >= 1`, `line_end >= line_start`, both 1-based inclusive, referring to the **old** (pinned) file.
6. Diff direction is old→new (`git diff -U0 <sha> -- file`, not reversed).

**Postconditions:**

- On a non-`None` return `(ns, ne)`: `ne - ns == line_end - line_start` (width preserved) and `ns >= 1` (since non-overlapping hunks above the range can delete at most `line_start - 1` lines).
- `None` means "at least one pinned line changed/deleted, or lines were inserted *strictly between* two pinned lines" — i.e., the pinned block is no longer contiguous intact text.

**Invariants:** the function is pure — no I/O, no mutation, deterministic.

## Parameters

| Parameter | Type | Meaning | Edge cases |
|---|---|---|---|
| `hunks` | `list[tuple[int, int, int, int]]` | `(old_start, old_count, new_start, new_count)` per hunk header. `new_start` is **ignored** — new positions are derived purely from offset arithmetic. | Empty list → identity mapping. `old_count == 0` (pure insertion) is legal and must be present — this is why the caller uses `parse_diff_hunks_full`, not `parse_diff_hunks`, which *skips* insertion hunks. `old_start` may be `0` (insertion at top of file). |
| `line_start` | `int` | First pinned line, 1-based inclusive, old-file numbering. | Not validated; must be ≥ 1. |
| `line_end` | `int` | Last pinned line, inclusive. | `line_start == line_end` (single line) is fine: the internal-insertion test can never fire (`line_start <= old_start < line_end` is unsatisfiable), correctly — you can't insert *between* one line and itself. |

## Return Value

- `tuple[int, int]` — the pinned range's new (working-tree) line numbers, shifted by the cumulative net line-count change of all hunks **entirely above** the range.
- `None` — a hunk "touches" the range: it changes/deletes a pinned line (interval overlap) or inserts lines strictly inside it. The caller must translate this; `git_locate_pinned_lines` maps `None` → `status: "changed", matches: 0`.

Note the asymmetric boundary policy, both of which are correct:
- A pure insertion *immediately before* the range (`old_start == line_start - 1`) **shifts** the range.
- A pure insertion *immediately after* the range (`old_start == line_end`) is **ignored** — the pinned block is untouched.

## Algorithm

Per hunk, a three-way classification (each hunk falls into exactly one bucket, so iteration order is actually irrelevant to correctness; git emits ascending old order anyway, and the loop early-exits on the first touching hunk):

| Hunk shape | Condition | Effect |
|---|---|---|
| Pure insertion, point strictly inside range | `line_start <= old_start < line_end` | **return None** |
| Pure insertion, above range | `old_start < line_start` | `offset += new_count` |
| Pure insertion, at/after range end | `old_start >= line_end` | ignored |
| Non-empty old side, overlaps range | `old_end >= line_start and old_start <= line_end` (with `old_end = old_start + old_count - 1`) | **return None** |
| Non-empty old side, entirely above | `old_end < line_start` | `offset += new_count - old_count` |
| Non-empty old side, entirely below | `old_start > line_end` | ignored |

Return `(line_start + offset, line_end + offset)`.

The overlap test is the standard inclusive-interval intersection; because of the `-U0` assumption, overlap ⇒ every old line in the hunk was deleted or rewritten, so at least one pinned line is gone.

**Worked example.** Pinned range 4–6; diff since the pinned SHA contains:

1. `@@ -1,1 +1,3 @@` — line 1 replaced by 3 lines (net +2, entirely above) → `offset = 2`
2. `@@ -5,0 +7,2 @@` — 2 lines inserted after old line 5 (strictly inside 4–6) → **return None** — the pinned block is split; even though lines 4, 5, 6 all survive, they are no longer contiguous.

Replace hunk 2 with `@@ -10,3 +12,3 @@` (below the range, count-neutral) and the answer is `(6, 8)`.

## Side Effects

None. No I/O, no mutation, no global state, no external calls. The git interaction (the `subprocess` call, binary-file detection, error handling) all lives in the caller `git_locate_pinned_lines`.

## Error Handling

- Raises nothing under its contract. It has no validation: malformed tuples raise `ValueError` on unpacking; `line_end < line_start` or negative counts produce silent nonsense.
- `None` is the sentinel for "cannot map / changed" — errors and semantic failure share one channel. Git-level failures are handled one layer up (`git_locate_pinned_lines` returns `None` itself on non-zero exit or timeout, and pre-filters `^Binary files` output before calling this function).

## Usage Patterns

There is exactly one in-repo call site:

```
file_lines_changed_since(filepath, since_sha, start, end)   # boolean wrapper
  └─ git_locate_pinned_lines(...)                           # runs git diff -U0, filters binary
       └─ map_lines_through_hunks(parse_diff_hunks_full(diff), start, end)
```

Caller obligations:

1. Pass hunks from a **zero-context** diff in old→new direction.
2. Handle `None` as "changed" (or "inconclusive → fall back") — never treat it as a position.
3. Interpret an unchanged tuple as "fresh" and a shifted tuple as "moved" (with `matches` implicitly 1; the diff can't detect duplicate occurrences, unlike `locate_pinned_lines` which reports a real match count).

Note that `check_stale` itself, even in `git_aware` mode, uses the content-based `locate_pinned_lines`; this diff-based path serves `file_lines_changed_since`, which reduces the verdict to a boolean "did the pinned text change".

## Dependencies

- **Runtime**: none beyond builtins — it's pure tuple/int arithmetic.
- **Producer**: `parse_diff_hunks_full` (`re.finditer` over `@@` headers) defines the input shape and the count-defaults-to-1 and keep-pure-insertions rules.
- **Consumer**: `git_locate_pinned_lines` (which owns the `subprocess`/`git diff -U0` dependency).
- Conceptually depends on git's unified-diff numbering conventions (assumption #3 above).

---

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks_full` — The producer of this function's input; contrast it with `parse_diff_hunks`, which drops `old_count == 0` hunks — exactly the hunks this function needs to detect internal insertions and line shifts.
- [function] `reasons/check_stale.py:git_locate_pinned_lines` — The sole caller; shows how `None` vs. an equal vs. a shifted tuple becomes "changed" / "fresh" / "moved", and how binary diffs and git errors are pre-filtered.
- [function] `reasons/check_stale.py:locate_pinned_lines` — The content-based counterpart; compare its sliding-window hash scan, real `matches` count, and ability to find text that was *moved into* the range — capabilities this diff-based mapping deliberately lacks.
- [general] `unified-diff-hunk-semantics` — Git's `-U0` conventions: `-0,0` for a top-of-file insertion, omitted count meaning 1, and why insertion position is encoded as "after old line N" — the convention the `old_count == 0` branch silently encodes.
- [file] `tests/test_check_stale_pinned_lines.py` — Tests covering the pinned-line fresh/moved/changed machinery; likely the fastest way to see boundary cases (insertion before/inside/after a range) exercised end-to-end.

## Beliefs

- `map-lines-through-hunks-is-pure` — It performs no I/O and mutates no state; its result is a pure function of its two arguments.
- `map-lines-through-hunks-preserves-range-width` — A non-None result is exactly `(line_start + k, line_end + k)` for one integer k, and k ≥ -(line_start - 1), so the result stays a valid 1-based range.
- `map-lines-through-hunks-requires-zero-context-hunks` — Its overlap test is only sound for `-U0` diffs, where hunk old-ranges contain only changed lines; context diffs would cause false "changed" results.
- `map-lines-through-hunks-rejects-internal-insertions` — A pure-insertion hunk with `line_start <= old_start < line_end` returns None even though every pinned line individually survives, because the pinned block loses contiguity.
- `git-locate-pinned-lines-maps-none-to-changed` — The only caller translates None into `{"status": "changed", "matches": 0}`, an equal tuple into "fresh", and a shifted tuple into "moved" with matches hardcoded to 1.
