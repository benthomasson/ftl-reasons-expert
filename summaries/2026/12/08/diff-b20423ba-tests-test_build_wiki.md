---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_build_wiki.py (b20423ba)

Relevant — the added `TestProvenanceFormat` and `TestProvenanceApi` classes are still present in the current `tests/test_build_wiki.py`, and the current `_format_node` / `build_wiki` implementations expose the exact provenance behaviors these tests exercise.

The tests lock down formatting invariants for wiki provenance: source lines, multi-justification rendering, `used_by` role distinctions, `Why OUT` explanations, hidden-node handling, and cross-page link integrity.

## Beliefs

- `wiki-source-rendering-uses-pinned-lines` — Wiki source provenance renders the primary source with its URL and `pinned_lines` metadata as `(lines A-B)`, and lists supplementary `sources` under `**Also sourced from:**`.
- `wiki-justification-formatting-depends-on-count` — A single justification renders as top-level `**Depends on:**` / `**Unless:**`, while multiple justifications render one `**Justification N:**` line per justification and mark the `supporting_justification` as `(active)`.
- `wiki-used-by-renders-role-specific-links` — When `used_by` is present, wiki nodes show separate `**Used by (as antecedent):**` and `**Used by (in outlist):**` lines and suppress the generic `**Supports:**` line; hidden dependents are filtered or counted, never named.
- `wiki-why-out-explains-out-status` — OUT nodes with `truth` context get a `**Why OUT:**` line explaining retractions and, per justification, which antecedent is OUT or which unless-node is IN; IN nodes do not get this line.
- `wiki-cross-page-links-resolve-to-existing-anchors` — Generated wiki links must target an existing markdown page and an anchor matching a `### node-id` heading; the tests validate this across all generated pages.

## Maintenance Signals

No maintenance signals detected.
