---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The absence of `visible_to` on every MCP tool means `access_tags` and `export_markdown` interact as a full-network egress path for agents.

# The Full-Network Egress Path

## Summary

The claim is that `access_tags` (the protection) ceases to protect anything for agent traffic because `export_markdown` (the bulk-dump egress) is invoked through MCP entry points that never accept or forward `visible_to` (the enforcement param). Three facts from the observations make this concrete:

1. **`visible_to` is opt-in at the backend.** In `reasons/pg.py`, every gated method only filters **when the caller passes a non-`None`** value: `get_status` (line 649/666), `show_node` (678/696), `search` (736/775), `lookup` (940/986), `list_negative` (1082/1102), `list_gated` (1258/1309), `export_network` (1342/1361), `compact` (1830/1849), `trace_access_tags` (2142/2157). Default behavior is "see everything."

2. **The API and CLI do thread `visible_to`.** `reasons/api.py:2616` declares `export_markdown(visible_to: list[str] | None = None, ...)`; `reasons/cli.py:1088` calls `api.export_markdown(visible_to=_parse_visible_to(args), ...)`; the combined export at `reasons/api.py:2451` passes `visible_to=visible_to`. Test `tests/test_access_tags.py:281` (`test_export_markdown_respects_visible_to`) proves filtering actually works when the argument is supplied.

3. **The MCP layer strips it entirely.** Every `@mcp.tool()` in `reasons/mcp_server.py` takes only business arguments. `search` (line 47), `show` (61), `explain` (70), `list_beliefs` (84), `trace` (near 130), `compact` (near 150) all call `api.*(..., db_path=_get_db())` with no `visible_to`. Most tellingly, the MCP `export_markdown` tool is:

```python
# reasons/mcp_server.py:577
@mcp.tool()
def export_markdown() -> str:
    return api.export_markdown(db_path=_get_db())     # <-- visible_to defaults to None
```

That single line, combined with `reasons/export_markdown.py:47` iterating `network.nodes.values()` unfiltered and emitting every node's `text`, `source`, `source_url`, `Depends on`, and `Unless` lines, is the full-network disclosure channel. Because `visible_to=None`, the pg backend's `export_network` (line 1342/1361) generates no visibility predicate and the markdown renderer serializes everything.

## Why `access_tags` + `export_markdown` together are the hazard

`access_tags` are designed to be inherited transitively (`reasons/network.py:_inherit_access_tags` at line 204 and `_propagate_access_tags` at line 218; verified by `test_explain_inherits_restriction_from_antecedent` in `tests/test_access_tags.py`). So a derived belief that depends on `finance`-tagged premises carries `["finance"]` and cannot be explained/traced by a caller with `visible_to=["public"]`. The protection is real and tested end-to-end at the API level.

`export_markdown` is the highest–bandwidth MCP tool because it emits *the entire belief corpus in one call*, with source paths, source URLs, dependency edges, retraction reasons, and stale/superseded metadata — enough for an agent to reconstruct the graph without further queries. It is precisely the tool where `visible_to` enforcement matters most.

The "interaction" the claim names is therefore: **the intended gate (`access_tags` filtered via `visible_to`) is present on the `export_markdown` code path in `reasons/api.py`, but the MCP surface in `reasons/mcp_server.py:577` invokes that path with the gate open by default.** An agent connected via MCP therefore has, by design omission, a full-network read channel — not because `access_tags` is broken, but because the MCP entry point never lets the caller express a scope.

## It is not just `export_markdown`

The signature audit shows the whole MCP tier is unaudited against `visible_to`:

- `search` (line 47) → unfiltered; the API supports `visible_to` (see `pg.py:736`), MCP does not.
- `list_beliefs` (line 84) → no `visible_to`; `api.list_nodes` in `pg.py:1169-1207` has a `visible_to` filter clause (`jsonb_array_length(n.metadata->'access_tags') = 0` … `<@ %s::jsonb`) that is never triggered.
- `explain` (line 70) → calls `api.explain_node(node_id, db_path=_get_db())`; the underlying `pg.py:2125` accepts `visible_to` and raises `PermissionError` when forbidden (test `test_explain_raises_on_forbidden`, `tests/test_access_tags.py`), but MCP cannot supply it.
- `trace` (line 130) → same pattern against `pg.py:2132` `trace_assumptions`.
- `compact` (line ~150) → same pattern against `pg.py:1830`.

So `export_markdown` is the most severe instance (bulk exfil) but not the only one — the claim's emphasis on `export_markdown` is about *impact*, not exclusivity.

## Why this is "for agents" specifically

The MCP server's own docstring (top of `reasons/mcp_server.py`) advertises `_find_db()` walking up from cwd or `REASONS_DB` — i.e., a process-wide, identity-less database binding. `_get_db()` (line ~40) caches one path in `_db`. There is no per-call identity, no context object, no middleware. Combined with the tool signatures, the trust boundary is "whoever can speak MCP inherits the process's full database view." For a human running `reasons-cli` in their own repo this is fine; for an agent running with restricted intent, it is an unconditioned full read.

## What would need to change / what the code doesn't yet show

- Each `@mcp.tool()` would need a `visible_to: list[str] | None = None` parameter threaded to `api.*`.
- Or the MCP server would need a per-session context (FastMCP supports context objects) that sets a default `visible_to` before `db_path=_get_db()`.
- Neither is visible in the first 400 lines of `reasons/mcp_server.py`, nor implied by any signature.

**Missing from observations:** the body of `reasons/api.py:2616-2622` (to confirm `visible_to` is forwarded into the pg backend, not just accepted); the body of `reasons/pg.py:_is_visible` (to confirm subset semantics hit by `test_list_nodes_multi_tag_requires_all`); and the remaining ~200 lines of `reasons/mcp_server.py` (400-600) to fully exclude a hidden auth/context wrapper. The signature-level evidence is strong but not exhaustive for a security conclusion.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Audit lines 400-600 to confirm no hidden FastMCP context object or middleware injects a default `visible_to` (the `export_markdown` tool at line 577 is visible, but `status`, `list_gated`, `topics`, `show_proposal` are not yet shown).
- [function] `reasons/api.py:export_markdown` — Confirm the body forwards `visible_to` into `export_network` so the protection is in place at the API layer (line 2616 docstring is visible, body is not).
- [function] `reasons/pg.py:_is_visible` — Read the exact subset-match predicate; whether it is strict inclusion (`visible_to ⊇ access_tags`) or intersection determines whether multi-tag beliefs are ever reachable via a partial scope.
- [function] `reasons/pg.py:export_network` — Verify how `visible_to` becomes a SQL predicate at lines 1342-1411, and whether nogoods are filtered with the same clause (the test `test_export_network_filters_nogoods` implies yes).
- [file] `reasons/cli.py` — Contrast `_parse_visible_to(args)` at line 1088 with `reasons/mcp_server.py:577`; the CLI already demonstrates the correct wiring pattern that MCP is missing.

## Beliefs

- `mcp-tools-omit-visible-to` — Every `@mcp.tool()` in `reasons/mcp_server.py` (search:47, show:61, explain:70, list_beliefs:84, trace, compact, export_markdown:577) declares no `visible_to` parameter, so no MCP caller can scope results to a tag set.
- `export-markdown-default-discloses-entire-network` — `reasons/mcp_server.py:577` calls `api.export_markdown(db_path=_get_db())` with `visible_to=None`, and `reasons/export_markdown.py:47` iterates `network.nodes.values()` with no filter, serializing all node text, sources, and edges into the returned markdown.
- `visible-to-enforcement-requires-explicit-argument` — In `reasons/pg.py`, gating is conditional on `visible_to is not None` (lines 666, 696, 775, 986, 1102, 1309, 1361, 1849, 2157); omitting the argument (the MCP default) is equivalent to "show everything."
- `access-tags-inherit-transitively` — `reasons/network.py:_inherit_access_tags` (line 204) and `_propagate_access_tags` (line 218) merge tag sets from all antecedents into derived nodes, so any belief downstream of a tagged premise carries the union of its ancestors' tags.
- `cli-threads-visible-to-mcp-does-not` — `reasons/cli.py:1088` passes `visible_to=_parse_visible_to(args)` into `api.export_markdown`, while `reasons/mcp_server.py:577` passes nothing, demonstrating the capability exists in the codebase but is unwired on the MCP surface.
- `export-markdown-respects-visible-to-when-supplied` — `tests/test_access_tags.py:281` (`test_export_markdown_respects_visible_to`) asserts that `api.export_markdown(visible_to=["public"], ...)` excludes a `finance`-tagged node from the markdown, confirming the protection is implemented and tested at the API layer only.
