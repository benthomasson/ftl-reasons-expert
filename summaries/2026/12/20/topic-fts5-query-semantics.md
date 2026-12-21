---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Learn how SQLite FTS5 combines bare terms versus quoted terms and `OR` expressions, to interpret `search_source_chunks` and `api.search`.

# How FTS5 combines terms — reading `search_source_chunks` and `api.search`

Everything in this question is decided by one string: whatever gets bound to the `MATCH ?` parameter. Both functions are, at bottom, parameterized FTS5 expression runners — `reasons/ask.py:242` (`WHERE chunks_fts MATCH ?`) and `reasons/api.py:3595` (`SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?`). The observations show us the MATCH sites, the schemas/tokenizers, and a solid behavioral test contract — but **not** the query-construction code itself (`ask.py` lines 220–250, `api.py` lines ~3236–3600). So here's the FTS5 grammar you need, what the observations prove, and what they can't.

## 1. `MATCH ?` binds an FTS5 *expression*, not a search string

FTS5 parses the bound value with its own grammar (separate from the tokenizer). The three combination behaviors:

| Bound string | FTS5 interpretation | Row matches when |
|---|---|---|
| `red hat summit` | `red AND hat AND summit` (implicit AND) | all three tokens occur — any order, any indexed column |
| `"red hat summit"` | one **phrase** | the three tokens occur consecutively, in order |
| `red OR hat OR summit` | explicit **union** | any one token occurs |

Gotchas that matter for this codebase:

- **Precedence:** NOT > AND > OR, and *juxtaposition equals AND*. So `a OR b c` parses as `a OR (b AND c)`. If you want union semantics, you must emit `OR` explicitly — FTS5 never defaults to it.
- **Operators must be uppercase.** Lowercase `or`/`and`/`not` are searched as literal tokens. (Amusingly, the fixture text "…JSON or Markdown" in `tests/test_search_sources.py:50` contains the token `or`.)
- **Quoting per-token is the escape hatch.** `"and"` is a literal term, not an operator. Since `MATCH ?` is a bound parameter there's no *SQL* injection — but there *is* FTS-expression injection: raw user text containing quotes, `*`, `NEAR`, or `OR` changes meaning unless each token is quoted.
- **The parser rejects prose.** Bareword characters are ASCII letters/digits/underscore plus non-ASCII. An unquoted `?`, `.`, or stray quote raises `fts5: syntax error near "…"`. An **empty** MATCH string is also a syntax error. Both facts force defensive code.
- **The tokenizer applies to query terms too.** Terms in the MATCH expression go through the table's tokenizer, so they match what it produces: `unicode61` case-folds (no stemming, and *no stop-word list* — `the` is a searchable token); `porter` additionally stems.

## 2. The two FTS surfaces in this repo

| | `search_source_chunks` | `api.search` |
|---|---|---|
| Definition | `reasons/ask.py:219` | `reasons/api.py:3236` |
| MATCH site | `ask.py:242` | `api.py:3595` |
| Index | `chunks_fts` = `fts5(text, content=chunks, content_rowid=id)` — **external content**, only `text` indexed (test fixtures, e.g. `tests/test_search_sources.py:23`) | `nodes_fts` = `fts5(id, text, tokenize='porter unicode61')` (`reasons/storage.py:22, 78`) |
| Tokenizer | default unicode61 (case-fold only, per fixtures) | porter + unicode61 (stemmed) |
| Ranking | unobserved (only the MATCH line is visible) | `ORDER BY rank` — FTS5's bm25 column, negative scores, ascending = best first — with a bound `LIMIT ?` |
| Query input | **prose**: user questions (`ask.py:324, 443, 469`), CLI query (`cli.py:1531`), or a belief's text (`api.py:4588`, `top_k=3`) | a user query string |

Two asymmetries worth internalizing: `nodes_fts` indexes **both** `id` and `text`, so a bare term matches either column (that's plausibly how "search by text or ID" per `CLAUDE.md` works); and `nodes_fts` stems while the fixture `chunks_fts` doesn't — so `retraction` matches `retractions` in node search but not in chunk search. Also note `repair.py:41` (`MATCH_PROMPT`) is a false positive from the pattern search — an LLM prompt, not FTS.

## 3. `search_source_chunks`: what the tests prove

Because queries are prose ("What is the Summit about?", whole belief sentences), the function must sanitize before `ask.py:242`. The test contract pins down:

- **Empty query → `[]`** (`tests/test_search_sources.py:84`). Raw `MATCH ''` raises, so there's an early guard between `ask.py:219` and `242`.
- **Missing DB → `sqlite3.OperationalError`** (`tests/test_search_sources.py:92`). `sqlite3.connect()` happily creates an empty file; the error comes from the missing `chunks_fts` table at the MATCH — so no blanket try/except, and no schema check.
- **Not a whole-query phrase.** `"exported JSON"` returns the chunk "…exported as JSON or Markdown" (`tests/test_search_sources.py:99`). The tokens aren't adjacent, so the function does **not** quote the entire query as one phrase. Consistent with bare AND, per-token quoting, or OR.
- **The `top_k` test is the interesting one.** Query `"network belief retraction"` against the three fixture rows (`tests/test_search_sources.py:79`): no row contains all three tokens, so implicit-AND yields **zero rows** and `LIMIT` never engages. OR yields two rows (row 1 via `retraction`, row 3 via `network`/`belief`), making `top_k=1` meaningful. The assertion `<= 1` passes either way — but the test's name and intent only make sense under OR semantics, or an AND-then-fallback strategy. **Inference, not proof.**
- **A stop-word fallback exists by name.** `test_stop_words_fallback_still_searches` ("the a an", line 89) plus the prose tests in `tests/test_ask.py:646, 659, 663` ("a b c", "What is the Summit about?", "What is the") suggest: tokenize → strip punctuation → drop stop words → if nothing remains (or nothing matches), fall back. Under plain AND, "the a an" matches nothing; under OR it hits row 3 via `the`. The assertions are weak (`isinstance(list)`), so the fallback's exact shape is unconfirmed.
- **Metadata requires a join.** Results carry `text`, `filename`, `section`, `cluster` (line 67), but `chunks_fts` indexes only `text` as external content — so the SQL joins `chunks` on `rowid = id`.

The `tests/test_ask.py:628–637` trio ("Red Hat Summit", "Summit Boston", "OpenShift Kubernetes") looks designed to discriminate phrase vs. bag-of-words matching, but the fixture content (line ~620) and assertions aren't in the observations.

## 4. `api.search`: what's known

The signature (`api.py:3236`) includes `visible_to`, so FTS hits are presumably post-filtered via `_is_visible` (`api.py:33`). The retrieval primitive at `3595` returns **IDs only**, bm25-ranked — which pairs naturally with explicit `OR`: recall-oriented union, relevance-ordered. Porter stemming means inflectional variants match. The Postgres twin (`reasons/pg.py:736`, with `include_out`) must emulate whatever expression-building `api.py` does — comparing the two reveals which semantics are FTS5-specific.

## 5. What's missing

1. **`ask.py` lines 220–250** — the tokenization, stop-word list, quoting, and AND/OR join. This is *the* code that answers the title question for chunk search.
2. **`api.py` ~3236–3300 and ~3560–3600** — how `query` becomes the expression bound at `3595`, and whether exact-ID lookup is separate from text match.
3. **Production schema for the sources DB** — the `fts5` pattern search hits only `storage.py` and tests; nothing in this repo creates `chunks`/`chunks_fts`. The test fixtures define the de facto contract; the real DB is built elsewhere, and `sources_db` arrives as a path (e.g. `api.py:4588`).
4. **`tests/test_ask.py` fixture content and assertions** (~lines 615–665) — needed to confirm what the natural-language tests actually prove.

**When you open `ask.py:219`, look for:** an empty/whitespace guard; a tokenizing regex (something like `re.findall(r"\w+", query.lower())`); a stop-word set and its fallback trigger; per-token quoting (`f'"{t}"'`); the join (`" ".join` = AND vs `" OR ".join` = OR); possible `*` suffixes for prefix matching; and the final `execute(..., (expr, top_k))` feeding `MATCH ?` at line 242.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Read lines 219–250: the tokenization, stop-word fallback, quoting, and AND/OR join that directly answer the bare-vs-quoted-vs-OR question.
- [function] `reasons/api.py:search` — Body starting at 3236; find how `query` is transformed before the `nodes_fts MATCH ?` at line 3595, and how text search vs. exact ID lookup combine.
- [file] `tests/test_ask.py` — Fixtures (lines 365, 620, 732, 785) and assertions at 628–663 encode the natural-language contract: prose sanitization, stop-word fallback, and phrase vs. bag-of-words behavior.
- [general] `fts5-query-grammar` — SQLite's FTS5 full-text query syntax docs (phrases, implicit AND, OR/NOT precedence, prefix `*`, NEAR, column filters, bareword charset) — the grammar these functions compile user input into.
- [function] `reasons/pg.py:search` — The Postgres reimplementation (line 736); contrasting it with `api.search` reveals which retrieval semantics are FTS5-specific and which are the API's own contract.

## Beliefs

- `nodes-fts-uses-porter-unicode61` — `api.search`'s index is created with `tokenize='porter unicode61'` (`reasons/storage.py:22, 78`), so query terms match stemmed, case-folded variants of node text.
- `chunks-fts-is-external-content-indexing-text-only` — `chunks_fts` is declared `fts5(text, content=chunks, content_rowid=id)` (`tests/test_search_sources.py:23`), so `search_source_chunks` must join `chunks` on rowid to return `filename`/`section`/`cluster`.
- `search-source-chunks-returns-empty-list-for-empty-query` — `search_source_chunks("", db)` returns `[]` (`tests/test_search_sources.py:84`), implying a guard before the `MATCH` at `reasons/ask.py:242` because FTS5 raises a syntax error on an empty MATCH string.
- `api-search-orders-matches-by-bm25-rank` — `reasons/api.py:3595` executes `SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?`, returning relevance-ordered node IDs (ascending bm25, most negative first) with a parameterized limit.
- `search-source-chunks-does-not-treat-query-as-phrase` — querying `"exported JSON"` returns the chunk "…exported as JSON or Markdown" (`tests/test_search_sources.py:99`), proving multi-word queries are combined as individual terms rather than one contiguous quoted phrase.
