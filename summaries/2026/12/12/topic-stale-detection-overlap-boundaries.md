---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: How returned `(start, end)` ranges are compared against belief line spans, including inclusive-end behavior.

## How `(start, end)` ranges are compared to belief line spans

In the observed code, belief line spans are **1-based and inclusive at both ends**. A single line is represented as `(n, n)`. The code does not use a generic interval-overlap helper; instead, the pin is used either as a **search window** for quotations or as an **exact slice** to hash and locate.

### 1. Range parsing and validation

- `check_stale.parse_pinned_lines` (`reasons/check_stale.py:75-85`) parses metadata `pinned_lines` as `"start-end"`. It rejects missing/malformed values and returns `None` when `line_start < 1` or `line_end < line_start`. Because it requires two dash-separated parts, a single-line value like `"12"` is malformed for this parser.
- `check_quotes.parse_line_range` accepts both `"12"` and `"12-40"`. `"12"` becomes `(12, 12)`; `"12-40"` becomes `(12, 40)`. It applies the same `first >= 1` and `last >= first` validation.
- `check_quotes.split_source_lines` splits a trailing `:12` or `:12-40` off a source path using `_LINE_SUFFIX`; single-line suffixes become `(n, n)`.
- `parse_unified_diff_hunks` (`reasons/check_stale.py:449-459`) returns old-side ranges as `(start, start + count - 1)`, so the hunk end is also inclusive.

### 2. `check_quotes`: pin is used as an inclusive search window

`_FileIndex.lines(first, last)` in `reasons/check_quotes.py` does:

```python
selected = self.raw.split("\n")[first - 1:last]
self._ranges[key] = CollapsedText("\n".join(selected), first_line=first)
```

Since Python slice stops are exclusive, `last` is included in the selected text. `first_line=first` then makes `CollapsedText.line_at()` report original 1-based line numbers.

`_check_pieces` in `reasons/check_quotes.py` compares a quotation against the pin like this:

```python
if pin is not None:
    lines = index.lines(*pin).find_sequence(pieces)
    if all(line is not None for line in lines):
        return FOUND, ...
lines = index.whole.find_sequence(pieces)
found = FOUND_ELSEWHERE if pin is not None else FOUND
```

So a quotation is `FOUND` only if all of its pieces are found **in order within the pinned inclusive line range**. If the pin exists but the pieces are found only in the whole file, the status becomes `FOUND ELSEWHERE`; otherwise it is `MISSING`. This is not numeric range overlap; it is a restricted substring search inside the pinned slice.

### 3. `check_stale`: pin is used as an exact hash slice

`_hash_slice` (`reasons/check_stale.py:47-48`) hashes:

```python
lines[line_start - 1:line_end]
```

So `line_end` is included. `hash_lines` documents this explicitly as “1-based, inclusive” (`reasons/check_stale.py:62-63`).

`_range_hash` (`reasons/check_stale.py:51-54`) returns `None` when `line_end > len(lines)`. Thus a pin that runs past EOF has no lines hash, and the whole file decides.

`locate_pinned_lines` (`reasons/check_stale.py:89-106`) compares the stored line hash to the current file:

- Fresh: `_range_hash(lines, line_start, line_end) == lines_hash`.
- Width: `width = line_end - line_start + 1`.
- Search candidate starts: `range(1, len(lines) - width + 2)`.
- Candidate hash: `_hash_slice(lines, start, start + width - 1)`.
- Moved result: `line_end = nearest + width - 1`.

This consistently treats both the original belief span and candidate spans as inclusive on both ends.

`check_stale.check_stale` (`reasons/check_stale.py:185`) uses `parse_pinned_lines` and `pinned_lines_hash`; when the file changed and a lines hash exists, it calls `locate_pinned_lines` to distinguish `fresh`, `lines_moved`, and `content_changed`.

### 4. What is not visible

The observations do **not** show a generic range-overlap function, nor do they show how `parse_unified_diff_hunks` results are compared to belief `pinned_lines` spans. If the question is specifically about diff-hunk ranges vs. belief spans, the caller/consumer of `parse_unified_diff_hunks` is missing from the observations.

## Topics to Explore

- [function] `reasons/check_stale.py:locate_pinned_lines` — Shows exact inclusive hashing and moved-line detection.
- [function] `reasons/check_quotes.py:_check_pieces` — Shows pinned-window search vs. whole-file fallback for quotations.
- [function] `reasons/check_quotes.py:_FileIndex.lines` — Shows how an inclusive `(first, last)` pin becomes a `CollapsedText` slice.
- [function] `reasons/check_stale.py:parse_unified_diff_hunks` — Returns inclusive old-side ranges; find its caller to understand diff-to-pin comparison.
- [file] `reasons/api.py` — Contains wrappers like `check_stale`, `check_quotes`, and `_pin_lines` that shape how pinned metadata is stored and passed.

## Beliefs

- `line-ranges-are-1-based-inclusive` — All observed span parsers and hash helpers treat `end` as included, e.g. `_hash_slice` uses `lines[start - 1:end]` and `locate_pinned_lines` computes width as `end - start + 1`.
- `check-stale-pin-parser-requires-dash` — `parse_pinned_lines` in `check_stale.py` returns `None` for a single-line value without a dash because it indexes `parts[1]`.
- `check-quotes-pin-parser-accepts-single-line` — `parse_line_range` in `check_quotes.py` converts `"12"` to `(12, 12)` and `"12-40"` to `(12, 40)`.
- `check-quotes-uses-pin-as-search-window` — `_check_pieces` first searches quotation pieces inside `_FileIndex.lines(*pin)`; if not all are found, it searches the whole file and returns `FOUND ELSEWHERE` when a pin exists.
- `check-stale-locate-uses-inclusive-width` — `locate_pinned_lines` derives `width = line_end - line_start + 1` and searches candidate inclusive ranges `start..start + width - 1`.
