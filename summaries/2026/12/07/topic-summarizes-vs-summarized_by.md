---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explore the difference between the summary node’s forward coverage list and the covered nodes’ back-reference metadata.

## Difference between forward coverage and back-references

The two fields describe the same summary relationship from opposite directions.

### 1. Summary node’s forward coverage list: `metadata["summarizes"]`

A summary node owns a forward list of the node IDs it covers:

- `Network.summarize(...)` is defined at `reasons/network.py:768`.
- The summary node stores the covered node IDs under `metadata["summarizes"]`.
- The tests confirm this directly:
  - `net.nodes["summary-abc"].metadata["summarizes"] == ["a", "b", "c"]` in `tests/test_summarize.py`.

So the direction is:

```text
summary node -> [covered node IDs]
```

This list is the forward, summary-owned view of coverage.

### 2. Covered nodes’ back-reference metadata: `metadata["summarized_by"]`

Each covered node stores the reverse reference: which summary node(s) cover it.

- `reasons/network.py:804-809` explicitly marks summarized nodes:
  - reads `metadata.get("summarized_by", [])`
  - appends `summary_id` if it is not already present
  - writes the list back into `metadata["summarized_by"]`
- The tests confirm this:
  - `"s" in net.nodes["a"].metadata["summarized_by"]`
  - `"s" in net.nodes["b"].metadata["summarized_by"]`
  - in `tests/test_summarize.py`, `test_covered_nodes_get_metadata`.

So the direction is:

```text
covered node -> [summary node IDs]
```

### 3. The practical difference: `compact()` consumes the forward list, not the back-references

The clearest behavioral difference is in `reasons/compact.py:116-129`.

`compact()` builds `covered_by_summary` from the summary nodes’ forward lists:

```python
summarizes = node.metadata.get("summarizes")
if summarizes:
    summary_nodes.append(node)
    for covered_id in summarizes:
        covered_by_summary.add(covered_id)
```

Then it hides covered regular nodes:

```python
visible_nodes = summary_nodes + [
    n for n in regular_nodes if n.id not in covered_by_summary
]
```

So compact output visibility is driven by the summary’s forward `summarizes` list.

The observed compact logic also uses the forward list to display the coverage count:

- `reasons/compact.py:148-149`:
  ```python
  summarizes = node.metadata.get("summarizes", [])
  sum_info = f" (covers {len(summarizes)} nodes)" if summarizes else ""
  ```

Within the observed `compact()` logic at `reasons/compact.py:116-149`, the covered nodes’ `summarized_by` metadata is not used. That metadata answers a reverse question: “Given this node, which summaries cover it?” It is useful for provenance or reverse lookup, but it is not what currently hides nodes in compact output.

### 4. Coverage metadata is not what maintains summary truth

The summary’s truth value is maintained through its justification, not through `summarizes` or `summarized_by`.

Tests show the summary is created with an `SL` justification over the covered nodes:

- `tests/test_summarize.py::test_summary_depends_on_covered_nodes`
  ```python
  j = net.nodes["s"].justifications[0]
  assert j.type == "SL"
  assert set(j.antecedents) == {"a", "b"}
  ```

And retracting a covered node retracts the summary:

- `tests/test_summarize.py::test_summary_out_when_covered_node_out`
- `tests/test_summarize.py::test_summary_restored_when_covered_restored`

So there are really two related but distinct structures:

1. **Semantic dependency:** summary node’s `SL` justification over covered nodes.
2. **Coverage/presentation metadata:** `summarizes` and `summarized_by`.

The metadata lists are not the truth-maintenance mechanism; they describe the abstraction/coverage relationship used by compact presentation and provenance.

### 5. Both directions must be kept consistent and are persisted

`Network.summarize(...)` must update both sides:

- forward list on the summary node
- back-reference list on each covered node

Persistence tests verify both survive a save/load round trip:

- `tests/test_summarize.py::TestSummarizePersistence::test_round_trip`
  ```python
  assert loaded.nodes["s"].metadata["summarizes"] == ["a", "b"]
  assert "s" in loaded.nodes["a"].metadata["summarized_by"]
  ```

If only `summarizes` existed, compact hiding could still work, but reverse provenance would be missing. If only `summarized_by` existed, the current compact logic would not hide covered nodes because it reads `summarizes`.

One detail not visible in the provided snippets is the exact line inside `Network.summarize` that writes the forward `metadata["summarizes"]` list. The tests confirm the resulting invariant, but the exact assignment is not shown in the observation set.

## Topics to Explore

- [function] `reasons/network.py:summarize` — Read the full implementation to see exactly where `summarizes` is written and how it is kept consistent with `summarized_by`.
- [function] `reasons/compact.py:compact` — Follow the visibility and hiding logic that consumes `metadata["summarizes"]`.
- [file] `tests/test_summarize.py` — The tests encode the expected invariants for forward coverage, back-references, compact hiding, persistence, and truth cascading.
- [function] `reasons/api.py:summarize` — See how the public API wrapper persists or delegates the summary relationship.
- [general] `many-to-many-summary-coverage` — Investigate whether one covered node can be referenced by multiple summaries and how `summarized_by` supports that.

## Beliefs

- `summary-forward-coverage-is-stored-in-summarizes` — A summary node stores covered node IDs under `metadata["summarizes"]`.
- `covered-nodes-store-backrefs-in-summarized-by` — Each covered node stores summary IDs under `metadata["summarized_by"]`, appending without duplicating the same summary ID.
- `compact-uses-forward-coverage-to-hide-covered-nodes` — `compact()` builds `covered_by_summary` from `summarizes` and filters regular nodes against it; the observed compact code does not read `summarized_by`.
- `summary-truth-is-driven-by-sl-justification-not-coverage-metadata` — Summary IN/OUT state follows the `SL` justification over covered nodes, not the `summarizes` or `summarized_by` lists.
- `summarize-persists-both-coverage-directions` — The persistence round-trip test asserts both `summarizes` and `summarized_by` survive save/load.
