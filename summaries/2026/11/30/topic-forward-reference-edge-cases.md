---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Probe whether `add_node("b", sl=["a"])` before `add_node("a")` leaves a stale index, and whether `import_json` is the only consumer that depends on `_rebuild_dependents()` to fix it.

## Short answer

The observations are **not sufficient to prove either claim**.

- We **cannot** determine whether `add_node("b", sl=["a"])` before `add_node("a")` leaves a stale index because the body of `add_node` at `reasons/api.py:277` is not shown, and no observed test covers that exact ordering.
- `import_json` is **not supported as the only consumer** of `_rebuild_dependents()`. The observations show direct calls in `reasons/import_agent.py:37`, `reasons/import_agent.py:84`, and `reasons/storage.py:433`, plus many test usages. The body of `import_json` at `reasons/api.py:2176` is also missing, so its relationship to those call sites is unverified.

## 1. Does out-of-order `add_node` leave a stale index?

The key implementation is missing. `add_node` is defined at:

- `reasons/api.py:277` — `def add_node(`

But the observations do not include its body. So we cannot see whether it:

1. fails if the antecedent node does not exist,
2. silently skips reverse-index registration,
3. creates a placeholder,
4. queues the dependency until later,
5. or registers it through another path such as `add_justification`.

The observed tests also do **not** cover the specific ordering in question. The dependents-integrity tests cover normal mutation paths, e.g.:

- `tests/test_dependents_integrity.py` — `test_after_add_node_with_justification`
- `tests/test_dependents_integrity.py` — `test_after_add_justification`
- `tests/test_dependents_integrity.py` — `test_after_retract_and_restore`

They do not appear to call `add_node("b", sl=...)` before `add_node("a")`.

The dangling-dependent tests are also not this case. `tests/test_dangling_dependents.py` manually injects ghost IDs into existing nodes’ `dependents` sets:

```python
net.nodes["a"].dependents.add("ghost")
```

That tests propagation robustness for **extra/dangling reverse-index entries**, not the case where a reverse-index entry is **missing** because the parent node did not exist when the child was added.

So the likely risk is not “stale extra entry” but rather “missing dependent entry”:

- `b` has a justification with antecedent `a`,
- `a` did not exist when `b` was added,
- therefore `a.dependents` may never receive `"b"`,
- and `verify_dependents()` should report a missing dependent if it compares justifications against reverse-index entries.

But that remains a hypothesis until `add_node` is inspected.

A useful probe would be:

```python
from reasons import Justification
from reasons.network import Network

net = Network()
net.add_node("b", "Derived B", justifications=[
    Justification(type="SL", antecedents=["a"]),
])
net.add_node("a", "Premise A")

print(net.nodes["a"].dependents)   # expected: {"b"}
print(net.verify_dependents())     # expected: [] if consistent

net._rebuild_dependents()
print(net.nodes["a"].dependents)
print(net.verify_dependents())
```

At the API level, first confirm the accepted `sl` type. Observed tests use strings such as `sl="a,b,c"` in `tests/test_any_mode.py:22`, while the prompt uses `sl=["a"]`. The accepted type is not established by the observations.

## 2. Is `import_json` the only consumer of `_rebuild_dependents()`?

No, not based on the observations.

`_rebuild_dependents` is defined at:

- `reasons/network.py:27` — `def _rebuild_dependents(self) -> None:`

Direct production call sites include:

- `reasons/import_agent.py:37` — `network._rebuild_dependents()`
- `reasons/import_agent.py:84` — `network._rebuild_dependents()`
- `reasons/storage.py:433` — `network._rebuild_dependents()`

There are also many test usages in `tests/test_dependents_integrity.py`.

`import_json` is defined at:

- `reasons/api.py:2176` — `def import_json(...)`

But its body is not shown. So we cannot tell whether `import_json`:

- calls `_rebuild_dependents()` directly,
- delegates to `Storage` or `import_agent`,
- or relies on some other repair path.

What we can say is: **`import_json` is not the only observed call site or consumer of `_rebuild_dependents()`**. At minimum, `import_agent` and `storage` contain production call sites. Whether those are ultimately invoked by `import_json` requires tracing the call graph.

The `find_rebuild_dependents_definition` query returning zero is misleading; the usages list clearly shows the definition at `reasons/network.py:27`.

## What is missing

To fully answer both parts, inspect:

- the body of `reasons/api.py:277:add_node`
- the body of `reasons/api.py:2176:import_json`
- `reasons/network.py:27:_rebuild_dependents`
- the code around `reasons/storage.py:433`
- the code around `reasons/import_agent.py:37` and `reasons/import_agent.py:84`
- whether `sl` accepts a list, a comma-separated string, or both
- whether `add_node` routes through `add_justification` or writes `dependents` directly

## Topics to Explore

- [function] `reasons/api.py:add_node` — Contains the implementation that determines whether an out-of-order antecedent is skipped, rejected, or queued.
- [function] `reasons/network.py:_rebuild_dependents` — Defines the canonical reverse-index rebuild logic, including whether it clears stale entries before rebuilding.
- [file] `reasons/storage.py` — Contains the production call site at line 433 and may be the path used by serialization/import code.
- [file] `reasons/import_agent.py` — Contains two `_rebuild_dependents()` calls and shows why imported agent data needs repair.
- [general] `out-of-order-add-node-regression-test` — A focused probe should add `b` before `a`, call `verify_dependents()`, then call `_rebuild_dependents()` and re-verify.

## Beliefs

- `rebuild-dependents-defined-in-network-py` — `_rebuild_dependents` is defined at `reasons/network.py:27`.
- `rebuild-dependents-has-call-sites-outside-import-json` — Direct calls exist at `reasons/import_agent.py:37`, `reasons/import_agent.py:84`, and `reasons/storage.py:433`.
- `verify-dependents-detects-missing-and-extra-index-entries` — Tests in `tests/test_dependents_integrity.py` assert that `verify_dependents()` detects both extra ghost dependents and missing dependents.
- `dangling-dependents-tests-model-extra-index-entries` — `tests/test_dangling_dependents.py` manually adds nonexistent IDs to `dependents`; it does not test adding a child before its antecedent node exists.
- `add-node-tests-use-string-sl` — Observed tests pass `sl` as comma-separated strings such as `sl="a,b,c"` in `tests/test_any_mode.py:22`; no observed test uses `sl=["a"]`.
