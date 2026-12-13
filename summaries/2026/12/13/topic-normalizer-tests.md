---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Tests typically assert the shape of the returned list and are the fastest way to recover the intended contract.

# Why Tests Are the Fastest Path to the Returned-List Contract

## The core observation

The `search_shape_contract_in_tests` and `search_shape_contract_in_docs` queries in the observations both returned **zero matches** (`total_count: 0`). There is no docstring, no `-> list` annotation surfaced, and no prose statement saying "returns a list of X." Yet the shape is unambiguous — it's encoded in the assertions.

The contract is recovered by reading *how* tests index into the result, not by reading a declaration.

## The contract as inferred from `tests/test_api.py`

Four distinct return shapes appear in the first 300 lines, and each is pinned only by assertions:

### 1. Dict-with-list envelope (`get_status`, `list_nodes`)

```python
# test_api.py, TestGetStatus.test_empty
result = api.get_status(db_path=db_path)
assert result["nodes"] == []
assert result["total"] == 0
```

The empty case is doing extra work here: it proves `result` is a **dict** (not a bare list) **and** that the `"nodes"` key exists even when there are no nodes. Without this test, a developer might guess `get_status()` returns `[]`.

Then `test_with_nodes` refines the *inner* shape:

```python
ids = [n["id"] for n in result["nodes"]]
assert "a" in ids and "b" in ids
```

So each element is a dict with at least an `"id"` key. `list_nodes` follows the same envelope — `test_list_depth_range` asserts `result["nodes"]` and `test_list_by_label_no_match` asserts `result["count"] == 0`, revealing both the `"nodes"` and `"count"` keys.

### 2. Bare list (`get_belief_set`)

```python
# test_api.py, TestGetBeliefSet.test_belief_set
result = api.get_belief_set(db_path=db_path)
assert result == ["a"]
```

This is the counterexample that makes the pattern meaningful — a *different* function returns a bare list, not a dict. You only learn that by seeing the direct `==` comparison against a list literal, with no key access. This is why "shape" is per-function, not project-wide.

### 3. Mutation envelope with `changed` (`retract_node`, `assert_node`, `propagate`)

```python
# TestRetractNode.test_retract_already_out
result = api.retract_node("a", db_path=db_path)
assert result["changed"] == []

# TestAssertNode.test_assert_already_in
assert result["changed"] == []

# TestPropagate.test_no_changes
assert result["changed"] == []
```

Three separate tests repeat the same shape, which is what makes this a **contract**: callers can rely on `["changed"]` being a list that is empty exactly when nothing moved. The existing positive tests (`test_retract_cascades` doing `set(result["changed"]) == {"a", "b"}`) then pin the *contents* — node IDs, not node dicts.

### 4. Mixed envelope (`add_nogood`)

```python
# TestAddNogood.test_nogood
assert result["nogood_id"] == "nogood-a-b"
assert result["nodes"] == ["a", "b"]
assert len(result["changed"]) > 0
```

This one stores a bare ID list under `"nodes"` (not dicts), plus `"changed"` from the mutation family. Only the test reveals that `"nodes"` here is `list[str]` while `get_status()["nodes"]` is `list[dict]`.

## Why the empty-case assertions are the fastest signal

Every one of the four shapes above is settled by a test whose **only** job is to exercise the zero-length path (`test_empty`, `test_retract_already_out`, `test_assert_already_in`, `test_no_changes`, `test_list_by_label_no_match`). These are the highest-value tests for recovering a contract because:

- `result["changed"] == []` distinguishes "returns dict with empty list" from "returns empty list" from "returns None."
- `result["nodes"] == []` proves the key exists on the empty path — a source read of only the non-empty branch would miss whether the key is always present.
- `result == ["a"]` proves `get_belief_set` is *not* wrapped in a dict.

## What the observations do NOT cover

The search results returned `total_count: 0` for `def .*list|-> list|return \[`, which means **no source for `reasons/api.py` was included**. As a result:

- We can infer the tested contract, but cannot confirm the implementation matches for, e.g., un-tested filter combinations of `list_nodes`.
- `tests/test_api.py` was truncated to 300 of 2441 lines, so shapes for `search`, `explain_node`, and others beyond the shown slice are unverified.
- `tests/test_outlist.py` shows `api.add_node` returning a dict (`result["truth_value"]`, `result["type"]`) but not the full key set.

The missing piece is the source of `reasons/api.py` and the remaining ~2100 lines of `tests/test_api.py` — together those would confirm whether the tested shapes are *complete* contracts or just the observed subset.

## Topics to Explore

- [file] `reasons/api.py` — Verify each tested return shape actually originates here and check for return statements that no test exercises.
- [function] `reasons/api.py:list_nodes` — The dict-with-`nodes`-and-`count` envelope and how `min_depth`/`max_depth`/`label` filters combine.
- [function] `reasons/api.py:get_belief_set` — Why this one returns a bare list while `get_status` returns a dict; confirm it's intentional.
- [file] `tests/test_api.py` — Read lines 300–2441 for the untested-by-observation shapes (`search`, `explain_node`, `compact`).
- [general] `api-return-shape-convention` — Whether "mutation ops return `{changed: [...]}`" is a documented rule or an emergent coincidence across `retract`, `assert`, and `propagate`.

## Beliefs

- `mutation-functions-return-changed-list` — `retract_node`, `assert_node`, and `propagate` all return a dict with a `"changed"` key whose value is a list of node IDs, empty when nothing moved.
- `get-status-returns-dict-with-nodes-list` — `get_status` returns a dict containing `"nodes"` (list of node dicts, each with at least `"id"`), `"total"`, and `"in_count"`.
- `get-belief-set-returns-bare-id-list` — `get_belief_set` returns a bare `list[str]` of IN node IDs, not a dict envelope.
- `list-nodes-returns-dict-envelope` — `list_nodes` returns a dict with `"nodes"` (list of dicts) and `"count"`, distinct from the bare-list shape of `get_belief_set`.
- `empty-case-tests-pin-return-type` — The empty-path tests (`test_empty`, `test_retract_already_out`, `test_assert_already_in`, `test_no_changes`, `test_list_by_label_no_match`) are what distinguish dict-envelope returns from bare-list returns.
