---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Understand how SQLite FTS5 interprets MATCH strings, especially since the code passes a query parameter directly into `MATCH ?`.

# How FTS5 Interprets the `MATCH` Right-Hand Side

## The short version

A bound parameter `?` only prevents **SQL injection**. It does **not** escape or neutralize anything on the right-hand side of `MATCH`: SQLite hands the bound text to FTS5's own query-language parser, which is a separate mini-language with its own operators, quoting, and error conditions. You can think of `MATCH ?` as accepting a *program* (an FTS5 query expression), not a *value*.

That means the two call sites in the observations must either (a) construct a safe FTS5 expression from user input, or (b) accept that user input can trigger FTS5 syntax errors or unintended behavior. The code does (a) in one place and we can only partially verify it in the other.

## FTS5 query language essentials

The text on the right of `MATCH` is parsed by FTS5:

- **Bare words** — one or more tokens separated by whitespace are implicitly `AND`ed (`foo bar` ≈ `foo AND bar`).
- **`"phrase"`** — double quotes make a phrase (adjacent tokens). A single quoted word is still a one-token phrase; effectively the same as a bare word but immune to operator interpretation.
- **`term*`** — prefix query (matches any token starting with `term`).
- **`AND`, `OR`, `NOT`** — boolean operators, uppercase only. `NOT` is binary in FTS5 (needs a left operand).
- **`( … )`** — grouping.
- **`column: …`** and **`{col1 col2}: …`** — column filters.
- **`NEAR(...)`** — proximity search.
- **`^`** — can appear in FTS5 in "initial token" queries.

Anything outside these rules (stray quotes, a binary `NOT` with no left side, an empty `NEAR()`, a trailing `AND`) raises `sqlite3.OperationalError: fts5: syntax error near ...`.

Critically, query tokens go through the **same tokenizer** as the indexed text, so `nodes_fts` with `porter unicode61 tokenchars '-_'` (`reasons/storage.py:71`, re-created in `save()` at line ~226) means:
- Query words are porter-stemmed (so a query for `retraction` stems to `retract` and matches `retractions` in text).
- `-` and `_` are treated as token characters rather than separators.

The `chunks_fts` table is different: in the tests it is created with no `tokenize=` clause (`tests/test_search_sources.py:23`, `tests/test_ask.py:365`), so it uses the default `unicode61` tokenizer **without** porter — meaning stems aren't matched there. Production `chunks_fts` may or may not follow the test schema; that isn't shown.

## Call site 1 — `reasons/ask.py:search_source_chunks`

At `reasons/ask.py:219`, `search_source_chunks` builds the FTS5 expression *before* binding it at `reasons/ask.py:242`:

```python
raw_words = re.findall(r'\w+', query)
words = [w for w in raw_words if w.lower() not in _STOP_WORDS and len(w) > 1]
if not words:
    words = [w for w in raw_words if len(w) > 1]
if not words:
    return []
fts_query = " OR ".join(f'"{w}"' for w in words)
...
cur.execute("""... WHERE chunks_fts MATCH ? ...""", (fts_query, top_k))
```

What this does to raw user input:

1. **`re.findall(r'\w+', query)` truncates the input to word characters.** Every FTS5 metacharacter — `"`, `(`, `)`, `:`, `*`, `^`, `-`, `+` — is stripped. So the user cannot inject `col:term`, `term*`, `NEAR(...)`, or unbalanced parentheses into the MATCH string. FTS5 will never see a syntax error caused by user punctuation, only by the punctuation the code itself inserts.
2. **Stop-word filtering** removes common English words (using `_STOP_WORDS` imported from `reasons.api`). If everything is filtered, it falls back to any `\w+` token with length > 1; if still empty it returns `[]` (this is what `tests/test_search_sources.py:test_empty_query` and `test_stop_words_fallback_still_searches` exercise).
3. **Quoting each word** — `f'"{w}"'` prevents FTS5 from interpreting a term that happens to be `AND`, `OR`, `NOT`, or `NEAR` as a boolean operator. This matters even though `\w+` already removes dangerous punctuation, because operators are *words*.
4. **Joining with `" OR "`** — uppercase `OR` is an FTS5 operator, so the final query is a disjunction: *any* of the extracted terms matching is a hit. This is recall-oriented (as opposed to `AND`-style all-terms matching). Note that the query is still subject to the table's tokenizer, so with porter stemming `"retraction"` matches `retractions` too.

Because of steps 1–3, `fts_query` is always a syntactically valid FTS5 expression, even for arbitrary user text. The `?` placeholder is then just how a *string* is handed to SQLite's prepared statement; FTS5 still parses it as query language.

One consequence worth flagging: hyphens and underscores are dropped by `\w+` (except `_`), so a query like `foo-bar` becomes `"foo" OR "bar" …` — which is fine for a `chars` table using default tokenization, but would not allow the caller to search a `foo-bar` token on a table built with `tokenchars '-_'`.

### Error handling

`search_source_chunks` can still raise `sqlite3.OperationalError` for reasons unrelated to query syntax — e.g., a missing/unreadable DB, or a DB whose `chunks_fts` isn't FTS5 (`tests/test_search_sources.py:test_bad_db_raises`). The higher-level wrapper `_search_source_chunks` (`reasons/ask.py:251`) catches both `sqlite3.OperationalError` and `sqlite3.DatabaseError` and returns `""`. So the answer flow degrades gracefully, but the public function itself is not "safe-by-default."

## Call site 2 — `reasons/api.py:_fts_query`

At `reasons/api.py:3241`:

```python
def _fts_query(conn, terms: list[str], limit: int = 200) -> list[str]:
    ...
    "SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?",
```

Here the input is already `terms: list[str]` rather than a raw string. The function body (lines 3245–3270) is not in the observations, so we can't confirm whether it quotes each term, joins with `AND` or `OR`, or performs progressive relaxation. What we *can* say from the surrounding docstrings:

- `_fts_search` at `reasons/api.py:3271` is described as "Search using FTS5 full-text index with porter stemming **and progressive relaxation**." That suggests it tries a strict query first (likely all terms `AND`ed), catches `sqlite3.OperationalError`/no-result cases, and loosens the query (e.g., `OR`, prefix `term*`, or dropping terms) — the classic "progressive relaxation" pattern.
- `search()` at `reasons/api.py:3087` documents "SQLite FTS5 for ranked **all-terms** matching by default" (line 3099) and "Falls back to substring matching if FTS5 table is not available" (line 3104). So `_fts_query` is meant to implement `AND` semantics, in contrast with `search_source_chunks`, which explicitly uses `OR`.
- `_or_search` (`reasons/api.py:3315`) and the CLI help (`reasons/cli.py:3709` — "Use pipes for OR: term1|term2") suggest the pipe-separated path is split upstream, and each term is fed to the FTS layer separately; the `|` itself never reaches FTS5.
- `search()` also supports `regex=True` (line 3119), in which case the query never reaches `MATCH` at all and `_regex_search` is used instead.

So the picture is: raw user input is tokenized/split at the Python layer, then a controlled FTS5 expression is built, then bound to `?`. The bound parameter never carries user punctuation into FTS5's parser.

## What `?` actually does (and doesn't do)

- **Does:** prevent SQL injection into the surrounding statement — user text can't add `; DROP TABLE …`, quote out of the string, or introduce new SQL.
- **Doesn't:** escape or disable FTS5 syntax. Any FTS5 metacharacter that ends up in the bound value is still interpreted by FTS5. If you `MATCH ?` with `"foo AND"` or `"("`, FTS5 raises a syntax error regardless of the fact that it was a parameter.

This is the exact reason the ask path tokenizes on `\w+` and wraps each word in double quotes: it converts arbitrary user text into a syntactically valid, unambiguous FTS5 expression.

## What's missing from the observations

- The body of `_fts_query` (`reasons/api.py:3241–3270`) isn't included, so we can't verify whether each `terms` element is quoted, whether `AND`/`OR` is used, or whether a syntax error can propagate.
- The production schema for `chunks_fts` isn't shown; only the test schema (`tests/test_search_sources.py:23`) which uses the default tokenizer (no porter). Whether production `chunks_fts` uses porter, `tokenchars '-_'`, etc., determines chat the phrase-matching behavior of `search_source_chunks` actually is.
- `_STOP_WORDS` in `reasons/api.py` is not shown; the ask path imports it and relies on its contents for the filtering step.
- The progressive-relaxation body of `_fts_search` (`reasons/api.py:3271`) isn't shown, so we can't tell exactly which relaxations are attempted or which exception classes are caught.

## Topics to Explore

- [function] `reasons/api.py:_fts_query` — Constructs the MATCH string for `nodes_fts`; need to confirm quoting, `AND` vs `OR`, and relaxation ordering.
- [function] `reasons/api.py:_fts_search` — Implements "progressive relaxation"; check what happens to syntax errors and empty results.
- [function] `reasons/api.py:_or_search` — Pipe-separated OR path; verify that the user-supplied `|` never reaches FTS5.
- [file] `reasons/api.py` — Read `search()`'s dispatcher (lines 3087–3120) to see how FTS, substring, OR, and regex paths are chosen.
- [general] `production-chunks-fts-schema` — Determine the real `chunks_fts` `tokenize=` clause used to build `rag_fts.db`; tests use default tokenizer, but production `nodes_fts` uses `porter unicode61 tokenchars '-_'`.

## Beliefs

- `match-parameter-is-fts5-query-language-not-literal-text` — The `?` binding prevents SQL injection but does not escape FTS5 syntax; the bound text is still parsed as an FTS5 query expression.
- `search-source-chunks-quotes-and-ors-terms` — `reasons/ask.py:search_source_chunks` extracts `\w+` tokens, filters stop words, wraps each word in quotes, and joins with uppercase `" OR "` before binding to `MATCH ?`.
- `ask-search-extracts-word-chars-only` — `re.findall(r'\w+', query)` in `reasons/ask.py:search_source_chunks` strips all non-word characters, so FTS5 metacharacters (`"`, `(`, `)`, `:`, `*`, `^`) from user input never reach the MATCH string.
- `search-source-chunks-allows-operational-error` — `search_source_chunks` can raise `sqlite3.OperationalError` (e.g., missing DB per `tests/test_search_sources.py:test_bad_db_raises`); `_search_source_chunks` (`reasons/ask.py:251`) catches it and returns an empty string.
- `nodes-fts-uses-porter-stemming` — `nodes_fts` is created with `tokenize="porter unicode61 tokenchars '-_'"` (`reasons/storage.py:71`, re-created at ~line 226), so indexed text and query terms are porter-stemmed and `-`/`_` are token characters.
- `api-search-uses-all-terms-matching` — `api.search` documents all-terms FTS5 matching with progressive relaxation (`reasons/api.py:3099`, `_fts_search` at line 3271), in contrast to `ask.search_source_chunks` which explicitly uses `OR` semantics.
