---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: The original paper's SL / SUM / GF taxonomy; useful for deciding whether the remaining justification kinds are implemented or only planned (`tests/test_summarize.py:3`).

## The taxonomy and implementation status

`tests/test_summarize.py:3` gives the only observed design note for Doyle’s abstraction justifications:

> “Doyle’s SUM/GF justifications let you abstract away internal details. A summary node replaces a group of nodes in compact output.”

That note distinguishes the paper’s **SL / SUM / GF** taxonomy from what the code actually implements.

| Kind | Paper-level role | In this codebase |
|---|---|---|
| **SL** | Support-list justification: a node is IN iff all `inlist` antecedents are IN and all `outlist` nodes are OUT. | **Implemented.** `reasons/__init__.py:11` defines SL; `reasons/network.py:979-982` evaluates `SL`/`CP` justifications; `reasons/__init__.py:19` documents `type` as `"SL"` or `"CP"`. |
| **SUM** | Summary/abstraction justification: a summary node stands in for a group of nodes so internal detail can be hidden. | **Not implemented as a justification kind.** The `summarize` operation exists, but it creates an **SL** justification over the covered nodes (`reasons/network.py:777`, `reasons/network.py:795`) and stores `summarizes`/`summarized_by` metadata. Tests assert `j.type == "SL"` in `tests/test_summarize.py::test_summary_depends_on_covered_nodes`. |
| **GF** | The second abstraction justification named alongside SUM in the test header. The observations do **not** define GF’s exact semantics. | **Not implemented.** No observed code defines, branches on, persists, or tests a `"GF"` justification type. |

So the practical answer is:

- **SL is implemented.**
- **SUM is not implemented as a distinct justification type**, although summary-like behavior is implemented using SL plus metadata.
- **GF is not implemented and is only named in the test header.**
- The code also implements **CP**, which is outside the named `SL / SUM / GF` taxonomy.

### Evidence

- `reasons/__init__.py:11` — SL definition: node is IN iff all antecedents/inlist are IN.
- `reasons/__init__.py:19` — `type: str  # "SL" or "CP"`.
- `reasons/network.py:4` — “Nodes have justifications (SL or CP)”.
- `reasons/network.py:979-982` — Propagation explicitly handles `j.type in ("SL", "CP")`.
- `reasons/pg.py:45` — Database constraint: `CHECK (type IN ('SL', 'CP'))`. A `SUM` or `GF` justification would require a schema migration.
- `reasons/network.py:777` — `summarize` docstring: “The summary is IN when ALL summarized nodes are IN (SL justification).”
- `reasons/network.py:795` — `summarize` creates `Justification(type="SL", ...)`.
- `reasons/pg.py:1764` — Summary persistence inserts `'SL'`, not `'SUM'`.
- `tests/test_summarize.py` — Summary tests cover SL-based propagation, compact hiding, metadata, persistence, and API behavior; they do not assert a `SUM` or `GF` justification type.

Caveat: one gathered grep result (`grep_justification_kinds_in_summarize_test`) reports zero matches, but the included file content clearly contains `SL` and the `SUM/GF` header. I treat the file content as authoritative.

### Practical takeaway

If the goal is paper-faithful Doyle taxonomy, the remaining kinds are **planned/not implemented**. Adding `SUM` or `GF` would require more than a new string: propagation semantics (`reasons/network.py:979-982`), persistence constraints (`reasons/pg.py:45`), API exposure, and tests would all need changes. If the goal is merely summary/abstraction behavior, the current `summarize` operation already provides one implementation path, but it is SL-based rather than a distinct SUM justification.

## Topics to Explore

- [file] `tests/test_summarize.py` — Shows the intended summary behavior and confirms summaries are tested against SL semantics, not SUM/GF types.
- [function] `reasons/network.py:summarize` — Creates the summary node, SL justification, and `summarizes` metadata that drive compact output.
- [file] `reasons/pg.py` — Contains the `CHECK (type IN ('SL', 'CP'))` schema constraint and summary persistence logic; any SUM/GF work must update this layer.
- [file] `reasons/network.py` — Propagation logic around lines 979-982 is where new justification kinds would need validity semantics.
- [general] `Doyle TMS justification taxonomy` — The observations do not define GF precisely; consult the original paper for the exact SUM/GF validity rules.

## Beliefs

- `justification-types-are-sl-and-cp-only` — The observed `Justification.type` documentation, propagation branch, and Postgres schema accept only `"SL"` and `"CP"`.
- `summarize-creates-sl-justification` — `Network.summarize` creates a `Justification(type="SL")` over the covered nodes rather than a `SUM` justification.
- `summary-hiding-uses-metadata` — Compact hiding is driven by `summarizes`/`summarized_by` metadata, not by a distinct summary justification kind.
- `postgres-rejects-sum-and-gf-types` — The Postgres schema constraint `CHECK (type IN ('SL', 'CP'))` prevents persisting `SUM` or `GF` justifications without a migration.
- `sum-gf-are-planned-only` — No observed implementation defines or branches on `SUM` or `GF`; the only observed mention is the design note at `tests/test_summarize.py:3`.
