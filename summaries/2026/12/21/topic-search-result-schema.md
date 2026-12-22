---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The current search result objects have empty `matches` arrays and no file/line payload, so the schema needs inspection if repo-wide categorization is required.

## What the claim is actually saying

That sentence compresses an investigation result into three parts. Mapping each part to the observations:

### 1. "Search result objects have empty `matches` arrays"

This refers to the **investigation's own grep probes**, not runtime behavior — worth being explicit about so it isn't misread as a bug report. Two probes came back with `"matches": [], "total_count": 0`:

- `find_file_line_fields` (pattern `line_number|start_line|end_line|file_path|"line"|"file"`)
- `find_categorization_logic` (pattern `categor|classif`)

The codebase's own search functions *do* populate `matches` — e.g. `reasons/api.py:3184` (`matches = _match(query_terms)`) and `reasons/derive.py:611-619` (similarity matches as `(nid, sim)` tuples). The empty arrays belong to the probes, and they're empty precisely because the fields being hunted don't exist.

### 2. "No file/line payload"

Corroborated from two directions:

- The field-name grep found zero dict keys like `"file"`, `"line"`, `start_line`, or `file_path` anywhere.
- The only function that searches **source files**, `search_source_chunks` (`reasons/ask.py:219`), returns dicts whose tested contract (`tests/test_search_sources.py`, `test_returns_list_of_dicts`) is `text`, `filename`, `section`. `filename` is a bare name like `architecture.md` — no resolvable path, no line numbers. The backing table (`tests/test_search_sources.py:15`) is `chunks(id, text, cluster, filename, section)` with `chunks_fts(text)` — **no line columns exist**, so line payloads are impossible without a schema change.

The belief-search paths never had file/line in their contract at all: `reasons/api.py:3214` returns `"\n".join(node.id for node in matches[:20])`, and `reasons/mcp_server.py:58` and `reasons/pg.py:736` wrap that same node-ID/markdown output.

### 3. "The schema needs inspection if repo-wide categorization is required"

The logical consequence: categorization needs a data source for its categories (file paths, line ranges, clusters). Since no result object carries that data **and** no categorization code exists to consume it (`categor|classif` → 0 matches), the only place the data could live — or need to be added — is the schemas. The inspection found:

- **SQLite** (`reasons/storage.py`): ten tables. `node_sources` (line 87) carries `source_ref`, `pinned_sha`, and `pinned_lines TEXT` — the only persisted line-range metadata, stored as opaque text attached to belief nodes, never projected into search results. There's even a `repos` table (line 60, `name`/`path`) for registering repositories, but nothing links search hits to repo paths.
- **Postgres** (`reasons/pg.py`): only five tables — `rms_nodes` (23), `rms_justifications` (41), `rms_nogoods` (52), `rms_propagation_log` (61), `rms_network_meta` (70). No `node_sources` equivalent, so pinned-line metadata has no PG representation — an immediate parity gap.
- **Chunks DB**: `cluster` and `section` are proto-categorization columns, but every `CREATE TABLE chunks` in the observations is a **test fixture** (`tests/test_ask.py:356/599/723/776`, `tests/test_report_belief.py:171`, `tests/test_search_sources.py:15`) — no production builder appears under `reasons/`.

### Caveats the reader should know

The empty greps are pattern-narrow evidence. Line metadata *does* exist under other names: `pinned_lines` (`reasons/storage.py:87`), the `"line_end"`/`"matches"` keys documented in the staleness payload (`reasons/check_stale.py:94`), and `"lines_unhashed"` (`reasons/api.py:2770`). The accurate statement is: **search-result objects** lack file/line payloads; the pinning/staleness subsystem has line data, but nothing surfaces it through search. And "schema needs inspection" remains partly open — we've seen the test-level contract, not the production schema or its builder.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Read the implementation to see exactly which columns it SELECTs and which keys it emits; determines whether `cluster`/`section` are returned or dropped, and how cheaply a line column could be added.
- [general] `chunks-db-builder` — Locate the non-test code that creates and populates `chunks`/`chunks_fts` (none appears under `reasons/` in the observations); the production schema — and whether line offsets are captured at chunk time — is defined there.
- [file] `reasons/storage.py` — The unread second half (lines 250–516): `save()`, `add_source()`, and how `pinned_lines` strings are formatted and parsed — the only existing line-range storage.
- [file] `reasons/check_stale.py` — Documents a payload with `line_end`/`matches` keys (line 94); shows how pinned lines are resolved against a repo checkout, a working model for attaching line payloads to search results.
- [function] `reasons/pg.py:search` — The Postgres mirror's search; confirms what the five-table `rms_*` schema can return, defining the parity gap any repo-wide categorization must close.

## Beliefs

- `chunks-schema-lacks-line-columns` — The chunks FTS database schema (`tests/test_search_sources.py:15`) defines only `id, text, cluster, filename, section` with no line-number columns, so line-granular search payloads are impossible without a schema change.
- `codebase-lacks-categorization-logic` — A `categor|classif` grep across the codebase returns zero matches, so any repo-wide categorization would be new code rather than a refactor of existing logic.
- `pinned-lines-are-opaque-text` — `node_sources.pinned_lines` (`reasons/storage.py:87`) is a free-form TEXT column alongside `pinned_sha`; it is the only persisted line-range metadata and is never projected into any search result.
- `pg-schema-omits-node-sources` — The Postgres schema in `reasons/pg.py` creates only five `rms_*` tables (lines 23–70), omitting SQLite's `node_sources`, so pinned-line metadata has no Postgres representation.
- `api-search-produces-node-ids` — The belief-search path (`reasons/api.py:3236`) emits node IDs and markdown — line 3214 returns newline-joined node IDs — never file/line locations.
