---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: _can_close in reasons/check_quotes.py

# `_can_close` — `reasons/check_quotes.py`

A positional predicate: it decides whether the straight double-quote (`"`) at index `j` can plausibly act as a **closing** quotation mark, judged purely from its immediate neighbors.

## 1. Purpose

`"` is ambiguous in plain text: it can open a quote, close a quote, be an inch/second mark (`12"`), or be a dangling typo. Since `check_quotes.py` extracts quotations from a belief's text *literally* (no model) and verifies each against a source file, a mis-paired quote would produce a bogus "quotation" and a false MISSING/UNRESOLVED status. `_can_close` is one half of the disambiguation heuristic for straight quotes; `_can_open` is the other.

It directly encodes one sentence of the module docstring: a straight quote "closes one only where it is preceded by a character that is not whitespace, and followed by the end of the text or a character that is not a letter or digit."

Note what it does *not* do: it never reads `text[j]` (doesn't verify it's a `"`), knows nothing about pairing state, and is never applied to typographic marks (`«»`, `“”`), which pair structurally via `_closing_index`.

## 2. Contract

**Preconditions** — none enforced by the type system:
- `text` is the *complete* string being scanned. Boundary semantics ("start/end of the text") are defined against the whole string, not against any sub-range. In practice this is a belief node's full `node.text`.
- `0 <= j < len(text)`. The only caller (`_straight_spans`) guarantees this by iterating a range.
- `text[j] == '"'`. The function is only meaningful for straight-quote positions and cannot check this itself.

**Postconditions**: returns a `bool`; pure, deterministic, O(1); no I/O, no mutation, no allocation beyond two ≤1-character strings; never raises for in-range `j`.

**Invariants**:
- The empty string is a sentinel for "boundary": `before == ""` ⇔ `j == 0`; `after == ""` ⇔ `j == len(text) - 1`.
- Exact mirror symmetry with `_can_open`: `_can_close(text, j)` ⇔ `_can_open(text[::-1], len(text) - 1 - j)`. This single fact explains every asymmetry between the two predicates (see §5).

**Out-of-domain behavior** (undefined, but concretely): `j <= 0` silently returns `False` (the `j > 0` guard short-circuits); `j == len(text)` silently evaluates as if the quote were the last character; `j > len(text)` raises `IndexError` from `text[j - 1]`.

## 3. Parameters

- **`text: str`** — the full text being scanned, treated read-only. Only `text[j-1]` and `text[j+1]` are ever examined.
- **`j: int`** — the absolute index of the `"` under consideration. Edge cases:
  - `j == 0`: always `False` — a closing mark must have content before it (`bool(before)` fails).
  - `j == len(text) - 1`: the `after` clause is auto-satisfied (`not after`), so the result reduces to `not text[j-1].isspace()`.
  - Unicode: `isspace()`/`isalnum()` are Unicode-aware (NBSP counts as whitespace, `é` as a letter), even though the docstring speaks of English-style "letters or digits."

## 4. Return Value

`True` iff all three hold:

1. There is a character before the quote (`j > 0`), **and**
2. that character is not whitespace (alnum *or punctuation* — `"hello."` and `"hi",` close fine since `.`/`,` precede), **and**
3. the quote is the last character, or the next character is not a letter/digit (whitespace *or punctuation* both pass).

Each "poison" class is rejected on exactly one side, chiral to the opener:

| neighbor | blocks closing | blocks opening |
|---|---|---|
| whitespace before | ✅ | — |
| alnum before | — | ✅ |
| whitespace after | — | ✅ |
| alnum after | ✅ | — |

Punctuation is accepted on all four sides. Whitespace and alnum are each fatal on exactly one side — that *is* the whole heuristic.

The caller must handle `False`: in `_straight_spans` it does **not** mean "this quote opens" — the `elif _can_open(...)` decides that independently, and can silently reassign `opened`, abandoning the previous opener.

## 5. Algorithm

```python
before = text[j - 1] if j > 0 else ""              # "" means start-of-text
after  = text[j + 1] if j + 1 < len(text) else ""  # "" means end-of-text
return bool(before) and not before.isspace() and (not after or not after.isalnum())
```

1. **Fetch `before` with a start guard.** Essential twice over: without `j > 0`, `text[j - 1]` at `j == 0` would wrap to `text[-1]` — the *last* character — a classic negative-index bug that would consult the wrong end of the string.
2. **Fetch `after` with an end guard**, preventing `IndexError` at the final position; `""` encodes "end of text."
3. **Three short-circuited clauses:**
   - `bool(before)` is **load-bearing**. Since `"".isspace()` is `False`, removing this term would flip `_can_close('" "', 0)` from `False` to `True`, letting a quote at index 0 "close."
   - `not before.isspace()` — the quote must abut the quotation's last word; a space before is an *opener's* left context.
   - `not after or not after.isalnum()` — logically redundant (`"".isalnum()` is already `False`), kept to state the boundary case explicitly. Rejecting alnum-after kills measurement marks like `12"x24"`, where neither quote can close (alnum after) nor open (alnum before).

**Mirror symmetry, derived.** Substitute `rtext = text[::-1]`, `rj = len(text)-1-j`: `_can_open`'s `before` becomes `_can_close`'s `after` and vice versa; its `isalnum` clause maps onto the `isalnum` clause, its `isspace` clause onto the `isspace` clause; its start-of-text allowance maps onto the end-of-text allowance. The two predicates are exact reversals of each other — a useful invariant when changing either.

## 6. Side Effects

None. Pure function of its arguments: no mutation, no I/O, no module or global state, no logging. O(1) time and space.

## 7. Error Handling

- Raises nothing for valid `j`; both lookups are guarded precisely to make the function exception-free at the boundaries.
- There is no error channel — it is a predicate. Misuse (out-of-range `j`, or a non-`"` position) is silently wrong or, for `j > len(text)`, an `IndexError`. The type system prevents none of this; the invariant is maintained solely by the single caller.

## 8. Usage Patterns

The only in-module caller is `_straight_spans`:

```python
if opened is not None and _can_close(text, j):
    spans.append((opened, j)); opened = None
elif _can_open(text, j):
    opened = j
```

Obligations and consequences:
- Consulted **only when a span is open**, and **before** `_can_open` — the `if`/`elif` gives closing priority, so a quote satisfying both predicates (e.g., one flanked by punctuation on both sides, as in `(")`) closes rather than opens.
- Called with the **full `text` and an absolute index**, even though `_straight_spans` scans only a window `[lo, hi)` (the regions between typographic spans, per `extract_quotations`). Neighbor lookups see across window edges; "start of text" is only ever the true string start.
- A `True` verdict inside an open span closes it there — including at an inch mark. `He said "bring the 12" ruler"` pairs at the inch mark (yielding the quotation `bring the 12`) and the final quote is then ignored (alnum before, cannot open). The docstring's claim that the inch mark in `12" ruler` "is ignored" holds only when *no span is open* — there the mark fails `_can_open` and `_can_close` is never consulted. The `min_length` filter (default 12) weeds out short mis-spans but not this one; the reliable escape hatch is typographic marks, inside which straight quotes are plain text.
- Downstream pipeline: `_straight_spans` → `extract_quotations` → `check_quotes`, so each `"` outside typographic quotations costs at most one `_can_close` evaluation.

Pairing edge cases are exercised in `tests/test_check_quotes.py`.

## 9. Dependencies

- **None external.** No imports; only built-in `str.isspace()`, `str.isalnum()`, and `bool()`. Works on any Python 3 string.
- **Module-internal**: mirror-paired with `_can_open`; consumed by `_straight_spans`; the family exists to serve `extract_quotations` and the public `check_quotes` driver. Private by convention (leading underscore) — not part of any public API.

## Topics to Explore

- [function] `reasons/check_quotes.py:_can_open` — The chiral twin: same shape with `isalnum`/`isspace` swapped to opposite sides; reading both side by side makes the reversal symmetry concrete.
- [function] `reasons/check_quotes.py:_straight_spans` — The two-state machine consuming both predicates; where close-before-open priority, opener abandonment on the `elif`, and windowing actually live.
- [function] `reasons/check_quotes.py:extract_quotations` — How typographic spans fence off the regions where straight quotes are scanned, and how `min_length` filters degenerate spans.
- [file] `tests/test_check_quotes.py` — The edge-case matrix (inch marks, dangling quotes, nesting, mixed marks) that pins this heuristic's behavior down.
- [general] `straight-quote-disambiguation` — How SmartyPants / Pandoc's smart-quotes rules solve the same ambiguity with wider context windows; a useful benchmark for this two-character heuristic.

## Beliefs

- `can-close-rejects-text-start` — `_can_close(text, 0)` returns `False` for every `text`: a closing straight quote must have a preceding non-whitespace character.
- `can-close-mirrors-can-open-under-reversal` — For any `text` and valid `j`, `_can_close(text, j)` equals `_can_open(text[::-1], len(text) - 1 - j)`.
- `can-close-allows-inch-mark` — `_can_close('12" ruler', 2)` returns `True`; the inch mark is ignored only because it fails `_can_open` and `_straight_spans` consults `_can_close` solely when a span is open.
- `can-close-precedes-can-open` — In `_straight_spans`, closing is tested before opening (`if`/`elif`), so a quote satisfying both predicates closes the open span instead of starting a new one.
- `can-close-guards-prevent-bounds-errors` — The `j > 0` and `j + 1 < len(text)` guards make `_can_close` exception-free for all `0 <= j < len(text)` and prevent `text[-1]` wraparound at `j == 0`.
