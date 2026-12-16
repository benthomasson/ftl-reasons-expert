---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# File: tests/test_check_quotes.py

# `tests/test_check_quotes.py`

## Purpose

This is the pytest suite for the `check-quotes` feature. It specifies the behavior of quotation extraction and validation against source files, both through the internal helpers in `reasons.check_quotes` and through the public API/CLI entry points.

It owns coverage for:

- parsing quoted spans from belief text
- normalizing source text and locating matches by line
- handling ellipsis-separated quotation fragments
- resolving source paths and repository-registered sources
- pinning searches to line ranges
- access-tag visibility
- read-only guarantees
- CLI output and exit codes

The tests are primarily black-box, asserting observable API results and CLI output rather than implementation details.

## Key Components

### Fixtures and helpers

- `GUIDE` and `RU`
  - In-memory source documents used to create `docs/guide.md` and `docs/ru.md`.
  - Line numbers matter heavily. For example, `"The parser accepts only strict mode input"` spans GUIDE lines 3–4 and reports line `3`; `"The cache is flushed on every write"` is on line `8`.

- `workdir(tmp_path)`
  - Creates a temporary docs directory with `guide.md` and `ru.md`.
  - Returns the temporary root.

- `db_path(workdir)`
  - Initializes a SQLite database at `workdir/reasons.db` via `api.init_db(db_path=...)`.
  - Returns the DB path.

- `run_cli(*args, db_path=None)`
  - Builds argv as `["reasons", "--db", db_path, ...args]`.
  - Patches `sys.argv`, `sys.stdout`, and `sys.stderr`.
  - Calls `reasons.cli.main()`.
  - Catches `SystemExit` and returns `(stdout, stderr, exit_code)`.
  - If `main()` returns without `SystemExit`, returns exit code `0`.

- `_quotes(result, node_id)`
  - Searches `result["nodes"]` for the given node ID and returns its `quotations`.
  - Raises `AssertionError` if the node is absent.

### Imported helpers under test

From `reasons.check_quotes`:

- `extract_quotations(text, min_length=...)`
  - Extracts quoted spans from text.
  - Tests specify support for `«...»`, `“...”`, and straight `"..."` quotes.
  - Default minimum length is effectively `12` characters, as confirmed by CLI output `"No quotations of at least 12 characters"` and the `"short"` example.
  - Collapses internal whitespace: `"spread   over\n  two lines"` becomes `"spread over two lines"`.
  - Nested typographic quotes stay inside the outer quotation rather than being emitted separately.
  - Straight quotes inside a typographic quotation are preserved as part of the outer text.
  - Unclosed quotes are ignored.
  - Cyrillic text is supported.
  - Stray straight quotes, such as inch marks, must not break pairing of subsequent quotations.

- `split_pieces(quote, min_length=...)`
  - Splits a quotation around ellipsis-like separators:
    - `...`
    - `…`
    - `[...]`
    - `(…)`
    - with or without surrounding spaces
  - Drops pieces shorter than the minimum length.
  - With no ellipsis, returns the whole quotation.

- `parse_line_range("3-8")`
  - Returns `(3, 8)`.
  - `"5"` returns `(5, 5)`.
  - Empty, reversed (`"8-3"`), or invalid (`"x"`) ranges return `None`.

- `split_source_lines("docs/a.md:12")`
  - Splits a valid trailing line suffix from a source string.
  - Examples:
    - `"docs/a.md:12"` → `("docs/a.md", (12, 12))`
    - `"docs/a.md:3-9"` → `("docs/a.md", (3, 9))`
    - `"docs/a.md"` → `("docs/a.md", None)`
  - A colon in a repository-qualified path is preserved: `"repo:docs/a.md"` → `("repo:docs/a.md", None)`.

- `CollapsedText(text, first_line=1)`
  - Normalizes source text to a single-line whitespace-collapsed form.
  - `find_line(substring)` returns the original line number where the substring begins, or `None`.
  - Supports `first_line` offset.
  - Enforces word boundaries when an edge is alphanumeric: matching inside a word like `"ong data is recalculated later"` fails.
  - Does not require word boundaries around punctuation edges, e.g. `"(a, b) is the call"` matches.
  - Matching is case-sensitive.

### Test classes

- `TestExtractQuotations`
  - Covers quote mark variants, min length, whitespace collapsing, nesting, unbalanced marks, Cyrillic, and ignored unclosed quotes.

- `TestStrayStraightQuotes`
  - Covers robustness against inch marks and dangling straight quotes.
  - Verifies that straight-quoted spans do not swallow typographic quotations.
  - One test name, `test_code_assignment_is_not_an_opening`, is slightly misleading: it actually asserts that `strict` is extracted from `mode="strict"` when `min_length=3`.

- `TestSplitPieces`
  - Parameterized over ellipsis forms.
  - Verifies short pieces are dropped.
  - Verifies no ellipsis returns the original quotation.

- `TestHelpers`
  - Tests `parse_line_range`, `split_source_lines`, and `CollapsedText`.

- `TestCheckQuotesApi`
  - Tests `api.check_quotes(...)` behavior against nodes, sources, pins, access tags, retraction, source registration, and read-only constraints.

- `TestCheckQuotesCli`
  - Tests `check-quotes` output, `--format json`, `--min-length`, `--all`, `--node`, `--visible-to`, `--strict`, and PostgreSQL refusal.

## Patterns

- **Fixture isolation**: `tmp_path` plus `api.init_db` gives each test its own filesystem and database.
- **Class-based grouping**: tests are organized by unit of behavior.
- **Parameterized table tests**: `TestSplitPieces.test_ellipsis_forms` covers many separator spellings with one test body.
- **CLI black-box harness**: `run_cli` patches argv/stdout/stderr and captures `SystemExit`, avoiding subprocess overhead.
- **End-to-end integration tests**: many tests write files, create DB nodes, and exercise `api.check_quotes` or the CLI.
- **Read-only verification**: `test_no_write_to_database` compares raw DB bytes before and after `check_quotes`.
- **Status-oriented assertions**: API tests assert on `FOUND`, `FOUND ELSEWHERE`, `MISSING`, and `UNRESOLVED` rather than exceptions.

## Dependencies

This test file depends on:

- `reasons.api`
  - `init_db`, `add_node`, `add_source`, `add_repo`, `set_metadata`, `retract_node`, `check_quotes`, `clear_network_cache`
- `reasons.check_quotes`
  - `CollapsedText`, `extract_quotations`, `parse_line_range`, `split_pieces`, `split_source_lines`
- `reasons.cli.main`
- Python standard library: `json`, `sys`, `io.StringIO`, `unittest.mock.patch`
- `pytest`

No production code imports this test file. It is discovered by pytest and depends on the implementation in `reasons/check_quotes.py`, `reasons/api.py`, and `reasons/cli.py`.

## Flow

1. A test uses `workdir` to create source files.
2. `db_path` initializes a temporary database.
3. The test arranges state by calling `api.add_node`, `api.set_metadata`, `api.add_source`, `api.add_repo`, or `api.retract_node`.
4. The test then:
   - calls helper functions directly (`extract_quotations`, `split_pieces`, `CollapsedText`), or
   - calls `api.check_quotes(...)`, or
   - invokes `run_cli("check-quotes", ...)`.
5. `api.check_quotes` is expected to:
   - enumerate relevant nodes
   - extract quotations from node text
   - split ellipsis fragments
   - resolve source paths
   - read and collapse source text
   - locate each piece in order
   - assign status, line, pinned-lines, source, and piece metadata
   - aggregate counts
6. CLI tests then assert text/JSON formatting and process exit code.

## Invariants

- Quotation extraction recognizes `«»`, `“”`, and straight `"..."`.
- The default minimum quotation length is `12` characters.
- Whitespace inside quotations and source files is collapsed before matching.
- Source matching is case-sensitive.
- A match must not begin or end inside an alphanumeric word.
- Ellipsis-separated pieces must appear in order.
- If any ellipsis piece is missing or out of order, the whole quotation is `MISSING`.
- If all pieces are found but not within a pinned/source line range, status is `FOUND ELSEWHERE`.
- If a piece is found outside a pin but the quotation is otherwise found in order, the piece line can be outside the pin.
- Missing source files or nodes with no source produce `UNRESOLVED`.
- Nodes with no quotations are omitted from `result["nodes"]`, but `nodes_checked` still counts them.
- Retracted/out nodes are skipped by default.
- `include_out=True` includes retracted nodes.
- An explicit `node_id` check includes a retracted node.
- Unauthorized access to an explicitly requested tagged node raises `PermissionError`.
- `visible_to=[]` sees only untagged nodes; `visible_to=["restricted"]` sees untagged plus matching tagged nodes.
- `api.check_quotes` must not write to the database.
- PostgreSQL-backed `api.check_quotes` is not supported and raises `NotImplementedError`.
- CLI exit code is:
  - `0` for `FOUND`, `FOUND ELSEWHERE`, and `UNRESOLVED` unless `--strict`
  - `1` for `MISSING`
  - `1` for `UNRESOLVED` with `--strict`
  - `1` for unknown node, access errors, and PostgreSQL misuse
- JSON CLI output has exactly these count keys: `FOUND`, `FOUND ELSEWHERE`, `MISSING`, `UNRESOLVED`.

## Error Handling

- `parse_line_range` and `split_source_lines` avoid exceptions by returning `None` or preserving the original path when parsing fails.
- `extract_quotations` ignores unclosed marks and handles stray straight quotes without raising.
- Missing source files are data-level `UNRESOLVED` statuses, not exceptions.
- `api.check_quotes(node_id="nope")` raises `KeyError`.
- Explicitly requesting an invisible tagged node raises `PermissionError`.
- `api.check_quotes(pg_conninfo=..., domain_id=...)` raises `NotImplementedError`.
- The CLI translates unknown-node and access failures into stderr messages and exit code `1`.
- The CLI refuses `--pg` for `check-quotes` with `"not supported with --pg"` on stderr.
- `run_cli` catches `SystemExit`, so CLI tests can assert exit codes without terminating pytest.

## Topics to Explore

- [file] `reasons/check_quotes.py` — Implementation of quotation extraction, ellipsis splitting, source resolution, and status calculation.
- [function] `reasons/api.py:check_quotes` — How node filtering, visibility, counts, and source metadata are assembled.
- [function] `reasons/cli.py:main` — How `check-quotes` output and exit codes are produced.
- [general] `source-pinning-and-line-ranges` — How `pinned_lines`, `source:line-range`, `FOUND`, and `FOUND ELSEWHERE` interact.
- [general] `quotation-parsing-edge-cases` — Straight-quote pairing, nested typographic quotes, inch marks, and ellipsis behavior.

## Beliefs

- `check-quotes-default-min-length-is-12` — The CLI reports “No quotations of at least 12 characters”, and `extract_quotations` skips the 5-character example by default.
- `check-quotes-statuses-are-four-valued` — `api.check_quotes` returns quotation statuses from the set `FOUND`, `FOUND ELSEWHERE`, `MISSING`, and `UNRESOLVED`.
- `ellipsis-pieces-must-appear-in-order` — Reversed ellipsis pieces produce `MISSING`, while pieces found in order outside a pin produce `FOUND ELSEWHERE`.
- `check-quotes-is-read-only` — The test suite verifies `api.check_quotes` leaves the SQLite database bytes unchanged.
- `single-missing-piece-causes-missing-quotation` — If one ellipsis-separated piece is missing, the entire quotation is marked `MISSING`.
