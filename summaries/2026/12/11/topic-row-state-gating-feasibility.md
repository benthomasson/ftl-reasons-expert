---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Determine what inputs row-state gating would require and whether the current data flow can provide them.

## What "row-state gating" needs vs. what the code already provides

### Interpreting "row-state gating"

The codebase does not use the literal term "row-state gating", but it does implement gating in the sense of **a belief node being suppressed by an `unless` reference to another node, conditional on that other node's state (IN/OUT)**. The tests make this concrete: `tests/test_report_gated.py:33-35` builds `gated-conclusion` with `sl="support-for-gated", unless="blocker-x"`, and the whole `report_gated` / `list_gated` machinery exists to surface *which* IN nodes are currently blocking *which* downstream conclusions. That is a row-state (IN/OUT) driven gate.

So "row-state gating" here means: for each gated target node, know its own state, the state of the blocker node that gates it, and the `unless` edge connecting them — then report/act on the consequence.

### Inputs that a row-state gating feature would require

From the signatures and schemas visible in `reasons/report_gated.py`, gating needs the following inputs:

1. **Per-blocker state and identity** — the set of currently-IN nodes acting as blockers, their text, and their IDs. `_build_structured_report` (`reasons/report_gated.py:42`) reads this out of `gated_data["blockers"]`, iterating `blockers.items()` at lines 73–78.
2. **Gated-target association** — for each blocker, the list of nodes it currently gates, each with `id` and `text`. See `report_gated.py:84-93` (`gated = bdata["gated"]`, then per-item `g['id']` / `g['text']`), and the test fixture at `tests/test_report_gated.py:36-41`.
3. **Impact metadata per blocker** — a `dependent_count` in `blocker_details`; `report_gated.py:86-87` calls `detail.get("dependent_count", 0)`.
4. **Retracted-premise rows** — `{id, text, retract_reason, dependent_count}` (`report_gated.py:66-71`; test at `tests/test_report_gated.py:57-65`).
5. **Network-wide totals** — `in_count` and `out_count` as scalar aggregates, only for the summary line (`report_gated.py:53-56`).
6. **Implicitly: the raw per-row state vector and `unless` edges** — the reporting layer consumes already-aggregated `gated_data`; it never reads `node.state` or `node.unless` directly. To actually *evaluate* gating (as opposed to describing a pre-computed result), you would need each node's IN/OUT state, its `sl`/`unless` lists, and the current state of each `unless` target.

### Whether the current data flow can supply them

**Partially — aggregation is supplied, raw row state is not (in the observed files).**

What the current pipeline *does* provide:

- `api.report_gated` (`reasons/api.py:4487`) returns `{report, blocker_count, gated_count, retracted_count}` — confirmed by `tests/test_report_gated.py:197-214`. It is the producer of the three aggregate inputs (`gated_data`, `retracted_premises`, `blocker_details`) plus `in_count`/`out_count`.
- `gated_data`'s shape is `{"blockers": {bid: {"text": ..., "gated": [{id, text}, ...]}}, "blocker_count": int, "gated_count": int}` — matches `report_gated.py:49-50, 73-93` and the fixture at `tests/test_report_gated.py:32-46`.
- `blocker_details[bid]["dependent_count"]` is supplied by `api.report_gated` (test at `tests/test_report_gated.py:88, 195`).
- `retracted_premises` includes `retract_reason`, which comes from `api.retract_node(... reason=...)` (`tests/test_report_gated.py:29-31`).

What the flow **cannot** provide from the observations alone:

- **No per-row state in `gated_data`**: the structure carries `id` and `text` for gated nodes, never their IN/OUT state, and never their `sl` support. So any gating logic that needs "is this row IN, OUT, or OUT-because-gated" would have to come from elsewhere.
- **No `unless` edges in `gated_data`**: the structure is the *result* of resolving gating, not the raw graph. The originating edges are only created via `api.add_node(..., unless="blocker-x")` and must live in the DB.
- **Bodies of the producers are unobserved**: `api.list_gated` (`reasons/api.py:4086`), `pg.list_gated` (`reasons/pg.py:1258`), and `api.report_gated` (`reasons/api.py:4487`) are only referenced by name/line. Whether `pg.list_gated` selects per-node state, or only the pre-aggregated "blockers → gated" pairs, cannot be determined from the snippet. Same gap for `network.recompute_all` (`reasons/import_agent.py:317, 489`), which is the likely place IN/OUT state transitions actually happen.
- **Alternative "outlist-gated" semantics** (`reasons/derive.py:34, 57, 80`) appear to describe a related but distinct gating flavor ("positive claim" + "unless"). Only docstrings are visible — the implementation that would define the true input contract is not in the observations.

### Bottom line

If "row-state gating" means *reporting* which IN blockers currently gate which OUT conclusions, the current data flow is sufficient: `api.report_gated` → `report_gated` already receives blockers, gated IDs, per-blocker dependent counts, retracted premises, and IN/OUT totals. If it means *evaluating* gating from row states — i.e., deciding gating based on each node's state and its `unless` edges — the flow as observed does not expose those primitives; they would need to be surfaced from `reasons/pg.py:1258 list_gated`, `reasons/api.py:4086 list_gated`, or `reasons/network.py recompute_all`, none of which are shown here.

## Topics to Explore

- [function] `reasons/api.py:4086:list_gated` — Assembles `gated_data`; reveals whether per-row state and `unless` edges reach the reporting layer.
- [function] `reasons/pg.py:1258:list_gated` — The underlying data access; determines what columns (state, unless targets) are actually retrievable.
- [function] `reasons/network.py:recompute_all` — Where IN/OUT propagation and state transitions occur; the only plausible source of raw per-row state for evaluating gating.
- [file] `reasons/derive.py` — Documents "outlist-gated conclusions" semantics (lines 34, 57, 80); an adjacent gating flavor whose contract may differ from `unless`-based gating.
- [function] `reasons/api.py:4487:report_gated` — Glue between `list_gated` and `report_gated`; confirms which of the three aggregate inputs is computed where.

## Beliefs

- `report-gated-requires-gated-data-schema` — `report_gated()` (`reasons/report_gated.py:161`) requires `gated_data` containing `blockers`, `blocker_count`, and `gated_count`; the test fixture at `tests/test_report_gated.py:32-46` builds exactly this shape.
- `blockers-map-contains-gated-list` — Each `blockers[bid]` entry must provide `text` and `gated` (a list of `{id, text}`), read at `reasons/report_gated.py:84-93`.
- `blocker-details-requires-dependent-count` — `blocker_details` entries are consumed as `detail.get("dependent_count", 0)` at `reasons/report_gated.py:86-87`, so a missing count silently becomes zero.
- `gated-data-has-no-per-row-state` — The `gated_data` consumed by `report_gated` carries only `id`/`text` for gated nodes, never a per-node IN/OUT state field.
- `gating-is-unless-based` — Gating is modeled by `unless=` on `api.add_node(...)` pointing at a blocker node (`tests/test_report_gated.py:33-35`), not by an explicit gate object.
- `recompute-all-produces-propagation-counts` — `network.recompute_all()` returns an iterable whose length is reported as the propagated count (`reasons/import_agent.py:317, 331, 489, 513`).
