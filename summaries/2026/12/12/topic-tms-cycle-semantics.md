---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Determine whether this project intends rejection, well-founded models, or stratification; the code currently documents none of these

## Determining the Intent: Rejection, Well-Founded Models, or Stratification?

**Short answer:** Evidence suggests **none of the three is an explicit design intent**. Two of them have zero hits, and the third is a false positive (workflow rejection, not TMS rejection). The actual algorithm documented in code is **Doyle's (1979) TMS** — truth-value propagation over justification networks with outlist-based default negation. It is closest in spirit to a *well-founded* computation, but the code neither documents nor enforces stratification, which may be a latent gap.

### 1. "Rejection" — evidence is workflow, not belief semantics

Every `reject|rejection|rejected` hit falls into one of four unrelated buckets:

- **Git plumbing:** `.git/hooks/pre-receive.sample:5,19`.
- **Hive proposal workflow:** `reasons/mcp_server.py:505-515`, `reasons/api.py:6617-6656`, `reasons/cli.py:2218/3745-3764/4405`, `reasons/storage.py:131` — a `proposals` table with a `status` column constrained to `('pending','accepted','rejected','withdrawn','stale')`. `api.py:6625` even comments *"No truth change."* This is clearly not a belief-network operation.
- **Schema/input validation:** `tests/test_deduplication.py:171,184` (self-reference rejected), `reasons/embeddings.py:53` (parser docstring).
- **Test fixture:** `tests/test_mcp_server.py:478-484` exercises proposal rejection end-to-end.

None of these indicate a **TMS rejection mechanism** (e.g., "node is rejected from the belief set"). Rejection as a TMS/ATMS concept is absent.

### 2. "Well-founded models" — zero documentation

`search_well_founded_terms` returns **0 matches**. The canonical WFS/well-founded-model vocabulary (Van Gelder et al., 1991) does not appear. However:

- `reasons/network.py:1-10` explicitly states the implementation is *"Doyle's (1979) TMS algorithm"*, with `SL` (support-list) and `CP` justifications, IN/OUT propagation, retraction cascades, and restoration. The propagation is deterministic: `add_node` computes `node.truth_value = self._compute_truth(node)` (`network.py:~150`) and `_propagate` recomputes dependents.
- `_compute_truth` is the central truth-derivation function — **but it is not shown in the observations**. That is the single most important missing piece. Without it, I cannot confirm whether cycle handling inside `_compute_truth` is well-founded (fixpoint with cycle detection) or simply decorative.

So: not documented as "well-founded", but the algorithm's determinism is the *kind* of thing that a well-founded computation would produce. The absence of the term is meaningful.

### 3. "Stratification" — zero documentation

`search_stratification_terms` returns **0 matches**. Yet the code *has* the structure that stratification is usually introduced to tame:

- `reasons/network.py:_rebuild_dependents` and `_inherit_access_tags` iterate `j.outlist` alongside `j.antecedents` — i.e., negative dependencies via outlist **do exist**.
- `reasons/derive.py:DERIVE_PROMPT` unleashes LLM proposals to create `GATE` nodes with `Unless: <ids>` lines (`_build_derived_section` and `parse_proposals` at `derive.py:380+`). Cross-node choices are non-deterministic (gated), so an outlist cycle is representable.
- `reasons/derive.py:_get_depth` has an explicit **"cycle guard"** comment (`memo[node_id] = 0`) — the code anticipates cycles in the justification graph but does not prevent them, only bounds the depth calculation.

If the intent were stratification, we would expect either (a) a static check that GATE/outlist edges are well-founded (no cycles through negative dependencies), or (b) documented ordering guarantees. Neither exists.

### What the code *actually* implements

- **Doyle-style TMS** (`network.py` class `Network`, docstring lines 1-9): SL justifications, `outlist` negative dependencies, IN/OUT propagation, restoration.
- **Dependency-directed backtracking** (`network.py:add_nogood`, `find_culprits`, `_entrenchment`; exercises in `tests/test_backtracking.py`) — a distinct conflict-resolution strategy. Backtracking is *not* stratification and *not* well-founded semantics; it is a heuristic repair over the TMS graph.
- **Dialectical argumentation** (`tests/test_dialectical.py` — challenge/defend with cascading restoration) — an extra layer that layers *arguments* as beliefs. It reuses TMS propagation; it does not add stratified semantics.
- **Defeater classification** (`tests/test_classify_defeaters.py` and `review.classify_defeat_reason`) — labels defeat reasons with LLM metadata (7 `DEFEAT_REASON_TYPES`); again workflow, not semantics.

### What is missing from the observations

- **`reasons/network.py:_compute_truth`** — not shown. Everything about "well-founded" hinges on this function: does it fixpoint over justifications? Does it handle GATE cycles? Does it break ties deterministically?
- **`reasons/network.py:_propagate`** — partially shown via delegation; not enough to confirm convergence behavior when outlist cycles exist.
- **Any documented invariant** (README, docstring, or test) requiring acyclic outlists between GATE nodes. Absent from all provided files.
- **`reasons/network.py:challenge` / `defend`** implementations — referenced by `tests/test_dialectical.py` but not shown; they wire the negotiation layer.

### Bottom line for your colleague

The project does **not** intend rejection (as a belief semantics), well-founded models, or stratification as documented design vocabulary — the term searches confirm this. The underlying mechanism is Doyle TMS with SL/outlist justifications, and it relies on a truth-computation (`_compute_truth`) that is *undocumented* and *not shown*. If "well-founded" is the intended behavior, it is an **implicit design property** in `_compute_truth`, not a stated one. If GATE/outlist cycles are possible, **stratification is a latent correctness requirement the code does not enforce** — the `derive.py` `_get_depth` cycle guard is the only acknowledgment that cycles exist.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — The undocumented core that determines whether truth values are well-founded or arbitrary; everything in the analysis hinges on its implementation.
- [function] `reasons/network.py:add_nogood` — The dependency-directed backtracking entry point; explains how contradictions are resolved outside any well-founded/stratified framework.
- [function] `reasons/derive.py:_get_depth` — The only place the code acknowledges potential cycles in the justification graph; check whether similar cycle handling exists in `_compute_truth` and `_propagate`.
- [general] `gate-outlist-cycle-handling` — Search for tests or code that assert behavior when two GATE beliefs list each other in `Unless:`; absence of such tests would confirm stratification is unenforced.
- [file] `reasons/network.py` — Full read of `challenge`, `defend`, `_compute_truth`, and `_propagate` to confirm the dialectical layer rides on TMS rather than introducing a new semantics.

## Beliefs

- `doyle-tms-is-the-documented-algorithm` — `reasons/network.py:1-9` explicitly states the implementation is Doyle's (1979) TMS with IN/OUT propagation and retraction cascades.
- `reject-proposal-is-workflow-not-tms-rejection` — All 60 `reject*` matches trace to proposal status, git hooks, or input validation; `reasons/api.py:6625` states *"No truth change."*
- `stratification-is-not-documented` — Pattern `stratifi|stratification|stratified|strata` returns 0 matches across the codebase.
- `well-founded-is-not-documented` — Pattern `well[-_ ]?founded|wellfounded|WFS|WFT` returns 0 matches; the well-founded property, if any, is implicit in `_compute_truth`.
- `outlist-cycles-are-not-prevented` — `reasons/derive.py:_get_depth` contains a cycle guard (`memo[node_id] = 0`) suggesting the code tolerates rather than rejects cycles through negative (`Unless`) dependencies.
