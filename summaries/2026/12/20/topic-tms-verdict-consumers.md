---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Downstream code (exports, reports, contradiction checks) that consumes `valid`/`accurate`/`classification` fields and might derive a score from them

# Downstream Consumers of `valid` / `accurate` / `classification` Fields

## First, disambiguate: "valid" means three different things here

Before tracing consumers, you need to know the codebase uses "valid" in three distinct roles. Confusing them will send you down the wrong path:

1. **A review-result field** — a boolean on dicts produced by review steps (`reasons/review.py:5` describes structural validation). Consumed in `reasons/repair.py:375` and `:518`.
2. **TMS justification validity** — `reasons/network.py:977` checks "if a justification is currently valid." This drives node status: `reasons/network.py:963-964` — "A node is IN if ANY justification is valid. Prefers the newest (last-added) valid justification as the designated support."
3. **A local variable name** — `reasons/derive.py:623-644` returns `(valid, skipped)` where `valid` is a *list* of proposals that passed validation, then consumed by `apply_proposals` (line 647) and `write_proposals_file` (line 673). Not a field at all.

## The consumption chain

```
review.py produces dicts with {valid, error_type}
  ├─> repair.py:375,518       invalid = [r for r in review_results if not r.get("valid", True)]
  ├─> repair_premises.py:62   error_type = review_result.get("error_type", "inaccurate")
  └─> propose_update.py:37    beliefs that are "accurate and well-supported" are skipped

network.py justification validity (line 977)
  └─> node truth_value (IN/OUT)  [network.py:963-964]
        ├─> contradictions.py:75   valid_ids filter scopes contradiction detection
        ├─> embeddings.py:448      reports render "**Status:** {r['truth_value']}"
        ├─> api.py:3539,3581-3583  search API returns {"id", "score", "truth_value", "text"}
        └─> network.py:292-331     entrenchment score → find_culprits (line 299)
```

## Consumers in detail

### Repair pipeline — the primary consumer of the `valid` field

`reasons/repair.py:375` and `:518` both use `invalid = [r for r in review_results if not r.get("valid", True)]`. Note the **fail-open default**: a review dict missing the `valid` key is treated as valid. Contrast that with `reasons/repair_premises.py:62`, which defaults a missing `error_type` to `"inaccurate"` — a **fail-closed** default. That asymmetry is worth remembering when you're debugging why a belief did or didn't get repaired.

`reasons/propose_update.py:37` also gates on accuracy: beliefs judged "accurate and well-supported" are excluded from the update proposal output.

### Contradiction checking

`reasons/contradictions.py:75` accepts `valid_ids` — "Optional set of valid belief IDs to filter claims against." So contradiction detection is **scoped to the valid subset** of the network, not run over everything. This couples contradiction checking to the TMS: the caller presumably builds `valid_ids` from nodes whose justifications are currently valid.

### Exports and reports — mostly opaque from these observations

Here's the catch: the actual export/report implementations were **not** read. Everything under `reasons_lib/` (`export_card.py`, `export_markdown.py`, `report_belief.py`, `report_gated.py`, `contradictions.py`, `metadata.py`) is a 3-line backwards-compatibility shim that does `from reasons.<module> import *`. The real code lives in `reasons/export_card.py`, `reasons/export_markdown.py`, `reasons/report_belief.py`, `reasons/report_gated.py`, and `reasons/metadata.py` — none of whose bodies are in the observations.

What we *can* infer: reports display TMS-derived status, not raw review fields. `reasons/embeddings.py:448` formats results as `**Score:** {r['score']:.4f}  **Status:** {r['truth_value']}` — so reports pair a retrieval score with the node's `truth_value`, which is itself derived from justification validity (`network.py:867` builds reason strings like `f"{j.type} justification valid"`).

## Score derivation — three unrelated "scores"

1. **Entrenchment score** (`reasons/network.py:292-331`): computed from node structure, *not* directly from `valid`/`accurate` fields. Fixed increments of +100, +50, +25 (lines 309, 313, 315), `+ len(node.dependents) * 10` (line 318), plus a per-type bonus via `type_scores.get(btype, 20)` (lines 322-329). The docstring at line 299 says `find_culprits` uses it to "prefer retracting less-entrenched" nodes during contradiction resolution. So validity affects this score **indirectly**: a node losing its valid justifications goes OUT, which changes dependent counts downstream.
2. **The same formula duplicated in `reasons/pg.py:3344-3373`** — identical structure (+100/+50/+25, deps×10, `type_scores`, default 20) for what appears to be a Postgres backend alongside the SQLite default (`derive.py:647` shows `db_path="reasons.db"`). Two implementations of one formula that must be kept in sync — a maintenance hazard.
3. **Cosine similarity scores** (`reasons/embeddings.py:200`, `:414-429`): `cosine_scores` feeds `rank`, which returns `{"ranked": [(node_id, score)], "missing", "stale"}`, sorted by `(-score, id)`. `reasons/api.py:3539-3583` surfaces this as search results with `score` rounded to 6 decimals, alongside `truth_value`.

The `type_scores` dict at `network.py:322` / `pg.py:3364` is the closest thing to a "classification" consumer in the sample — a belief's type/classification maps to an entrenchment bonus — but the dict contents weren't shown.

## What's missing from the observations

- **Bodies of the real export/report modules** — only `reasons_lib/` shims were read. Whether `report_gated.py` filters on validity gates, or `export_card.py` renders review metadata, is unknown.
- **No direct `classification` field consumers** appear in the 29 sampled matches (out of 291 total). Either they exist beyond the sample, or the concept is encoded as `error_type` / belief `btype`.
- **The review dict schema** — `reasons/review.py`'s output fields beyond "structurally valid."
- **Who builds `valid_ids`** for the contradiction checker.
- One caution from `reasons/import_agent.py:10`: an "always-valid fallback" justification "defeat[s] per-belief retraction" — downstream retraction logic depends on validity being genuinely revocable, so imports must not smuggle in always-valid justifications.

---

## Topics to Explore

- [file] `reasons/export_card.py` — The real export implementation hidden behind the `reasons_lib` shim; reveals which node fields (status, score, review metadata) actually get rendered.
- [file] `reasons/report_gated.py` — The "gated" name suggests reports that filter content on validity/status gates; this is the most likely direct consumer of `valid` fields in reporting.
- [function] `reasons/network.py:find_culprits` — Consumes the entrenchment score to choose retraction targets during contradiction resolution; the bridge between scores and belief revision.
- [file] `reasons/review.py` — Upstream producer of the `valid` and `error_type` fields; defines the schema that repair and repair_premises consume with different defaults.
- [general] `entrenchment-score-parity` — The scoring formula is duplicated between `reasons/network.py:292-331` and `reasons/pg.py:3344-3373`; verify whether changes to one propagate to the other.

## Beliefs

- `reasons-lib-reexports-reasons` — Every module under `reasons_lib/` (export_card, export_markdown, report_belief, report_gated, contradictions, metadata) is a 3-line shim that re-exports from the corresponding `reasons/` module.
- `repair-defaults-missing-valid-to-true` — `reasons/repair.py:375,518` filters with `r.get("valid", True)`, so a review dict lacking a `valid` key is treated as valid and skipped by repair.
- `valid-justification-enables-node-in-status` — A node's truth_value is IN if and only if at least one of its justifications is currently valid, with the newest valid justification chosen as designated support (`reasons/network.py:963-964`).
- `entrenchment-score-guides-culprit-selection` — `find_culprits` uses the entrenchment score (fixed increments + dependents×10 + type bonus) to prefer retracting less-entrenched nodes when resolving contradictions (`reasons/network.py:299`).
- `contradiction-check-filters-by-valid-ids` — The contradiction checker accepts an optional `valid_ids` set that scopes claim comparison to currently-valid beliefs only (`reasons/contradictions.py:75`).
