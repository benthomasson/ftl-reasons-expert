---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Compare `plainto_tsquery`, `phraseto_tsquery`, `websearch_to_tsquery`, and `to_tsquery` operator behavior.

# Comparing `plainto_tsquery`, `phraseto_tsquery`, `websearch_to_tsquery`, and `to_tsquery`

## What this codebase actually uses

The only observed usage of any `*to_tsquery` function is **`plainto_tsquery`**, in `reasons/pg.py` around lines 740–749 (inside a larger, not-fully-shown `search()` method — only 400 of 3736 lines were returned). The surrounding code builds an SQL predicate of the form:

```sql
AND (to_tsvector('english', text) @@ plainto_tsquery('english', %s)
     ... )
ORDER BY ... plainto_tsquery('english', %s) ... DESC
```

Line 740 carries the explicit rationale comment: `# plainto_tsquery handles arbitrary user input safely`.

The supporting index is declared in the `INDEXES` constant:

```sql
CREATE INDEX IF NOT EXISTS idx_rms_nodes_fts
  ON rms_nodes USING gin(to_tsvector('english', text));
```

So the design is: a GIN index over `to_tsvector('english', text)`, matched against a `tsquery` derived from user input via `plainto_tsquery('english', …)`.

> **Caveat:** the observations do **not** contain any direct call to `phraseto_tsquery`, `websearch_to_tsquery`, or `to_tsquery` in this project, and `search_tests_for_search_queries` returned 0 matches. The comparison below is therefore the general PostgreSQL semantics of these four functions, framed against how the project's single implementation (`plainto_tsquery`) fits in. Anything project-specific about the other three would need more code.

## Semantics of the four functions

All four return a `tsquery` value that is then matched with the `@@` operator against a `tsvector`. The difference is **how they build the query tree from an input string**, and **what input grammar they accept**.

| Function | Input grammar | How tokens are combined | Raises on bad input? |
|---|---|---|---|
| `to_tsquery` | **Operator DSL** (`&`, `\|`, `!`, `<->`, `<N>`, `:*`, parentheses) | Whatever the operators say | **Yes** — invalid syntax (spaces, unmatched parens, bare stop words) errors |
| `plainto_tsquery` | Plain text | ANDs every lexeme (`a & b & c`) | No |
| `phraseto_tsquery` | Plain text | Ordered phrase with `<->` gaps; keeps stop-word positions | No |
| `websearch_to_tsquery` | Search-engine style (`"quoted phrase"`, `or`, `-negate`) | Uses operators it recognizes, ANDs the rest | No |

### `to_tsquery`

The lowest-level of the four. It requires the caller (or programmer) to produce a **valid `tsquery` literal**. For example `to_tsquery('english', 'cat & dog')` is fine, but `to_tsquery('english', 'cat dog')` raises `syntax error in tsquery`. Each lexeme must already be a lexeme *after* the configured parser processes it — stop words and punctuation are not tolerated as literals. Because a CLI user can pass `"tool-use"`, `"foo OR bar"`, or a bare `"the"`, this is **not safe for arbitrary user input**, which is precisely why `reasons/pg.py` does not use it.

### `plainto_tsquery`

Takes free text, runs it through the text-search parser + dictionary (here `'english'`), and **ANDs** the resulting lexemes. Stop words are dropped. `plainto_tsquery('english', 'propagation uses BFS')` becomes `'propag' & 'bfs'`. It never raises on input. This is the safe default — and it is the one `reasons/pg.py` uses at lines 746 and 749 for both the `@@` predicate and the ranking expression.

One important behavior: if *all* tokens are stop words (e.g., `"the a an"`), the result is the **empty `tsquery`**, which matches **zero** rows. `tests/test_pg.py::TestSearch::test_search_no_results` and the README statement (`Search nodes by text or ID (case-insensitive)`, `README.md:180`) imply this is acceptable behavior here, but no test asserts it.

### `phraseto_tsquery`

Also takes free text, but instead of `&` it uses the **phrase operator `<->`** between adjacent tokens, so words must appear in order with the exact spacing implied by the source text. Stop words are preserved as positional gaps (`<N>`), so `"the cat sat"` still enforces adjacency of `cat` and `sat`. It never raises on input. This is what you'd reach for if `reasons search` needed to support `"exact phrase"` matching — but the codebase does not (line 740 explicitly opts for the "safe arbitrary input" behavior of `plainto_tsquery`).

### `websearch_to_tsquery`

Accepts a **websearch-style** free-text syntax: `"..."` for phrases, `or`/`OR` for disjunction, a leading `-` for negation, plus free terms that get `&`-ed together. Crucially, it **never raises** on malformed input — it degrades to plain-text lexing. It was introduced in PostgreSQL 11 as the "safe for user-facing search boxes" counterpart to `to_tsquery`. It would be a drop-in upgrade over `plainto_tsquery` if you wanted to expose `-negation` and OR in the CLI while still being injection-safe and error-free.

## Practical implications for this repo

1. **The matching vector and the query must use the same configuration (`'english'`).** `idx_rms_nodes_fts` is defined over `to_tsvector('english', text)`. Line 746's `plainto_tsquery('english', %s)` matches, so the index can be used. If a future change used `'simple'` or `'english_stem'`, the index would not be used and queries would silently full-scan.
2. **`plainto_tsquery` is conservative.** It ANDs everything, so `search("propagation bfs")` becomes `propag & bfs` and narrows. That explains `test_search_by_text` only asserting either the term appears in the returned text or the ID appears (`tests/test_pg.py`, `TestSearch`).
3. **The alternative functions are not exercised anywhere observable.** No test in `tests/test_pg.py::TestSearch`, and no line in `tests/test_search_sources.py` (which is a *SQLite FTS5* path via `search_source_chunks`, not Postgres `tsquery`), verifies phrase, negation, OR, prefix (`:*`), or ranking semantics.
4. **The comment at `reasons/pg.py:740`** is the only documented rationale, and it is exactly the argument for `plainto_tsquery` / `websearch_to_tsquery` over `to_tsquery`.

## What is missing / needs verification

- The full body of the `search()` method in `reasons/pg.py` surrounding lines 740–749 (we only saw lines 1–400 of 3736). The exact `WHERE`/`ORDER BY`/ranking function (`ts_rank` vs `ts_rank_cd`) and whether the second `plainto_tsquery('english', %s)` at line 749 is evaluated twice are not visible.
- Any tests that observe **ranking order** or match behavior across the four function variants. None observed.
- Whether the CLI ever routes through `websearch_to_tsquery` in a code path outside the returned slice.

## Topics to Explore

- [function] `reasons/pg.py:search` — The full method containing lines 740–749; confirm ranking, whether `plainto_tsquery` is evaluated twice, and whether any branch ever reaches a different `*to_tsquery` function.
- [file] `reasons/pg.py` — Look at the `INDEXES`/`SCHEMA` constants and any other `to_tsvector` usage to ensure the query config (`'english'`) stays in sync with `idx_rms_nodes_fts`.
- [file] `tests/test_pg.py` — `TestSearch` currently only asserts substring/ID presence; extending it would reveal whether stop-word-only queries, phrases, or rankings are expected to matter.
- [general] `postgres-tsquery-semantics` — Verify edge cases against PG docs: empty tsquery from all-stopword `plainto_tsquery`, prefix `:*`, `websearch_to_tsquery` negation, and `phraseto_tsquery` `<N>` gaps.
- [general] `search-source-chunks-path` — Distinguish the SQLite FTS5 source-chunk search (`tests/test_search_sources.py`, `search_source_chunks` in `reasons/ask.py`) from the Postgres `tsquery` search; they share the word "search" but share no operators.

## Beliefs

- `search-uses-plainto-tsquery` — `reasons/pg.py:746` builds the full-text predicate with `plainto_tsquery('english', %s)`, and `reasons/pg.py:749` reuses it for ordering.
- `plainto-tsquery-ands-tokens` — `plainto_tsquery` joins lexemes with `&`, so multi-word queries narrow rather than broaden; this is consistent with `TestSearch` only asserting substring/ID presence.
- `index-config-must-match-query-config` — `idx_rms_nodes_fts` indexes `to_tsvector('english', text)`; queries must keep `'english'` in both `to_tsvector` and `plainto_tsquery` for the GIN index to be used.
- `to-tsquery-rejected-for-user-input` — The comment at `reasons/pg.py:740` documents the deliberate choice of `plainto_tsquery` over `to_tsquery` because the former tolerates arbitrary user input without syntax errors.
- `other-tsquery-variants-unused-and-untested` — No observed line or test in the observed files calls `phraseto_tsquery`, `websearch_to_tsquery`, or `to_tsquery`, and no test asserts phrase/negation/OR/ranking semantics.
