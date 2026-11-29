---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Compare the read-only `verify_dependents()` contract with the mutating `_rebuild_dependents()` to understand how corruption is detected vs. repaired.

## Contract comparison

**Caveat:** The observations give the signatures and call sites for both methods, but not the actual bodies of `reasons/network.py`. So the exact line-by-line algorithm is missing. The contract below is inferred from the signatures, tests, and production call sites.

| Aspect | `verify_dependents()` | `_rebuild_dependents()` |
|---|---|---|
| Definition | `reasons/network.py:44` | `reasons/network.py:27` |
| Signature | `def verify_dependents(self) -> list[str]` | `def _rebuild_dependents(self) -> None` |
| Mutates state? | No — read-only | Yes — destructive rebuild |
| Purpose | Detect corruption | Repair corruption |
| Output | List of human-readable error strings | `None` |
| Clean state signal | `[]` | Not applicable; it just normalizes |
| Primary usage | Tests/diagnostics | Import/load paths and repair tests |

### Detection: `verify_dependents()`

`verify_dependents()` is the **read-only integrity check**. The tests in `tests/test_dependents_integrity.py` define its observable contract:

- A clean network returns an empty list: `assert net.verify_dependents() == []` at `tests/test_dependents_integrity.py:102`.
- It detects **extra reverse-index entries**. For example, adding `"ghost"` to a node’s `dependents` set produces an error containing `"extra"` and `"ghost"` at `tests/test_dependents_integrity.py:108`.
- It detects **missing reverse-index entries**. For example, removing `"b"` from an antecedent’s `dependents` set produces an error containing `"missing"` and `"b"` at `tests/test_dependents_integrity.py:117`.
- It must not mutate state. `test_does_not_modify_state` calls `verify_dependents()` and then asserts the bogus `"ghost"` entry is still present at `tests/test_dependents_integrity.py:125`.

The tests imply the check compares each node’s actual `dependents` set against the dependents implied by the justification graph. Both `antecedents` and `outlist` references are part of that reverse index, as shown by `test_outlist_dependency` and `test_both_antecedent_and_outlist` in `tests/test_dependents_integrity.py`.

### Repair: `_rebuild_dependents()`

`_rebuild_dependents()` is the **mutating canonical rebuild**. Its contract is also established by tests:

- It clears existing `dependents` entries before rebuilding. `test_rebuild_clears_stale_entries` injects `"phantom"` into a node’s `dependents`, verifies corruption exists, calls `_rebuild_dependents()`, and asserts `"phantom"` is gone at `tests/test_dependents_integrity.py:80-89`.
- It recomputes the reverse index from justifications. A single antecedent relationship produces `net.nodes["a"].dependents == {"b"}` in `test_single_dependency`.
- It handles `outlist` dependencies too: `test_outlist_dependency` expects the dependent to appear in the outlist target’s `dependents`.
- It repairs both corrupt cases:
  - Extra entry: `tests/test_dependents_integrity.py:227-228` detects corruption with `verify_dependents()`, repairs with `_rebuild_dependents()`, then verifies clean.
  - Missing entry: `tests/test_dependents_integrity.py:237-238` does the same after clearing a required dependent.
- It is idempotent: calling it twice produces the same dependents snapshot in `test_rebuild_idempotent`.

Production usages show it is used after bulk operations where recomputing is safer than incrementally maintaining the index:

- `reasons/import_agent.py:37` and `reasons/import_agent.py:84` call `network._rebuild_dependents()`.
- `reasons/storage.py:433` calls `network._rebuild_dependents()`.

In contrast, `verify_dependents()` has no production call sites in the observations; it is used by tests and integrity assertions such as `assert_clean()` at `tests/test_dependents_integrity.py:24`.

### How they fit together

The two methods form a **detect → repair** loop:

1. After mutations, tests call `assert_clean()`, which runs `verify_dependents()` and fails if the reverse index is inconsistent.
2. If corruption exists, `_rebuild_dependents()` clears all dependents and recomputes them from justifications.
3. A subsequent `verify_dependents()` should return `[]`.

Also note that `reasons/verify.py` in the observations is unrelated to this mechanism — it verifies beliefs against source documents via an LLM, not the dependents reverse index. The relevant verification function is `reasons/network.py:verify_dependents`.

The dangling-dependent tests in `tests/test_dangling_dependents.py` show an adjacent runtime behavior: propagation skips ghost dependent IDs with warning logs rather than crashing. That does not replace integrity checking; it is defensive runtime handling for corrupt or stale reverse-index entries.

## Topics to Explore

- [function] `reasons/network.py:verify_dependents` — Read the exact implementation to confirm iteration order, error message format, and how it handles dangling antecedent references.
- [function] `reasons/network.py:_rebuild_dependents` — Inspect the clear-and-recompute logic, especially how `antecedents`, `outlist`, and missing referenced nodes are handled.
- [file] `reasons/network.py` — Review all mutation paths (`add_node`, `retract`, `add_justification`, `supersede`, `challenge`, etc.) to see which maintain `dependents` incrementally.
- [file] `reasons/storage.py` — Look around line 433 to understand why loading/restoring calls `_rebuild_dependents()`.
- [file] `reasons/import_agent.py` — Look around lines 37 and 84 to see why import operations rebuild the dependents index.

## Beliefs

- `verify-dependents-is-read-only` — `verify_dependents()` returns error strings but does not alter any node’s `dependents` set, as asserted by `test_does_not_modify_state`.
- `verify-dependents-produces-error-list` — `verify_dependents()` returns `[]` for a clean index and strings containing `extra` or `missing` plus the relevant node id for corruption.
- `rebuild-dependents-mutates-and-clears` — `_rebuild_dependents()` returns `None` and clears all `dependents` entries before recomputing them from justifications.
- `rebuild-dependents-repairs-verify-errors` — Calling `_rebuild_dependents()` after a non-empty `verify_dependents()` result makes the next verification clean in the corruption tests.
- `dependents-index-includes-outlist-references` — The reverse `dependents` index tracks both `antecedents` and `outlist` references, as shown by `test_outlist_dependency` and `test_both_antecedent_and_outlist`.
