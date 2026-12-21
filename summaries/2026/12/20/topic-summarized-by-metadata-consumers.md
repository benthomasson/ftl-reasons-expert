---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Grep for `summarized_by` to see how compact output actually elides nodes; the summary's value is only realized by those readers.

# `summarized_by`: the back-pointer that compact never reads

## 1. What the grep actually surfaces

`summarized_by` has exactly **eight** occurrences in the codebase, and they split cleanly into two writers and a handful of test readers:

**Writers (production code):**
- `reasons/network.py:806–809` — inside the in-memory/SQLite `Network` summarize flow: `covered = self.nodes[nid].metadata.get("summarized_by", [])` … `self.nodes[nid].metadata["summarized_by"] = covered`. It's a read-modify-write: each *covered* node gets the summary's id appended to a list in its metadata.
- `reasons/pg.py:1788–1791` — the Postgres twin does the identical dance (`meta.get("summarized_by", [])` … `meta["summarized_by"] = covered`), i.e., the logic is duplicated per storage backend rather than shared.

**Readers (tests only):**
- `tests/test_summarize.py:66–67` — `test_covered_nodes_get_metadata` pins the creation contract (`"s" in net.nodes["a"].metadata["summarized_by"]`).
- `tests/test_summarize.py:157` — the `Storage` round-trip proves the back-pointer survives save/load.
- `tests/test_pg.py:1180` — the PG equivalent.

That's the whole story of `summarized_by`: it is **write-only in production code**. Nothing at runtime ever consumes it.

## 2. The twist: compact elides via `summarizes`, not `summarized_by`

Despite the framing of the task, `compact()` never touches `summarized_by`. The elision engine in `reasons/compact.py` keys off the *forward* pointer, `summarizes`, stored on the summary node itself. Section 3 (`reasons/compact.py:114–133`) does this:

```python
for node in in_nodes:                       # line 119
    summarizes = node.metadata.get("summarizes")
    if summarizes:
        summary_nodes.append(node)
        for covered_id in summarizes:
            covered_by_summary.add(covered_id)
    else:
        regular_nodes.append(node)

visible_nodes = summary_nodes + [           # line 128 — the actual elision
    n for n in regular_nodes if n.id not in covered_by_summary
]
```

So the relation is denormalized into two halves:

| Key | Lives on | Role | Who reads it |
|---|---|---|---|
| `summarizes` | the summary node | authoritative forward pointer | `reasons/compact.py:compact` (lines 120, 148) |
| `summarized_by` | each covered node | reverse index / back-pointer | tests only, today |

The grep is therefore a slight misdirection: it shows you where the *contract's mirror image* is stamped, while the elision logic itself consults the other key. Both halves are persisted by both backends, but only one is load-bearing for rendering.

## 3. Why the elision is safe

Two details make "hide covered nodes behind a summary" non-lossy:

1. **Only IN nodes participate** (`reasons/compact.py:115–126`). A summary that has gone OUT lands in the OUT partition and never contributes to `covered_by_summary`, so its covered nodes stay visible. That's exactly what `test_out_summary_does_not_hide` in `tests/test_summarize.py` pins: after `net.retract("a")`, node `b` still appears in the IN section.
2. **Truth-value coupling via an SL justification.** `net.summarize` attaches an SL justification over the covered nodes (`test_summary_depends_on_covered_nodes`: `j.type == "SL"`, `antecedents == {"a", "b"}`). Retract any covered node → summary goes OUT (`test_summary_out_when_covered_node_out`); re-assert it → summary comes back IN (`test_summary_restored_when_covered_restored`). So an IN summary *certifies* all its covered nodes are IN — compact can never hide a node behind a stale summary. Compact also suppresses the summarization justification from the dependency rendering via the `j.label != "summarizes"` check at `reasons/compact.py:143`, so covered ids don't leak back into the summary's `<- deps` display.

Note also that the OUT and Nogood sections (lines 79–112) do no summary filtering at all — elision is exclusively an IN-section behavior.

## 4. Where the value is realized — and by whom

`summarize()` doesn't shrink anything: covered nodes are still stored, truth-maintained, and persisted (`tests/test_summarize.py:157`, `tests/test_pg.py:1180`). The payoff — one `[summary] s: … (covers 2 nodes)` line replacing N lines under a fixed chars/4 token budget — materializes **only when a renderer honors the metadata**. Mechanically, the elision filter runs *before* the budget loop (`reasons/compact.py:128–133` vs. the loop at 138–158), so hidden nodes consume zero budget; that freed budget is the entire ROI.

Within the observed code, the one renderer that realizes this value is `reasons/compact.py:compact`, whose docstring targets "CLAUDE.md files or LLM context windows." The reachable paths to it are thin: `api.compact` (exercised end-to-end by `test_summarize_affects_compact` in `tests/test_summarize.py`) and the legacy shim `reasons_lib/compact.py`, a 3-line `from reasons.compact import *` re-export implying external importers.

`summarized_by` serves the *opposite* direction of reader: something holding a covered node (an API response, a dump) could learn "you're folded into `s`" without scanning for summaries. No production code does that yet — it's a forward-compatibility hook, and the tests exist to keep that contract honest across refactors and both backends.

Finally, compact is epistemically transparent about eliding: the header counts all tracked nodes (line 54), summary lines report `(covers N nodes)` (line 149), and a footer reports `(N nodes hidden by summaries)` (lines 160–161) — distinct from the budget-driven `(... more IN nodes omitted)` line, so a reader can tell "hidden by summary" apart from "cut for budget."

## 5. What the observations can't tell you

- **The consumers grep is broken.** `grep_compact_consumers` searched for `compact` and returned **0 matches**, which contradicts the very files we just read (they mention `compact` throughout). That grep was clearly mis-scoped, so production callers of `compact()` cannot be enumerated from these observations; `api.compact` is known only indirectly via the test.
- **The `summarize` bodies weren't shown.** We saw only grep lines 806/809 and 1788/1791. Whether `summarized_by` appends dedupe, and whether anything ever *removes* a back-pointer (e.g., when a summary is deleted or permanently OUT), is unknown. A stale `summarized_by` can't affect compact — it never reads it — but would mislead any future consumer of the reverse index.
- **Nested summaries are unhandled/untested.** `visible_nodes` (line 128) adds *all* `summary_nodes` unconditionally; the covered-filter applies only to `regular_nodes`. A summary covered by another summary would still render alongside its parent.
- `reasons/api.py` itself was never read; the summarize result contract (`summary_id`, `truth_value`, `over`) is inferred from `test_summarize_api`.

## Topics to Explore

- [function] `reasons/network.py:summarize` — We only saw lines 806–809 via grep; read the full method to verify it sets `summarizes` on the summary node, appends without duplicates, and check whether `summarized_by` is ever cleaned up.
- [function] `reasons/api.py:compact` — The API-layer entry point exercised by `test_summarize_affects_compact`; likely the production consumer that injects compact output into CLAUDE.md / LLM context windows.
- [general] `compact-consumers` — The consumers grep returned zero matches (mis-scoped); re-run it properly to find who actually calls `compact()` outside of tests.
- [general] `summarized_by-staleness` — Whether retracting or deleting a summary strips back-pointers from covered nodes; stale entries are invisible to compact but would mislead future readers of the reverse index.
- [general] `nested-summaries` — compact includes all `summary_nodes` in `visible_nodes` unconditionally (`reasons/compact.py:128`), so a summary-of-summary renders next to its parent; no test pins this behavior.

## Beliefs

- `compact-elides-via-summarizes-not-summarized-by` — `reasons/compact.py:compact` builds its hidden-node set exclusively from `metadata["summarizes"]` on IN summary nodes (lines 116–131); it never reads `summarized_by`.
- `summarized_by-is-write-only-in-production` — The only non-test references to `summarized_by` are read-modify-writes in `reasons/network.py:806–809` and `reasons/pg.py:1788–1791`; every read of the key is a test assertion.
- `summarize-attaches-sl-justification-over-covered-nodes` — `net.summarize` gives the summary node an SL justification (label `"summarizes"`) whose antecedents are the covered nodes, so retracting any covered node forces the summary OUT.
- `out-summary-stops-elision` — compact applies summary-based elision only within the IN section, so an OUT summary leaves its still-IN covered nodes visible (`test_out_summary_does_not_hide`).
- `compact-reports-elision-to-reader` — compact output always accounts for hidden content: the header counts all nodes, summary lines show `(covers N nodes)`, and a `(N nodes hidden by summaries)` footer distinguishes summary elision from budget truncation.
