---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Design rationale for converting `retract_reason` metadata to graph-native defeaters (why the graph replaces strings).

# Design Rationale: From `retract_reason` strings to graph-native defeaters

## The status quo: `retract_reason` is passive metadata

`retract_reason` is a free-text string written into `node.metadata`. It's produced on retraction by:
- `reasons/api.py:1341`, `reasons/api.py:1382` (`meta["retract_reason"] = reason`)
- `reasons/network.py:173`
- `reasons/pg.py:375`

And every consumer of that field is **display or reporting code**:
- `reasons/compact.py:100–102` (renders `(stale: …)`)
- `reasons/export_markdown.py:54, 103–105, 129–130`
- `reasons/report_gated.py:67, 130`
- `reasons/cli.py:306, 570–571`
- `reasons/pg.py:1966–1968`

Crucially, **no truth-value computation, no cascade, and no justification logic ever reads `retract_reason`**. The propagation engine cannot reason about it — it's an opaque string a human reads. Its only semantic function is "label this OUT node with an explanatory note."

That creates three problems:

1. **It is not actionable.** The string cannot be invalidated, restored, or re-derived. To undo a retraction, a user has to manually flip the node back to IN (losing the audit trail) or hand-edit metadata.
2. **It is not compositional.** If the reason itself is later shown to be wrong (e.g. the "stale" source was refreshed), there's no graph object to retract — the string is just text.
3. **It is not inspectable by the engine.** Cascades, `what-if` simulations, and nogood solving can't include the reason as a participant — the reason lives "outside" the truth-value graph.

## What a defeater node changes

`defeat_justification` (covered in `tests/test_defeat_justification.py`) creates a **first-class node** whose truth value participates in propagation. It records:

- `metadata["defeater_type"]`, `metadata["defeats_node"]`, `metadata["defeats_justification"]` (`test_defeat_justification.py:41–43`)
- the defeater's id in the **defeated justification's `outlist`** (`test_defeat_justification_basic` line 43–46 in the file, `assert result["defeater_id"] in node["justifications"][0]["outlist"]`)

This buys several properties that strings cannot:

### 1. Reversibility becomes a graph operation
`test_reversibility` in `tests/test_migrate_defeaters.py` shows the migration payload:

```
api.migrate_retract_to_defeaters(dry_run=False, db_path=db)
# derived stays OUT

api.retract_node("migrated-retraction-derived-j0", db_path=db)
# derived is IN again
```

Same behavior is asserted directly in `tests/test_defeat_justification.py:test_defeat_restoration_on_retract`. This is the central payoff: **the reason for being OUT is itself a node you can retract**, and the original belief automatically restores. Nothing equivalent is possible with a `retract_reason` string — the string cannot be "retracted."

### 2. Cascading and outlist semantics apply uniformly
Because the defeater is stored as an entry on the justification's `outlist` (`test_defeat_justification_added_to_outlist`), the existing propagation engine treats it like any other node. `test_defeat_cascade_to_dependents` (`tests/test_defeat_justification.py`) shows downstream nodes flowing to OUT automatically. A string in metadata participates in none of this.

### 3. The reason becomes typed, not free-form
Downstream tooling can attach a semantic category via `classify_defeat_reason_types` / `DEFEAT_REASON_TYPES` (`reasons/review.py`, exercised by `tests/test_classify_defeaters.py:TestDefeatReasonTypes`, `assert len(DEFEAT_REASON_TYPES) == 7`). That lets you query *why* things are OUT in aggregate (`defeater_type_filter="migrated-retraction"`), which is impossible when the reason lives only as prose in `metadata.retract_reason`.

### 4. Metadata cleanup prevents dual sources of truth
`test_metadata_cleared` asserts `"retract_reason" not in node["metadata"]` and `"_retracted" not in node["metadata"]` after migration. `reasons/api.py:1708` performs `node.metadata.pop("retract_reason", None)`. This is deliberate: **after migration the graph is the single source of truth**, not the string. The string is *preserved* as the defeater node's text (see `reasons/api.py:1686`, `f"{retract_reason} (defeats {nid} justification {satisfied_idx})"`), so human readability is retained without leaving a dangling parallel channel.

## Guardrails baked into the migration design

The migration function (`migrate_retract_to_defeaters`, `reasons/api.py:1626–1714`) is not a blind rewrite. The tests reveal the design constraints:

- **Only satisfiable justifications are converted** (`test_skip_unsatisfied_justification`). If the node is OUT because an antecedent is OUT, not because of the retraction, migrating it would *invent* a defeater that misrepresents the causal story. The docstring at `reasons/api.py:1628` says "Finds OUT nodes with `retract_reason` metadata whose justifications would…" — the `would be satisfied` guard is exactly this.
- **Dry-run is the safe default** (`test_dry_run`) — the result separates `migrated` (performed) from `skipped` (`test_skip_unsatisfied_justification`, `test_skip_no_retract_reason`) and `errors` (`test_error_on_missing_node`), so a partial batch is unambiguous.
- **Per-node filtering** (`test_node_ids_filter`) makes it safe to migrate a subset without touching others.
- **Deterministic IDs** (`migrated-retraction-derived-j0`, asserted in `test_basic_migration`) — reproducible across reruns and stable enough that `test_reversibility` can address the defeater by id.

## What is missing from these observations

- The observations reference a symbol `migrate_defeaters` in `find_migrate_defeaters_symbol`, but that symbol **does not exist**; the real name is `migrate_retract_to_defeaters` (`reasons/api.py:1626`). The rationale should always be pinned to that function.
- The design rationale isn't stated verbatim in any doc returned here. `CHANGELOG.md:33–35` and `SKILL.md` (~line 38 showcase retraction cascades and restoration) imply the philosophy ("the network figures out the cascade"), but the specific *"why graph replaces strings"* decision isn't written down. That rationale is inferred from the tests (`test_reversibility`, `test_metadata_cleared`, `test_skip_unsatisfied_justification`) and from the fact that every `retract_reason` consumer is display-only.
- The full `defeat_justification` implementation (`reasons/api.py`, around line 1341–1382 per the writer call sites) is not in the observation payload — only its tests are. Reading the implementation would confirm whether the defeater inherently supports the same reversibility semantics that `migrate_retract_to_defeaters` relies on.

## Topics to Explore

- [function] `reasons/api.py:migrate_retract_to_defeaters` — Read lines 1626–1714 to see the satisfied-justification check and the exact metadata pop order during conversion.
- [function] `reasons/api.py:defeat_justification` — Confirms how a defeater node is wired into a justification's `outlist` and what metadata fields it sets; the migration reuses this contract.
- [file] `tests/test_defeat_justification.py` — The canonical behavioral spec for graph-native defeaters (reversibility, cascading, multiple-justification handling).
- [file] `reasons/review.py` — Where `classify_defeat_reason` and `DEFEAT_REASON_TYPES` live; shows why typed defeaters were worth migrating *to*.
- [general] `retract-reason-consumers` — Enumerate every read of `retract_reason` to confirm the "display-only" claim and to spot any remaining code path that should be migrated to defeater traversal.

## Beliefs

- `retract-reason-is-display-only` — Every read of `retract_reason` in the codebase is in compact/export/report/CLI rendering code; no truth-value or cascade logic reads it.
- `migrate-retract-replaces-metadata` — `migrate_retract_to_defeaters` creates a defeater node, then pops `retract_reason` (and `_retracted`) from `node.metadata` so the graph becomes the sole source of truth.
- `defeater-node-enables-restoration` — Retracting a migrated defeater node (e.g. `migrated-retraction-<id>-j<N>`) causes the defeated node to return to IN, verified by `test_reversibility`.
- `migration-skips-unsatisfied-justifications` — Nodes whose OUT state is caused by an OUT antecedent rather than retraction are skipped from migration to avoid inventing misleading defeaters.
- `defeater-id-is-deterministic` — Migrated defeaters are named `migrated-retraction-<node-id>-j<index>`, stable across reruns and addressable by `retract_node`.
- `defeater-type-enables-classification` — Only graph-native defeaters can be classified via `classify_defeat_reason_types` because they carry `defeater_type` metadata that free-text `retract_reason` does not.
