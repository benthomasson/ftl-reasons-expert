---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Review the extractor’s handling of stray straight quotes, nested marks, unbalanced quotes, and ellipsis order against the test matrix.

# Review: `extract_quotations` vs. the test matrix

## Observation hygiene (read this first)

Two items in the observation payload are misleading and should be corrected before you trust the rest:

- `locate_extractor_symbol` searched for `extract_quotes`, but the actual symbol is **`extract_quotations`** in `reasons/check_quotes.py` (≈ line 130). Count 0 is a name mismatch, not a missing function.
- All three `search_*_edge_case_terms` / `search_all_tests_*` calls returned 0 matches even though `tests/test_check_quotes.py` plainly contains `TestStrayStraightQuotes` (≈ line 116), `test_nested_guillemets` (≈ line 95), `test_unbalanced_inner_mark_closed_by_outer` (≈ line 103), and `test_ellipsis_forms` (≈ line 172). Those searches are stale or pointed at the wrong path. Base the review on the file bodies, not those empty results.

Everything below is grounded in `reasons/check_quotes.py` (417 lines) and `tests/test_check_quotes.py` (519 lines).

---

## 1. Stray straight quotes

**Mechanism.** Straight quotes are never handled by the typographic stack. `extract_quotations` (≈ line 130) first computes `typographic = _typographic_spans(text)`, then sweeps only the **gaps** between typographic spans with `_straight_spans(text, lo, hi)`:

```python
for start, end in typographic + [(len(text), len(text))]:
    spans.extend(_straight_spans(text, lo, start))
    lo = end + 1
```

Inside `_straight_spans` (≈ line 115), each `"` is classified by `_can_open` / `_can_close` (≈ lines 103, 109):

- `_can_open` — allowed iff the char before is empty or non-alnum **and** the char after is non-whitespace.
- `_can_close` — allowed iff the char before is non-whitespace **and** the char after is empty or non-alnum.

An `opened` slot is a one-bit state machine: close it if possible, else try to open.

**Against the matrix.**

| Test (`tests/test_check_quotes.py`) | What the rules do |
|---|---|
| `test_inch_mark_before_typographic_and_straight_quotations` (≈119) | `12"` — before is `2` (alnum) → `_can_open` false, `opened` is `None` so `_can_close` is never reached. No spurious open. |
| `test_inch_mark_between_quotations` (≈127) | Same, and the two legitimate straight spans are still paired in the same pass. |
| `test_dangling_straight_quote_at_end` (≈135) | Trailing `"` — after is empty → `_can_open` false, before is space → `_can_close` false. Ignored. |
| `test_dangling_straight_quote_at_start` (≈139) | Leading `"` — after is space → `_can_open` false. Ignored; the later `"…"` still pairs. |
| `test_code_assignment_is_not_an_opening` (≈143) | `mode="strict"` — before `=` is non-alnum → opens; before close is `t`, after is space → closes. `"strict"` yielded (test uses `min_length=3`). |
| `test_straight_span_cannot_swallow_typographic_quotation` (≈149) | Because `_straight_spans` is called per-gap, the first `"first,` is opened in the pre-`«` gap and never closed (silently dropped), and the trailing `"` after `last` cannot open (before `t` is alnum). Only `«The cache…»` survives. |
| `test_straight_quotes_inside_typographic_quotation_kept` (≈153) | `"mode"` inside `«»` is not in any gap, so `_straight_spans` never sees it — it is preserved verbatim in the outer quote. |
| `test_two_straight_quotations` (≈157) | The `opened` slot toggles correctly; both pairs extracted. |

**Design consequence.** The gap-sweep plus the `_can_open`/`_can_close` rules together guarantee the invariant stated in `TestStrayStraightQuotes`'s docstring: *"A stray straight quote must not shift the pairing of other quotations."*

---

## 2. Nested marks

**Mechanism.** `_closing_index` (≈ line 69) uses an explicit stack seeded with the closing mark expected by the opening char (`_PAIRS = {"«": "»", "“": "”"}` at ≈ line 53):

```python
stack = [_PAIRS[text[start]]]
for j in range(start + 1, len(text)):
    ch = text[j]
    if ch in stack:
        while stack.pop() != ch:
            pass
        if not stack:
            return j
    elif ch in _PAIRS:
        stack.append(_PAIRS[ch])
```

`_typographic_spans` (≈ line 88) then walks the text, and on a successful close jumps to `end + 1` — so **only the outermost typographic quotation** is registered.

**Against the matrix.**

- `test_nested_quotation_is_part_of_outer` (≈91) — `«the mode "strict" is the only one»`. The inner `"strict"` is *straight*, so it never enters the stack: `»` is the first `ch in stack` and closes. The extracted slice includes `"strict"` verbatim. ✅
- `test_nested_guillemets` (≈95) — `«outer «inner» more outer»`. At the inner `«`, `ch in _PAIRS` pushes `»` → stack `[» , »]`. The inner `»` pops one (empty? no, one remains). The outer `»` pops the last one and returns. Then `i = end + 1` skips the inner pair. Outer span wins. ✅
- `test_straight_quotes_inside_guillemets` (≈99) — same as above; straight quotes never affect the stack, so they end up in the extracted text.

This also matches the module docstring's first rule (`reasons/check_quotes.py` lines 7–10: *"they nest among themselves, straight quotes inside them are part of their text, and an opening mark never closed is ignored. Only the outermost typographic quotation is checked."*).

---

## 3. Unbalanced quotes

Two different kinds of "unbalanced" are handled:

**(a) Unbalanced inner typographic mark, closed by outer.** That is exactly the `while stack.pop() != ch: pass` loop. In `test_unbalanced_inner_mark_closed_by_outer` (≈103):

```python
text = "«a 5“ screen is the smallest one» and more"
```

At `«`, push `»`; at `“`, push `”`; at `»`, pop `”` (≠ `»`), then pop `»` (== `»`), stack empty → return. The returned slice `text[start+1:end]` **includes the stray `“`**, which is what the test expects (`"a 5“ screen is the smallest one"`). This is the only test that exercises the multi-frame unwind.

**(b) Unclosed opening mark, ignored.** `_closing_index` returns `None` when the stack never empties; `_typographic_spans` advances `i += 1` (line 99) and effectively treats the mark as plain text, allowing a later span to be found. In `test_unclosed_mark_ignored` (≈107):

```python
text = "an «unclosed mark and then “a closed quotation here”"
```

`«` cannot close → `spans` unaffected. `_typographic_spans` then encounters the curly `“` and finds its matching `”`. Result: only `a closed quotation here`. ✅

**(c) Stray straight quotes inside a typographic span.** Since `_typographic_spans` slices them into the span's content, `_straight_spans` never sees them. This is why `test_straight_quotes_inside_typographic_quotation_kept` (≈153) works and why `test_straight_quotes_inside_guillemets` returns the inner `"mode"` verbatim.

---

## 4. Ellipsis order

**Mechanism.**

- `_ELLIPSIS` (≈ line 56): `\s*[\[(]?\s*(?:\.{3,}|…)\s*[\])]?\s*` — one regex covers `...`, `…`, `[...]`, and `(…)`, absorbing surrounding whitespace.
- `split_pieces` (≈ line 150): `_ELLIPSIS.split(quote)`, strip, keep fragments with `len(p) >= min_length`.
- `CollapsedText.find_sequence` (class ≈ line 182): each piece is searched from `pos = i + len(previous_piece)`, so pieces are **strictly sequential and non-overlapping**.
- `_check_pieces` (≈ line 320 region) returns `FOUND` when all pieces are ordered within the pinned range, `FOUND ELSEWHERE` when they are ordered only in the whole file, `MISSING` otherwise.

**Against the matrix.**

- `test_ellipsis_forms` (≈172, parametrized over 6 strings) — every form hits `_ELLIPSIS` and yields `["the cache is flushed", "on every write"]` with `min_length=5`. ✅
- `test_short_pieces_dropped` (≈175) — `"and ... the cache is flushed"` → pieces `["and", "the cache is flushed"]`, `"and"` (3) < default 12, dropped. ✅
- `test_no_ellipsis` (≈178) — no regex match, whole quote returned. ✅
- `test_pieces_around_ellipsis_found` (API, ≈ line 260) — `«The cache is flushed … never on read»` → both pieces on line 8 → `FOUND`, `pieces` array populated. ✅
- `test_pieces_in_reverse_order_are_missing` (API, ≈ line 270) — pieces are `Unknown keys…` (line 4–5) then `The parser…` (line 3). `find_sequence` finds the first, then searches *after* it — the second is behind the cursor → `MISSING`, and the `pieces` array is `["FOUND", "MISSING"]`. ✅ This is the key "order matters" test.
- `test_pieces_in_order_within_pinned_lines` (≈ line 280) — pinned `3-5`; both pieces in order inside the pin → `FOUND` with lines `[3, 5]`. ✅
- `test_pieces_in_order_only_across_the_pin` (≈ line 290) — pinned `3-5`; ordered only in the whole file → `FOUND ELSEWHERE` with lines `[3, 8]`. ✅
- `test_one_piece_missing_makes_quotation_missing` (≈ line 370) — one piece missing → whole quotation `MISSING`. ✅

---

## Gaps and sharp edges worth flagging

1. **`_straight_spans` silently drops a dangling open at a segment boundary.** In `test_straight_span_cannot_swallow_typographic_quotation`, the first `"first,` opens inside the pre-`«` gap but the function returns without ever seeing a close, so it's lost. That's the intended behavior (the invariant requires it), but it is *not* explicit — there's no comment or log. If future tests try to assert "the opening `"first,` was dropped, not closed", that behavior is currently only implicit in `_straight_spans`'s return.

2. **`_can_close` requires `after` to be non-alnum.** No test exercises `"quote"word` (a closing `"` immediately followed by an alnum). Under the current code, the trailing `"` cannot close and cannot open, so `"quote` is left dangling. That's a plausible behavior but not covered.

3. **Same-kind typographic nesting (`“a “b” c”`) is un-tested.** The stack would push `”` twice and only close on the second `”`; the semantics are reasonable but untested.

4. **`_typographic_spans`'s `i += 1` fallback for unclosed openings** is exercised only indirectly by `test_unclosed_mark_ignored`, and only because the surviving span is of a different kind (`“…”` after an unclosed `«`). No test has a *typographic* span that survives an *unclosed earlier typographic* of the same kind, nor of a different kind with a nested close.

5. **`split_pieces` uses the same `min_length` as `extract_quotations`.** Because `extract_quotations` already filters by `min_length`, `split_pieces`'s filter is a second-level filter for *pieces*, not for the whole quotation. No test exercises a case where the whole quotation passes but *every* piece is below `min_length` (which would still leave `pieces == []` and `check_quotes` would silently skip — `reasons/check_quotes.py` ≈ line 397 checks `if pieces:`).

6. **`_ELLIPSIS` assumes balanced bracket forms.** `"[... "` (open bracket, no close) and `"... ]"` both split fine incidentally, but a fixture with `"[ ... ]"` or `"((…))"` isn't in the matrix.

## Topics to Explore

- [function] `reasons/check_quotes.py:_can_open` — Explore whether the "preceded by non-alnum" rule wrongly rejects straight-quote openings after typographic-close characters like `»`; today that's untested.
- [function] `reasons/check_quotes.py:_closing_index` — Walk the `while stack.pop() != ch` loop with a fixture like `«a “b» c` to confirm the multi-frame unwind (the only test that hits it is `test_unbalanced_inner_mark_closed_by_outer`).
- [file] `tests/test_check_quotes.py` — Cross-check the `TestStrayStraightQuotes` docstring ("must not shift the pairing") against the implicit "dangling open is silently discarded" behavior in `_straight_spans`.
- [general] `ellipsis-piece-ordering-semantics` — Confirm that `find_sequence`'s `pos = i + len(piece)` (a) forbids overlap and (b) permits zero-gap concatenation, since neither bound is asserted in tests.
- [diff] `reasons/check_quotes.py` — Diff the module docstring (lines 6–19) against the implementation to see whether any documented rule (e.g., "a mark that can do neither… shifts no other pairing") is actually asserted by a test.

## Beliefs

- `straight-quote-spans-exclude-typographic-interiors` — `_straight_spans` is invoked only on the gaps between `_typographic_spans`, so a straight-quote pair can never contain a `«…»` or `“…”` quotation.
- `unclosed-typographic-opening-is-ignored` — `_closing_index` returns `None` when the stack never empties, and `_typographic_spans` advances past the mark without blocking later spans.
- `outer-closing-mark-unwinds-inner-stack-frames` — In `_closing_index`, a closing mark pops stack frames until it finds its own match, so `«a “b» c` closes the inner left-curly frame and then the guillemets.
- `straight-quote-open-requires-non-alnum-before` — `_can_open` rejects a `"` preceded by a letter or digit, which is why `12"` behaves as an inch mark rather than an opening quote.
- `ellipsis-piece-order-is-enforced-by-find-sequence` — `CollapsedText.find_sequence` advances the search cursor to the end of the previous piece, so reverse-ordered pieces produce `MISSING` (as asserted by `test_pieces_in_reverse_order_are_missing`).
- `extract-quotations-filters-below-min-length` — `extract_quotations` drops any collapsed quotation shorter than `min_length`, so `split_pieces` only ever sees quotes that already meet the threshold.
