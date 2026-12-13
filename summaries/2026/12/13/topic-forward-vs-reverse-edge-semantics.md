---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether the toleration policy for dangling dependents is mirrored for dangling antecedents, and whether that symmetry is intentional or emergent.

## Direct answer

No — the observed toleration policy is **not mirrored** for dangling antecedents at the propagation layer. Dangling dependents have an explicit, tested `warn`-and-skip behavior in `_propagate`; dangling antecedents are handled elsewhere, and the exact handling is only partly visible in the observations. The broad “don’t crash on missing references” behavior may be symmetric in effect, but the specific policy is **emergent rather than intentionally mirrored**.

### Dangling dependents: explicit, dedicated policy

The dependent-side behavior is clearly intentional:

- `reasons/network.py:942` logs a warning when propagation encounters a dependent ID that is not a real node:
  - `self._log("warn", dep_id, f"dangling dependent of {current_id}")`
- `tests/test_dangling_dependents.py:1-3` describes the test module as validating that propagation skips dangling dependent references with a warning instead of crashing with `KeyError` (issue #22).
- The test suite covers many paths:
  - retract: `tests/test_dangling_dependents.py:14`
  - assert: `tests/test_dangling_dependents.py:20`
  - warnings: `tests/test_dangling_dependents.py:47`
  - dangling IDs not in `changed`: `tests/test_dangling_dependents.py:179`
  - dangling IDs not entering `visited`: `tests/test_dangling_dependents.py:209`
- Dangling dependents are also treated as index-integrity problems: `verify_dependents()` detects an extra dependent such as `"ghost"` in `tests/test_dependents_integrity.py`, and `_rebuild_dependents()` clears stale entries in `test_rebuild_clears_stale_entries`.
- The storage-layer search for `dependent` returned zero matches, which is consistent with dependents being an in-memory reverse index that can be rebuilt rather than primary persisted data.

So the dependent policy is: **tolerate during propagation with a warning, but detect/repair as an index inconsistency elsewhere.**

### Dangling antecedents: no analogous propagation warning observed

No mirror of the `network.py:942` warning is visible for antecedents:

- The observed `dangling` search does **not** show a `"dangling antecedent"` warning in `reasons/network.py`.
- There is a test named `test_dangling_antecedent_reference` at `tests/test_dependents_integrity.py:313`, but it is in the **integrity** test module, not the dangling-dependent propagation module. Its body was not included in the returned lines, so its exact assertions are unknown.
- `reasons/derive.py:627-630` shows a different, derivation-layer policy: proposals with missing antecedents or missing `unless` nodes are collected into `skipped` with a `"missing nodes"` reason. That is not the same as the propagation warning policy.

Thus, based on the observations, dangling antecedents are **not handled by the same `_propagate` warn-and-skip mechanism**. They appear to be handled by integrity/rebuild logic and/or derivation validation, but the exact runtime behavior in `_recompute` or antecedent evaluation is not shown.

### Intentional or emergent?

The dependent-side symmetry is **intentional**: it has a dedicated issue reference, dedicated tests, a specific warning message, and assertions about warning target/timestamp and propagation continuation.

The antecedent-side behavior looks **emergent / differently motivated**: there is no dedicated dangling-antecedent propagation test module and no observed analogous warning. The asymmetry likely reflects data-model differences:

- Dependents are a reverse index/cache; a dangling dependent is stale index data that propagation can safely skip and `_rebuild_dependents()` can repair.
- Antecedents are primary justification references; a missing antecedent is a real logical/reference defect or an unsatisfied condition, so it is treated through integrity checks or derivation skipping instead of a propagation warning.

This conclusion is somewhat limited because the observations do not include the body of `test_dangling_antecedent_reference`, the full `_propagate`/`_recompute` implementation, or `add_node`/`add_justification` handling for missing antecedent IDs. What is missing is the actual antecedent evaluation path in `Network`.

## Topics to Explore

- [file] `reasons/network.py` — Inspect `_propagate` and the antecedent evaluation path around line 942 to confirm whether missing antecedents are skipped, treated as `OUT`, or raise.
- [function] `reasons/network.py:verify_dependents` — Understand exactly how extra/missing dependents are computed and whether dangling antecedents affect the expected reverse index.
- [file] `tests/test_dependents_integrity.py` — Read the full `test_dangling_antecedent_reference` at line 313 to see what behavior is actually asserted.
- [file] `reasons/derive.py` — Review the missing-antecedent skip logic at lines 627-630 and distinguish derivation-layer validation from network propagation.
- [general] `dependents-index-persistence` — Confirm whether the dependents reverse index is intentionally non-persisted and rebuilt in memory, which would explain why dangling dependents are tolerated differently from missing antecedents.

## Beliefs

- `dangling-dependent-propagation-logs-warning` — `Network._propagate` emits a `warn` log with target equal to the missing dependent ID and message `dangling dependent of <current_id>` at `reasons/network.py:942`.
- `dangling-dependent-propagation-skips-invalid-ids` — Tests assert dangling dependent IDs are excluded from the returned `changed` list and do not enter the visited set (`tests/test_dangling_dependents.py:179`, `:209`).
- `dangling-dependents-have-dedicated-regression-suite` — `tests/test_dangling_dependents.py` is dedicated to issue #22 and covers retract, assert, challenge, and add_justification paths.
- `dangling-antecedents-have-integrity-test-only` — The observed test named `test_dangling_antecedent_reference` is located at `tests/test_dependents_integrity.py:313`, not in the dangling-dependent propagation suite.
- `derive-pipeline-skips-missing-antecedents` — `reasons/derive.py:627-630` records proposals with missing antecedent or `unless` IDs as skipped with a missing-nodes reason.
- `storage-layer-has-no-dependent-index` — The storage-layer search for `dependent` returned zero matches, consistent with dependents being rebuilt in memory rather than persisted.
