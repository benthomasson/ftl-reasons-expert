---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Explore whether missing-node references in an export are intentional (visibility filtering) or bugs (dangling IDs), and how downstream consumers should distinguish them.

## Verdict

In `reasons/export_markdown.py`, missing-node references are **not caused by visibility filtering**. The exporter writes every node in `network.nodes`:

- It sorts all nodes at line 48: `nodes = sorted(network.nodes.values(), ...)`.
- It loops over all of them at line 50 and writes a heading at line 61: `lines.append(f"### {node.id} [{status}] {btype}")`.
- It even preserves OUT nodes and relabels them `STALE` when retraction metadata exists at lines 52–54.
- Tests confirm this: `tests/test_export_markdown.py::test_retracted_node` expects `### a [OUT] OBSERVATION`, and `test_stale_metadata` expects `### a [STALE]`.

Visibility filtering exists elsewhere: `api.search`, `api.lookup`, and `api.compact` hide OUT nodes by default and expose `include_out` / `--show-out` behavior, as shown in `tests/test_hide_out.py` and `tests/test_lookup_id_and_hidden_out.py`. But `export_markdown` does not use that API path and has no `include_out`, `visible_to`, or access-tag logic. So a missing ID in this export is **not** an OUT-hiding artifact.

The practical answer is:

- A missing `Depends on` target is a **dangling inlist antecedent** and should be treated as a data-integrity bug.
- A missing `Unless` target may be **intentional** under SL outlist semantics: an absent outlist node is treated as OUT/not believed. `tests/test_outlist.py::TestOutlistBasic::test_outlist_node_not_in_network` explicitly validates this.
- A missing `Defeated by` target should not happen if the exporter is internally consistent, because the exporter only emits `Defeated by` when the target node exists and has `defeats_node` matching the current node.
- A missing `Affects` target in a nogood is also a dangling reference and should be flagged.

## How the exporter handles references

In `reasons/export_markdown.py`, the reference collection is uneven:

- `Depends on` is emitted from every justification antecedent without checking existence:
  - Lines 79–82 append every `j.antecedents` ID to `all_deps`.
  - Lines 92–93 print `- Depends on: ...`.
  - There is no `network.nodes.get(a)` check. A missing antecedent is therefore preserved as a dangling reference.

- `Unless` is emitted from outlist entries, including missing ones:
  - Line 84 does `o_node = network.nodes.get(o)`.
  - If `o_node` is missing, the `if o_node and ...` branch fails, and lines 90–91 append `o` to `all_unless`.
  - Lines 94–95 print `- Unless: ...`.
  - This means the export cannot distinguish an intentionally absent outlist node from a dangling outlist ID. That is semantically acceptable for outlist defaults, but ambiguous for consumers.

- `Defeated by` requires the target to exist:
  - Lines 85–89 only add to `all_defeaters` when `o_node` exists and `o_node.metadata.get("defeats_node") == node.id`.
  - Lines 96–99 print `- Defeated by: ...`.
  - Therefore, if a consumer sees a `Defeated by` ID that has no corresponding `### <id>` claim heading, the export or source network is inconsistent.

- Nogood `Affects` is not validated:
  - Line 124 prints `- Affects: {', '.join(ng.nodes)}` without checking whether each ID exists in `network.nodes`.

The `export_card` implementation does not emit per-node references; it only reports aggregate counts such as `beliefs_out` in frontmatter. So dangling-reference ambiguity is primarily a `beliefs.md` / `export_markdown` issue.

## How downstream consumers should distinguish

Downstream consumers should parse the claim headings first:

```text
### <node-id> [<status>] <beliefs-type>
```

This is produced at `reasons/export_markdown.py` line 61. Build a set of all exported claim IDs, including `[OUT]` and `[STALE]` headings. Do not assume only `[IN]` nodes are real.

Then resolve references as follows:

1. `Depends on: <id>`:
   - If `<id>` is not in the claim ID set, report it as a **dangling inlist antecedent**. This is likely a bug or corrupt source network.
   - Do not excuse it as visibility filtering, because `export_markdown` exports all nodes.

2. `Unless: <id>`:
   - If `<id>` is not in the claim ID set, treat it as an **absent outlist condition**, not automatically as a bug.
   - Per `tests/test_outlist.py::TestOutlistBasic::test_outlist_node_not_in_network`, missing outlist nodes are valid and mean “not currently believed.”
   - If strict closure is required, report it as `unresolved-outlist`, but not as `dangling-inlist`.

3. `Defeated by: <id>`:
   - If `<id>` is not in the claim ID set, treat it as an **export inconsistency**. The exporter only emits this line when the target node exists and has matching defeater metadata.

4. Nogood `Affects: <id>`:
   - If `<id>` is not in the claim ID set, report it as a **dangling nogood reference**.

5. Compare the number of parsed claim headings against the `node_count` frontmatter value:
   - `export_markdown` sets `node_count=len(network.nodes)` at line 18 and writes it into frontmatter at line 27.
   - Since the exporter writes every node, a count mismatch indicates truncation, parser error, or an externally filtered export, not normal OUT visibility filtering.

6. Do not apply `api.search` / `api.lookup` “hidden OUT” rules to the markdown export:
   - The query APIs hide OUT nodes by default and expose `--show-out`; the markdown export does not.
   - A `Depends on` target may appear later in the file because OUT nodes are sorted after IN nodes, so resolve against the whole file, not just “seen so far.”

## Caveats / missing evidence

The observations do not include:

- `reasons/network.py`, so we cannot see whether normal APIs can create missing inlist antecedents or whether validation happens earlier.
- The `network.json` export/import implementation, so we cannot confirm whether JSON export preserves or repairs dangling references.
- Any `export_markdown` test for dangling antecedents, dangling outlist entries, or dangling nogood `Affects` entries.
- The `access_tags` / `visible_to` implementation details. `tests/test_lookup_id_and_hidden_out.py::test_invisible_out_nodes_are_not_counted` covers query visibility, not export visibility.

Also, the provided grep result reports zero matches for `hide_out|hidden|visibility|access_tag|outlist|dangling|missing`, but the supplied test contents clearly contain terms like `hidden`, `include_out`, `outlist`, and `dangling`. That grep summary appears unreliable and should not be used as evidence.

## Topics to Explore

- [file] `reasons/export_markdown.py` — Inspect the exact reference-collection logic for `Depends on`, `Unless`, `Defeated by`, and nogood `Affects`.
- [file] `tests/test_outlist.py` — Understand why absent outlist nodes are semantically valid and how outlist propagation treats them.
- [file] `tests/test_hide_out.py` — Compare query-level OUT hiding with the markdown exporter, which includes OUT and STALE nodes.
- [function] `reasons/network.py:_propagate` — See how dangling reverse dependents are warned and skipped; the exporter lacks an analogous validation path.
- [general] `network-json-schema` — Determine whether `network.json` is the authoritative place to resolve references and whether it includes visibility or filtering metadata.

## Beliefs

- `export-markdown-includes-out-and-stale-nodes` — `export_markdown` writes every `network.nodes` entry and only relabels OUT nodes as STALE when retraction metadata exists.
- `export-markdown-does-not-filter-by-visibility` — `export_markdown` has no `include_out`, `visible_to`, or access-tag filtering; query-level OUT hiding is implemented in `api.search` / `api.lookup` / `api.compact`.
- `missing-inlist-antecedents-are-exported-without-validation` — `all_deps` appends every justification antecedent without checking `network.nodes`, so missing inlist IDs appear as `Depends on` references.
- `missing-outlist-nodes-are-semantically-valid` — An absent outlist node is treated as OUT/not believed in `tests/test_outlist.py`, and `export_markdown` emits it as an `Unless` reference.
- `defeated-by-requires-existing-node` — `export_markdown` only emits `Defeated by` when the outlist target exists and has `defeats_node` matching the current node.
