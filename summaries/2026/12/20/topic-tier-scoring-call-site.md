---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Find where numeric tiers are consumed, such as ranking, filtering, sorting, or export.

# Where numeric tiers are consumed: they aren't

I ran this down, and the honest answer is a **negative finding**: there is no numeric tier system being consumed anywhere in this codebase — not in ranking, filtering, sorting, or export. The grep for `[Tt]ier` returns 11 hits total, and every one of them is either an inert comment or a substring false positive. If someone told you "tiers flow into the ranking/export logic," the evidence doesn't support it.

## Decoding the 11 "tier" matches

**1. Section banners in the MCP server (4 hits — comments, not data).**
`reasons/mcp_server.py` lines 54, 172, 264, and 540 are comment delimiters:

- `# --- Tier 1: Core ---` (line 54)
- `# --- Tier 2: Reasoning ---` (line 172)
- `# --- Tier 3: Proposals ---` (line 264)
- `# --- Tier 4: Data management ---` (line 540)

These organize the MCP tool registrations into conceptual groups (core → reasoning → proposals → data management). The numbers exist only inside comments — nothing parses, compares, stores, or exports them. Delete the comments and behavior is identical. This is likely the source of the "numeric tiers" idea in conversation, but as code, it's documentation.

**2. "frontier" false positives in `api.py` (7 hits).**
`reasons/api.py` lines 3352–3370 match purely because `fron`**`tier`** contains "tier". It's a breadth-first traversal: `frontier = set(matched_ids)` seeds a worklist, each iteration expands a node's antecedents/dependents into `next_frontier`, and swaps (`frontier = next_frontier`). This is dependency-closure logic (expanding a match set to its connected subgraph), not tiering.

**3. Docs: zero matches.** `tier_semantics_in_docs` is empty — there's no documented tier semantics to trace, either because no docs mention tiers or because no docs were indexed (the observations can't distinguish these).

## What ranking, filtering, sorting, and export actually key on

Since the premise was "tiers feed these paths," here's what those paths really consume:

**Ranking = full-text relevance, not tiers:**
- `reasons/ask.py:243` — `ORDER BY chunks_fts.rank` (SQLite FTS5 relevance for chunk retrieval)
- `reasons/api.py:3595` — `SELECT id FROM nodes_fts WHERE nodes_fts MATCH ? ORDER BY rank LIMIT ?`
- `reasons/pg.py:748` — `ORDER BY ts_rank(to_tsvector('english', text), ...)`

"Rank" here is an FTS relevance score. It's the only "rank" concept in the system.

**Sorting = structural counts and derivation depth:**
- `reasons/compact.py:44, 131` — nodes sorted by `len(n.dependents)` descending (fan-out as a proxy for importance)
- `reasons/cluster.py:136, 187` — clusters sorted by size (`-len(clusters[c])`)
- `reasons/derive.py:356` — derived nodes sorted by `- _get_depth(...)`: **derivation depth is the closest thing to a numeric hierarchy that's actually consumed**
- `reasons/report_gated.py` (`_build_structured_report`, `_format_data_for_prompt`) — retracted premises sorted by `-r["dependent_count"]`, blockers sorted by `-len(kv[1]["gated"])`

**Filtering = recency and tenancy:**
- `reasons/api.py:6365` — `ORDER BY created_at DESC`
- `reasons/pg.py:1811` — `ORDER BY id DESC LIMIT %s`
- The pervasive `WHERE domain_id = %s` clauses in `pg.py` are tenant scoping, not tiering.

**Export = status, counts, and depth:**
- `reasons/export_markdown.py` (`export_markdown`) — nodes sorted with `key=lambda n: (n.truth_value != "IN", n.id)`: IN before OUT, alphabetical within each. Status is enriched to `STALE` via `retract_reason`/`stale_reason` metadata; `beliefs_type` comes from metadata. No tier field is read.
- `reasons/export_card.py` (`export_card`) — emits counts (`beliefs_total/in/out`, `premises`, `derived`, `nogoods`), a retraction percentage, and `max_depth` via `_node_depth`. If tiers existed as data, you'd expect a tier breakdown here; there is none.
- `reasons/build_wiki.py` (`_assign_topics`) — groups nodes by word-frequency matching on ID segments; ordering downstream comes from `cluster.py`'s size-based sorts.

## What the observations can't rule out

- The **data model** (`reasons/network.py`) and SQL schemas weren't inspected, so a tier *field* could exist in storage — but with zero consumption sites codebase-wide, it can't be reaching any ranking/filtering/sorting/export path even if stored.
- The empty docs search may reflect missing doc indexing rather than genuine absence.
- The grep wouldn't catch synonyms (`level`, `priority`, `grade`). "Rank" does appear, but only as FTS rank.
- Only the first 200 lines of `build_wiki.py` were read.

## Topics to Explore

- [file] `reasons/mcp_server.py` — See which tools live under each Tier 1–4 comment banner and confirm the tiers are purely organizational labels with no runtime meaning
- [file] `reasons/network.py` — Inspect the Node/Network data model to confirm whether any tier-like field exists in storage at all
- [function] `reasons/derive.py:_get_depth` — Derivation depth is the numeric hierarchy actually consumed by sorting (derive.py:356) and reporting (export_card.py's `_node_depth`)
- [general] `fts-ranking-pipeline` — Trace how `chunks_fts.rank` (ask.py:243), `nodes_fts` (api.py:3595), and `ts_rank` (pg.py:748) produce relevance ordering — the real "ranking" in this system
- [file] `reasons/export_markdown.py` — The canonical export ordering (IN-first, then alphabetical) plus the metadata-driven status/type mapping; where a tier field would surface if one existed

## Beliefs

- `mcp-tier-labels-are-comment-only` — The "Tier 1"–"Tier 4" strings in reasons/mcp_server.py (lines 54, 172, 264, 540) are comment banners grouping MCP tool registrations; no code parses, compares, or exports them.
- `frontier-matches-are-substring-false-positives` — All seven `[Tt]ier` matches in reasons/api.py (lines 3352–3370) are the substring "tier" inside `frontier`/`next_frontier` variables in a BFS expansion of a matched node set.
- `search-ranking-uses-fts-relevance-not-tiers` — Result ordering in search comes from full-text relevance: `chunks_fts.rank` (ask.py:243), `nodes_fts ... ORDER BY rank` (api.py:3595), and `ts_rank` (pg.py:748).
- `export-markdown-sorts-by-status-then-id` — reasons/export_markdown.py orders nodes with `key=lambda n: (n.truth_value != "IN", n.id)`, so IN nodes precede OUT nodes and each group is alphabetical.
- `derivation-depth-replaces-tier-as-numeric-hierarchy` — The numeric hierarchy consumed in sorting and reporting is derivation depth: derive.py:356 sorts by `- _get_depth(...)` and export_card.py reports `max_depth` computed via `_node_depth`.
