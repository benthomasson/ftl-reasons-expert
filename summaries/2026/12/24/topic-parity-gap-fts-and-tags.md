---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The three SQLite-only helpers (`_get_node_tags`, `_filter_by_tags`, `_fts_search`) are the biggest first obstacles to uniform parity; a short design doc on how they map to `pg.py`'s GIN indexes will save rework later.

# The three helpers vs. `pg.py`'s GIN indexes: what the observations support, and what they don't

## The short version

The claim is directionally right and worth acting on — but the observations under-substantiate it in a specific way you need to know about before writing the doc. **None of the three helpers' definitions or call sites were actually captured.** The search for `_get_node_tags|_filter_by_tags|_fts_search` returned `matches: [], total_count: 0` — yet the header comment in `reasons/storage.py` (≈ lines 16–19) explicitly attributes the phrase-of-parts query strategy to `api._fts_search`. So at least one of the three demonstrably exists, lives in `reasons/api.py`, and that file was never read. Both greps in the observations returned empty match lists even though the file contents they returned contain the searched patterns verbatim (`fts5`, `jsonb`, `ILIKE`, `CREATE TABLE` are all over `storage.py` and `pg.py`). Treat those searches as tool failures, not evidence of absence. `_get_node_tags` and `_filter_by_tags` are almost certainly also in `reasons/api.py`, wrapping the `node_tags` table that `storage.py`'s `SCHEMA` defines (≈ lines 79–84).

(Line numbers below are approximate — counted from the top of the returned content, since the observations didn't annotate lines.)

## Why these three helpers are the parity bottleneck

Two architectural facts make "first obstacles" credible:

1. **Parity is method-by-method dispatch.** `tests/test_pg_dispatch.py` shows `_pg_dispatch(conninfo, domain_id, "show_node", node_id="a")` forwards to the same-named `PgApi` method (`test_dispatch_passes_kwargs` asserts `mock_pg.show_node.assert_called_once_with(node_id="a")`). Anything that isn't a `PgApi` method can't be dispatched. Module-level helpers in `api.py` that embed raw SQLite SQL are structurally outside that contract — every `api.py` function that calls them is blocked until each helper is either re-expressed as a `PgApi` method or given a PG twin.

2. **They're shared plumbing with silent-divergence semantics.** FTS backs `search` (and possibly `lookup`); tag filtering backs list/filter commands. One helper blocks many commands at once. And their semantics — tokenizer behavior, stemming, stopwords, ranking, tag-containment direction — are exactly the kind that produce methods passing membership-style tests (`tests/test_pg.py::test_search_by_id` just asserts `"prop-bfs" in result`) while returning different result *sets and orders* in production.

There's precedent for this pain: `storage.py`'s `_init_schema` contains a migration that detects an FTS tokenizer change by inspecting `sqlite_master` and rebuilds `nodes_fts` from scratch — the comment notes releases up to 0.59.0 had different hyphenation semantics. The codebase has already paid for one FTS-semantics mismatch. Pinning semantics in a doc *before* porting is how you avoid paying twice.

## The mapping the doc must record

One correction to the claim's framing first: of `pg.py`'s three GIN indexes (INDEXES constant, ≈ lines 86–88), only `idx_rms_nodes_fts ON rms_nodes USING gin(to_tsvector('english', text))` is relevant to `_fts_search`. The other two (`gin(antecedents)`, `gin(outlist)`) serve dependency lookups, not tags or FTS. The tag helpers map to an index that **doesn't exist yet** — that's the rework trap.

| SQLite construct (`storage.py`) | PG counterpart (`pg.py`) | Decisions the doc must pin |
|---|---|---|
| `nodes_fts` FTS5, `tokenize='porter unicode61'`, columns `(id, text)` (SCHEMA ≈ line 77; rebuilt wholesale in `Storage.save()`) | `idx_rms_nodes_fts` GIN over `to_tsvector('english', text)`; `PgApi.search` queries `@@ plainto_tsquery('english', %s) OR id ILIKE %s`, orders by `ts_rank`, `LIMIT 20` | **ID coverage**: FTS5 tokenizes ids; PG's tsvector covers only `text`, with an index-unsupported leading-wildcard `ILIKE` fallback. **Tokenizer**: unicode61 splits hyphen/underscore words and `_fts_search` re-queries them as a *phrase of their parts* (storage.py ≈ lines 16–19); `plainto_tsquery` ANDs lexemes and the `english` config has its own stopwords — pin a fixture set of kebab-case ids. **Ranking**: FTS5 `rank` vs `ts_rank` — is order part of the parity contract? **Maintenance**: rebuild-on-`save()` vs engine-maintained (doc note only). |
| `node_tags(node_id, tag)` + `idx_node_tags_tag` (SCHEMA ≈ lines 79–84); written in `save()` from `metadata["access_tags"]` (as `access:<t>`) and `metadata["tags"]` (bare); external `add_tags()` rows snapshotted/restored across saves | No table. Tags live in `rms_nodes.metadata` JSONB (`add_node(access_tags=...)` stores a sorted array); visibility filtered by `metadata->'access_tags' <@ %s::jsonb` in `list_nodes`, or Python-side via `_is_visible` (definition beyond line 1500 — unobserved) | **Storage model**: normalized `rms_node_tags` vs JSONB. If JSONB, INDEXES needs an expression GIN (e.g. `gin((metadata->'access_tags'))`) — currently missing, so `<@` runs unindexed. **Vocabulary**: `access:` prefix vs JSON key — pick one canonical form or cross-backend exports disagree. **Semantics**: "has tag" (`?`/`@>`) vs "visible to" (`<@` subset) are different operations; `_filter_by_tags` is presumably the former. **Bare `tags`** have no observed PG path at all. |

## The "index exists" vs "query uses it" trap

A third finding the doc should capture: `PgApi.list_nodes(has_dependents=True)` filters via `jsonb_array_elements_text(j.antecedents)` — a function expansion that the GIN indexes on `antecedents`/`outlist` **do not serve** (GIN jsonb_ops supports `@>`, `?`, `?|`, `?&`, not element-enumeration equality). So even where pg.py has the GIN index, the observed query may not hit it. The doc should specify the operator-to-index contract (`j.antecedents ? n.id` instead of `jsonb_array_elements_text`) so the mapping is enforced at the query level, not just the schema level. (Caveat: `_find_dependents` lives in the unobserved 60% of `pg.py` and may already do this.)

Also note `PgApi.lookup` deliberately bypasses FTS entirely — it loads all nodes and justifications and does Python-side substring matching with progressive relaxation, importing `_STOP_WORDS` from `reasons.api`. If SQLite's `lookup` uses `_fts_search`, the backends already diverge mechanically even where results coincide. The doc must decide whether parity is result-level or mechanism-level.

## What's missing before the doc can be written

1. **`reasons/api.py`** — definitions and call sites of all three helpers; the SQLite `search`/`lookup`/list implementations; `_STOP_WORDS`, `NEGATIVE_TERMS`, `_TOPIC_STOP_WORDS`.
2. **`pg.py` lines 1500–3738** (≈60% of the file) — `_is_visible`, `_find_dependents`, `_expand_neighbors`, `_inherit_access_tags`, import/sync machinery, and any tag-*mutation* methods (SQLite's `add_tags()` writes directly to `node_tags`; a PG equivalent determines whether the doc covers writes, not just reads).
3. **A working call-site enumeration** — both greps returned zero matches contradicting the file contents.
4. **`tests/test_pg_dispatch.py` lines 400–573** — the rest of the dispatch surface and the full `_require_sqlite` gate list, which is the de facto parity backlog.
5. **Tag/FTS test coverage** — `test_api.py` exists per CLAUDE.md but wasn't read; needed to know which behaviors are already pinned.

## Topics to Explore

- [file] `reasons/api.py` — Home of `_fts_search` (per storage.py's header comment) and presumably `_get_node_tags`/`_filter_by_tags`; contains the SQLite search/lookup/list implementations and shared constants pg.py already imports. The single most important missing read for the mapping doc.
- [file] `reasons/pg.py` — Lines 1500–3738 (~60% of the backend) are unobserved and contain `_is_visible`, `_find_dependents`, `_expand_neighbors`, `_inherit_access_tags`, and the import/sync machinery the tag/FTS helpers must map onto.
- [function] `reasons/pg.py:lookup` — PG's lookup bypasses the FTS GIN index entirely (full scan + Python substring matching with progressive relaxation over "belief blocks"); comparing it with the SQLite lookup decides whether parity is result-level or mechanism-level.
- [general] `tag-storage-model` — Normalized `rms_node_tags` table vs JSONB `metadata->'access_tags'` plus a missing expression GIN index; includes the `access:` prefix vs JSON-key vocabulary mismatch and the has-tag vs visible-to (`<@`) semantic split.
- [general] `fts-tokenizer-parity` — How `porter unicode61` tokenization and `_fts_search`'s phrase-of-parts trick map onto PG's `to_tsvector('english', ...)` parser, stopword list, and `plainto_tsquery` vs `phraseto_tsquery` — the core semantic decision in the design doc.

## Beliefs

- `sqlite-fts-indexes-id-and-text` — SQLite's `nodes_fts` FTS5 table indexes both `id` and `text`, while pg.py's `idx_rms_nodes_fts` GIN index covers only `to_tsvector('english', text)` and `PgApi.search` matches ids via an index-unsupported `id ILIKE '%query%'` fallback.
- `pg-metadata-lacks-gin-index` — pg.py's INDEXES block creates GIN indexes on the nodes' text tsvector and justifications' antecedents/outlists but none on `rms_nodes.metadata`, so the `metadata->'access_tags' <@ %s::jsonb` visibility filter in `PgApi.list_nodes` executes without index support.
- `storage-save-rebuilds-fts-wholesale` — `Storage.save()` in storage.py drops and recreates `nodes_fts` and reinserts every node on each save, whereas pg.py's module docstring commits to per-operation transactions with no full-network load/save.
- `node-tags-stores-two-tag-families` — storage.py's `node_tags` table persists `access:`-prefixed tags from `metadata["access_tags"]` and bare tags from `metadata["tags"]`, while the observed pg.py code stores only `access_tags` as a JSONB metadata key with no bare-tag equivalent.
- `pg-dispatch-forwards-by-method-name` — `_pg_dispatch` forwards calls to the same-named `PgApi` method with the original kwargs (asserted by `test_dispatch_passes_kwargs`), so module-level SQLite helpers in api.py fall outside the dispatch contract and must be re-expressed as PgApi methods for parity.
