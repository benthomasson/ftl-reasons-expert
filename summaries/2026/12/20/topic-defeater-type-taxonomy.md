---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Clarify whether `migrated-retraction` is a formal defeater type or only a migration artifact.

# Is `migrated-retraction` a Formal Defeater Type?

**Short answer: it's a provenance label, not a formal type — but the nodes it labels are fully first-class defeaters, and the label happens to work as a queryable class.** The distinction that matters is between the *node* (formal, functional) and the *type string* (migration bookkeeping).

## Where it's born

Exactly one place in production code creates `migrated-retraction` nodes: `migrate_retract_to_defeaters` (`reasons/api.py:1621`). Inside that function:

- `reasons/api.py:1684` — the ID template: `f"migrated-retraction-{nid}-j{satisfied_idx}"`
- `reasons/api.py:1693` — the metadata: `"defeater_type": "migrated-retraction"`

The only other production reference is `reasons/cli.py:304`, which *reconstructs* the ID with a fallback (`m.get("defeater_id", f"migrated-retraction-{...}")`) when rendering migration results. That fallback exists because dry runs don't actually create the node — `test_dry_run` in `tests/test_migrate_defeaters.py` asserts `"defeater_id" not in result["migrated"][0]`. Note that the naming convention is duplicated as a string literal in two files rather than shared as a constant — the first hint that this is a convention, not a typed enum.

## What the migration actually does

From `tests/test_migrate_defeaters.py`:

- **Candidate rules:** a node qualifies only if it is OUT, has `retract_reason` metadata, and has at least one *satisfied* justification (`test_skip_no_retract_reason`, `test_skip_unsatisfied_justification`). The `satisfied_idx` in the ID template confirms the defeater targets a specific satisfied justification slot.
- **Effect:** it creates a defeater node that defeats the justification "via outlist" (per the `test_basic_migration` docstring), sets `defeater_type: "migrated-retraction"` plus `defeats_node` metadata, and then **clears the legacy `retract_reason` and `_retracted` metadata** (`test_metadata_cleared`).
- **The node is a genuine RMS defeater:** retracting `migrated-retraction-derived-j0` restores the original belief to IN (`test_reversibility`). No special-casing anywhere — normal outlist semantics.

So the *nodes* are formal in every functional sense. The *label* is where the question lives.

## Evidence it's not a formal type

1. **No closed taxonomy exists.** A search for argumentation-theory vocabulary (`rebutting`, `undercutting`, `rebuttal`, `undercutter`) finds exactly one hit in the entire codebase — `"defeater_type": "rebuttal"` in a hand-built fixture in `tests/test_export_markdown.py:109`. Nothing enumerates legal `defeater_type` values.
2. **The string encodes origin, not argumentative role.** "migrated-retraction" answers *"where did this node come from?"*, not *"does it rebut or undercut?"*. A formal type would describe defeat semantics; this describes a creation event.
3. **The real formal taxonomy lives in a different field.** `DEFEAT_REASON_TYPES` (in `reasons/review.py`, per the import in `tests/test_classify_defeaters.py`) is a closed 7-value set — we've seen `unsupported-conjunct`, `over-generalizes`, `scope-mismatch`, and `invalid-inference` — assigned post-hoc by `classify_defeat_reason_types` via an LLM call. That's `defeat_reason_type`, a separate metadata field on the same nodes.

| Field | Observed values | Assigned by | Semantics |
|---|---|---|---|
| `defeater_type` | `migrated-retraction`, `rebuttal` (test fixture) | creation time (migration or `defeat_justification`) | provenance, free-form |
| `defeat_reason_type` | the 7 `DEFEAT_REASON_TYPES` | LLM classification | formal failure-mode taxonomy |

## Evidence it still *acts* like a type

- It's a legal argument to the general API: the classify test setup creates a `migrated-retraction` defeater directly via `api.defeat_justification(..., defeater_type="migrated-retraction")` (`tests/test_classify_defeaters.py:69`) — bypassing the migration entirely. The field is clearly not structurally tied to migration machinery.
- `classify_defeat_reason_types` accepts `defeater_type_filter="migrated-retraction"` (`tests/test_classify_defeaters.py:131`), and skip messages cite the actual type when filtering (`:126`). So "all migration-synthesized defeaters" is a queryable class — practically useful, since you may not want to spend LLM calls classifying nodes whose defeat reason is just "we retracted it."
- Note that the same test filters on `"invalid-inference"` and it's a plain string match against metadata that simply matches nothing — filtering validates against no registry, reinforcing that `defeater_type` is free-form.

## What the observations can't settle

- The body of `migrate_retract_to_defeaters` (we've seen two lines of a function starting at `reasons/api.py:1621`) — in particular whether it writes `defeater_type` blindly or validates it, and how `satisfied_idx` is chosen.
- `defeat_justification`'s implementation — whether `defeater_type` is validated anywhere on write.
- `reasons/review.py` — we know it exports the 7-value `DEFEAT_REASON_TYPES` and `classify_defeat_reason`, but not the full list or the LLM prompt.
- Whether any docs define intended `defeater_type` values.

## Practical takeaway

Treat `migrated-retraction` as **provenance metadata with query semantics**: it marks "this defeater was synthesized by the retraction→defeater migration of a legacy `retract_reason`." If a colleague asks *"what kind of defeat is this, argumentatively?"* — the answer lives in `defeat_reason_type`, not `defeater_type`. If they ask *"is this node safe to retract like any other defeater?"* — yes, `test_reversibility` proves it.

---

## Topics to Explore

- [function] `reasons/api.py:migrate_retract_to_defeaters` — Read the full implementation (from line 1621) to confirm candidate selection, satisfied-justification logic, and whether `defeater_type` is validated or written blind.
- [function] `reasons/api.py:defeat_justification` — The general defeater-creation API; its handling of the `defeater_type` parameter determines whether the field is free-form metadata or checked against a set.
- [file] `reasons/review.py` — Home of `DEFEAT_REASON_TYPES` (the actual closed taxonomy) and `classify_defeat_reason`; needed to draw the `defeater_type` vs `defeat_reason_type` boundary precisely.
- [general] `retraction-to-defeat-migration` — The architectural shift from `retract_reason` metadata and `retract_node` cascades (`reasons/network.py:149`) to outlist-based defeaters that motivated this migration in the first place.
- [function] `reasons/api.py:classify_defeat_reason_types` — How `defeater_type_filter` selects nodes and how LLM-assigned `defeat_reason_type` metadata relates to the provenance label.

## Beliefs

- `migrate-retract-to-defeaters-produces-migrated-retraction` — The only production code that creates `migrated-retraction` nodes is `migrate_retract_to_defeaters` (`reasons/api.py:1621`); `reasons/cli.py:304` merely reconstructs their IDs for display.
- `migrated-retraction-is-provenance-not-taxonomy` — The `migrated-retraction` value records a node's origin (synthesized from legacy `retract_reason` metadata) rather than its argumentative role, and no code enumerates legal `defeater_type` values.
- `defeater-type-is-orthogonal-to-defeat-reason-type` — `defeater_type` is free-form, creation-time metadata, while `defeat_reason_type` is assigned post-hoc from the closed 7-value `DEFEAT_REASON_TYPES` set in `reasons/review.py`.
- `migrate-retract-to-defeaters-clears-legacy-metadata` — Successful migration deletes `retract_reason` and `_retracted` from the target node's metadata, making the migration destructive to the legacy representation.
- `migrated-retraction-defeaters-are-reversible` — Retracting a `migrated-retraction` defeater node restores the defeated belief to IN (`test_reversibility`), proving these nodes are first-class outlist defeaters with no special-casing.
