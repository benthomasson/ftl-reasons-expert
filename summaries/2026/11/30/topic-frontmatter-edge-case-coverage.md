---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Determine whether unclosed frontmatter, CRLF, BOM, and duplicate keys have tests or only undocumented behavior.

## Finding

Based on the provided observations, **none of these four edge cases have visible tests or documentation**:

1. **Unclosed frontmatter**
2. **CRLF line endings**
3. **BOM / `utf-8-sig`**
4. **Duplicate frontmatter keys**

The broader conclusion is: they appear **untested and undocumented in the observed matches**, but for some cases the actual runtime behavior cannot be confirmed because the body of `strip_frontmatter` is not included in the observations.

| Edge case | Visible tests? | Visible docs? | Evidence / caveat |
|---|---:|---:|---|
| Unclosed frontmatter | No | No | Search for `unclosed|unterminated|missing.*---|end.*frontmatter|closing.*frontmatter` only found `tests/test_derive.py:1097`, an unrelated “unclosed brace” test. |
| CRLF | No | No | `CRLF`/`splitlines` search only found `reasons/api.py:5307` and `reasons/api.py:5547`, both for `plan_text`, not frontmatter. |
| BOM | No | No | No observed `utf-8-sig`, `utf_8_sig`, or `BOM` matches in the frontmatter path. |
| Duplicate keys | No | No | `duplicate` matches are about `duplicate_of` / `deduplicate`, e.g. `reasons/api.py:1312`, `reasons/api.py:5406`, `reasons/cli.py:155`, `reasons/cli.py:1447`; not YAML duplicate-key handling. |

## Implementation and test evidence

The relevant implementation entry point is:

- `reasons/import_beliefs.py:21` — `def strip_frontmatter(text: str) -> tuple[str, dict[str, str]]:`
- `reasons/import_beliefs.py:22-26` — docstring says it strips simple YAML frontmatter if present and returns `(text, {})` if no frontmatter is present. It does **not** document malformed, unclosed, duplicate-key, BOM, or CRLF behavior.
- `reasons/import_beliefs.py:180` — calls `strip_frontmatter(beliefs_text)`.
- `reasons/pg.py:2393-2395` — imports and uses the same `strip_frontmatter`.

There are frontmatter-related tests in `tests/test_export_card.py`, but they are for **exported card frontmatter**, not import-side edge cases:

- `tests/test_export_card.py:11-14` — `_parse_frontmatter(text)` asserts the presence of YAML frontmatter delimiters.
- `tests/test_export_card.py:46`, `52`, `58`, `64`, `70`, `76`, `82`, `88`, `94`, `100`, `106` — use `_parse_frontmatter` to assert valid generated metadata fields.

The tests-only frontmatter search returned no matches, while the broader search found `tests/test_export_card.py`. So the safest interpretation is: **there are frontmatter tests for card export, but no observed dedicated tests for `strip_frontmatter` malformed-input behavior.**

Documentation search for `frontmatter|front matter|duplicate keys|CRLF|BOM|unclosed|unterminated` returned **0 matches**, supporting the “undocumented” part of the conclusion.

## Important limitation

The observations do **not** include the body of `strip_frontmatter`, so we cannot determine exact behavior for unclosed frontmatter or duplicate keys. It is possible the implementation has implicit behavior, but the observations show no tests or docs that specify it. To confirm, inspect `reasons/import_beliefs.py:21` through the end of `strip_frontmatter`.

## Topics to Explore

- [function] `reasons/import_beliefs.py:strip_frontmatter` — Inspect the exact parsing logic for closing delimiters, newline handling, BOM characters, and duplicate key assignment.
- [file] `tests/test_export_card.py` — Confirm these tests validate exported frontmatter only, not malformed import frontmatter.
- [file] `reasons/pg.py` — Check whether the Pg import path introduces any separate normalization or encoding behavior around `strip_frontmatter`.
- [general] `frontmatter-edge-case-tests` — Search for or add tests covering unclosed frontmatter, CRLF, BOM, and duplicate keys.
- [file] `reasons/api.py` — Review the only observed `splitlines` usage around lines 5307 and 5547 to confirm it is unrelated to frontmatter parsing.

## Beliefs

- `strip-frontmatter-is-simple-parser` — `reasons/import_beliefs.py:21` defines `strip_frontmatter`, and its docstring describes a simple frontmatter parser rather than full YAML processing.
- `frontmatter-tests-validate-export-card-metadata` — `tests/test_export_card.py:11-14` and its call sites validate generated card frontmatter, not malformed import input.
- `no-observed-bom-crlf-handling-in-frontmatter` — The only BOM/CRLF-related matches are `splitlines` calls in `reasons/api.py:5307` and `reasons/api.py:5547`, unrelated to `strip_frontmatter`.
- `duplicate-key-matches-are-dedup-not-yaml` — Observed `duplicate` matches refer to `duplicate_of` or `deduplicate` features, e.g. `reasons/api.py:1312` and `reasons/api.py:5406`, not YAML duplicate-key handling.
- `docs-have-no-frontmatter-edge-case-mentions` — The documentation search returned zero matches for frontmatter, duplicate keys, CRLF, BOM, unclosed, or unterminated.
