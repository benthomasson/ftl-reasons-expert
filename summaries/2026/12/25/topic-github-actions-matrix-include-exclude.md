---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Learn the exact additive vs. subtractive semantics of matrix `include` and `exclude`.

# Matrix `include`/`exclude` semantics — what the observations actually show

## Short answer: the premise doesn't hold in this codebase (as observed)

I can't give you the exact additive vs. subtractive semantics of matrix `include` and `exclude`, because **nothing by that name exists anywhere in the observed code**. Three independent searches came back empty:

| Search | Result |
|---|---|
| `include` in the library | 0 matches |
| `exclude` in the library | 0 matches |
| `Matrix` symbol definition | 0 definitions |

The only occurrences of the word "matrix" are two lines in `reasons/api.py` referring to the same local variable — a *numeric* similarity matrix, not a configurable construct with include/exclude lists. So the question either refers to something the observations never touched (most likely CI workflow config — see the last section), or it's conflating terminology with the **scope-belief machinery**, which *does* have an additive/subtractively-shaped semantics. I'll cover both.

## The only matrix in the code: `sim_matrix`

- `reasons/api.py:5835` — `sim_matrix = normed @ normed.T`
- `reasons/api.py:5855` — `if sim_matrix[i, j] >= threshold:`

`normed` is almost certainly a stack of L2-normalized embedding vectors (one per node text), so `normed @ normed.T` computes the pairwise cosine similarity between every pair of nodes, and line 5855 selects pairs at or above a threshold — the classic shape of near-duplicate or related-node detection.

The key point for your question: **this matrix is derived from data, not configured**. Nothing in the observed code adds or removes rows/columns via include/exclude lists. Its extent is whatever set of nodes existed when it was computed. There is no configuration surface here for additive-vs-subtractive semantics to attach to.

## The nearest additive/subtractive semantics: `defeat_with_scope`

If "additive vs. subtractive" was really aimed at the scope machinery (`tests/test_defeat_with_scope.py`), the tests pin down these semantics exactly:

**Additive — `establishes` / scope beliefs.** Each entry in `scope_findings` declares what an antecedent establishes, e.g. `{"antecedent": "premise-a", "establishes": "safety", "does_not_establish": "traceability"}`. `defeat_with_scope` turns each finding into a brand-new **premise node** that is IN, has no justifications, and carries `metadata["scope_of"]` and `metadata["for_defeater"]` (`test_scope_beliefs_are_premises`). Pure addition to the graph.

**Subtractive — `does_not_establish` / `missing_property` → defeat.** The collective gap, summarized by `missing_property`, grounds a **derived defeater node** whose single SL justification takes the scope belief IDs as antecedents (`test_defeater_is_derived`: `j["type"] == "SL"`, `j["antecedents"] == result["scope_belief_ids"]`, `metadata["defeats_node"]`, `metadata["defeats_justification"] == 0`). That flips the target's justification and drops it from IN to OUT (`test_defeat_with_scope_basic`).

**Crucially, the subtraction is itself implemented additively — and is fully reversible.** The system never deletes or annotates the target's justification; it adds nodes, and IN/OUT falls out of graph evaluation. The defeat is therefore exactly as durable as the scope beliefs: retract one (`test_challenge_scope_restores_target`) and the chain scope → defeater → target cascades back OUT → OUT → IN. The defeat also survives export/import as ordinary graph structure (`test_defeat_with_scope_in_export`), confirming it's persistent data, not a computed flag.

But note: nothing here is named `include` or `exclude`, and none of it is a matrix. It's "scope", not matrix filtering — don't stretch the analogy.

## A caveat that weakens the negative result

The library search for `"scope"` returned **0 matches** — yet `tests/test_defeat_with_scope.py` calls `api.defeat_with_scope(...)` in every test, which must be defined in the library (presumably in `reasons/api.py`, which is clearly enormous given line 5835). So the library searches were run against the wrong path, a stale index, or an incomplete file set. Treat the 0-match results for `include`/`exclude` the same way: **weak evidence, not proof of absence**. Re-run against the full tree — including synonyms (`only`/`except`, `keep`/`drop`, `allow`/`deny`, `filter_in`/`filter_out`) — before concluding anything.

## If the question came from CI configuration

"Matrix include and exclude" is the standard vocabulary of CI matrix strategies (e.g., GitHub Actions `strategy.matrix`): the base matrix is the cross product of its keys, `include` is additive (appends combinations, and can extend already-generated combinations with extra variables), and `exclude` is subtractive (removes matching combinations via partial match, and cannot add anything). None of the observations cover `.github/workflows/` or any YAML — if that's the source of the question, that's the missing evidence, and the exact ordering/override rules must be read from those files.

## What's missing to answer definitively

- The function body containing `reasons/api.py:5835` — what `normed` embeds and what the threshold branch at line 5855 actually does.
- The implementation of `defeat_with_scope` and its lower-level primitive `defeat_justification` (seen in `tests/test_classify_defeaters.py`, accepting a `defeater_type` like `"migrated-retraction"`).
- Lines 200–306 of `tests/test_defeat_with_scope.py` — the observation cut off mid-test (`test_scope_ids_are_unique`).
- Any CI/workflow or config files, if that's the real source of the question.

## Topics to Explore

- [function] `reasons/api.py:defeat_with_scope` — The implementation behind the tests; shows exactly how additive scope-belief premises are created and wired into a derived SL defeater.
- [file] `reasons/api.py` — Read lines ~5820–5880 to learn what `normed` embeds and what happens when `sim_matrix[i, j] >= threshold` (the only matrix in the code).
- [repo] `.github/workflows/` — If "matrix include/exclude" means CI matrix strategy, the semantics live here; none of the observations cover config files.
- [function] `reasons/api.py:defeat_justification` — The lower-level defeat primitive used by `tests/test_classify_defeaters.py`; takes a `defeater_type` (one of 7 `DEFEAT_REASON_TYPES`) and is what `defeat_with_scope` likely composes.
- [general] `search-coverage-audit` — The library grep for "scope" returned zero matches despite `api.defeat_with_scope` existing; audit search paths/indices before trusting the include/exclude zero-match results.

## Beliefs

- `sim-matrix-is-derived-not-configured` — `sim_matrix` (reasons/api.py:5835) is computed at runtime as `normed @ normed.T`, a pairwise similarity matrix whose extent is determined by the nodes present, with no include/exclude configuration surface anywhere in the observed code.
- `defeat-with-scope-produces-scope-belief-premises` — Each entry in `scope_findings` becomes a new IN premise node with no justifications and metadata keys `scope_of` and `for_defeater`.
- `defeater-requires-scope-beliefs` — The defeater from `defeat_with_scope` has exactly one SL justification whose antecedents are the scope belief IDs, so retracting any single scope belief flips the defeater OUT and restores the defeated target to IN.
- `defeat-with-scope-raises-typed-errors` — `defeat_with_scope` raises KeyError for unknown node IDs, ValueError for a node with no justifications, IndexError for an out-of-range justification index, and ValueError for an empty `scope_findings` list.
- `scope-search-zero-match-is-unreliable` — The library search for "scope" returned 0 matches while the tests call `api.defeat_with_scope`, so the 0-match results for "include"/"exclude" are weak evidence of absence, not proof.
