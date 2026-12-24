---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Whether stored tags on derived nodes should be treated as authoritative or as a cache to be recomputed on load.

# Stored tags on derived nodes: authoritative or cache?

## Short answer

**The observations are insufficient to answer this question as posed — because tags don't exist in this codebase.** Four independent searches all returned zero matches:

| Observation | Pattern | Inferred scope | Matches |
|---|---|---|---|
| `tag_handling_in_derive` | `tags?` | `reasons/derive.py` | 0 |
| `tag_persistence_in_storage` | `tag` | `reasons/storage.py` | 0 |
| `tags_as_metadata` | `tag` | model/metadata definitions | 0 |
| `tag_assertions_in_derive_tests` | `tags?` | `tests/test_derive.py` (all 1,100 lines) | 0 |

There is no tag field on nodes, no tag persistence, no tag handling in the derive pipeline, no tag ingestion in proposals, and no test expectations about tags. The question likely conflates "tags" with `label`, the closest real feature — or refers to a planned/branch feature not present in these observations.

That said, **the codebase answers the underlying design question decisively by precedent**: classificatory metadata about derived nodes is treated as a *view computed from the graph at read time*, never as stored state. If tags were added, they should be a cache — or better, not stored at all.

## The precedent: three patterns for node metadata

**1. Authored data is authoritative.** The only stored metadata on derived nodes is authored provenance: `text`, `justifications` (antecedents, outlist, mode), and `label`. Labels are set once at creation (`api.add_node("derived-ab", ..., label="test", ...)` in the `simple_network` fixture, `tests/test_derive.py` ≈ lines 31–39) or parsed from LLM proposals (`- Label: cross-agent authentication flow`, asserted in `test_parse_proposals_derive` ≈ lines 174–189). Nothing ever recomputes a label — the `recompute|refresh_tags|recompute_tags|derive_tags` search found zero matches, so no refresh logic exists anywhere it was scoped.

**2. Classificatory data is computed on demand.** Everything that *could* be a tag is derived from graph structure at read time, not stored:

- **Agent attribution**: `_detect_agents(nodes)` infers agent groupings from node-ID namespaces (`agent-a:*`), excluding `:active`, every time `build_prompt` runs (`test_detect_agents` ≈ lines 92–105; `test_build_prompt_detects_agents` ≈ lines 80–89 asserts `stats["agents"] == 2` computed live).
- **Depth**: `_get_depth` walks justifications on demand (`test_get_depth` ≈ lines 108–119).
- **Derived-ness itself**: `build_prompt` computes `stats["total_derived"]` from the presence of justifications (`test_build_prompt_basic`).
- The derive module's imports (`_filter_by_topic`, `_tokenize_id`, `_jaccard` — `tests/test_derive.py` lines 7–21) suggest topic filtering is token-similarity computed at runtime, same habit.

**3. Stored derived state is a cache, never silently trusted.** Truth values (IN/OUT) are stored but recomputed on every mutation ("BFS propagation ensures all dependents are recomputed when a node changes" — CLAUDE.md Design Decisions) and on demand (`uv run reasons propagate # recompute all truth values`, ≈ line 78). Hashes are stored but verified (`check-integrity`, `check-stale`) and backfillable (`backfill-hashes`). And when stored state disagrees with reality, the policy is drastic: "No STALE status — uses IN/OUT only; staleness triggers retraction" (≈ line 93). Even the retention of retracted nodes (≈ line 94) keeps *justification structure* for cheap restoration — the truth value itself is still recomputed.

## The decision rule this implies

Apply one litmus test: **if you deleted every stored tag, could you regenerate them from the graph?**

- **Yes** (agent, depth, derived-status, topic) → cache. Follow the `_detect_agents` pattern: don't store, compute at read time. Storing them would create a stale-cache hazard with no existing verification mechanism — the worst of both worlds.
- **No** (authored provenance) → authoritative, like `label`: set once at creation, never recomputed.

Note the search patterns are literal (`tag`), so tag-like data under other names (keywords, categories, topics) would not have matched — one reason the full sources below are needed.

## What's missing to answer definitively

1. **`reasons/derive.py` full source** — only the 3-line shim `reasons_lib/derive.py` (re-exports `from reasons.derive`) was retrieved. Need `apply_proposals` to confirm the write path persists only `{id, text, antecedents, unless, label, mode}`.
2. **`reasons/storage.py` schema** — the table definitions weren't shown; a tag-like column under another name would be invisible to the literal search.
3. **The load path** (`api.export_network`, storage reads) — no observation shows whether anything is recomputed *on load* today; evidence suggests recomputation is mutation-driven plus the manual `propagate` command.
4. **`reasons/import_beliefs.py`** — if the upstream beliefs CLI's markdown format carries tags, this is the only place they could enter the system.
5. **Scope clarification** — whether "tags" means a planned feature, another branch, or a conflation with `label`.

## Topics to Explore

- [file] `reasons/derive.py` — The real derive module behind the shim; contains the proposal schema, `apply_proposals` write path, and the topic-filter helpers (`_filter_by_topic`, `_tokenize_id`, `_jaccard`) that are the closest thing to tag-like functionality
- [function] `reasons/derive.py:apply_proposals` — Determines exactly which fields are persisted when a derived node is created; the authoritative-vs-cache question is decided here
- [file] `reasons/storage.py` — Node table schema and round-trip behavior; confirms whether any tag-like column exists under another name
- [file] `reasons/import_beliefs.py` — The beliefs.md parser; the only place external tag data could enter the network
- [general] `label-vs-tags-semantics` — Decide whether future tags are authored provenance (like `label` → authoritative) or derivable classification (like agent detection → compute on demand)

## Beliefs

- `derive-pipeline-lacks-tag-handling` — Pattern searches for `tags?`/`tag` across the derive module, storage, and tests/test_derive.py all return zero matches; no tag feature exists in this codebase.
- `labels-are-authored-once-never-recomputed` — Labels on derived nodes are set at creation or parsed from proposals' `- Label:` line and no code path ever recomputes them.
- `truth-values-are-event-driven-cache` — IN/OUT status is stored but recomputed by BFS propagation on every node change and via the explicit `propagate` command, making it a cache of justification structure rather than authoritative data.
- `detect-agents-infers-agent-groups-from-node-ids` — Agent attribution is computed at prompt-build time from ID namespaces (excluding `:active` nodes) by `_detect_agents`, never read from stored metadata.
- `staleness-causes-retraction` — The system has no STALE status; when stored hashes disagree with current sources, affected nodes are retracted (OUT) rather than marked with a separate stale state.
