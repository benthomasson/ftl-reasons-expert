---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How `metadata["summarizes"]` hides regular IN nodes while always keeping summary nodes visible.

## How `metadata["summarizes"]` hides regular IN nodes while keeping summary nodes visible

The short version: a summary node stores the IDs it covers in its own `metadata["summarizes"]` list. Compact rendering treats any node with a non-empty `metadata["summarizes"]` as a summary node, builds a hidden-set from those lists, and then suppresses ordinary IN nodes whose IDs appear in that hidden-set while exempting the summary nodes themselves.

### 1. Summary creation records coverage on the summary node

When a summary is created, the summary node gets `metadata = {"summarizes": list(over)}`:

- `reasons/network.py:797-801`
- `reasons/pg.py:1752`
- `reasons/pg.py:1764` also inserts the special `'summarizes'` label in SQL storage.

The summary node also gets an SL justification whose antecedents are the covered nodes. Tests confirm this in `tests/test_summarize.py`:

- `test_summary_depends_on_covered_nodes`
- `test_create_summary`
- `test_round_trip`

Covered nodes may also get `metadata["summarized_by"]`, but compact’s hiding logic is driven by the summary node’s `metadata["summarizes"]`, not by the covered nodes’ back-reference metadata.

### 2. Compact builds a hidden-set from active summary nodes

In `reasons/compact.py:120-123`:

```python
summarizes = node.metadata.get("summarizes")
if summarizes:
    for covered_id in summarizes:
        ...
```

That loop collects or marks the covered node IDs as hidden. The PostgreSQL compact path mirrors the same logic at `reasons/pg.py:1986-1989`.

The tests define the expected behavior:

- `tests/test_summarize.py::test_summary_replaces_covered_in_compact` — covered nodes `a` and `b` disappear, uncovered node `c` remains.
- `tests/test_summarize.py::test_out_summary_does_not_hide` — if the summary is OUT, covered nodes are not hidden.

So the hiding set is only meaningful for summaries that are active in the IN portion of compact output.

### 3. Summary nodes are exempted from the hiding set

`reasons/compact.py:139` sets:

```python
is_summary = bool(node.metadata.get("summarizes"))
```

`reasons/pg.py:2005` mirrors this. This flag distinguishes a summary node from a regular node:

- A regular covered node has no `metadata["summarizes"]`, so `is_summary` is false.
- A summary node has non-empty `metadata["summarizes"]`, so `is_summary` is true.

The exact skip condition between lines 139 and 143 is not included in the observation, but the matched lines and tests show the intended behavior: when a node ID is in the hidden-set, compact skips it only if it is not a summary node. That is why regular IN nodes covered by a summary disappear, while the summary node itself remains visible.

### 4. The summary node stays visible and reports how much it covers

After the hiding decision, compact reads `metadata["summarizes"]` again to annotate the summary:

- `reasons/compact.py:148-149`
- `reasons/pg.py:2013-2014`

```python
summarizes = node.metadata.get("summarizes", [])
sum_info = f" (covers {len(summarizes)} nodes)" if summarizes else ""
```

Tests assert this behavior:

- `tests/test_summarize.py::test_covers_count_shown` expects `"covers 2 nodes"`.
- `tests/test_summarize.py::test_hidden_count_shown` expects `"hidden by summaries"`.

### 5. The special `summarizes` justification is suppressed in compact output

Compact also avoids exposing the covered node IDs through the summary node’s justification antecedents:

- `reasons/compact.py:143` — `if j.antecedents and j.label != "summarizes":`
- `reasons/pg.py:2009` — same check.

So even though the summary node has an SL justification over the covered nodes, compact does not print that justification’s antecedent list as part of the summary display. This prevents hidden regular IN nodes from leaking through the summary’s justification details.

### Important nuance

`reasons/metadata.py` is about network-level export/storage metadata, not per-node `metadata["summarizes"]`. The relevant metadata is attached to individual nodes by `Network.summarize` / PostgreSQL summarize logic, then read by the compact rendering paths in `reasons/compact.py` and `reasons/pg.py`.

The observations do not include the exact line that compares `node.id` against the hidden-set and branches on `is_summary`, but the matched lines plus `tests/test_summarize.py` make the mechanism clear.

## Topics to Explore

- [file] `reasons/compact.py` — Full compact render loop around lines 120-149, including the exact hidden-set skip condition and summary annotation output.
- [function] `reasons/network.py:Network.summarize` — How summary nodes are created, how the `summarizes` metadata is attached, and how the special SL justification is built.
- [file] `reasons/pg.py` — PostgreSQL mirror of summary persistence and compact rendering around lines 1752, 1764, 1986-2014.
- [file] `tests/test_summarize.py` — Behavioral tests for hiding covered nodes, OUT-summary behavior, and compact annotations.
- [general] `summarizes-vs-summarized_by` — Explore the difference between the summary node’s forward coverage list and the covered nodes’ back-reference metadata.

## Beliefs

- `summary-node-metadata-summarizes-drives-compact-hiding` — Compact reads `metadata["summarizes"]` from summary nodes to decide which covered node IDs are hidden.
- `summary-nodes-are-exempt-from-summary-hiding` — Nodes with non-empty `metadata["summarizes"]` are identified via `is_summary` and are not suppressed by the summary hiding set.
- `out-summaries-do-not-hide-covered-nodes` — If a summary node is OUT, its covered nodes are not hidden in compact output.
- `summarizes-justification-is-suppressed-in-compact` — Compact skips justification rendering for justifications labeled `"summarizes"` to avoid exposing covered node IDs through antecedents.
- `pg-compact-mirrors-sqlite-compact-summary-logic` — The PostgreSQL compact path duplicates the same `summarizes` hiding and “covers N nodes” annotation behavior.
