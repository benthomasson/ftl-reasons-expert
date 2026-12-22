---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Broaden the search to annotated constants, enum members, imported aliases, and tuple/list-based constants.

## Context: what this codebase is

The `reasons/` package is a belief-network / truth-maintenance tool. Beliefs cite **sources** (files like `architecture.md`); `reasons/check_stale.py` checks whether a source changed since a node was created, `reasons/check_quotes.py` checks that quotations in a belief's text actually appear in its source file, and `reasons/ask.py` (per its tests) provides full-text search over chunked source documents. The task title — "broaden the search to annotated constants, enum members, imported aliases, and tuple/list-based constants" — is about a **search for name definitions in Python code**, and each of the four categories maps cleanly onto Python `ast` node types.

## What the task means

"Broaden" presupposes an existing search that currently recognizes only the simplest binding form, `NAME = <literal>`. The four additions are:

| Category | Source form | AST node | In-repo example? |
|---|---|---|---|
| Annotated constants | `MIN_LEN: int = 12` | `AnnAssign` with `value is not None` | No — annotations in observed code are confined to function signatures |
| Enum members | `class Status(Enum): FOUND = 1` | `Assign`/`AnnAssign` in an Enum `ClassDef` body | No enums anywhere in the observed files |
| Imported aliases | `import x as y`, `from m import n as p` | `Import`/`ImportFrom`, binding `alias.asname` | Only plain imports; no `as`-aliases observed |
| Tuple/list constants | `STATUSES = (A, B, C)` | `Assign` whose value is `Tuple`/`List` | **Yes** — see below |

Two implementation subtleties: an `AnnAssign` with `value=None` (`x: int`) binds nothing and must be skipped; enum members can alias one another (`OK = FOUND`), which duplicates definitions unless deduplicated.

## What the observations establish

**The tuple/list case has a live example.** `reasons/check_quotes.py` (the read started at line 0, so excerpt lines are 0-based) contains exactly the pattern the task names:

```python
FOUND = "FOUND"                                 # line 43
FOUND_ELSEWHERE = "FOUND ELSEWHERE"             # line 44
MISSING = "MISSING"                             # line 45
UNRESOLVED = "UNRESOLVED"                       # line 46

STATUSES = (FOUND, FOUND_ELSEWHERE, MISSING, UNRESOLVED)  # line 48
DEFAULT_MIN_LENGTH = 12                         # line 50
_RANK = {FOUND: 0, FOUND_ELSEWHERE: 1, MISSING: 2}        # line 61
```

`STATUSES` (line 48) is the crux: its value is a tuple of **names**, not literals. A search that only indexes literal assignments reports `FOUND`…`UNRESOLVED` and `DEFAULT_MIN_LENGTH` but never `STATUSES`. (`_RANK` at line 61 is the dict-shaped cousin — its *keys* are names — the natural next case after tuples/lists.)

**The alias case is demonstrated by the observation process itself.** `find_search_sources_symbol` searched for the symbol `search_sources` and found **zero definitions** — yet the feature exists under other names: `search_source_chunks` in `reasons/ask.py` (imported at `tests/test_search_sources.py` line 7) and `cmd_search_sources` in `reasons/cli.py` (imported in each of the three CLI tests, ≈ lines 114/129/144). Neither identifier equals `search_sources`; an exact-name definition search cannot bridge that gap. Likewise, `reasons/check_quotes.py` line 40 (`from .check_stale import resolve_source_path`) binds a name used throughout the module but defined in `reasons/check_stale.py` (≈ line 131, where it resolves `'repo-name/path/to/file.md'` strings to filesystem paths). Following `ImportFrom` is exactly what the "imported aliases" item requires.

**There is no AST machinery to extend.** The greps for `import ast|AnnAssign|ast.parse|ast.walk` and for `constant|enum member|imported alias` both returned **zero matches**. Within the searched scope, no AST parsing exists, nothing mentions these categories, and three of the four target forms have no in-repo examples. This task is net-new code, not a modification of existing AST logic.

**A caveat on the negative results.** `locate_search_functions` reported zero matches for `def search|def scan|def extract|def find_` — yet the very excerpt we were shown contains `def extract_quotations(...)` at ≈ line 127 of `reasons/check_quotes.py`, and `search_source_chunks` exists in `reasons/ask.py`. Either the grep's matching is stricter than the pattern reads (word boundaries: `search` inside `search_source_chunks` is followed by `_`, defeating a `\b`-anchored match) or it was scoped to paths excluding these files. The observation doesn't say which — so every zero-match result is ambiguous between "absent" and "not searched."

## The main gap: which search is being broadened?

The only search the observations actually locate searches **prose, not code**. `tests/test_search_sources.py` shows `search_source_chunks(query, db, top_k=…)` querying a SQLite FTS5 virtual table (`CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)`, ≈ line 22) whose rows carry `text`, `cluster`, `filename`, `section` — chunked documents. Its contract is visible in the tests: returns a list of dicts keyed `text`/`filename`/`section`; `[]` for empty or unmatched queries; `top_k` limits results; a missing db path raises `sqlite3.OperationalError`; even a stop-word query (`"the a an"`) returns a list, hinting at a fallback path. Broadening *that* search to Python constructs would be a claim about **what gets indexed** (extracting constants/enums/aliases into the chunks database). But the task's vocabulary is unmistakably AST-shaped, pointing at a **symbol/definition search over source code** — a component the observations never located.

## What's missing

1. **The search implementation being broadened** — no observation identifies its module, current matching logic, or result schema.
2. **`reasons/ask.py` and `reasons/cli.py`** — only their exports are known via test imports; reading them settles which "search" is meant.
3. **The chunking/indexing pipeline** — whatever populates `chunks`/`chunks_fts` was never observed.
4. **Grep scopes** — which files each pattern ran against, so zero matches can be read as absence rather than blind spots.
5. **Fixtures** — no annotated constants, enums, or aliased imports exist in the observed code; `reasons/check_quotes.py:STATUSES` is the only in-repo test case.

## Topics to Explore

- [file] `reasons/ask.py` — Home of `search_source_chunks`; reading it settles whether the "search" to broaden is the FTS5 query path or a separate symbol search living alongside it.
- [function] `reasons/cli.py:cmd_search_sources` — The CLI wrapper formatting results as text or JSON; its args contract (`query`, `db`, `top_k`, `format`) is what any broadened search must keep working.
- [file] `reasons/check_quotes.py` — Living fixture for the tuple-constant case (`STATUSES`, line 48) and import-following (`resolve_source_path` from `.check_stale`, line 40); the natural first acceptance test.
- [general] `ast-definition-extraction` — Designing `ast.walk` handlers for `AnnAssign`-with-value, Enum `ClassDef` bodies, `Import`/`ImportFrom` with `asname`, and `Tuple`/`List`-valued `Assign` nodes, including bare-annotation and enum-alias edge cases.
- [repo] `chunks-indexing-pipeline` — Whatever builds the `chunks`/`chunks_fts` tables; if constants, enums, and aliases must become FTS-searchable, extraction happens here, not in the query.

## Beliefs

- `statuses-is-tuple-of-constant-names` — `reasons/check_quotes.py` line 48 binds `STATUSES` to a tuple of the names `FOUND`, `FOUND_ELSEWHERE`, `MISSING`, `UNRESOLVED` (each a string literal bound at lines 43–46), so a literal-only constant finder cannot index it.
- `search-source-chunks-queries-fts5` — `search_source_chunks` in `reasons/ask.py` runs FTS5 queries over a `chunks_fts` virtual table content-linked to `chunks` (columns `text`, `cluster`, `filename`, `section`) and returns a list of dicts keyed `text`, `filename`, `section`.
- `missing-db-causes-operational-error` — Per `tests/test_search_sources.py`, calling `search_source_chunks` with a nonexistent database path raises `sqlite3.OperationalError`, while an empty or unmatched query returns `[]`.
- `searched-scope-lacks-ast-machinery` — No file in the searched scope imports `ast` or references `AnnAssign`, `ast.parse`, or `ast.walk`, so handling the four new definition forms requires introducing AST parsing rather than extending it.
- `exact-symbol-search-misses-cli-alias` — A definition search for the symbol `search_sources` returns zero results even though the feature exists as `cmd_search_sources` (`reasons/cli.py`) and `search_source_chunks` (`reasons/ask.py`), demonstrating the alias/name-variant blind spot the task targets.
