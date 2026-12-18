---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Verify edge cases against PG docs: empty tsquery from all-stopword `plainto_tsquery`, prefix `:*`, `websearch_to_tsquery` negation, and `phraseto_tsquery` `<N>` gaps.

## Summary

**None of the four edge cases you asked about are addressed — in code or in tests.** The only full-text-search path in the repo uses `plainto_tsquery('english', …)`, and the search tests exercise only happy-path queries. Everything else (`:*` prefix, negation, `<N>` gaps) is absent because the code never touches `to_tsquery`, `websearch_to_tsquery`, or `phraseto_tsquery`.

## Observation gap worth flagging first

The automated observations returned **zero matches** for `plainto_tsquery|…|tsquery|tsvector|@@` (`locate_full_text_search_implementation.total_count = 0`) and zero definitions for `search_sources` (`find_search_sources_symbol.count = 0`). Both are **wrong**:

- `reasons/pg.py` clearly contains `to_tsvector('english', text) @@ plainto_tsquery('english', %s)` inside `PgApi.search`.
- `tests/test_search_sources.py` imports `from reasons.ask import search_source_chunks`, so a real `search_sources`-adjacent symbol exists in `reasons/ask.py`.

So the two locate tools have a coverage/pattern bug. My analysis below is based on the **manual read** of `reasons/pg.py` and the test files, not on the locator output.

## Current implementation (what actually runs)

`reason`'s `PgApi.search` in `reasons/pg.py` (shown inside the first 800 lines of that 3,738-line file):

```python
if query.strip():
    cur.execute(
        "SELECT ... FROM rms_nodes WHERE domain_id = %s "
        "AND (to_tsvector('english', text) @@ plainto_tsquery('english', %s) "
        "     OR id ILIKE %s) "
        "ORDER BY ts_rank(to_tsvector('english', text), "
        "         plainto_tsquery('english', %s)) DESC "
        "LIMIT 20",
        (pid, query, f"%{query}%", query),
    )
else:
    cur.execute(
        "SELECT ... WHERE domain_id = %s AND id ILIKE %s LIMIT 20",
        (pid, f"%{query}%"),
    )
```

Key properties:

- **One query parser only:** `plainto_tsquery`. It AND-joins all lexemes and strips stopwords. It never interprets operator syntax.
- **Safety:** `plainto_tsquery` cannot raise on malformed input (its contract), so arbitrary user text is "safe" — but that safety comes at the cost of any query DSL.
- **ID fallback:** `OR id ILIKE '%…%'` is the rescue path for anything FTS can't express (including stopword-only queries).
- **Empty-string shortcut:** `query.strip() == ""` skips FTS entirely and does ID-only match. This is *different* from an all-stopword query — see below.

## Verification against PG docs, one edge case at a time

### 1. Empty `tsquery` from all-stopword `plainto_tsquery`

You don't hit the `else:` branch here, because `query.strip()` for `"the a an"` is truthy. So `plainto_tsquery('english', 'the a an')` runs and, per PG's text-search docs, produces an **empty `tsquery`** (`''::tsquery`). The `@@` operator against an empty tsquery returns **false for every row**, not true. So:

- `to_tsvector('english', text) @@ plainto_tsquery('english', 'the a an')` → false for all nodes.
- The only surviving matches come from `OR id ILIKE '%the a an%'`, which is almost certainly nothing.

**Net behavior:** the user gets "No results found." This is *acceptable* but for the wrong reason — it's coincidental, not by design. Note the contrast with `query.strip() == ""`, where the empty branch skips FTS entirely. So `""` and `"the a an"` end up in superficially similar territory (ID-only effectively) via different paths.

**Tests:** `tests/test_pg.py:TestSearch` has `test_search_no_results` using `"zzzznonexistent"` — a real (non-stopword) lexeme. It does **not** cover the all-stopword case. `tests/test_search_sources.py:test_stop_words_fallback_still_searches` also exists but hits **SQLite FTS5**, not Postgres, and only asserts `isinstance(results, list)` — it proves nothing about the PG `plainto_tsquery` path.

**Verdict:** undocumented, untested, but currently non-broken by luck.

### 2. Prefix `:*`

`plainto_tsquery` does **not** parse `:*`. If a user types `"run:*"`, tokenization strips `:` and `*` as non-lexeme characters; the resulting tsquery is just `'run'`. More importantly, even plain `"run"` only matches the stem `run` (which the English stemmer produces from `run`, `runs`, `running`), **not arbitrary prefixes** — `"runn"` won't match, and `"run:*"` isn't a prefix operator.

To get prefix behavior you must use `to_tsquery('english', 'run:*')`. There is **no `to_tsquery` usage anywhere** in the observed code.

**Tests:** none. `test_search_by_text` uses `"propagation"` — an exact stem match.

**Verdict:** prefix search is silently unavailable. A user typing `:*` gets an exact-lexeme search for the stemmed word before `:*`.

### 3. `websearch_to_tsquery` negation

The code uses `plainto_tsquery`, so `"auth -oauth"` becomes `plainto_tsquery('english', 'auth -oauth')`, which tokenizes to `'auth' & 'oauth'` (both terms required). That is the **opposite** of the user's intent, and it's a real semantic bug for anyone who's used to web-search syntax. To get correct behavior you must switch that branch to `websearch_to_tsquery('english', …)`, which produces `'auth' & !'oauth'`.

**Tests:** none requires negative-term handling. `tests/test_pg.py:TestSearch` has no `-`-style query.

**Verdict:** broken by omission. If users ever type `-term`, results will be *narrower* than expected, not *broader*.

### 4. `phraseto_tsquery` `<N>` gaps

`plainto_tsquery('english', 'quick <2> fox')` treats `<` and `>` as non-lexeme punctuation and `2` as a number lexeme, so the query becomes roughly `'quick' & '2' & 'fox'` — never a phrase/gap operator. Only `to_tsquery` (with `<N>`) or `phraseto_tsquery` (default `<->` = distance 1 phrase) can produce adjacency constraints.

**Tests:** none. `test_search_by_text` uses single-word queries.

**Verdict:** query phrases and gap expressions are not supported; literal `<N>` in user input will *worsen* precision by requiring the tokens `quick`, `2`, and `fox` to all be present.

## What's missing from the observations

To confirm real PG behavior (not just doc-parsed behavior), the following are **not** in the observed data:

- An integration test that sends `plainto_tsquery('english', 'the a an')` against a real DB and asserts the row count (should be 0 from `@@`, plus whatever ILIKE finds).
- Any `EXPLAIN` output for the FTS query.
- The `reasons/ask.py` file (imported by `tests/test_search_sources.py`) — the `search_source_chunks` function's SQL could indicate whether prefix/negation is intentionally supported elsewhere.
- Precise line numbers for `PgApi.search` (the read truncated at line 800 of 3,738; the method appears inside that window but I can only label it "within the first 800 lines").

If you need to *verify* the doc claims empirically, spawn a real PG and run:

```sql
SELECT plainto_tsquery('english', 'the a an');        -- ''::tsquery
SELECT plainto_tsquery('english', 'auth -oauth');     -- 'auth' & 'oauth'
SELECT websearch_to_tsquery('english', 'auth -oauth');-- 'auth' & !'oauth'
SELECT plainto_tsquery('english', 'quick <2> fox');   -- 'quick' & '2' & 'fox'
SELECT ''::tsquery @@ to_tsvector('english','a');     -- false
```

## Topics to Explore

- [function] `reasons/pg.py:PgApi.search` — Confirm the exact line range of the FTS block and whether the top of the method has any pre-processing that normalizes user input before `plainto_tsquery`
- [file] `reasons/ask.py` — `search_source_chunks` (imported in `tests/test_search_sources.py`) — determine whether the SQLite FTS5 path actually does prefix/negation differently, which might have inspired the question
- [file] `tests/test_pg.py` — Expand `TestSearch` with an all-stopword case, a `-term` negation case, and a `:*` case; also add an assertion that stops at the tsquery level, not just "No results"
- [general] `postgres-tsquery-parsers` — Compare `plainto_tsquery` vs `to_tsquery` vs `websearch_to_tsquery` vs `phraseto_tsquery` in the PG 16 docs to decide which parser matches the product's intent
- [general] `ilike-fallback-scope` — Reassess whether `OR id ILIKE '%…%'` is masking (and thereby tolerating) empty-tsquery behavior; measure how often it fires on real queries

## Beliefs

- `plainto-tsquery-only` — The entire PostgreSQL FTS path in `reasons/pg.py` uses exactly one parser, `plainto_tsquery`, and never calls `to_tsquery`, `websearch_to_tsquery`, or `phraseto_tsquery`.
- `empty-tsquery-matches-nothing` — `plainto_tsquery('english', '<all stopwords>')` yields an empty tsquery whose `@@` result is false for every row, so the ILIKE-on-id fallback is the only remaining matcher.
- `stopword-tests-cover-sqlite-not-pg` — `tests/test_search_sources.py:test_stop_words_fallback_still_searches` exercises SQLite FTS5 (`search_source_chunks`), not the PG `PgApi.search` path, so it provides no coverage for the all-stopword tsquery edge case.
- `negation-is-inverted-in-plainto` — A user-supplied `-term` under `plainto_tsquery` becomes a **required** term, i.e. `'term'`, not `!'term'`, which narrows results instead of excluding.
- `locate-tools-have-coverage-gaps` — `locate_full_text_search_implementation` and `find_search_sources_symbol` both returned zero matches/definitions despite FTS and `search_source_chunks` demonstrably existing, so their output cannot be used as ground truth.
