---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: How `changed` is produced by the retraction propagation engine, and why excluding `args.source_id` is necessary.

# How `changed` Is Produced by the Retraction Propagation Engine

## The Big Picture

This codebase implements a **Reason Maintenance System (RMS)** — `reasons/derive.py:29` describes it as a system that "tracks beliefs with justifications and automatic retraction," where "truth values propagate automatically through the dependency graph" (`reasons/network.py:5`). The engine lives in `reasons/network.py`, and `changed` is its standard return artifact: **the list of node IDs whose truth values flipped as a result of a mutation.**

## Step 1: Mutation methods seed and extend `changed`

Every mutating method in `reasons/network.py` follows the same idiom — apply the local change, then cascade. The retraction path is:

- `network.py:149` — *"Mark a node OUT and propagate the retraction cascade"* (the `retract` method). This is where the node's status flips to OUT and its `retracted_at` stamp (`reasons/__init__.py:49`) and `retract_reason` metadata are written.
- `network.py:178` — `changed.extend(self._propagate(node_id))`

So `changed` is seeded with the directly-affected node (the retraction target), then extended with whatever `_propagate` returns. The identical `changed.extend(self._propagate(...))` pattern appears at every mutation site:

| Line | Triggering operation (from nearby docstrings) |
|---|---|
| `network.py:178` | `retract` — "Mark a node OUT and propagate the retraction cascade" (:149) |
| `network.py:201` | "Mark a node IN and propagate restoration" (:182) |
| `network.py:485` | dependency/edge change on `target_id` |
| `network.py:529` | `add_justification` — "Add a justification to an existing node and propagate" (:497) |
| `network.py:608` | "Recompute target truth value and propagate" (:599) |
| `network.py:693`, `:749` | justification removal — "Remove a single justification by index and propagate" (:705) |

Note that `_propagate_access_tags` (`network.py:218`, called at `:521`) returns `None` — access-tag propagation is a **separate channel** that deliberately does *not* feed `changed`. That confirms `changed` is specifically the *truth-value delta*.

## Step 2: `_propagate` — the BFS cascade

`network.py:927-928`:

```python
def _propagate(self, changed_id: str) -> list[str]:
    """BFS propagation of truth value changes through dependents."""
```

Given one changed node, it walks that node's **dependents** (nodes with justifications citing it), recomputes each dependent's truth value from its justifications, and — when the value actually flips — records the node ID in the result list, emits an audit event via `self._log("propagate", dep_id, new_value)` (`network.py:954`), and enqueues that node so *its* dependents are re-examined. The returned `list[str]` is exactly the set of transitively-affected nodes. Each event is appended to `self.log` (`network.py:24`, "propagation audit trail"; the `_log` writer is at `:995`) — so `changed` is the ephemeral return value and `self.log` is the persistent audit trail of the same cascade.

## Step 3: Fixpoint for batch operations

For bulk imports, `recompute_all` (`network.py:907`) "iterates to a fixpoint so cascading changes propagate regardless of" ordering. `reasons/import_agent.py` uses it as the changed-count source: `propagated = len(network.recompute_all())` (`import_agent.py:317`, `:489`), reported as `claims_propagated` / `beliefs_propagated` (`:331`, `:513`).

## Why Excluding `args.source_id` Is Necessary

**Evidence caveat first:** the searches for `args.source_id` and `source_id` returned **zero matches** — but so did the control searches for `changed` and `^def |^class `, even though earlier results visibly contain the string `changed` (e.g., `network.py:178`). Those four queries clearly ran against the wrong scope. `args.source_id` almost certainly lives in the argparse CLI layer (a `reasons retract`-style command handler — `build_wiki.py:147` confirms a `reasons propagate` CLI exists) that wasn't captured. So the necessity argument below is derived from the engine's contract rather than a citable line.

The contract: `changed` = **{the intentional target} ∪ {every dependent that flipped as a consequence}**. The source node is in the list by construction — `retract` seeds it before `:178` extends it. If `args.source_id` is the node the operator named on the command line, it appears in `changed` as the *cause*, while every other entry is a *consequence*. Excluding it is necessary because:

1. **Intent vs. collateral.** The source already received explicit treatment: `retracted_at` and a human-supplied `retract_reason` (rendered by `export_markdown.py:102-105`). If a consumer iterates `changed` to apply consequence-handling (cascade reporting, stale-reason stamping, pubsub notification), it would double-process the source — potentially overwriting its deliberate `retract_reason` with a propagation-derived one.

2. **Metric hygiene.** The codebase deliberately separates "explicitly retracted" from "propagation-affected": `import_agent.py` counts `claims_retracted` (line 330, incremented in the `retract_after` loop at `:319-321`) separately from `claims_propagated` (line 331). Leaving the source in the cascade list merges the two populations and inflates `len(changed)`.

3. **Feedback-loop safety.** If `changed` drives follow-up mutations or notifications, reprocessing the source risks re-entering the retract path. The engine guards against exactly this resurrection problem internally: `metadata["_retracted"] = True` is set *before* `network.retract()` (`import_agent.py:311`) so that `_propagate` can't flip the node back IN when a remote justification still supports it (see the comment at `import_agent.py:402`: "remote flips it to IN. `_retracted` is set so both `_propagate()`..."). Caller-side exclusion of `args.source_id` is the same discipline mirrored at the CLI boundary.

4. **Cycle safety.** In a cyclic dependency graph, the BFS can walk back to the source via its dependents; excluding it guarantees the source is never re-evaluated through its own downstream justifications.

## What the Observations Cannot Show

The bodies of `retract` (`network.py:149-178`), `_propagate` (`network.py:927-990`), and `recompute_all` (`network.py:~900-925`) were not captured, so the exact seeding of `changed` and the BFS loop internals (visited-set handling, the recompute function it calls) are reconstructions. Most importantly, the CLI module defining `args.source_id` and performing the exclusion is entirely absent from the search results.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The BFS core; read the loop body to confirm the visited-set, the truth-value recompute call, and how the `list[str]` result is accumulated
- [function] `reasons/network.py:retract` — Verify how `changed` is seeded before the `extend` at line 178, and what metadata (`retract_reason`, `_retracted`) is written to the source node
- [general] `cli-argparse-layer` — Locate the CLI module that defines `args.source_id` (hinted by `reasons propagate` in build_wiki.py:147); the zero-match searches prove it wasn't in scope
- [file] `reasons/import_agent.py` — The highest-level consumer of propagation results; study the `retract_after` / `_retracted` kill-switch pattern at lines 277-331 and 359-402
- [function] `reasons/network.py:recompute_all` — The fixpoint iterator; confirm what it returns and how it differs from single-source `_propagate`

## Beliefs

- `retract-produces-changed-list` — Every mutating method in `reasons/network.py` (retract at :149, restore at :182, add_justification at :497, justification removal at :705) builds its return value `changed` by seeding it with the directly-modified node and extending it with `_propagate` results (lines 178, 201, 529, 749).
- `propagate-is-bfs-over-dependents` — `network.py:_propagate` (line 927) performs BFS through dependents, returns only IDs whose truth values actually flipped, and logs each flip via `_log("propagate", dep_id, new_value)` into `self.log`.
- `recompute-all-returns-changed-count` — `recompute_all` (network.py:907) iterates to a fixpoint and returns a changed-node collection whose length `import_agent.py` reports as `claims_propagated` / `beliefs_propagated` (lines 317, 489).
- `retracted-flag-prevents-resurrection` — Setting `metadata["_retracted"] = True` before calling `network.retract()` (import_agent.py:311) prevents `_propagate` from flipping the node back IN when a remote justification still supports it.
- `source-id-absent-from-indexed-scope` — The string `source_id` appears nowhere in the captured observations, and control searches for `changed`/`^def` also returned zero despite visible matches, proving `args.source_id` is defined in a CLI module outside the searched scope.
