---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Understand `@@ -old_start,old_count +new_start,new_count @@` so the fixtures use valid hunk headers.

# Understanding `@@ -old_start,old_count +new_start,new_count @@`

## The shape of a hunk header

Every unified-diff hunk starts with one line:

```
@@ -old_start,old_count +new_start,new_count @@ optional section heading
```

Four integers, in two pairs:

| Field | Meaning |
|---|---|
| `old_start` | 1-based line number in the **original** file where the old block begins |
| `old_count` | how many original lines the hunk covers (context lines + lines removed) |
| `new_start` | 1-based line number in the **modified** file where the new block begins |
| `new_count` | how many modified lines the hunk covers (context lines + lines added) |

The trailing text after the closing `@@` (e.g. `def some_function():` in `tests/test_pin_sources.py:291`) is a free-form section heading. It is **not** parsed — both regexes in `reasons/check_stale.py` (`line 454`: `^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@` and `line 470`: `^@@ -(\d+)(?:,(\d+))? \+(\d+)(?:,(\d+))? @@`) stop at the second `@@`. That means fixtures may include a heading or omit it, and the tests still work.

## `,count` is optional — and omitting it means 1

This is the single most common source of invalid fixtures. `-42` is shorthand for `-42,1`, not `-42,0` and not "unbounded". The parser encodes exactly that at `reasons/check_stale.py:472-473`:

```python
old_count = int(m.group(2)) if m.group(2) is not None else 1
new_count = int(m.group(4)) if m.group(4) is not None else 1
```

So `tests/test_pin_sources.py:303`'s `@@ -42 +42,2 @@` means: one old line, two new lines — a line-for-line replacement/expansion at line 42, **not** an insertion.

## `old_count == 0` is the pure-insertion case, and it is asymmetric

`tests/test_pin_sources.py:307` shows `@@ -89,0 +90,3 @@`. When `old_count` is 0, the normal range arithmetic breaks down (`old_start + old_count - 1` would be 88, an inverted range), so git uses a different convention:

- `old_start` (89) is the old line **the new lines follow**, not the first line of a block.
- `new_start` (90) is the **first** new line.
- The hunk body is exactly 3 lines, all prefixed `+`.

The code documents this convention in the docstring at `reasons/check_stale.py:464-467` ("Unlike parse_diff_hunks, pure insertions (old_count 0) are kept: for them old_start is the old line the new lines follow") and handles it in the special branch at `check_stale.py:488-492`:

```python
if old_count == 0:
    if line_start <= old_start < line_end:      # insertion splits the pinned range
        ...
    if old_start < line_start:                  # insertion is above the range
        offset += new_count
```

Note the boundary is deliberately strict (`old_start < line_end`): inserting immediately *after* the last pinned line does not shift it.

## Why the fixtures must be internally consistent

`check_stale.py` uses only the headers, so header-only fixtures are fine for these tests. But the arithmetic still has to hold together, because the offset tracking at `check_stale.py:494-498` assumes it:

```python
old_end = old_start + old_count - 1
if old_end >= line_start and old_start <= line_end:   # inclusive overlap
    ...
    offset += new_count - old_count
```

Two invariants to preserve when hand-writing fixtures:

1. **Body line counts must match the header.** `old_count` = number of ` ` and `-` prefixed body lines; `new_count` = number of ` ` and `+` prefixed body lines. A fixture fed to `git apply` or `patch` will be rejected otherwise; `check_stale` alone won't notice, so a wrong fixture can pass silently while encoding a scenario that can never occur in a real diff.
2. **`new_start` is a running position**, not independent. It must equal `old_start + (net delta of all preceding hunks in the same file)`. That is why `tests/test_pin_sources.py:298` has `@@ -50,2 +51,2 @@` — a `+1` offset carried from an earlier hunk — and why `-89,5 +89,7 @@` (net `+2`) is fine at the top of a file.

## Worked examples from the fixtures

```
@@ -89,5 +89,7 @@ def some_function():
```
Old block lines 89–93; new block lines 89–95; net +2. A valid body: 4 context lines, 1 `-`, then 3 `+` (4+1 = 5 ✓, 4+3 = 7 ✓).

```
@@ -42 +42,2 @@
```
Old block = line 42 only (`old_count` defaulted to 1); new block = lines 42–43; net +1. Valid body: `-old`, `+a`, `+b`.

```
@@ -89,0 +90,3 @@
```
Insertion after old line 89; three `+` lines become new lines 90–92; net +3.

## Caveats the observations leave open

- The function *names* at `reasons/check_stale.py:450` and `:462` are not visible — only their bodies. The behavior described above is inferred from the docstring at line 464 and the loop at 487-498.
- `\d+` also matches `0`, so `@@ -0,0 +1,3 @@` (new-file creation) parses without error, but its `old_start = 0` will never satisfy `line_start <= old_start` in the insertion branch. If you need a new-file fixture, verify the expected offset behavior empirically.
- Both regexes require a space before the closing `@@`, so a fixture like `@@ -1,2 +1,2@@` will **not** be recognized. Always write `@@` with surrounding spaces.

## Topics to Explore

- [file] `reasons/check_stale.py` — Lines ~450–500 hold both header regexes, the `old_count == 0` branch, and the offset accumulation that all hunk fixtures must satisfy
- [file] `tests/test_pin_sources.py` — The canonical header-only fixtures at lines 291–307, useful as templates for new ones
- [file] `tests/test_check_stale_pinned_lines.py` — Line 526 documents the `(old_start, old_count, new_start, new_count)` tuple contract; shows how pinned ranges are asserted against hunks
- [general] `unified-diff-hunk-grammar` — The POSIX/GNU `diff` spec for optional counts, zero-count ranges, and section headings
- [general] `difflib-unified-diff` — Generating hunk headers programmatically instead of hand-writing them, avoiding count/offset mistakes in fixtures

## Beliefs

- `hunk-header-count-defaults-to-one` — When `,count` is omitted (e.g. `@@ -42 +42,2 @@`), `reasons/check_stale.py:472-473` defaults the missing count to 1, never 0.
- `zero-old-count-marks-pure-insertion` — `old_count == 0` selects a distinct code path at `reasons/check_stale.py:488-492` where `old_start` denotes the line the new lines follow rather than the first line of a block.
- `hunk-overlap-test-is-inclusive` — `reasons/check_stale.py:494-495` computes `old_end = old_start + old_count - 1` and treats a hunk as overlapping a pinned range when `old_end >= line_start and old_start <= line_end`.
- `hunk-offset-accumulates-net-delta` — `reasons/check_stale.py:498` shifts subsequent line numbers by `new_count - old_count` (and by `new_count` alone for insertions at 492), so fixtures must keep `new_start` consistent with preceding hunks' net deltas.
- `hunk-header-regex-requires-closing-at-at` — Both regexes in `reasons/check_stale.py` (lines 454, 470) anchor on `^` with `re.MULTILINE` and require a space before the closing `@@`, so the trailing section heading is ignored but a malformed terminator breaks matching.
