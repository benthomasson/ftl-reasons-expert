---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: If a Python import extractor is ever added, this is the design question to answer: `ast.Import`/`ast.ImportFrom` nodes vs. line-oriented matching.

# Python import extractor: `ast.Import`/`ast.ImportFrom` vs. line-oriented matching

## What the codebase tells us

Two facts shape this design question.

First, **no import extractor exists yet.** `ast_and_import_node_usage` reports 0 matches for `ast\.Import|ImportFrom|import ast`, and the 21 hits on `extract.*import|import.*extract|parse.*import|import.*parse` are false positives: ordinary import statements (`reasons/import_agent.py:23`, `reasons/pg.py:2395`), CLI subparser names (`reasons/cli.py:3772`, `3786`, `3791`, `3795`, `3820` — `import-agent`, `import-beliefs`, `import-json`, `import-hf`, `import-api`), and HF helpers (`reasons/hf.py:_parse_repo_id`). So this is a greenfield decision, not a refactor.

Second, **the surrounding machinery is line-oriented and already well-built.** The pinning subsystem consumes line ranges, not syntax trees:

- `reasons/check_quotes.py:345` reads `node.metadata["pinned_lines"]`; `:360` does `parse_line_range(pinned)`; `:378-394` reconstructs `pinned_lines` in the result.
- `reasons/api.py:992-999` shows the DB row shape: `source_type, source_ref, source_url, source_hash, pinned_sha, pinned_lines, label, added_at`. `add_source(...)` at `:1079` has `source_type: str = ""`.
- `tests/test_check_stale_pinned_lines.py` (imports at 8-16) exercises `pin_lines`, `pin_update`, `hash_lines`, `file_lines_changed_since`, `map_lines_through_hunks`, and the `lines_moved` reason with `old_lines`/`new_lines`/`matches`.
- `reasons_lib/import_beliefs.py`, `reasons_lib/check_stale.py`, `reasons_lib/import_agent.py` are 3-line re-export shims — each is effectively a single `from reasons.X import *` line.

The only real precedent for "extraction" in the repo is line-prefix parsing in `reasons/import_beliefs.py:86,115,249-250` (`"- Source type: "`), but that parses *markdown*, which has no AST. Python is the exception where an AST exists.

## The two approaches, concretely

**Line-oriented matching** — scan each line with a regex like `^\s*(import|from)\s+`:
- Trivial to implement, so shims in `reasons_lib/*.py` are trivially captured.
- Degrades gracefully on unparseable Python (a file mid-edit).
- **False positives**: `"import os"` inside a docstring or a `# import os` comment looks like an import.
- **Misses structure**: a parenthesized multi-line `from x import (\n a,\n b,\n)` is not a single line; alias lists, relative imports (`from . import x`, where the "module" is `.`), and `import a, b` need real parsing to normalize.
- Cannot distinguish top-level imports from conditional ones (`if TYPE_CHECKING:`, `try/except ImportError`), which matters if the extractor is meant to describe declared dependencies.

**AST approach** — walk `ast.parse` and collect `ast.Import`/`ast.ImportFrom` nodes:
- Each node carries `lineno`/`end_lineno`, which map **directly** onto the pinned-lines model — so AST is compatible with `check_stale`/`check_quotes`, not opposed to them.
- Correctly handles multi-line imports, aliases, relative levels, and ignores strings/comments.
- Fails completely when a file does not parse — the same failure mode `check_stale` would have to design around.

## Why AST wins for the parser layer

For a tool that *hashes pinned lines and detects `lines_moved`* (`tests/test_check_stale_pinned_lines.py:test_moved_after_insertion_above`), false positives are expensive: a docstring containing `"import os"` pinned as an import would produce spurious `content_changed` / `lines_moved` results and erode trust in the staleness engine. Line matching will also silently mis-handle aliased imports and relative imports — exactly the surface that a dependency-tracking extractor exists to describe. AST gives you `(level, module, name)` tuples directly, which is what you'd normalize a source into anyway.

Note one AST caveat: `import os; import sys` produces two nodes with identical `lineno`/`end_lineno`. The extractor must emit both rather than dedupe by line.

## Why line-oriented wins for the storage layer

Everything downstream of the parser already speaks line ranges: `pin_lines`, `hash_lines`, `parse_line_range`, `pinned_lines_hash`, and the `old_lines`/`new_lines` fields of the `lines_moved` result (`reasons/check_quotes.py:360,378`, `tests/test_check_stale_pinned_lines.py`). An extractor that returns raw import strings (e.g., `"os"`, `"reasons.api"`) would be a foreign body — the pinning/hashing/invalidation code would have to grow a parallel non-line-based path.

## The right framing: hybrid, not either/or

The design question is a false dichotomy in this codebase. The recommended shape:

1. **Parse with `ast`** to locate `Import`/`ImportFrom` nodes and capture `lineno`/`end_lineno`.
2. **Emit pinned line ranges** (via `parse_line_range`-compatible metadata) so the existing `pin_lines`/`hash_lines`/`check_stale`/`check_quotes` pipeline works unchanged.
3. **Store structured names** (`module`, `name`, `level`, `asname`) as optional per-range metadata for consumers that need them, without changing the invalidation contract.
4. **Fall back to line matching** only on `SyntaxError`, and flag those extractions so downstream callers know the result is approximate.

This satisfies the `reasons_lib/*.py` shims (each yields a single-line `from reasons.X import *` pinned range), respects `add_source(..., source_type=...)` at `reasons/api.py:1079` (the import lines become sources under a new `source_type`), and reuses `hash_lines` / `map_lines_through_hunks` for free.

## What's missing from the observations

- The body of `check_stale` and `hash_lines` in `reasons/check_stale.py` is not shown — only the shim at `reasons_lib/check_stale.py` and the tests. We can infer the contract from tests but not the error semantics for unparseable inputs.
- `reasons/api.py:add_source` (line 1079) signature is visible; its body and the accepted `SOURCE_TYPES` set (`api.py:370`) are not, so we can't confirm whether a new `source_type="import"` (or `"py-import"`) fits the enum.
- There is no existing schema for per-line metadata beyond `pinned_lines` and `pinned_lines_hash`, so whether the "structured names" payload has a home is unknown.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — The invalidation engine that would consume any extractor output; missing from the observations and central to the decision.
- [function] `reasons/api.py:add_source` — Defines the `source_type` contract a new import source must fit into.
- [file] `reasons/check_quotes.py` — Shows how pinned line ranges are consumed at verification time, and how `FOUND` / `FOUND ELSEWHERE` is decided.
- [file] `tests/test_check_stale_pinned_lines.py` — Documents the exact expectations for `lines_moved`, `content_changed`, and backfill behavior an extractor must plug into.
- [general] `source-type-taxonomy` — The set of `SOURCE_TYPES` values at `reasons/api.py:370` and how each maps to `source_ref` semantics.

## Beliefs

- `no-ast-import-parsing-exists` — The repository currently contains zero uses of `ast.Import`, `ast.ImportFrom`, or `import ast`; any import extractor is entirely new code.
- `import-extractor-symbols-are-false-positives` — The 21 hits for `extract.*import|import.*extract|parse.*import|import.*parse` are ordinary import statements, CLI subparser names, and HF helpers — not an existing extractor.
- `pinned-lines-is-the-storage-contract` — Downstream staleness and quote checking consume `pinned_lines` line ranges (`reasons/check_quotes.py:345,360,378`; `reasons/api.py:992-999`), so any extractor must emit line ranges to reuse that pipeline.
- `ast-spans-map-to-pinned-lines` — `ast.Import`/`ast.ImportFrom` nodes expose `lineno`/`end_lineno`, which can be translated directly into the `pinned_lines` format via `parse_line_range`.
- `import-beliefs-precedent-is-line-oriented` — The only existing extraction code, `reasons/import_beliefs.py:86,115,249-250`, parses markdown by line prefix, not via AST — a precedent that does not transfer to Python because Python has an AST.
