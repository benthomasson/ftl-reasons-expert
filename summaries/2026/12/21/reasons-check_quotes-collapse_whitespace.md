---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: collapse_whitespace in reasons/check_quotes.py

# `collapse_whitespace`

A two-line utility that defines one half of the whitespace-insensitive equality this whole module is built on.

### 1. Purpose

The module's matching policy (from the docstring: *"Case and every character count; whitespace runs are collapsed on both sides"*) requires that a quotation lifted from a belief's text be findable in a source file even where line wrapping, indentation, and paragraph breaks differ. This function implements that normalization for the **quotation side**: it reduces any run of whitespace — spaces, tabs, newlines, NBSPs — to a single space and drops leading/trailing whitespace. The **source side** gets the same treatment via `CollapsedText`, whose `.text` is built with an identical `\S+` tokenization. So this function isn't just cosmetic cleanup; it defines the canonical form that quote matching (`CollapsedText.find` substring search) depends on.

### 2. Contract

**Preconditions:** `text` is a `str`. Any content is acceptable — empty, whitespace-only, multi-line, Unicode.

**Postconditions:**
- The output contains no whitespace run longer than one character, and no leading or trailing whitespace.
- The maximal runs of non-whitespace characters ("tokens") are preserved *exactly* and in order — only the separators between them change. Case, punctuation, and every non-whitespace character are untouched.
- Idempotent: `collapse_whitespace(collapse_whitespace(x)) == collapse_whitespace(x)`.
- Equivalent to `" ".join(text.split())`.

**Unenforced invariant the module silently relies on:** `CollapsedText(text).text == collapse_whitespace(text)`. The two implementations are separate (`CollapsedText` hand-rolls the tokenization because it needs index bookkeeping). Nothing in the type system ties them together; change one without the other and quote matching breaks silently — quotations would stop being found in sources that still match by eye.

### 3. Parameters

`text: str` — the string to normalize. In practice, the raw span between quotation marks (`text[start+1:end]` sliced in `extract_quotations`).

**Edge cases:**
- `""` → `""`; `"  \n\t "` → `""` (whitespace-only input collapses to empty).
- Input with no whitespace is returned unchanged by value.
- "Whitespace" here means **Unicode** whitespace: `\s` on a `str` pattern matches anything `Py_UNICODE_ISSPACE` accepts — NBSP `\u00a0`, NEL `\x85`, ideographic space `\u3000`, etc. all act as separators. Characters like the zero-width space `\u200b` are *not* whitespace and survive *inside* a token, where they will break a match against a source that lacks them.

### 4. Return Value

A new `str` — the canonical collapsed form. It never signals an error; an empty result simply means the input had no non-whitespace content. Note that `extract_quotations` measures `min_length` against this collapsed result, so length thresholds are post-collapse: a quote padded with internal whitespace counts *shorter* than its raw span length.

### 5. Algorithm

1. `re.findall(r"\S+", text)` scans left-to-right and collects every maximal run of one-or-more non-whitespace characters. Greedy `+` makes each match maximal; scanning resumes after each match, so whitespace runs are simply skipped over. Leading/trailing whitespace yields no tokens — that's why the "strip the ends" in the docstring needs no explicit `.strip()`.
2. `" ".join(...)` reassembles the tokens with exactly one space between adjacent tokens; an empty token list joins to `""`.

Complexity: O(n) time and space in `len(text)`. The pattern is compiled once and cached by the `re` module.

### 6. Side Effects

None. Pure function — no mutation, no I/O, no module state. The only effect is `re`'s internal pattern cache, which is shared and benign.

### 7. Error Handling

Nothing is raised for valid `str` input. A non-`str` argument (e.g., `None` or `bytes`) makes `re.findall` raise `TypeError` ("expected string or bytes-like object" / "cannot use a string pattern on a bytes-like object"). There is no guard or try/except; the type hint is the entire contract.

### 8. Usage Patterns

- **`extract_quotations`** is the sole in-module caller: it collapses the text inside each quote span *before* the `len(quote) >= min_length` filter, and *before* `split_pieces` splits at ellipses. Consequence: a quotation spanning multiple lines in a belief's text is still matchable, because newlines collapse to spaces on both sides.
- **The matching counterpart** is `CollapsedText`: a quote matches iff its collapsed form appears as a substring of `CollapsedText(source).text` (subject to the word-boundary rules in `CollapsedText.find`).
- This function **discards all position information** — which is exactly why `CollapsedText` exists separately: it needs to map collapsed indexes back to original line numbers (`line_at`), so it re-implements the tokenization with bookkeeping rather than calling this function. The duplication is deliberate, but it creates the sync hazard described in §2.
- Caller obligations: don't expect raw-length semantics from `min_length`; don't assume ASCII-only whitespace.

### 9. Dependencies

- `re` (stdlib) — the only import used; a leaf utility with no dependency on module state or sibling functions.
- Its critical relationship is *implicit*: parity with `CollapsedText.__init__`'s `re.finditer(r"\S+", ...)` + `" ".join(parts)` construction.

**Assumptions not enforced by the type system:** Unicode (not ASCII) whitespace semantics; idempotency; the `CollapsedText` parity invariant; and that callers treat the output as canonical for comparison rather than for display (positions and original spacing are gone).

## Topics to Explore

- [function] `reasons/check_quotes.py:extract_quotations` — The primary caller; shows how quote spans are sliced, collapsed, and filtered by collapsed length before piece-splitting.
- [function] `reasons/check_quotes.py:CollapsedText` — The source-side twin that reproduces this exact tokenization while mapping collapsed indexes back to line numbers; the two must stay in sync for matching to work.
- [file] `tests/test_check_quotes.py` — Pin down which collapse and matching behaviors (Unicode whitespace, multiline quotes, min-length edge cases) are actually tested.
- [general] `unicode-whitespace-semantics` — How Python's `re` `\s`, `str.isspace()`, and `str.split()` agree on what counts as whitespace, and why that choice matters when sources contain NBSP or ideographic spaces.
- [function] `reasons/check_quotes.py:split_pieces` — Operates on already-collapsed quotes; the `_ELLIPSIS` pattern tolerates spacing that, at that point, can only ever be a single space.

## Beliefs

- `collapse-whitespace-is-idempotent` — Applying `collapse_whitespace` to its own output returns the output unchanged, for every `str` input.
- `collapse-whitespace-preserves-token-sequence` — The maximal non-whitespace runs in the output are identical and in the same order as in the input; only the separators between them are replaced by single spaces.
- `collapse-whitespace-equivalent-to-str-split-join` — `collapse_whitespace(text) == " ".join(text.split())` for all `str` inputs, since `re` `\s` and `str.split()` use the same Unicode whitespace predicate.
- `quote-matching-requires-normalization-parity` — Quotations are collapsed by this function while sources are normalized by `CollapsedText`, and any divergence between the two tokenizations silently breaks FOUND/MISSING matching.
- `min-length-measures-collapsed-length` — The `min_length` threshold in `extract_quotations` is applied to the quote *after* whitespace collapsing, so raw whitespace does not count toward the minimum.
