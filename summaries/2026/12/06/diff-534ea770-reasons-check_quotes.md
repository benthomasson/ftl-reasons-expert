---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/check_quotes.py (534ea770)

**Relevance check:** The diff is still relevant. The current `reasons/check_quotes.py` contains exactly the changed code: `_PAIRS` no longer maps `'"'`, `_can_open`/`_can_close`/`_straight_spans`/`_typographic_spans` exist, `CollapsedText.find`/`line_at`/`find_sequence` are present with the word-boundary logic, and `_check_pieces` replaces `_check_piece`. The observed test suite (`tests/test_check_quotes.py`) exercises these exact behaviors (`TestStrayStraightQuotes`, `test_pieces_in_reverse_order_are_missing`, `test_inside_word_is_missing`).

## Explanation

The change addresses two independent failure modes in literal quotation checking:

1. **Pairing.** Previously all three quote marks (`«`, `“`, `"`) were handled by one stack-based `_closing_index`, with `"` closing itself. A single stray straight quote (an inch mark, a dangling mark) consumed the next `"` and shifted the pairing of every later quotation — producing a bogus MISSING span while real quotations went unchecked. The fix decomposes pairing into two independent passes: typographic pairs are located first (`_typographic_spans`, unchanged stack semantics, only outermost returned, unclosed openers ignored), then straight quotes pair only in the *gaps* between typographic spans. Straight quotes additionally need contextual evidence — an opener after start/non-alnum and before non-space; a closer after non-space and before end/non-alnum — so a mark that can do neither is inert.

2. **Matching.** Previously each ellipsis piece was searched independently via `find_line`, and the quotation's status was `max(_RANK)` over the piece statuses. Now `_check_pieces` calls `find_sequence`, which requires pieces in source order (each searched after the end of the previous), and only yields FOUND/FOUND ELSEWHERE if *all* pieces are found. `CollapsedText.find` also enforces a soft word boundary: a piece that begins/ends with a letter or digit is rejected if the source has a letter or digit adjacent, killing matches like `ong data…` inside `Wrong data…`. Finally, a MISSING quotation suppresses `line` in the result, since the first piece's line is not a meaningful location for an overall miss.

## Beliefs

- `typographic-quotes-pair-before-straight-quotes` — `extract_quotations` locates typographic spans over the whole text first and pairs straight quotes only inside the gaps, so a straight-quote span can neither swallow nor hide a typographic quotation.
- `straight-quote-pairing-requires-context` — A straight quote opens only after start-of-text or a non-alphanumeric character and before a non-whitespace character, and closes only after a non-whitespace character and before end-of-text or a non-alphanumeric character; a mark satisfying neither is ignored and shifts no other pairing.
- `piece-matching-is-ordered` — `CollapsedText.find_sequence` searches each ellipsis piece at or after the end of the previously located piece, so a quotation whose pieces appear in the source in reverse order is MISSING.
- `piece-matching-rejects-word-interior-matches` — `CollapsedText.find` rejects a match when the piece begins/ends with an alphanumeric character and the adjacent character in the collapsed source is alphanumeric, preventing matches inside longer words.
- `quotation-status-requires-all-pieces-in-order` — `_check_pieces` returns FOUND (in the pin) or FOUND ELSEWHERE (whole file only) only when every piece is located in order; otherwise MISSING, and a MISSING quotation reports `line: None` regardless of which pieces were found.

## Belief Maintenance Signals

- Any belief stating that `_PAIRS` maps every opening mark including the straight `"` to its closer is now false — `_PAIRS` holds only the typographic pairs and straight-quote handling moved to the separate `_straight_spans` pass.
- Any belief that a quotation's status is the worst (max-rank) individual piece status is superseded — status is now derived from whole-sequence success in `_check_pieces`.
- Any belief that `CollapsedText.find_line` is the single matching primitive used by the checker should be updated: `find`/`find_sequence`/`line_at` are the primitives, `find_line` is a thin wrapper retained for tests and single-piece lookups.
- Any belief asserting that a MISSING result still carries the line of its first found piece is invalidated — `line` is forced to `None` when status is MISSING.
