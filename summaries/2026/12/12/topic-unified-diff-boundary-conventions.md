---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: The spec rule that empty old ranges use the line-after-which-insertion-happens as their start, and why that matters for downstream line-number tracking

## The rule

In unified diff format, a hunk header `@@ -N,C +M,D @@` is parsed into `(old_start, old_count, new_start, new_count)`. The spec rule in question only matters when `old_count == 0` — a **pure insertion** — because then the old side of the hunk is an empty range. The rule says: for such hunks, `old_start = N` is the old line **after which** the new lines were inserted (the last line the diff still saw above the gap), *not* `N+1`.

This is stated verbatim in the insertion-retaining parser at `reasons/check_stale.py:464-467`:

> "Unlike parse_diff_hunks, pure insertions (old_count 0) are kept: for them old_start is the old line the new lines follow."

Note that this file has **two** parsers:

- `parse_diff_hunks` (`reasons/check_stale.py:451`) — *skips* `count=0` hunks entirely, with the rationale "pure insertions that don't affect old lines." That's fine when you only care whether the *old* content changed.
- The parser near `reasons/check_stale.py:464` — *keeps* pure insertions and applies the rule above. This is the one that must be used when mapping a *pinned line range* to new line numbers, because an insertion above a pinned block shifts it, an insertion inside it invalidates it, and an insertion below it leaves it alone.

The downstream classification loop is at `reasons/check_stale.py:487-495`, and its conditions line up exactly with that three-way split:

- `line_start <= old_start < line_end` (L489) → insertion falls **inside** the block
- `old_start < line_start` (L491) → insertion is **above** the block (shift down)
- `old_end = old_start + old_count - 1` (L494) → for a pure insertion this yields `old_start - 1`, i.e., an empty interval whose *start* is still the anchor line

## Why the "line above the gap" convention matters

The test `tests/test_check_stale_pinned_lines.py:526-534` pins a block at lines `3-4` and enumerates the four boundary cases:

| Hunk `(old_start, old_count, new_start, new_count)` | Rule says | Expected result |
|---|---|---|
| `(0, 0, 1, 2)` | insertion after line 0 (top) | `(5, 6)` — moved |
| `(2, 0, 3, 1)` | insertion after line 2 | `(4, 5)` — moved |
| `(3, 0, 4, 1)` | insertion after line 3 | `None` — inside, stale |
| `(4, 0, 5, 1)` | insertion after line 4 | `(3, 4)` — unchanged |

The `None` sentinel is the crucial bit: an insertion *between* lines 3 and 4 breaks the contiguity of the pinned block, so no single new range can represent it — `test_insertion_inside_range_counts_as_change` (L252) and `test_stale_after_insertion_inside_lines` (L131) assert that. Conversely `test_insertion_above_is_not_a_change` (L259) and `test_moved_after_insertion_above` (L140) assert that insertions above only *move* the block; `tests/test_check_stale_pinned_lines.py:148` checks the reported `old_lines == "3-4"`.

If the convention were `old_start + 1` (first line *below* the gap):

- `(3, 0, …)` would map to start `4`, which sits at the *end* of `[3, 4]` — easily misread as "below the block," **missing staleness**.
- `(2, 0, …)` would map to start `3` — the block start — easily misread as "inside the block," **falsely marking a moved belief stale**.
- `(0, 0, …)` would map to start `1`, same false-positive risk at the top of the file.

Using `old_start = N` makes the three regions `[above]`, `[inside]`, `[below]` partition cleanly at `L < S`, `S ≤ L < E`, `L ≥ E`. That's precisely the partition the conditions at L489/L491 encode.

Concretely for downstream tracking, misclassifying a hunk shifts the pinned block by the wrong amount or drops the `(old, new)` pair entirely, which then surfaces in:

- `reasons/check_stale.py:336-348` — builds `old_lines` / `new_lines` strings for `moved` results
- `reasons/cli.py:1177` — renders `lines: {old_lines} -> {new_lines} (text unchanged)`
- `reasons/storage.py:90` — persisted `pinned_lines` column (e.g., `"3-4"`) in `node_sources`, whose round-trip fidelity depends on this mapping

## What the observations do *not* show

The full body of the insertion-retaining parser near `reasons/check_stale.py:464-510` and the function name of the mapping helper are not visible, so the exact branch order after L495 (e.g., how `new_start` is combined with `old_start < line_start` to compute the shifted range) is inferred from the test expectations rather than read from the source. The `pinned_lines` parse/format helper is also not shown.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains both diff parsers and the pinned-range mapping loop (L451, L464-510); read them side by side to see the insert-dropping vs. insert-keeping contract.
- [function] `reasons/check_stale.py:parse_diff_hunks` — Symbol at L451; contrast its `count=0` skip with the insertion-retaining parser used for range mapping.
- [general] pinned-range-mapping-loop — The loop at `reasons/check_stale.py:487-495` that converts a hunk + `[line_start, line_end]` into either a shifted `(new_start, new_end)`, `None` (stale), or unchanged.
- [file] `tests/test_check_stale_pinned_lines.py` — The boundary table at L526-534 is the executable spec for the rule; also L131, L140, L252, L259.
- [file] `reasons/storage.py` — `node_sources.pinned_lines` (L90) is the persisted representation that must survive the mapping round-trip.

## Beliefs

- `empty-old-range-uses-preceding-line-as-start` — For pure-insertion hunks (`old_count == 0`), the insertion-retaining parser records `old_start` as the old line the new lines follow, per `reasons/check_stale.py:466-467`.
- `parse-diff-hunks-drops-pure-insertions` — `parse_diff_hunks` (`reasons/check_stale.py:451`) skips hunks with `old_count == 0`, while a second parser retains them specifically for pinned-range mapping.
- `insertion-inside-pinned-range-produces-none` — When `old_start` falls in `[line_start, line_end)` (e.g., `(3,0,4,1)` against lines 3-4), the mapper returns `None` and the block is treated as changed (`tests/test_check_stale_pinned_lines.py:252`, L533).
- `insertion-above-pinned-range-causes-moved-not-stale` — Insertions with `old_start < line_start` shift the pinned range (3-4 → 4-5 or 5-6) and are reported as `moved` with `old_lines`/`new_lines`, not as stale (`tests/test_check_stale_pinned_lines.py:140,148,259`).
- `check-stale-reports-old-and-new-line-ranges` — `check_stale.py:336-348` populates both `old_lines` (pinned) and `new_lines` (current) for moved results, and `reasons/cli.py:1177` prints them as `old -> new (text unchanged)`.
