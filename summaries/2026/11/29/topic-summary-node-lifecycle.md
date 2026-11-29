---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How summary nodes are created, validated (`label != "summarizes"` guard in compact.py), and invalidated when their covered set changes.

## How summary nodes work

### 1. Creation

A summary node is created through `Network.summarize` (or its Postgres analogue `pg.summarize`). From `reasons/network.py` around lines 797–801 we can see the essential wiring:

```python
label="summarizes",
...
metadata={"summarizes": list(over)},
```

The same shape appears in `reasons/pg.py` around lines 1752–1764:

```python
metadata = {"summarizes": list(over)}
...
"VALUES (%s, %s, 'SL', %s, '[]', 'summarizes')",
```

So a summary is:

- A normal node whose id is chosen by the caller (`summary-abc`, `s`, …).
- Backed by a single `Justification` whose **`type` is `"SL"`** but whose **`label` is `"summarizes"`**. The SL antecedents are exactly the `over=[...]` set. This is confirmed by `tests/test_summarize.py:test_summary_depends_on_covered_nodes`:
  ```python
  j = net.nodes["s"].justifications[0]
  assert j.type == "SL"
  assert set(j.antecedents) == {"a", "b"}
  ```
- Carries `metadata["summarizes"] = list(over)` on the summary node itself (`test_create_summary`, line 28).
- Causes every covered node to gain `metadata["summarized_by"]` containing the summary id (`test_covered_nodes_get_metadata`).
- Returns a dict `{"summary_id", "truth_value", "over"}` from `Network.summarize` and `api.summarize`.

Input validation lives in `Network.summarize` (visible only via tests):
- `test_nonexistent_node_raises` → `KeyError` if any id in `over` is not present.
- `test_duplicate_summary_raises` → `ValueError` if a summary with that id already exists.

The summary is not a SUM/GF justification in the Doyle sense despite the module docstring mentioning SUM/GF — the implementation reuses an ordinary SL justification and *tags* it with `label="summarizes"`.

### 2. Validation — the `label != "summarizes"` guard in `reasons/compact.py`

The guard at `reasons/compact.py:143`:

```python
for j in node.justifications:
    if j.antecedents and j.label != "summarizes":
        deps = f" <- {', '.join(j.antecedents)}"
        break
```

is **purely presentational**, not a data-integrity check. It governs how the `<- antecedents` suffix is rendered.

For a summary node, its summarization justification has antecedents (the covered nodes) and `label="summarizes"`. Without the guard, the summary line would print something like:

```
- [summary] s: Summary <- a, b (covers 2 nodes)
```

which would double-communicate the same relationship: the antecedents (`a, b`) and the `covers 2 nodes` suffix (from `sum_info`, line 148–149) describe the same set. The guard makes the renderer skip that justification and pick the *first non-summarizing* justification with antecedents instead. Combined with:

```python
is_summary  = bool(node.metadata.get("summarizes"))     # line 139
prefix      = "[summary] " if is_summary else ""        # line 140
sum_info    = f" (covers {len(summarizes)} nodes)" ... # line 149
```

the result is that summaries display the human-meaningful `[summary] s: ... (covers N nodes)` form, and any genuinely *derived* summary would fall back to `<- dep` only if it also had a non-summarizes justification.

The other compact-side validation is the covered-set computation at lines 116–131:

```python
covered_by_summary: set[str] = set()
summary_nodes, regular_nodes = [], []
for node in in_nodes:                 # only IN nodes
    summarizes = node.metadata.get("summarizes")
    if summarizes:
        summary_nodes.append(node)
        for covered_id in summarizes:
            covered_by_summary.add(covered_id)
    else:
        regular_nodes.append(node)

visible_nodes = summary_nodes + [
    n for n in regular_nodes if n.id not in covered_by_summary
]
```

This is what makes summaries actually *hide* their covered nodes, and the count of hidden nodes appears at line 136 (`hidden_count`) and is printed near line 152 (`"... nodes hidden by summaries"`).

### 3. Invalidation when the covered set changes

Invalidation is **implicit** — it falls out of the fact that the summary is a plain SL node whose antecedents are the covered set. There is no separate "recompute summaries" pass.

- **Summary flips OUT:** `tests/test_summarize.py:test_summary_out_when_covered_node_out` — retracting `a` (a covered node) causes `net.nodes["s"].truth_value == "OUT"` because the single SL justification loses an antecedent. Standard belief-network propagation does the work.
- **Summary flips back IN:** `test_summary_restored_when_covered_restored` — re-asserting `a` restores the summary to `IN`.
- **Hiding stops when the summary is OUT:** In `compact.py`, `covered_by_summary` is populated *only* from `in_nodes` (line 116 starts with `covered_by_summary: set[str] = set()` and iterates `in_nodes` at line 118). An OUT summary is not in `in_nodes`, so its covered ids are never added, and the previously-hidden nodes reappear in the IN section. This is exactly what `test_out_summary_does_not_hide` checks: after `retract("a")` the summary is OUT, and `"b:"` still appears in the compact output.
- **Persistence:** `tests/test_summarize.py:TestSummarizePersistence.test_round_trip` shows the same behavior survives a `Storage.save`/`load` round-trip — the summary's justification and metadata are persisted, and cascade invalidation still works after reload. `reasons/pg.py:1986–2014` mirrors the compact logic for the SQL-backed path, so the same rules hold there.

### What the observations don't show

- The full body of `Network.summarize` and `pg.summarize` — only fragments (`network.py:797`, `pg.py:1752–1764`) and a handful of behavioral tests. In particular the exact `KeyError`/`ValueError` guards and how `summarized_by` is written into covered nodes are inferred from `tests/test_summarize.py`, not seen directly.
- Where (or whether) `metadata["summarized_by"]` on covered nodes is *removed* if a summary is later deleted or the covered set changes. `compact.py` never reads `summarized_by`, so it doesn't matter for rendering, but the lifecycle is not in these observations.

## Topics to Explore

- [function] `reasons/network.py:summarize` — Read the full implementation to see the exact validation (`KeyError`/`ValueError`), the `described_by`/`summarized_by` bookkeeping on covered nodes, and the returned result dict.
- [function] `reasons/network.py:retract` — The retraction routine is what propagates through the summary's SL justification and drives the summary OUT; understand the general belief-network invalidation here.
- [file] `reasons/pg.py` — The SQL-backed parallel implementation: `summarize` around line 1752 and the compact renderer around 1986–2014 should be checked for exact parity with `network.py`/`compact.py`.
- [general] `summarized_by-metadata-lifecycle` — Search for where `summarized_by` is written and (if anywhere) cleaned up, since the observations do not show removal on invalidation or deletion.
- [file] `tests/test_summarize.py` — Acts as the behavioral spec for creation, validation, compact hiding, persistence, and API surface; worth a full read once the implementations are in view.

## Beliefs

- `summary-uses-sl-justification` — A summary node is created with one `Justification(type="SL", label="summarizes", antecedents=over)` plus `metadata["summarizes"] = list(over)` on the node (network.py:797–801, pg.py:1752–1764).
- `summarizes-label-guard-prevents-duplicate-dependency-rendering` — The `j.label != "summarizes"` check at `reasons/compact.py:143` only influences which antecedents get printed as `<- ...`, so the summary's own summarizing justification is not rendered when `(covers N nodes)` already conveys the same set.
- `covered-node-invalidates-summary` — Retracting any node in a summary's covered set drives the summary OUT via ordinary SL propagation, and re-asserting restores it (tests: `test_summary_out_when_covered_node_out`, `test_summary_restored_when_covered_restored`).
- `out-summary-does-not-hide-covered` — Because `covered_by_summary` at `reasons/compact.py:116–124` is populated only from `in_nodes`, an OUT summary leaves its covered nodes visible in the IN section (`test_out_summary_does_not_hide`).
- `summarize-raises-on-missing-or-duplicate` — `Network.summarize` raises `KeyError` for a covered id not present in the network and `ValueError` for a duplicate summary id (`test_nonexistent_node_raises`, `test_duplicate_summary_raises`).
