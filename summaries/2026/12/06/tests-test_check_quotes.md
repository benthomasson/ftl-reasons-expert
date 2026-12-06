---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: tests/test_check_quotes.py

# Explanation: `tests/test_check_quotes.py`

## Purpose

This is the contract test suite for the `check-quotes` feature. It verifies that quotations embedded in belief text are extracted, matched against source files, resolved through source/pin metadata, and surfaced consistently through both the Python API and CLI.

The file owns testing for four layers:

1. **Quotation extraction primitives** — `extract_quotations`, `split_pieces`
2. **Parsing helpers** — `parse_line_range`, `split_source_lines`, `CollapsedText`
3. **API behavior** — `api.add_node`, `api.check_quotes`, metadata/source/repo resolution, access filtering
4. **CLI behavior** — command dispatch, output formatting, exit codes, flags such as `--strict`, `--all`, `--node`, `--format json`, `--visible-to`, and `--min-length`

It is a pure test module; production code does not import it.

---

## Key Components

### Module constants

- `GUIDE` — sample Markdown source used for most English tests. Important line mapping:
  - line 3: `The parser accepts only strict`
  - line 4: `mode input.`
  - line 5: `Unknown keys are rejected with an error.`
  - line 8: `The cache is flushed on every write and never on read.`
- `RU` — Cyrillic source used to verify Unicode handling.

### Fixtures and helpers

- `workdir(tmp_path)`  
  Creates an isolated temporary directory containing:
  - `docs/guide.md`
  - `docs/ru.md`  
  Returns the temp root.

- `db_path(workdir)`  
  Initializes a SQLite database at `<workdir>/reasons.db` using `api.init_db(db_path=path)` and returns the path string. Tests rely on relative source paths resolving relative to the database directory.

- `run_cli(*args, db_path=None)`  
  In-process CLI harness. It:
  - builds `sys.argv` as `["reasons", "--db", db_path, *args]` when a DB path is supplied
  - patches `sys.argv`, `sys.stdout`, and `sys.stderr`
  - calls `reasons.cli.main()`
  - catches `SystemExit` and returns `(stdout, stderr, exit_code)`
  - returns exit code `0` if `main()` returns normally

- `_quotes(result, node_id)`  
  Extracts the `quotations` list for a given node from an `api.check_quotes()` result; raises `AssertionError` if the node is missing.

### Test classes

#### `TestExtractQuotations`

Tests the low-level `extract_quotations(text, min_length=...)` contract.

Key behaviors asserted:

- Recognizes three quote styles:
  - guillemets: `«...»`
  - typographic curly quotes: `“...”`
  - straight quotes: `"..."`

- Short quotations are filtered by `min_length`. The default filters a 5-character quote like `short`; `min_length=5` includes it.
- Internal whitespace is collapsed: `«spread   over\n  two lines»` → `"spread over two lines"`.
- Nested quotations are not emitted separately; the outer quotation includes the nested marks:
  - `«the mode “strict” is the only one»`
  - `«outer text «inner text» more outer»`
  - `«the key "mode" selects the parser»`
- Unbalanced inner marks can be treated as literal content when the outer quotation closes.
- Unclosed quote marks are ignored.
- Cyrillic quotations are supported.

#### `TestStrayStraightQuotes`

Focuses on straight-quote pairing edge cases, especially inch marks and mixed quote styles.

Important contracts:

- A straight inch mark such as `12"` must not shift pairing of later straight quotations.
- Dangling straight quotes at the start or end are ignored.
- A straight quote pair that contains a typographic quotation must not be emitted as one large straight quotation; the inner typographic quotation is preferred.
- Straight quotes inside a guillemet quotation are preserved as part of the outer quotation.
- Two valid straight quotations are both extracted.

#### `TestSplitPieces`

Tests `split_pieces(quote, min_length=...)`.

It verifies ellipsis splitting for all supported forms:

- `...`
- `…`
- `[...]`
- `(…)`

with or without surrounding spaces. Pieces are trimmed and short pieces are dropped. Example:

```python
split_pieces("the cache is flushed ... on every write", min_length=5)
# ["the cache is flushed", "on every write"]
```

#### `TestHelpers`

Tests helper parsing and text-search behavior.

- `parse_line_range("3-8") == (3, 8)`
- `parse_line_range("5") == (5, 5)`
- Invalid, empty, or descending ranges return `None`.
- `split_source_lines` splits only valid source suffixes:
  - `"docs/a.md:12"` → `("docs/a.md", (12, 12))`
  - `"docs/a.md:3-9"` → `("docs/a.md", (3, 9))`
  - `"docs/a.md"` → `("docs/a.md", None)`
  - `"repo:docs/a.md"` stays unchanged because the suffix is not a line range.
- `CollapsedText`:
  - collapses whitespace and newlines to single spaces
  - maps collapsed text back to original line numbers
  - supports `first_line` offsets
  - enforces word boundaries when the needle starts/ends with word characters
  - does not enforce the same boundary rule for punctuation-ended matches

#### `TestCheckQuotesApi`

Exercises `api.add_node()` and `api.check_quotes()` end-to-end against local files and SQLite.

Verified API result shape includes:

- `result["nodes"]`
- `result["counts"]`
- `result["nodes_checked"]`
- per-node `node_id`, `sources`, `unresolved_sources`, `quotations`
- per-quotation `quote`, `status`, `line`, `pinned_lines`, `pieces`, and sometimes `source`

The four quotation statuses are central:

| Status | Meaning |
|---|---|
| `FOUND` | Quotation or all pieces found inside the effective pinned range, or no pin exists. |
| `FOUND ELSEWHERE` | Quotation found in the same source but outside the pinned range. |
| `MISSING` | Source resolved, but the quote/piece was not found, or pieces are out of order. |
| `UNRESOLVED` | Source cannot be resolved, or the node has no source. |

Additional API contracts asserted:

- Matching is case-sensitive.
- A single changed letter produces `MISSING`.
- Whitespace/newlines in source text are collapsed before matching.
- Word-boundary matches are required for word-character ends; matching inside a word is `MISSING`.
- Ellipsis-separated pieces must appear in the same order as written.
- One missing piece makes the whole quotation `MISSING`.
- Pieces found in order inside a pinned range produce `FOUND`.
- Pieces found in order but across the pinned boundary produce `FOUND ELSEWHERE`.
- `pinned_lines` metadata and source line suffixes can restrict matching.
- Multiple sources are supported through `api.add_source()`.
- Registered repo sources are supported through `api.add_repo()`.
- Missing sources and nodes without sources become `UNRESOLVED`.
- Nodes without quotations are not listed in `result["nodes"]`, but still count toward `nodes_checked`.
- Retracted/OUT nodes are skipped by default; `include_out=True` includes them.
- Explicit `node_id="a"` can retrieve an OUT node even without `include_out=True`.
- Unknown node IDs raise `KeyError`.
- `check_quotes()` must not write to the database; the test compares raw SQLite bytes before and after.
- PostgreSQL-backed `check_quotes()` raises `NotImplementedError`.
- Access filtering uses `visible_to`: untagged nodes are always visible; tagged nodes require a matching tag. Direct access to a hidden node raises `PermissionError`.

#### `TestCheckQuotesCli`

Exercises the CLI through `run_cli`.

Verified behavior:

- All quotations found → exit code `0`, output contains `FOUND`, source path, line number, and summary counts.
- Any `MISSING` quotation → exit code `1`.
- `UNRESOLVED` alone → exit code `0` unless `--strict` is passed.
- `FOUND ELSEWHERE` alone → exit code `0`; output includes pinned annotation such as `(pinned 1-2)`.
- `--format json` emits JSON with exact `counts` keys:
  - `FOUND`
  - `FOUND ELSEWHERE`
  - `MISSING`
  - `UNRESOLVED`
- Default minimum quotation length is 12; `--min-length 3` lowers it.
- `--all` includes OUT nodes.
- `--node a` includes the specified node, including OUT nodes.
- Unknown node IDs produce exit code `1` and an error containing `"not found"`.
- `--visible-to public` hides restricted nodes; `--visible-to restricted` includes them.
- Direct access to a hidden node via `--node tagged --visible-to public` produces an error.
- `--pg` with `check-quotes` is refused with exit code `1` and `"not supported with --pg"`.

---

## Patterns

- **Class-based pytest organization** groups tests by feature boundary: extraction, straight-quote edge cases, pieces, helpers, API, CLI.
- **Fixtures for filesystem and DB isolation** use `tmp_path`, so tests do not depend on repository-local source files.
- **In-process CLI testing** patches `sys.argv`, `sys.stdout`, and `sys.stderr` instead of launching subprocesses.
- **Parameterization** is used for ellipsis forms in `TestSplitPieces`.
- **Black-box contract testing** focuses on public API/CLI behavior rather than private implementation details.
- **Helper assertion functions** such as `_quotes()` reduce repeated result-shape navigation.
- **Edge-case matrices** are explicit: quote styles, nested quotes, stray inch marks, line ranges, pinned ranges, source resolution, access tags, OUT nodes, unresolved sources, PG rejection.

---

## Dependencies

### Imports

- Standard library:
  - `json`
  - `sys`
  - `io.StringIO`
  - `unittest.mock.patch`
- Third-party:
  - `pytest`
- Production modules:
  - `reasons.api`
  - `reasons.check_quotes.CollapsedText`
  - `reasons.check_quotes.extract_quotations`
  - `reasons.check_quotes.parse_line_range`
  - `reasons.check_quotes.split_pieces`
  - `reasons.check_quotes.split_source_lines`
  - `reasons.cli.main`

### Reverse dependencies

This is a leaf test module. Nothing in production imports it. It depends on the public contracts of:

- `reasons/check_quotes.py`
- `reasons/api.py`
- `reasons/cli.py`

The tests also implicitly depend on source resolution behavior: relative paths such as `docs/guide.md` are resolved from the database directory or registered repository roots, not from the pytest process working directory.

---

## Flow

1. Pytest loads fixtures.
2. `workdir` creates temporary Markdown source files.
3. `db_path` initializes an isolated SQLite database.
4. Pure-function tests call `extract_quotations`, `split_pieces`, `parse_line_range`, `split_source_lines`, and `CollapsedText` directly.
5. API tests:
   - add nodes with quotation text and sources
   - optionally set metadata, add sources, register repos, retract nodes
   - call `api.check_quotes(...)`
   - inspect statuses, line numbers, pieces, counts, source lists, and errors
6. CLI tests:
   - add data through the API
   - call `run_cli(...)`
   - assert captured stdout/stderr and exit code
7. Inside `check_quotes`, the tested behavior is effectively:
   - select visible/included nodes
   - extract quotations from node text
   - split ellipsis-separated pieces
   - resolve sources and pinned line ranges
   - collapse source text for whitespace-insensitive matching while retaining line mappings
   - verify case-sensitive matches and word boundaries
   - verify piece order
   - classify each quotation as FOUND, FOUND ELSEWHERE, MISSING, or UNRESOLVED
   - aggregate per-node results and global counts
8. CLI formats the result as text or JSON and maps statuses to exit codes.

---

## Invariants

- The default quotation minimum length is 12 characters; shorter quotations are skipped.
- Quotation matching is case-sensitive.
- Source and quotation whitespace is collapsed before matching; newlines do not prevent a match.
- Word-boundary checks apply when the match starts or ends with a word character.
- Nested quotations are not extracted separately; the outer quotation owns the inner marks.
- Unclosed quotation marks are ignored.
- Stray straight quotes, especially inch marks, must not corrupt pairing of valid straight quotations.
- A straight quotation containing a typographic quotation should not swallow the typographic quotation.
- Ellipsis-separated pieces must appear in the same order as written.
- If any ellipsis piece is missing, the whole quotation is `MISSING`.
- Line ranges are 1-based and inclusive.
- A source line suffix is recognized only if the final colon segment parses as a valid line range.
- A quotation found outside its pinned range but elsewhere in the source is `FOUND ELSEWHERE`, not `MISSING`.
- `FOUND ELSEWHERE` does not cause CLI failure by default.
- `UNRESOLVED` does not cause CLI failure unless `--strict` is used.
- `MISSING` causes CLI exit code `1`.
- The JSON `counts` object contains exactly the four status keys.
- `check_quotes` is read-only with respect to the SQLite database.
- OUT nodes are excluded by default but can be included via `include_out=True`, `--all`, or explicit `--node`.
- Untagged nodes are always visible; tagged nodes require a matching entry in `visible_to`.
- Direct access to a hidden node raises `PermissionError`.
- Unknown node IDs raise `KeyError` in the API and become CLI errors.
- PG-backed `check_quotes` is unsupported and raises `NotImplementedError`.

---

## Error Handling

- API-level failures are explicit exceptions:
  - `KeyError` for unknown node IDs
  - `PermissionError` for direct access to a hidden tagged node
  - `NotImplementedError` for PostgreSQL-backed `check_quotes`

- CLI converts those failures into stderr output and exit code `1`:
  - unknown node → `"not found"`
  - hidden node → an error containing `"Error"`
  - PG mode → `"not supported with --pg"`

- `run_cli` catches `SystemExit` so CLI failure can be asserted without terminating pytest.

- Quotation problems are data, not exceptions:
  - unresolved source → `UNRESOLVED`
  - missing text → `MISSING`
  - found outside pin → `FOUND ELSEWHERE`

- `UNRESOLVED` is non-fatal for CLI exit status unless `--strict` is supplied.

---

## Topics to Explore

- [file] `reasons/check_quotes.py` — Implementation of quotation extraction, straight-quote pairing, `CollapsedText`, source resolution, and status classification exercised by this suite.
- [function] `reasons/api.py:check_quotes` — Public API contract for node filtering, visibility, pinned lines, multiple sources, and result aggregation.
- [function] `reasons/api.py:add_source` — How additional sources are stored and later reflected in `result["nodes"][0]["sources"]`.
- [file] `reasons/cli.py` — CLI flag parsing, text/JSON rendering, exit-code mapping, and PG refusal behavior.
- [general] `quotation-matching-edge-cases` — Review the extractor’s handling of stray straight quotes, nested marks, unbalanced quotes, and ellipsis order against the test matrix.

## Beliefs

- `check-quotes-default-min-length-is-12` — The CLI and quotation extraction default filters quotations shorter than 12 characters; `test_min_length` asserts the 12-character threshold message.
- `check-quotes-pieces-must-appear-in-order` — Ellipsis-separated pieces are `FOUND` only when every piece occurs in the same order as written; reverse order produces `MISSING`.
- `check-quotes-does-not-write-db` — `api.check_quotes` leaves the SQLite database bytes unchanged, as asserted by `test_no_write_to_database`.
- `check-quotes-statuses-are-four` — JSON output’s `counts` object contains exactly `FOUND`, `FOUND ELSEWHERE`, `MISSING`, and `UNRESOLVED`.
- `check-quotes-unresolved-not-fatal` — The CLI exits `0` when only `UNRESOLVED` quotations are present unless `--strict` is passed.
