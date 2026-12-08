---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/build_wiki.py (37bc6551)

The diff is still relevant: the current file `reasons/build_wiki.py` contains exactly the post-change code — the new `_link`, `_links`, `_source_text`, `_format_sources`, `_used_by`, and `_out_reason` helpers, the extended `_format_node` signature (`truth`, `hidden`), the updated `build_wiki` signature with `truth`/`hidden`, and the index IN/OUT columns. The `used_by` usages in `reasons/api.py` (line 4072 importing `_used_by`, line 4079 populating `detail["used_by"]`) also match the change. Proceeding to Step 2.

The change solves a "thin page" problem: previously structured wiki pages only showed text, status, and antecedents, so a reader couldn't see provenance, the outlist (what a belief is *unless*), who uses a belief, or *why* an OUT node is retracted. The diff adds those views while preserving the `--visible-to` privacy contract by routing all ID rendering through `_links`, which counts hidden nodes instead of naming them, and by introducing a `used_by` field that supersedes the legacy `Supports` line on API-built pages (but not on model-written pages).

## Beliefs

- `links-prevents-hidden-node-names` — Every rendered ID list goes through `_links`, which filters out IDs in the `hidden` set and appends a count like "N hidden node(s)" instead of naming them; this is the invariant that keeps `--visible-to` pages from leaking hidden node IDs.

- `used-by-replaces-supports-on-api-pages` — `_format_node` emits "Used by (as antecedent)" / "Used by (in outlist)" lines and suppresses the legacy "Supports:" line whenever `node_detail["used_by"]` is present; `Supports` from `dependents` is only rendered when `used_by is None` (i.e., non-API/model-written pages).

- `out-reason-requires-truth-map` — A "Why OUT" line is produced only when `truth` (a full `{node_id: "IN"/"OUT"}` map) is passed to `_format_node`/`build_wiki` and the node's own `truth_value == "OUT"`; without `truth`, OUT nodes render exactly as before.

- `out-reason-classifies-retraction-kinds` — `_out_reason` labels a justification-less OUT node "retracted premise", a node with `metadata["_retracted"]` "retracted directly", and otherwise emits one "justification N:" segment per justification listing OUT antecedents (`antecedent OUT: …`) and IN outlist nodes (`unless-node IN: …`), falling back to "holds now (run \`reasons propagate\`)" if neither fails.

- `format-sources-composes-primary-and-add-source-rows` — `_format_sources` renders the node's own `source` (with `source_url` and `metadata["pinned_lines"]`) as the "**Source:**" line, then any `sources` rows added via add-source as "**Also sourced from:**", skipping rows whose `source_ref` equals or is empty/duplicate of the primary source.

- `build-wiki-index-shows-in-out-counts` — `build_wiki`'s index table gained IN and OUT columns computed from each grouped node's `node_details[…]["truth_value"]` (via `values.count('IN')` / `values.count('OUT')`), independent of the `truth` parameter.

## Maintenance signals

No maintenance signals detected (no existing beliefs surfaced by `reasons_search` for this area). Note that any pre-existing belief asserting the old `build_wiki(node_details, groups, output_dir, model, timeout, parallel)` or `_format_node(node_id, node_detail, node_to_page, all_details)` signatures, or the old `| Topic | Beliefs |` index format, would now be outdated.
