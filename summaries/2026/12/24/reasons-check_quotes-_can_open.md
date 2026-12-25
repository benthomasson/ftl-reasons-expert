---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: _can_open in reasons/check_quotes.py

# `_can_open` — Opening-position test for straight quotes

```python
def _can_open(text: str, j: int) -> bool:
    before = text[j - 1] if j > 0 else ""
    after = text[j + 1] if j + 1 < len(text) else ""
    return (not before or not before.isalnum()) and bool(after) and not after.isspace()
```

## 1. Purpose

`_can_open` decides whether the straight double quote (`"`) at `text[j]` is *positioned* like an opening quotation mark, as opposed to an inch mark (`12" ruler`), a closer, or a dangling mark. The `"` character is ambiguous in prose; this function is one half of the disambiguation heuristic described in the module docstring ("a straight quote opens a quotation only where it is preceded by the start of the text or a character that is not a letter or digit, and followed by a character that is not whitespace"). It exists so `extract_quotations` can find genuine quoted spans in a belief's text — spans that `check_quotes` will then verify against the cited source file.

A notable detail: the function never reads `text[j]` itself. It judges the character at `j` entirely from its two neighbors plus the caller's guarantee that `text[j] == '"'`.

## 2. Contract

**Preconditions (assumed, never checked):**
- `text[j] == '"'`. The function happily evaluates neighbors of any character.
- `0 <= j < len(text)`. `j == 0` and `j == len(text) - 1` are handled explicitly via sentinels, but other out-of-range values are silently mishandled (see §7).
- In practice, `j` also lies in a region *outside* typographic spans — but that exclusion is enforced by the caller chain (`extract_quotations` → `_straight_spans`), not here.

**Postcondition:** returns `True` iff (j is at the start of text OR `text[j-1]` is not alphanumeric) AND (a character follows at `j+1`) AND that character is not whitespace.

**Invariants:** pure and referentially transparent — the result depends on at most `text[j-1]`, `text[j+1]`, and `len(text)`. No module state is consulted or mutated.

## 3. Parameters

- **`text: str`** — the *whole* string being scanned, not a slice. Neighbor lookups use absolute indexes, and the `""` sentinel for `before` means "start of the whole text" only if you pass the whole text. `_straight_spans` always passes the full text with an absolute `j`; passing a substring with a slice-relative index would silently change boundary semantics.
- **`j: int`** — index of the quote character. Edge cases:
  - `j == 0` → `before` is `""`, left condition automatically satisfied.
  - `j == len(text) - 1` → `after` is `""` → always `False`; a quote at the very end can never open (a quotation needs content).
  - Previous char alphanumeric (`12"`) → `False` (inch-mark reading wins).
  - Next char whitespace, including `\n` and NBSP → `False`. So a `"` ending a line can never *open*; a `"` starting a line (before is `\n`, not alnum) can.

`isalnum()`/`isspace()` are Unicode-aware: `é`, `٣`, `½` count as alphanumeric; `\xa0` counts as whitespace. The heuristic therefore generalizes beyond ASCII — presumably intended, since the module also handles `«…»` and `“…”`.

## 4. Return Value

`bool`. `True` means "this `"` *may* open a straight quotation" — a **permission**, not a decision. The decision (which quote becomes the opener) belongs to `_straight_spans`, which holds the `opened` state. `False` conflates several situations — could-be-closer, inch mark, dangling — and the caller distinguishes them only by also consulting `_can_close` and the open-quotation state. Callers never need to handle exceptions from this function for in-contract inputs.

## 5. Algorithm

1. `before = text[j-1]` if `j > 0` else `""` — left neighbor; empty string as start-of-text sentinel.
2. `after = text[j+1]` if `j+1 < len(text)` else `""` — right neighbor; empty string as end-of-text sentinel.
3. Return the conjunction of three tests:
   - **`not before or not before.isalnum()`** — left context is a word boundary. (Since `"".isalnum()` is `False`, this is logically equivalent to `not before.isalnum()`; the `not before` disjunct just states the start-of-text rule explicitly, mirroring the docstring.)
   - **`bool(after)`** — a quotation needs content to its right; end-of-text fails here.
   - **`not after.isspace()`** — opening quotes hug the first character of the quotation; `" text` with a space after the mark doesn't open.

Worked examples:

| Input (quote at `j`) | `before` | `after` | Result |
|---|---|---|---|
| `He said "hi"` | `' '` | `'h'` | `True` |
| `"hi" at start` (`j=0`) | `""` | `'h'` | `True` |
| `12" ruler` | `'2'` | `' '` | `False` — inch mark |
| `say "` (end of text) | `' '` | `""` | `False` — nothing to quote |
| `" spaced opener` (`j=0`) | `""` | `' '` | `False` — space after mark |
| `«a» "b"` | `' '` or `»` | `'b'` | `True` |

## 6. Side Effects

None. No I/O, no logging, no mutation, no external calls — just two index reads and three `str` predicate calls. Fully pure.

## 7. Error Handling

No exceptions are raised **for any `j >= 0`** — the function is total on that half of its domain. Misuse is silent, not rejected:

- `j >= len(text)`: the `after` guard fails, `after == ""`, returns `False`.
- `text[j] != '"'`: evaluated anyway; the neighbors decide, producing a plausible-looking but meaningless boolean.
- `j < 0`: the `before` branch is guarded by `j > 0` so it yields the start-of-text sentinel, but `after = text[j+1]` uses negative indexing — it can return garbage (`text[-3]` etc.) or raise `IndexError` when `j+1 < -len(text)` (e.g., `text="abc"`, `j=-5`).

In the only real call site, `j` comes from `range(lo, hi)` with `hi <= len(text)`, so these paths are never exercised.

## 8. Usage Patterns

Called from exactly one place — the pairing loop in `_straight_spans`:

```python
if text[j] != '"':
    continue
if opened is not None and _can_close(text, j):
    spans.append((opened, j))
    opened = None
elif _can_open(text, j):
    opened = j
```

Caller obligations: guarantee `text[j] == '"'` (done by the `continue` guard) and a valid `j` (done by `range(lo, hi)`), and invoke only within the gaps between typographic spans (`«…»`/`“…”` are handled separately by `_typographic_spans`/`_closing_index`, and straight quotes inside them are treated as their content — `_can_open` never sees them).

Two systemic behaviors worth knowing:
- The `elif` means a quote that can't close an open quotation but *can* open will **replace** an unclosed opener (`He said "a, "b"` pairs the last two quotes, dropping the first). "Last plausible opener wins."
- An inch mark can still *close* an open quotation (its `_can_close` test passes in `12" ruler`); only its inability to open is guaranteed. With nothing open, the `opened is not None` guard makes it inert, matching the docstring's "ignored and shifts no other pairing."

## 9. Dependencies

- **External:** none — only built-in `str` methods (`isalnum`, `isspace`) and `bool`.
- **Internal:** no imports. Its mirror counterpart is `_can_close` (the two rules are exact reverses: `_can_open(text, j) == _can_close(text[::-1], len(text) - 1 - j)`). Its only consumer is `_straight_spans`, which feeds `extract_quotations`, called by `check_quotes` on `node.text`. The same alnum-boundary idea recurs in `CollapsedText.find` (pieces must not match inside a word), keeping extraction and matching consistent.

**Assumptions not enforced by the type system:** `text[j] == '"'`; `0 <= j < len(text)`; `text` is the whole string (absolute indexing); prose typography conventions (openers follow word boundaries and hug the following text); and that Unicode `isalnum`/`isspace` are the right definitions of "letter or digit" / "whitespace" for all languages used in belief texts.

## Topics to Explore

- [function] `reasons/check_quotes.py:_can_close` — The mirror-image rule for closers; read both to see the reversal symmetry and how closer checks are guarded by `opened is not None`.
- [function] `reasons/check_quotes.py:_straight_spans` — The state machine that consumes `_can_open`/`_can_close` decisions, including the `elif` quirk where a new opener replaces an unclosed one.
- [function] `reasons/check_quotes.py:extract_quotations` — How typographic spans and straight-quote gaps are stitched together, and why a straight span can neither swallow nor hide a typographic quotation.
- [file] `tests/test_check_quotes.py` — Where the pairing rules (inch marks, dangling quotes, nesting, `min_length`) are pinned down; the fastest way to see intended edge behavior.
- [general] `smart-quote-disambiguation` — How Pandoc's `smart` extension and CommonMark distinguish openers from closers; compare their context windows with this two-neighbor rule.

## Beliefs

- `can-open-requires-boundary-left-and-nonspace-right` — `_can_open` returns `True` only when `j == 0` or `text[j-1]` is not alphanumeric, and a non-whitespace character exists at `text[j+1]`.
- `can-open-mirrors-can-close` — For every valid `j`, `_can_open(text, j) == _can_close(text[::-1], len(text) - 1 - j)`; the two rules are exact reverses of each other.
- `inch-mark-cannot-open` — A straight quote immediately preceded by an alphanumeric character (as in `12" ruler`) always fails `_can_open`, which is what keeps inch marks from starting quotations.
- `can-open-blind-to-typographic-spans` — `_can_open` never sees quotes inside `«…»`/`“…”` spans because `extract_quotations` invokes `_straight_spans` only on the gaps between typographic spans.
- `can-open-no-raise-for-nonnegative-j` — For any string and any `j >= 0`, `_can_open` returns without raising; `j` at or beyond the last index yields `False` via the empty `after` sentinel.
