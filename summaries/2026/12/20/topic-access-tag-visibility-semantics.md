---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Worth understanding whether dependency tag leakage is intentional and how callers enforce full-chain visibility.

# Dependency Tag Leakage and Full-Chain Visibility

## Short answer

The "leakage" of access tags from dependencies into derived nodes is **intentional** — it *is* the access-control feature (issue #38, per the docstring of `tests/test_access_tags.py`). Callers enforce full-chain visibility with a single opt-in `visible_to` argument on read APIs, and the union-based tag inheritance is precisely what makes that single-node check sufficient to protect the entire antecedent chain.

## The "leakage" is the feature

`tests/test_access_tags.py` opens with: *"Tests for access control via data source provenance tags (issue #38)."* The `TestInheritance` class pins down the semantics:

- **Union across parents**: a node derived from `["finance"]` and `["hr"]` antecedents carries `["finance", "hr"]`.
- **Explicit + inherited merge**: a derived node with its own `["ops"]` tag ends up with `["finance", "ops"]` — a caller cannot scrub inherited provenance by supplying their own tags.
- **Transitive through chains and diamonds**: tags flow down multi-step derivations and merge across converging paths.
- **Premises never inherit**: tags originate only from explicit data-source labeling at `api.add_node(access_tags=...)`.

So when you derive a conclusion from restricted data, the restriction "leaks" into the conclusion by design. Deriving from multiple restricted sources *tightens* access, because a viewer must hold **every** tag (`test_list_nodes_multi_tag_requires_all`).

## Why this leakage enables full-chain visibility

Union inheritance down the graph establishes an invariant: a node's tags are a **superset** of every ancestor's tags reachable through any justification. Therefore a viewer whose `visible_to` covers the target node automatically covers its entire support chain — no graph walk needed per query. The test docstring at `tests/test_access_tags.py:224` states this outright: *"Tag inheritance prevents explain from leaking restricted antecedents."* (That test body is in the unread portion of the file — lines 200–351 — so we see the intent, not the asserted behavior.)

The invariant is also maintained under mutation:

- `test_add_justification_updates_tags` — adding a second justification merges the new antecedent's tags into the target.
- `test_add_justification_propagates_tags_to_dependents` — **retroactive propagation**: once `a` gains a justification from tagged `secret`, nodes `a`, `b`, `c` all pick up `["finance"]` in one call. `add_justification` cascades to transitive dependents, not just the target.

The leakage is thus load-bearing: it converts full-chain access control into a per-node subset check.

## How callers enforce it

Enforcement lives at the API layer, is **opt-in**, and is per-call:

- `api.list_nodes(visible_to=...)`, `api.lookup(...)`, `api.search(...)` filter results; `api.show_node(..., visible_to=...)` raises `PermissionError` when the viewer's tags are insufficient (`test_show_node_raises_on_forbidden`).
- Semantics: `visible_to` must be a superset of the node's tags; untagged nodes are always visible.
- **No `visible_to` passed → no restriction** (`test_show_node_no_filter`, `test_list_nodes_visible_to_none_shows_all`). There is no ambient principal; a caller who forgets the argument sees everything.

Two layering facts:

- **Storage is tag-agnostic.** Grep for `tag` in the storage layer returned zero matches; tags ride inside the generic node `metadata` dict and round-trip through SQLite (`test_tags_persist_through_storage`). No enforcement happens at persistence.
- **A dedicated gated-report module exists**: `reasons_lib/report_gated.py` is a 3-line backwards-compat shim re-exporting `reasons.report_gated` — unread, but its name plus the line-224 docstring strongly suggest `explain`/`trace` output flows through it with `visible_to` filtering.

## What the observations can't answer

- The grep for `hidden|visible|gated` returned zero matches, yet `visible_to` appears throughout `tests/test_access_tags.py`. That grep was almost certainly treated as a **literal string** rather than alternation, so it's unreliable — we can't conclude enforcement code is absent, only that we haven't located it.
- The actual inheritance/propagation implementation (presumably in `reasons/network.py`) and the real `reasons/report_gated.py` weren't read.
- **The MCP surface looks like a gap**: `reasons/mcp_server.py:204` defines `add_justification(node_id, sl, unless, label) -> str` — no `visible_to`. Compare `reasons/api.py:406`, whose signature we haven't seen in full. If MCP read tools likewise omit visibility parameters, LLM-facing callers may have no enforcement path at all.
- **Removal semantics**: every observed mutation only grows tags. Nothing shows tags shrinking when a justification is removed or a node retracted — potentially leaving nodes over-restricted (safe but surprising).
- `tests/test_ask.py:403-404` also assert "leak," but that's a distinct concern: Status/Source metadata leaking into a natural-language prompt, not access tags.

## Topics to Explore

- [file] `reasons/report_gated.py` — The real gated-report module behind the `reasons_lib` shim; likely where `explain`/`trace` filter antecedents by `visible_to`, completing the full-chain story.
- [function] `reasons/api.py:add_justification` — Line 406 definition; how the API recomputes target tags, cascades to transitive dependents, and whether it accepts `access_tags`/`visible_to`.
- [file] `reasons/network.py` — The inheritance engine: where `add_node`/`add_justification` merge antecedent tags, and whether removal/retraction paths ever shrink them.
- [function] `reasons/mcp_server.py:add_justification` — Line 204; the MCP tool has no `visible_to` parameter — determine whether MCP read paths enforce visibility or are trusted by default.
- [file] `tests/test_access_tags.py` — Lines 200–351, the unread remainder containing the explain-leak test, `test_search_neighbors_filtered`, and any report-gating contract tests.

## Beliefs

- `derived-nodes-inherit-union-of-antecedent-tags` — A node created with justifications gets `access_tags` equal to the union of its explicit tags and all antecedents' tags, propagated transitively through chains and diamonds.
- `tag-inheritance-prevents-antecedent-leakage` — Because inherited tags are a superset of every ancestor's tags, gating a report on the target node's tags alone prevents restricted antecedents from being exposed (`tests/test_access_tags.py:224`).
- `visible-to-filtering-is-caller-opt-in` — `api.list_nodes`, `api.show_node`, `api.lookup`, and `api.search` return everything unless the caller passes `visible_to`; untagged nodes are visible to any viewer.
- `add-justification-propagates-tags-to-transitive-dependents` — `Network.add_justification` merges the new antecedents' tags into the target node and cascades them to all transitive dependents.
- `mcp-add-justification-omits-visible-to` — The MCP tool at `reasons/mcp_server.py:204` accepts only `node_id`, `sl`, `unless`, and `label`, exposing no visibility parameter.
