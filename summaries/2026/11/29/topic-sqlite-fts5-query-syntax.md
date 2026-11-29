---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Learn how quoted phrases, implicit AND, and operators like `NEAR` / `OR` / `*` interact — critical for reasoning about whether quoting individual terms fully sanitizes the input.

## Short answer

Quoting individual terms is **not a universal sanitizer**. It only helps if the surrounding query language and escaping rules make it safe. In this codebase, the two observed search paths are safe for different reasons:

- SQLite FTS5 path: `reasons/ask.py:search_source_chunks` tokenizes input with `re.findall(r'\w+', query)`, then joins double-quoted single tokens with explicit `OR`. The real sanitizer is the `\w+` tokenization plus explicit quoting, not quoting alone.
- PostgreSQL path: `reasons/pg.py` lines 740, 746, and 749 use `plainto_tsquery('english', %s)`. That parser does **not** interpret `OR`, `NEAR`, `*`, or quoted phrases as query operators. The real sanitizer is `plainto_tsquery`, not manual quoting.
- There is no observed `NEAR` usage: `find_near_operator_usage` returned `total_count: 0`.

## What the code actually builds

### SQLite FTS5 path

In `reasons/ask.py`, `search_source_chunks` builds an FTS5 query like this:

```python
raw_words = re.findall(r'\w+', query)
words = [w for w in raw_words if w.lower() not in _STOP_WORDS and len(w) > 1]
if not words:
    words = [w for w in raw_words if len(w) > 1]
if not words:
    return []
fts_query = " OR ".join(f'"{w}"' for w in words)
```

Then it executes:

```sql
WHERE chunks_fts MATCH ?
```

with `fts_query` bound as a SQL parameter.

This means:

- Input is reduced to word characters via `\w+`.
- FTS5 operators such as `NEAR`, `OR`, `*`, quotes, parentheses, and punctuation are not passed through from raw input.
- Each surviving token is wrapped in double quotes, making it a one-token FTS5 phrase.
- Terms are joined with explicit `OR`, so the query is a broad disjunction, not an implicit AND.
- SQL parameter binding prevents SQL injection, but it does **not** by itself prevent FTS5 query-language injection. The `\w+` extraction and quoting are what constrain the FTS5 grammar here.

So for this specific FTS5 path, quoting individual terms is safe because the terms have already been reduced to `\w+` tokens. Quoting alone would not be enough if raw input containing `"` were wrapped without proper FTS5 escaping.

### PostgreSQL path

`reasons/pg.py` lines 740, 746, and 749 show:

```python
# plainto_tsquery handles arbitrary user input safely
...
"AND (to_tsvector('english', text) @@ plainto_tsquery('english', %s) "
...
"         plainto_tsquery('english', %s)) DESC "
```

This path does not construct a `to_tsquery` expression. It passes user input to `plainto_tsquery`, which treats the input as plain text:

- Quotes are punctuation, not phrase delimiters.
- `OR` is not a tsquery operator; in English config it is likely treated as a stop word and removed.
- `NEAR` is not a PostgreSQL tsquery operator. PostgreSQL phrase/proximity syntax would use `<->` in `to_tsquery`, but this code does not use `to_tsquery`.
- `*` is not a prefix operator under `plainto_tsquery`; it is punctuation.
- Remaining lexemes are combined with AND semantics by `plainto_tsquery`.

So this path is safe from tsquery operator injection because it deliberately avoids an operator-aware parser. Again, quoting individual terms is not the mechanism.

## How the operators interact

| Construct | SQLite FTS5 | PostgreSQL `plainto_tsquery` | Observed code behavior |
|---|---|---|---|
| Quoted phrase `"foo bar"` | Phrase search | Quotes/punctuation ignored; becomes `foo & bar`, not a phrase | FTS5 path quotes single `\w+` tokens only; PostgreSQL path uses `plainto_tsquery`, so no real phrase semantics |
| Implicit AND | Space-separated terms require all terms | Lexemes are combined with `&` | FTS5 path explicitly uses `OR`; PostgreSQL path effectively ANDs lexemes |
| `OR` | Boolean OR operator | Not an operator; often stop-worded in English | FTS5 path inserts its own `OR` between sanitized terms |
| `NEAR` | FTS5 proximity operator | Not supported by `plainto_tsquery` | No observed `NEAR` usage |
| `*` | FTS5 prefix operator when outside quotes | Punctuation; no prefix behavior | `\w+` removes `*` in FTS path; `plainto_tsquery` ignores it |

The key security lesson: **quoting individual terms fully sanitizes only when the parser treats the quoted content as literal and when the quoting/escaping is correct for that parser.** Here, the FTS5 path is safe because `\w+` removes grammar characters and each token is quoted. The PostgreSQL path is safe because `plainto_tsquery` does not honor the dangerous grammar in the first place.

## Related escaping matches are not search sanitization

The `find_quote_sanitize_escaping_logic` results include:

- `reasons/propose_update.py:256-257` — escapes `"` for a generated CLI command string.
- `reasons/build_wiki.py:238` — uses `re.escape` for a regex boundary.
- Metadata tests in `tests/test_metadata.py` and `tests/test_metadata_extended.py` — frontmatter quoting behavior.

These are not evidence that the search paths quote or sanitize FTS/PostgreSQL query input. The search sanitization is inline in `search_source_chunks` and in the choice of `plainto_tsquery`.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Inspect the exact FTS5 query construction, stop-word fallback, and whether operator-character tests exist.
- [file] `reasons/pg.py` — Review the full-text search logic around lines 740–749 to confirm all PostgreSQL search paths use `plainto_tsquery` and not `to_tsquery`.
- [file] `tests/test_search_sources.py` — Current tests cover basic search, stop-word fallback, top-k, and empty queries, but not `OR`, `NEAR`, `*`, quotes, or malformed FTS syntax.
- [general] `sqlite-fts5-query-syntax` — Understand FTS5 phrase, prefix, implicit AND, `OR`, and `NEAR` grammar and how double-quote escaping works.
- [general] `postgres-plainto-vs-to-tsquery` — Compare `plainto_tsquery`, `phraseto_tsquery`, `websearch_to_tsquery`, and `to_tsquery` operator behavior.

## Beliefs

- `ask-search-source-chunks-builds-explicit-or-fts5-query` — `search_source_chunks` extracts `\w+` tokens and joins double-quoted single terms with explicit `OR` for SQLite FTS5.
- `ask-search-source-chunks-sanitizes-fts5-operators-via-tokenization` — FTS5 operator characters such as `*`, quotes, punctuation, and `NEAR` are removed by `re.findall(r'\w+', query)` before the quoted term is built.
- `pg-full-text-search-uses-plainto-tsquery` — `reasons/pg.py` lines 746 and 749 pass user input to `plainto_tsquery('english', %s)`, which avoids operator-aware tsquery parsing.
- `near-operator-is-not-used` — The observed codebase has zero `NEAR` matches, so proximity syntax is not part of the observed search paths.
- `sql-parameter-binding-does-not-prevent-query-language-injection` — Both search paths bind SQL parameters, but FTS5/tsquery safety comes from tokenization or `plainto_tsquery`, not parameter binding alone.
