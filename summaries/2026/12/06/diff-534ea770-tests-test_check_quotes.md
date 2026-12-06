---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: tests/test_check_quotes.py (534ea770)

## Step 1: Relevance

The diff's changes are still present in the current file: the new `TestStrayStraightQuotes` class, the `test_word_boundary_at_both_ends` / `test_boundary_does_not_apply_to_punctuation_ends` helper tests, and the new API tests (`test_pieces_in_reverse_order_are_missing`, `test_pieces_in_order_within_pinned_lines`, `test_pieces_in_order_only_across_the_pin`, `test_inside_word_is_missing`, `test_stray_inch_mark_end_to_end`) all appear intact in the shown file. The diff is relevant.

## Step 2: Beliefs

The commit addresses a bug where a stray straight quote (inch mark, dangling mark) shifted the pairing of every later quotation in a node, producing a bogus MISSING and skipping real quotations. The tests capture the new pairing and matching rules.

## Beliefs

- `extract-quotations-pairs-typographic-marks-before-straight` — `extract_quotations` finds typographic pairs (`«»`, `“”`) first and pairs straight quotes only outside those typographic spans, so a stray straight quote cannot shift the pairing of subsequent typographic quotations.
- `straight-quote-pairing-requires-non-alnum-context` — A straight `"` opens only when preceded by a non-alphanumeric character (or start of text) and closes only when followed by a non-alphanumeric character (or end); a mark satisfying neither is ignored as stray.
- `find-line-enforces-word-boundaries-for-alnum-ends` — `CollapsedText.find_line` rejects a match when the piece begins or ends with a letter/digit and would sit inside a longer word, but does not impose boundary checks when the piece begins or ends with punctuation.
- `ellipsis-pieces-must-appear-in-source-order` — Pieces split around an ellipsis are matched in their textual order within the source; a piece that appears before the preceding piece is reported MISSING, making the whole quotation MISSING (or FOUND ELSEWHERE when the ordered pieces span beyond a pinned line range).
- `typographic-outer-span-keeps-inner-straight-quotes` — Straight quotes occurring inside a typographic quotation remain part of the outer quotation and do not break or re-pair the outer span.

## Belief Maintenance Signals

No existing beliefs were retrieved (the search returned no `reasons.db`), so no specific belief IDs can be cited. Conceptually, any pre-existing belief asserting that straight quotes pair independently by simple alternation, that `find_line` does pure substring matching, or that ellipsis pieces are matched order-independently is now invalidated by this change.
