---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Follow how invisible premises/children become omitted tree nodes instead of explicit errors.

## What the observations show

The exact tree-child traversal code is not included in the observations, so I cannot point to the precise branch that says “this child is invisible, skip it.” However, the observed tests and renderers show the intended contract clearly: invisible/OUT nodes are filtered or omitted at the output layer, and missing pieces are rendered as absent/omitted/fallback content rather than raised as exceptions.

### 1. Retrieval hides OUT nodes by default

`tests/test_hide_out.py` establishes that search, lookup, and compact all default to hiding OUT nodes:

- `TestSearchHidesOut::test_default_excludes_out` expects `premise-out` not to appear.
- `TestSearchHidesOut::test_include_out_shows_all` expects it to appear only with `include_out=True`.
- `TestLookupHidesOut::test_default_excludes_out` does the same for lookup.
- `TestCompactHidesOut::test_default_excludes_out_section` asserts `compact()` omits the entire `OUT (retracted)` section unless `include_out=True`.

When hidden OUT nodes are the only matches, the result is a normal empty result, not an error:

- `tests/test_hide_out.py:TestSearchHidesOut::test_no_results_when_only_out_matches` expects `"No results found"`.
- `tests/test_hide_out.py:TestLookupHidesOut::test_no_results_when_only_out_matches` expects `"No beliefs found"`.

So the first mechanism is simple: the query/render layer filters hidden nodes before the caller sees them.

### 2. The hidden-OUT count is visibility-aware

`tests/test_lookup_id_and_hidden_out.py` adds a second layer: visible OUT nodes can be counted and reported as hidden, but invisible OUT nodes must not enter that count.

- `HINT = "2 matching nodes are OUT; add --show-out"` defines the CLI hint for visible hidden OUT nodes.
- `TestHiddenOutNote::test_search_notes_hidden_out_in_every_format` at `tests/test_lookup_id_and_hidden_out.py:82` and `test_lookup_notes_hidden_out_in_every_format` at line 89 require the hint across formats while keeping OUT nodes out of stdout.
- `test_api_reports_hidden_ids` verifies `api.search(..., out_hidden=hidden)` and `api.lookup(..., out_hidden=hidden)` collect the hidden OUT ids.
- `TestHiddenCountMatchesShowOut` documents the invariant: the hidden count equals the OUT nodes that the same query returns with `include_out=True`.
- `test_invisible_out_nodes_are_not_counted` at `tests/test_lookup_id_and_hidden_out.py:115` creates an OUT node with `access_tags=["secret"]` and queries with `--visible-to public`. It asserts `"OUT" not in err` for both search and lookup. Because the node is ACL-invisible, it is omitted before the hidden-OUT hint is computed.

That is the closest observed mechanism to “invisible children become omitted nodes rather than explicit errors”: visibility filtering happens before counting/rendering. The literal word `invisible` is mostly a test term; the production path appears to be access-tag/`visible_to` filtering. The only production `invisible` match in the observations, `reasons/api.py:4748`, is a reason-type synonym list and is not evidence of the tree visibility logic.

### 3. Missing report/tree pieces become fallback text or omitted lines

`reasons/report_belief.py:_build_structured_report` is a concrete example of omission instead of raising:

- If there is no justification chain:

```python
if not explain_steps:
    lines.append("No justification chain available.")
```

- If there are no root premises:

```python
if not premises_data:
    lines.append("No root premises found.")
```

- For each justification step, child-like details are only emitted if present:

```python
ants = step.get("antecedents", [])
if ants:
    lines.append(...)
label = step.get("label", "")
if label:
    lines.append(...)
outlist = step.get("outlist", [])
if outlist:
    lines.append(...)
```

- For source evidence, missing chunks are either omitted or rendered as `*No matching source chunks found.*`.

So absent/invisible antecedents or premises do not trigger an explicit error; they become empty sections, omitted lines, or explanatory fallback prose.

### 4. Truncation uses omission summaries, not errors

The codebase repeatedly uses “omitted” summaries for truncated output:

- `reasons/compact.py:88` — `"... ({remaining} more nogoods omitted)"`
- `reasons/compact.py:108` — `"... ({remaining} more OUT nodes omitted)"`
- `reasons/compact.py:154` — `"... ({remaining} more IN nodes omitted)"`
- `reasons/derive.py:358` — `"... ({len(derived) - count} more derived conclusions omitted)"`
- `reasons/pg.py:1956`, `1976`, and `2021` duplicate the compact-style omissions.

Tests confirm this behavior:

- `tests/test_compact.py:76`, `:84`, `:95`, and `:112` assert the omission strings.
- `tests/test_derive.py:462` expects `"7 more derived conclusions omitted"`.
- `tests/test_derive.py:479` asserts no `"omitted"` text when the full section fits.

Also relevant to tree-style derivation filtering: `reasons/derive.py:480` and `:499` conditionally add nodes based on `premises_only`, `has_dependents`, and `need_depth`, and `reasons/derive.py:483` skips nodes with justifications when `premises_only` is set. That is consistent with “filter, don’t fail,” though the exact tree traversal is not shown.

## What is missing

The observations do not include the actual code that walks premise/child edges during tree rendering and checks whether a child is invisible. To verify the exact tree-node omission path, we would need the implementation of search/lookup/derive visibility filtering, likely around:

- `reasons/api.py` search/lookup functions that accept `include_out`, `out_hidden`, and `visible_to`.
- `reasons/derive.py` around the node-building and tree-output code near lines 420–510.
- Any tree/explain renderer that consumes justification antecedents and filters access-tagged nodes.

Without that code, the safest conclusion is: the observed system implements omission as a layered policy — first filter invisible/OUT nodes from retrieval, then render only visible data, then represent truncation with explicit “omitted” placeholders.

## Topics to Explore

- [file] `reasons/api.py` — Locate the search/lookup implementation around `include_out`, `out_hidden`, and `visible_to` to confirm the visibility filter order.
- [file] `reasons/derive.py` — Inspect the derivation/tree-building code around lines 420–510 for how filtered premises and children are skipped.
- [function] `reasons/report_belief.py:_build_structured_report` — Shows the fallback rendering pattern for missing justification chains, antecedents, premises, and source chunks.
- [file] `tests/test_lookup_id_and_hidden_out.py` — Best behavioral spec for invisible OUT nodes not being counted and visible OUT nodes being reported via `out_hidden`.
- [general] `access-control-visibility-filter` — How `access_tags`/`--visible-to` filtering interacts with truth-value filtering before output rendering.

## Beliefs

- `out-hidden-collector-excludes-invisible-nodes` — `api.search` and `api.lookup` expose `out_hidden`, and tests require ACL-invisible OUT nodes not to produce hidden-OUT hints.
- `out-nodes-hidden-by-default` — `api.search`, `api.lookup`, and `api.compact` exclude OUT nodes unless `include_out=True` is passed.
- `visibility-filtering-precedes-out-hint` — The hidden-OUT hint is computed from visible query results, so access-hidden OUT nodes are omitted from both output and the hint count.
- `derive-truncation-emits-omitted-summary` — `reasons/derive.py:358` appends a “… more derived conclusions omitted” line instead of raising when derived output is truncated.
- `report-belief-falls-back-on-missing-premises` — `_build_structured_report` emits “No justification chain available.” and “No root premises found.” instead of raising for absent report data.
