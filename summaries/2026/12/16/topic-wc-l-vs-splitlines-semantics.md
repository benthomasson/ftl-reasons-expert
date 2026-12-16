---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Decide which "line count" semantics any reporting layer should use (POSIX newline-count vs. logical-line), since the two differ by one on terminated text.

## Decision

Use **git/logical-line semantics** for any reporting layer that displays source line numbers, line counts tied to source files, pinned line ranges, stale/moved line diagnostics, or quote ranges.

Do **not** use POSIX newline-count semantics (`text.count("\n")` / `wc -l`) for those user-facing line numbers.

The canonical helper is `reasons/check_stale.py:count_lines`, backed by `_split_lines`:

- `reasons/check_stale.py:28-33` — `_split_lines` splits on `b"\n"` and pops one trailing empty element.
- `reasons/check_stale.py:29` — its docstring says the lines are “numbered as git numbers them.”
- `reasons/check_stale.py:57-59` — `count_lines` returns `len(_split_lines(path.read_bytes()))`.

So the codebase’s semantics are:

| Content | `count_lines` / git logical-line | POSIX newline count |
|---|---:|---:|
| `b"a\n"` | 1 | 1 |
| `b"a\nb\n"` | 2 | 2 |
| `b"a"` | 1 | 0 |
| `b"a\nb"` | 2 | 1 |
| `b""` | 0 | 0 |

The important nuance: if your candidate “logical-line” implementation is `len(text.split("\n"))`, then it does add a phantom trailing line on terminated text. This codebase avoids that by popping the trailing empty element in `_split_lines`. The choice is therefore **not** naive `split("\n")` length; it is git-style logical lines with the trailing sentinel removed.

## Why reporting should follow this contract

Pinned ranges are 1-based and inclusive in this git/logical-line coordinate system:

- `reasons/api.py:3007-3032` — `pin_lines(...)` takes `line_start` and `line_end`.
- `reasons/check_stale.py:78-85` — `parse_pinned_lines` parses `"start-end"` and rejects `line_start < 1` or `line_end < line_start`.
- `tests/test_pin_sources.py:377,385,404,406` — tests exercise valid ranges like `89,93` and invalid ranges like `0,10` and `10,5`.

Range hashing and location logic use exactly that coordinate system:

- `reasons/check_stale.py:47-48` — `_hash_slice` uses `lines[line_start - 1:line_end]`.
- `reasons/check_stale.py:51-54` — `_range_hash` checks `line_end > len(lines)`.
- `reasons/check_stale.py:62-71` — `hash_lines` hashes a 1-based inclusive range; its docstring notes line terminators are left out.
- `reasons/check_stale.py:103-115` — `locate_pinned_lines` compares ranges and searches moved text using the same `len(lines)` and slice semantics.

If a reporting layer uses POSIX newline counts or naive `split("\n")` lengths, a pin to the last unterminated line can appear out of range, or a terminated file can grow a phantom empty line. That will make reports disagree with `check_stale`’s fresh/moved/changed verdicts.

There is also an existing line-mapping area worth auditing: `reasons/check_quotes.py:197` records newline offsets, `:224` maps offsets to line numbers, and `:260` extracts selected lines with `self.raw.split("\n")[first - 1:last]`. The offset mapping is close to logical-line numbering, but the extraction at line 260 is the kind of naive split that can introduce a trailing empty field. Reporting code should either reuse `_split_lines`-style semantics or explicitly document any different quote-range convention.

The observations do **not** include a dedicated reporting-layer function that emits source line counts. The decision is inferred from the pin/stale/range contract. If such a reporter exists, it should call `reasons.check_stale.count_lines` or share an equivalent helper rather than independently counting newlines.

## Practical rule

- For source files and pinned ranges: reuse `reasons/check_stale.py:count_lines` or an equivalent `_split_lines` helper.
- For in-memory source text: strip one trailing empty field after splitting on `"\n"` to match `_split_lines`.
- For generated markdown/report text: remember that `lines.append("")` in functions like `export_markdown` and `report_belief` is a formatting sentinel used before `"\n".join(lines)`, not necessarily a logical source line. Do not report `len(lines)` as a source line count without clarifying what is being counted.
- Only use POSIX newline counts when the metric is explicitly “number of newline characters” or when interoperating with `wc -l`. Label it as such and keep it out of pin/range reports.

## Topics to Explore

- [function] `reasons/check_stale.py:count_lines` — Canonical implementation of the git/logical-line semantics that reporting should reuse.
- [function] `reasons/check_stale.py:hash_lines` — Shows how pinned ranges are hashed and why line terminators are excluded from range hashes.
- [file] `reasons/check_quotes.py` — Contains separate newline-offset mapping and `raw.split("\n")` extraction that should be audited for trailing-newline consistency.
- [file] `tests/test_pin_sources.py` — Demonstrates the 1-based inclusive pin-range contract and invalid-range cases.
- [general] `reporting-layer-line-count-audit` — Search reporting/formatting modules for `count("\n")`, `split("\n")`, and `len(lines)` uses that may mix POSIX and logical-line semantics.

## Beliefs

- `count-lines-uses-git-logical-lines` — `reasons.check_stale.count_lines` returns `len(_split_lines(path.read_bytes()))`, which drops the trailing empty field from terminated files and counts an unterminated final line.
- `pinned-lines-are-one-based-inclusive` — `reasons.api.pin_lines` accepts `line_start` and `line_end`, and `parse_pinned_lines` rejects `line_start < 1` or `line_end < line_start`.
- `range-hashing-excludes-line-terminators` — `_hash_slice` joins selected line bodies with `b"\n"` and `hash_lines` hashes text without stored terminators.
- `count-lines-and-posix-newline-count-diverge-on-unterminated-final-line` — For `b"a\nb"`, `count_lines` returns 2 while a POSIX newline count returns 1.
- `naive-split-newline-adds-phantom-line-for-terminated-text` — `data.split(b"\n")` yields a trailing empty element for terminated data, but `_split_lines` pops it in `reasons/check_stale.py`.
