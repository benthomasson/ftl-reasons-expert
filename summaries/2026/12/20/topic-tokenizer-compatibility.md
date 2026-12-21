---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: `'english'` (Postgres) vs `'porter unicode61'` (SQLite) vs the default tokenizer used in chunk tests; without alignment, ranking differences are stemmer artifacts.

# `'english'` vs `'porter unicode61'` vs the chunk-test default: three text-analysis pipelines, one search feature

The repo searches the *same kind of content* through three different analyzer stacks. If you compare their results or rank orderings side by side, the differences you'll see are dominated by how each stack normalizes text — stemming, stopwords, hyphen handling — **not** by the retrieval logic or the scoring function. That's the "stemmer artifacts" warning: without aligning the analyzers, any ranking comparison measures the analyzer gap, not relevance.

## 1. The three pipelines

**SQLite `nodes_fts` — `porter unicode61`** (`reasons/storage.py:21-22`, SCHEMA literal at `:78`)
- `unicode61` tokenizes: every non-letter/digit character is a separator, so `-` and `_` split words (`response-validation-disabled` → `response` / `validation` / `disabled`), and tokens are case-folded.
- The `porter` wrapper applies the **classic 1980 Porter stemmer** (Porter1) to each token. No stopword list. Stemming is symmetric — query terms in `MATCH` go through the same tokenizer.
- The split-on-hyphen behavior is deliberate: the comment at `storage.py:17-19` explains that a stem of one part finds the word, and `api._fts_search` (docstring at `reasons/api.py:3623`) queries a compound word "as a phrase of its parts" so whole-word matches still work.
- Query + ranking: `SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?` (`api.py:3595`) — FTS5's default **BM25**, over *both* indexed columns (`id`, `text`).
- This tokenizer is a migration concern: releases ≤ 0.59.0 kept hyphenated words as one token (`porter unicode61 tokenchars '-_'`, recreated in `tests/test_api.py:356-357`). `storage.py:174-181` checks the stored `CREATE` SQL for `tokenize='porter unicode61'` and drops/rebuilds/repopulates the index otherwise; `Storage.save()` also recreates `nodes_fts` on every save, so drift self-heals.

**PostgreSQL — `'english'`** (`reasons/pg.py:84` index, `:746-749` query)
- `to_tsvector('english', text)` = Postgres default parser + **Snowball English (Porter2) stemmer** + **English stopword list**. Query side uses `plainto_tsquery('english', %s)` (`:746`, comment at `:740` notes it's safe for arbitrary input), which ANDs all terms.
- Ranking: `ts_rank(...)` DESC (`:748-749`) — term-frequency/proximity based, no document-length normalization by default.
- Coverage: the GIN index covers **`text` only** — node IDs never enter the tsvector, unlike SQLite's `fts5(id, text, ...)`.

**Chunk tables in tests — FTS5 default = bare `unicode61`** (`tests/test_ask.py:365, 620, 732, 785`; `tests/test_report_belief.py:172`; `tests/test_search_sources.py:23`)
- `CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` — **no `tokenize=` clause**, so SQLite's documented default applies: plain `unicode61`. That is, the same splitter as `nodes_fts` **minus the stemmer** (and no stopwords).
- Ranked by `ORDER BY chunks_fts.rank` (`reasons/ask.py:243`) — BM25 again, but over unstemmed tokens.

## 2. Axes of divergence

| Axis | `nodes_fts` (SQLite) | `rms_nodes` (Postgres) | `chunks_fts` (tests) |
|---|---|---|---|
| Hyphen/underscore | split into parts; compound reassembled as a phrase at query time | parser emits parts (plus compound tokens) | split into parts; no phrase compensation observed |
| Stemmer | Porter (1980) | Snowball English (Porter2) | **none** |
| Stopwords | kept as ordinary tokens | removed (English list) | kept |
| Scoring | BM25 (`ORDER BY rank`) | `ts_rank` | BM25 |
| Indexed content | `id` + `text` | `text` only | `text` |

## 3. Why ranking comparisons become stemmer artifacts

Before any scoring function runs, the **candidate sets** already differ:

- **Stopwords:** query `"the problem"` — Postgres reduces it to `problem`; SQLite matches `the` as an ordinary token, so documents containing only `the` can enter the SQLite result set (and perturb BM25 IDF) but never the Postgres one.
- **Inflection:** `justifications` matches a document saying `justification` under both Porter and Snowball (this is exactly what `tests/test_api.py:313` / `:373` pin down for `nodes_fts`), but **not** in `chunks_fts`, where tokens are matched literally.
- **Stemmer generation:** Porter1 and Snowball agree on most words but have documented edge-case disagreements, so cross-backend recall isn't identical even for cleanly stemmable words.
- **Hyphenated IDs:** `gl108-response-validation-disabled` is three stemmed tokens today, one opaque token in ≤ 0.59.0 — the reason the migration at `storage.py:174-181` and the legacy-tokenizer fixture at `test_api.py:356-357` exist.
- **Query semantics:** the SQLite path has an app-level "progressive relaxation" ladder (`api.py:3623`) and pipe-OR merging (`api.py:3669-3693`, `_merge_ranked` at `:3684`); Postgres is a fixed AND query.

So if you diff SQLite vs Postgres search output on the same data, the deltas are dominated by which tokens each pipeline even produces. The BM25-vs-`ts_rank` difference is real too — but it's unmeasurable until the analyzer layer is aligned.

## 4. Alignment options and their limits

- Aligning `chunks_fts` with `nodes_fts` is one string: add `tokenize='porter unicode61'` to the CREATE statements. Whether that's *wanted* depends on intent (exact-token chunk retrieval may be deliberate) — the observations don't show production-side creation.
- Full parity with Postgres is **unreachable**: you cannot configure `'english'` to behave like `porter unicode61` (different stemmer generation, stopwords, compound tokens) or vice versa. Practical options: stem-invariant evaluation queries, or normalize text in Python before both engines.
- Note the maintenance gotcha: `SCHEMA` at `storage.py:78` hardcodes the tokenizer literal while `FTS_CREATE` (`:22`) interpolates `FTS_TOKENIZE` (`:21`). Edit one without the other and the `:179` substring check will force an immediate FTS rebuild on every fresh database.

## 5. Gaps in the observations

- `api._fts_search`'s body is unseen — only its docstring (`api.py:3623`), the SQL (`:3595`), and `storage.py`'s comment describing the phrase-of-parts strategy. The relaxation ladder can't be verified from what's here.
- Production creation of `chunks_fts` isn't shown — only `ask.py:243` (the query) and test-side CREATEs. "Default tokenizer" is confirmed **for the tests only**.
- Test bodies at `test_api.py:313`, `:356-357`, `:373` aren't included, so their exact assertions are unknown.
- `pg.py`'s search method around `:740-749` is only quoted in fragments.
- Grep noise: `reporter` matched the `porter|unicode61` pattern (`tests/conftest.py:36-40`, `CODE_OF_CONDUCT.md:67`) — false positives, not tokenizer sites. Also, the `chunk` pattern returned zero matches even though `chunks_fts` appears under other patterns, so that scan's scope was narrower than the rest.

## Topics to Explore

- [function] `reasons/api.py:_fts_search` — The SQLite search implementation whose docstring (line 3623) promises "porter stemming and progressive relaxation"; read it to see the phrase-of-parts query construction and the relaxation ladder that `storage.py:17-19` alludes to.
- [file] `reasons/ask.py` — Only the `ORDER BY chunks_fts.rank` at line 243 is visible; find where `chunks_fts` is created in production to learn whether chunk search really runs unstemmed (bare `unicode61`) outside the tests.
- [diff] `issue-72-fts-stemming-relaxation` — The branch recorded in `.git/packed-refs:73` introduced the current stemming/relaxation behavior; its diff shows what search looked like when hyphenated words were single tokens (≤ 0.59.0).
- [general] `porter-vs-snowball-stemming` — Compare the classic Porter algorithm (FTS5's porter wrapper) against Postgres's Snowball English plus its stopword list; this defines the irreducible analyzer gap between the two backends.
- [general] `bm25-vs-ts-rank` — FTS5's `rank` is BM25 (length-normalized, column weights) while Postgres `ts_rank` is proximity/term-weight based with optional normalization; separating scoring effects from stemmer effects requires understanding both.

## Beliefs

- `nodes-fts-uses-porter-unicode61` — The SQLite node search index `nodes_fts` is created with `tokenize='porter unicode61'` (reasons/storage.py:21-22, :78), splitting hyphenated/underscored IDs into parts and applying classic Porter stemming to both indexed columns (`id`, `text`).
- `pg-search-uses-english-config` — The Postgres backend indexes and queries with the `'english'` text-search configuration (reasons/pg.py:84, :746-749), i.e. Snowball English stemming plus English stopword removal over the `text` column only, ranked by `ts_rank`.
- `chunk-tests-fts-is-unstemmed` — Every `chunks_fts` table created in tests (tests/test_ask.py:365/620/732/785, tests/test_report_belief.py:172, tests/test_search_sources.py:23) omits the tokenize option, so it uses FTS5's default `unicode61` tokenizer with no stemming — inflectional variants do not match there.
- `tokenizer-mismatch-triggers-fts-rebuild` — `Storage._init_schema` drops and rebuilds `nodes_fts` from the nodes table whenever its stored SQL lacks `tokenize='porter unicode61'` (reasons/storage.py:174-181), and `Storage.save` recreates `nodes_fts` on every save, so tokenizer changes reach existing databases.
- `sqlite-and-pg-ranking-differ-in-function` — SQLite search ranks with FTS5's BM25 via `ORDER BY rank` (reasons/api.py:3595, reasons/ask.py:243) while Postgres ranks with `ts_rank` (reasons/pg.py:748-749), so cross-backend ordering differences conflate analyzer divergence with scoring-function divergence.
