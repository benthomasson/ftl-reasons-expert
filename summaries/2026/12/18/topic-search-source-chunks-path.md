---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Distinguish the SQLite FTS5 source-chunk search (`tests/test_search_sources.py`, `search_source_chunks` in `reasons/ask.py`) from the Postgres `tsquery` search; they share the word "search" but share no operators.

# Distinguishing two "search" implementations

Both code paths rank text, both are called from a "search" command, and both return a list of results ordered by relevance. Beyond that, they share nothing: different engines, different storage, different query languages, different operators, different ranking algorithms. The overlap of the word "search" is a naming coincidence.

## Side-by-side

| Dimension | SQLite FTS5 (`reasons/ask.py` / `tests/test_search_sources.py`) | Postgres tsquery (`reasons/pg.py`) |
|---|---|---|
| Driver | `sqlite3` (Python stdlib) — `ask.py:5` | `psycopg` v3 — `pg.py:12-13` |
| Storage | FTS5 virtual table `chunks_fts` over a sibling `chunks` table (`test_search_sources.py:25`) | Plain column `rms_nodes.text` + GIN index on `to_tsvector('english', text)` (`pg.py:84`) |
| Match operator | `MATCH` (`ask.py:242`) | `@@` (`pg.py:746`) |
| Query parser | Manual: regex split → stop-word filter → `" OR "` join (`ask.py:225-232`) | Server-side `plainto_tsquery('english', %s)` (`pg.py:746`) |
| Ranking | `chunks_fts.rank` hidden column (BM25-derived) | `ts_rank(to_tsvector(...), plainto_tsquery(...))` (`pg.py:748-749`) |
| Text config | FTS5 tokenizer baked into the table (default `unicode61` in test; `porter unicode61` in `storage.py:78`) | `'english'` (stemming + stop words handled by Postgres) |
| Default boolean | OR between terms (`ask.py:232`) | AND between terms (default of `plainto_tsquery`) |
| Error type | `sqlite3.OperationalError` / `sqlite3.DatabaseError` (`test_search_sources.py:117`) | psycopg errors |
| Domain | Source document chunks (RAG) | Belief network nodes |

## The SQLite FTS5 source-chunk path

`search_source_chunks` (`reasons/ask.py:219`) is a small self-contained function:

1. **Pre-tokenize client-side**. `re.findall(r'\w+', query)` (`ask.py:225`) splits the user string, drops `api._STOP_WORDS` and one-character words (`ask.py:226`), and if the filter eliminates everything falls back to the raw tokens (`ask.py:227-228`). An all-empty result returns `[]` early (`ask.py:229-230`).
2. **Build an FTS5 query string**. `fts_query = " OR ".join(f'"{w}"' for w in words)` (`ask.py:232`). Double-quoting makes each term a phrase literal so FTS5 syntax characters in user input cannot become operators — a client-side injection guard analogous to (but not the same as) `plainto_tsquery`'s safety.
3. **Match against `chunks_fts`**. `WHERE chunks_fts MATCH ?` (`ask.py:242`), with `JOIN chunks c ON c.id = chunks_fts.rowid` so the FTS5 rowid lookup pulls the `filename`, `section`, `cluster` metadata from the content table.
4. **Rank**. `ORDER BY chunks_fts.rank` (`ask.py:243`) — `rank` is a special hidden FTS5 column that holds the current query's BM25-style score.
5. **Return dicts**. `sqlite3.Row` is converted to `dict` (`ask.py:248`).

The tests in `tests/test_search_sources.py` exercise these exact quirks: `test_stop_words_fallback_still_searches` (`test_search_sources.py:88-90`) relies on the fallback in step 1; `test_bad_db_raises` (`test_search_sources.py:116-118`) pins the `sqlite3.OperationalError` behavior because `search_source_chunks` does **not** catch errors. The catching is done at the wrapper `_search_source_chunks` (`ask.py:251-262`), which converts a raise into `""` and formats hits as markdown for concatenation into LLM prompts (`ask.py:257-262`).

The FTS5 table in the test is created with `content=chunks, content_rowid=id` (`test_search_sources.py:25`) — an FTS5 *external-content* table. That is: the index is separate, but the text of each row is served from `chunks` at query time.

## The Postgres tsquery path

`PgApi` in `reasons/pg.py` (starting at line ~108) never builds a query string. It uses three PostgreSQL primitives together:

- **Index** (`pg.py:84`): `CREATE INDEX ... USING gin(to_tsvector('english', text))` on `rms_nodes`. The index stores a language-normalized lexeme representation of the belief text.
- **Filter** (`pg.py:746`): `AND (to_tsvector('english', text) @@ plainto_tsquery('english', %s) ...)`. `plainto_tsquery` normalizes the user string into a tsquery, so the application never parses SQL-adjacent syntax itself — as the comment at `pg.py:740` states: *"plainto_tsquery handles arbitrary user input safely."*
- **Rank** (`pg.py:748-749`): `ORDER BY ts_rank(to_tsvector('english', text), plainto_tsquery('english', %s)) DESC`.

Every step of this flow lives in the database: tokenization, stemming, stop words, phrase detection, ranking. There is no equivalent of `ask.py:225-232` on the Python side — the Python dict-row mapping is the only client-side logic.

## Why the operators do not overlap

The claim "they share no operators" is literal in this codebase:

- **SQLite side**: `MATCH`, `"..."` phrase literals, `OR`, and the special `rank` column. These are all FTS5 / SQLite concepts.
- **Postgres side**: `@@`, `to_tsvector`, `plainto_tsquery`, and the `ts_rank(...)` function. These are all PostgreSQL text-search concepts.

Nothing in `reasons/ask.py` or `tests/test_search_sources.py` contains `@@` or `to_tsvector`; nothing in the `pg.py` tsvector path contains `MATCH`, `rank`, or FTS5 `OR` between quoted literals. The two searches do not even share a driver — reusing one against the other's storage would raise `sqlite3.OperationalError: no such module: fts5` or a psycopg syntax error.

There is a third, related-but-distinct FTS5 search worth noting: the **beliefs** search in `reasons/api.py:3623` uses the `nodes_fts` table (schema in `storage.py:22` and `storage.py:78`) with a `porter unicode61` tokenizer and a progressive-relaxation loop. It shares the FTS5 engine with `search_source_chunks`, but is a different table and different code path — so even "FTS5 search" is ambiguous within this repo.

## Topics to Explore

- [function] `reasons/pg.py:search` — The Postgres tsquery search entry point around pg.py:740; the surrounding method shows how `@@`/`ts_rank` are composed into a full query with a `LIMIT` and `dict_row` output
- [function] `reasons/api.py:search` — The beliefs FTS5 search over `nodes_fts`; a third FTS5 variant with different tokenizer (`porter`) and progressive relaxation logic
- [file] `reasons/storage.py` — Contains the `nodes_fts` FTS5 schema at lines 22 and 78; useful for comparing FTS5 tokenizer choices across the two SQLite tables
- [general] `fts5-vs-tsvector` — Fundamental design differences: virtual tables with hidden `rank` vs. GIN-indexed expression columns with SQL-function ranking
- [file] `tests/test_ask.py` — Contains the sibling tests for `_search_source_chunks` (`tests/test_ask.py:628-663`), showing how the wrapper formats column output into the LLM context

## Beliefs

- `search-source-chunks-uses-sqlite-fts5-match` — `reasons/ask.py:219` `search_source_chunks` filters rows via SQLite FTS5 `MATCH` on the `chunks_fts` virtual table, ordered by the FTS5 `rank` hidden column.
- `postgres-belief-search-uses-to-tsvector-at-at-plainto-tsquery` — `reasons/pg.py:746,748-749` matches belief text with `to_tsvector('english', text) @@ plainto_tsquery('english', %s)` and ranks with `ts_rank(...)`, never with `MATCH` or `rank`.
- `search-source-chunks-prefilters-stopwords-and-single-characters` — `reasons/ask.py:225-232` removes `_STOP_WORDS` and one-character tokens before building the FTS5 query, with a raw-token fallback if all tokens are filtered out.
- `search-source-chunks-defaults-to-or-between-terms` — `reasons/ask.py:232` joins quoted tokens with `OR`, whereas Postgres `plainto_tsquery` (pg.py:746) defaults to AND between terms.
- `source-chunk-search-targets-chunks-fts-not-nodes-fts` — `reasons/ask.py:242` queries `chunks_fts` over the `chunks` table, a different FTS5 table from the beliefs `nodes_fts` (storage.py:22,78) and from the Postgres tsvector index (pg.py:84) on `rms_nodes`.
- `search-source-chunks-lets-sqlite-errors-raise` — `search_source_chunks` does not catch `sqlite3` errors; `tests/test_search_sources.py:116-118` asserts `sqlite3.OperationalError` propagates, while the wrapper `_search_source_chunks` (`ask.py:254-257`) is the one that swallows them.
