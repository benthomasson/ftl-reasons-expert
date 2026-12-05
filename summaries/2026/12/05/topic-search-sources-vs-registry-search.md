---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Disambiguate the two unrelated "search" meanings in this repo: local doc FTS (§ above) vs. external registry popularity lookups (not present).

## Disambiguation: "search" in this repo

### TL;DR

There are **two real "search" code paths** and **zero external registry lookups**:

1. **Local document FTS** — `search_source_chunks()` in `reasons/ask.py:219`, backed by a SQLite **FTS5** virtual table (`chunks_fts`). Confirmed by `tests/test_search_sources.py`, which builds the index with `CREATE VIRTUAL TABLE chunks_fts USING fts5(...)`.
2. **Belief-network search** — `Storage.search()` in `reasons/pg.py:736`, wrapped by `api.search` and exposed as the `search_beliefs` LLM tool (`reasons/ask.py:521`) and as the MCP `search` tool (`reasons/mcp_server.py:58`). This searches *local belief nodes*, not documents and not package registries.

The assumed third meaning — **external registry popularity lookups (PyPI/npm/crates, download counts, stars)** — is **not present**. The evidence pattern `(registry|popularity|downloads|pypi|npm|crates|stars|package.*lookup|lookup.*package)` returns **0 matches** across the repo.

---

### 1. Local doc FTS (real, present)

- Function: `search_source_chunks(query, sources_db, top_k=10)` — `reasons/ask.py:219`.
- Non-public wrapper that builds ask-pipeline context: `_search_source_chunks(question, sources_db, top_k=10)` — `reasons/ask.py:251`; invoked at `reasons/ask.py:324, 443, 469`.
- Storage: SQLite FTS5 virtual table `chunks_fts`, indexed from a `chunks` table with columns `id, text, cluster, filename, section` — see `tests/test_search_sources.py` (`_create_fts_db`).
- Contract (enforced by tests):
  - Returns `list[dict]`; each row contains at least `text`, `filename`, `section` (`test_returns_list_of_dicts`).
  - Empty query → `[]` (`test_empty_query`); stop-word-only query still returns a list (`test_stop_words_fallback_still_searches`).
  - Missing DB raises `sqlite3.OperationalError` (`test_bad_db_raises`) — the function does not swallow DB errors.
- CLI surface: `reasons.cli.cmd_search_sources` with `--query / --db / --top-k / --format {text,json}`. Output format and the `"No matching chunks"` message are asserted in `TestSearchSourcesCli`.

So "search" here means **retrieval over local documentation chunks**, keyed by FTS match, returning file/section provenance.

### 2. Belief-network search (real, present — this is the one that gets confused)

This is the second meaning that actually exists, and it is *not* FTS and *not* external:

- `Storage.search(self, query, visible_to=None, format="markdown", include_out=False)` — `reasons/pg.py:736`. Searches belief nodes in the graph DB.
- Default `search_fn` in repair triage: `search_fn = lambda query, **kw: api.search(query, include_out=True, **kw)` — `reasons/repair.py:373`.
- Called inside `_do_search_and_link(...)` at `reasons/repair.py:316` as `search_fn(claim, format="json", db_path=db_path)`; results are parsed to a list of node dicts with `id / text / truth_value / match` (see `test_research.py::TestResearchBeliefs::test_search_and_link`).
- Exposed to the LLM as the `search_beliefs` tool — dispatch at `reasons/ask.py:521`, label formatting at `reasons/ask.py:527`.
- Exposed via MCP as `search(query, output_format="markdown", depth=1, ...)` — `reasons/mcp_server.py:58`.

The `search_and_link` repair pattern (`VALID_PATTERNS` at `reasons/repair.py:127`; implementation `_do_search_and_link` at `reasons/repair.py:300`) **sounds like it might hit an external registry**, but the `search_fn` it uses is the belief-network search. It links a derived belief to *existing local antecedent nodes*, it does not fetch package popularity data.

### 3. External registry popularity lookup (absent)

- `find_external_registry_lookup_terms` returned **0 matches** for `registry|popularity|downloads|pypi|npm|crates|stars|package.*lookup|lookup.*package`.
- No new function, class, or CLI command references package registries or popularity scoring.
- The `research` triage pattern (`reasons/repair.py:106, 127`) is an **LLM action category**, not a network call — it defers to a human/agent workflow rather than querying PyPI/npm.

Conclusion: the "external registry popularity" search feature the reader may have heard about **does not exist in this codebase**. If product requirements mention it, it is either planned, in another repo, or was conflated with the belief-network search above.

---

### Gaps in the observations (worth verifying)

- `find_fts_implementation` returned **0 matches** for `(?i)(fts|full.?text|tsvector|to_tsquery|MATCH|bm25|search_index)` in the `reasons/` source, yet `tests/test_search_sources.py` clearly exercises FTS5 and `search_source_chunks` must contain the `MATCH` clause. The observation is likely incomplete (glob missed the file, or the query string was built in a helper). **The body of `reasons/ask.py:219` was not captured** — that's the missing piece for full clarity on local doc FTS.
- `find_search_docs` returned 0 matches, so there's no README/doc prose that names either search feature — meaning the disambiguation rests entirely on code + tests.

---

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Read the actual body to see how the FTS5 `MATCH` query and `top_k` are constructed, since the FTS-pattern scan missed it.
- [function] `reasons/pg.py:search` — Confirm exactly which columns/fields the belief search returns and how `format="json"` vs `"markdown"` differ, since `repair.py` depends on the JSON shape.
- [function] `reasons/repair.py:_do_search_and_link` — Trace what `search_fn` returns and how nodes are matched/linked, to confirm no external network call is involved.
- [file] `reasons/cli.py` — Locate `cmd_search_sources` to see how output formatting and the "No matching chunks" message are produced (referenced in tests but not shown in observations).
- [general] `external-registry-lookup` — Re-run a repo-wide grep for `registry|pypi|npm|downloads|popularity` to independently confirm the feature is absent (and check migration/schema files outside `reasons/`).

## Beliefs

- `local-doc-fts-uses-sqlite-fts5` — `search_source_chunks` queries a SQLite `chunks_fts` FTS5 virtual table (proven by `_create_fts_db` in `tests/test_search_sources.py`).
- `search-source-chunks-returns-file-and-section-provenance` — Results are `list[dict]` containing at least `text`, `filename`, and `section` keys.
- `repair-search-fn-defaults-to-belief-network-search` — In `reasons/repair.py:373`, `search_fn` defaults to `api.search`, which maps to `Storage.search` in `reasons/pg.py:736`, not to any doc FTS or registry.
- `search-and-link-repair-searches-local-belief-nodes` — The `search_and_link` pattern (`reasons/repair.py:127, 300`) links a belief to existing local antecedent nodes via `search_fn`, not to external package registries.
- `no-external-registry-lookup-implements-popularity` — Repo-wide scans for `registry|popularity|downloads|pypi|npm|crates|stars` return 0 matches, so no external popularity lookup exists.
