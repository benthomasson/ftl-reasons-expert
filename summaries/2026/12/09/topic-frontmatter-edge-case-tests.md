---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search for or add tests covering unclosed frontmatter, CRLF, BOM, and duplicate keys.

## Summary

The frontmatter parsing entry point is `strip_frontmatter` in `reasons/import_beliefs.py:21`. It is reused by both import paths: `reasons/import_beliefs.py:180` and `reasons/pg.py:2397`. The function docstring says frontmatter is “simple”, but the actual implementation body is not included in the observations, so the exact current behavior for malformed input is not fully visible.

The dedicated edge-case search:

```text
(?i)(crlf|bom|ufeff|duplicate|unclosed|unterminated)
```

returned zero matches. That means there are no obvious tests for CRLF, BOM, duplicate keys, or unclosed/unterminated frontmatter. The only nearby “unclosed” hit is `tests/test_derive.py:1097`, which is about output template braces, not frontmatter.

## Existing frontmatter coverage

- `tests/test_metadata.py` has `TestStripFrontmatter` covering:
  - no frontmatter,
  - valid frontmatter,
  - quoted values.
- `tests/test_metadata_extended.py` has a module docstring claiming it covers “Frontmatter edge cases (partial, malformed, single-quoted)” around lines 7–9, but the first 200 lines were returned and the file has 328 lines total. The remaining lines should be inspected before adding duplicates.
- `tests/test_export_card.py:11` defines `_parse_frontmatter`, but that is a test helper for exported card text, not the import parser.
- `reasons/export_markdown.py:15` and `reasons/export_card.py:65` produce frontmatter, but parsing happens through `strip_frontmatter`.

## Gaps for the requested cases

Because the body of `strip_frontmatter` was not provided, the exact expected semantics for these cases must be confirmed before asserting behavior. The most useful next step is to inspect `reasons/import_beliefs.py:21` and the remainder of `tests/test_metadata_extended.py`.

Likely test additions belong in `tests/test_metadata.py::TestStripFrontmatter` or, preferably, `tests/test_metadata_extended.py` since that file is already intended for frontmatter edge cases.

Suggested tests, assuming the desired behavior is “invalid/unclosed frontmatter is not stripped”:

```python
def test_unclosed_frontmatter_returns_original():
    text = '---\nschema_version: "1.0"\n# Beliefs'
    body, fm = strip_frontmatter(text)
    assert body == text
    assert fm == {}


def test_crlf_frontmatter():
    text = '---\r\nschema_version: "1.0"\r\n---\r\n\r\n# Beliefs'
    body, fm = strip_frontmatter(text)
    assert fm["schema_version"] == "1.0"
    assert body.strip() == "# Beliefs"


def test_utf8_bom_before_frontmatter():
    text = '\ufeff---\nschema_version: "1.0"\n---\nContent'
    body, fm = strip_frontmatter(text)
    assert fm["schema_version"] == "1.0"
    assert body.strip() == "Content"


def test_duplicate_keys_document_parser_policy():
    text = '---\nproject_name: first\nproject_name: second\n---\nContent'
    body, fm = strip_frontmatter(text)
    # Adjust if implementation is first-wins or rejection.
    assert fm["project_name"] == "second"
```

Important caveat: the duplicate-key assertion depends on the parser’s current policy. A simple line parser using `dict[key] = value` will be last-wins; a safer parser may reject duplicates. The test should document the chosen contract rather than accidentally freeze an unknown bug.

For BOM and CRLF, consider adding one integration test through `api.import_beliefs` as well, because file reading, encoding, and newline handling may differ from calling `strip_frontmatter` directly.

## Topics to Explore

- [function] `reasons/import_beliefs.py:strip_frontmatter` — Inspect delimiter detection, line splitting, BOM handling, and duplicate-key assignment policy before writing assertions
- [file] `tests/test_metadata_extended.py` — Read lines 200–328 to confirm whether “malformed” or “partial” frontmatter tests already exist under different names
- [file] `tests/test_export_card.py` — Compare the card export frontmatter parser with the import parser to see whether edge-case behavior should match
- [function] `reasons/import_beliefs.py:import_into_network` — Exercise the full file-reading/import path for CRLF and BOM behavior
- [general] `frontmatter-parsing-contract` — Decide and document expected behavior for unclosed frontmatter, BOM, CRLF, and duplicate keys

## Beliefs

- `strip-frontmatter-is-documented-as-simple` — `strip_frontmatter` in `reasons/import_beliefs.py:21` is documented as a simple frontmatter parser, not a full YAML parser.
- `frontmatter-is-consumed-in-two-import-paths` — `strip_frontmatter` is called from `reasons/import_beliefs.py:180` and `reasons/pg.py:2397`.
- `existing-tests-lack-obvious-crlf-bom-duplicate-unclosed-cases` — The dedicated edge-case search for CRLF, BOM, duplicate, unclosed, and unterminated returned zero matches.
- `metadata-tests-cover-basic-frontmatter-behavior` — `TestStripFrontmatter` in `tests/test_metadata.py` covers no frontmatter, valid frontmatter, and quoted values.
- `export-card-tests-use-a-separate-frontmatter-parser` — `tests/test_export_card.py:11` defines `_parse_frontmatter` for exported card text, separate from the import parser.
