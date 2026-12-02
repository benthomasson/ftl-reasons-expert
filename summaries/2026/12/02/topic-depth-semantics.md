---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explore behavior for `depth=0`, `depth=1`, `depth>1`, and the PostgreSQL `depth != 1` limitation.

There are two different “depth” concepts in these observations, and they should not be conflated:

1. **Derivation depth** in `reasons/derive.py` — how far a belief is from base premises in a justification chain.
2. **Search expansion depth** in `reasons/mcp_server.py` / `reasons/api.py` — how many hops to expand along justification chains during search.

## Derivation depth behavior

The core implementation is `_get_depth` in `reasons/derive.py:115`.

### `depth=0`

A node is treated as depth `0` when it is not present in the `derived` mapping:

```python
if node_id not in derived:
    memo[node_id] = 0
    return 0
```

This matches the prompt language in `reasons/derive.py:32`:

> Base premises (depth-0): Observable facts with no justifications

The tests confirm this in `tests/test_derive.py:test_get_depth`: premises `a` and `b` return depth `0`.

Filtering behavior is also visible:
- `max_depth_filter=0` keeps only premises; `test_build_prompt_max_depth` asserts `total_derived == 0` and `total_in == 3`.
- `premises_only=True` excludes derived nodes; `test_build_prompt_premises_only` asserts `"derived-ab" not in prompt`.

### `depth=1`

A derived node with only depth-0 antecedents gets depth `1`:

```python
memo[node_id] = max_d + 1
```

In `tests/test_derive.py:test_get_depth`, node `c` has antecedents `a` and `b`, both depth `0`, so `_get_depth("c", ...) == 1`.

This matches `reasons/derive.py:33`:

> Derived conclusions (depth-1+): Justified by antecedents via SL rules

Also, `reasons/derive.py:45` describes grouping related base beliefs as creating:

> new depth-1

Filtering behavior:
- `min_depth=1` includes derived nodes at depth `1+`; `test_build_prompt_min_depth` asserts only `derived-ab` passes.
- `min_depth=1, max_depth_filter=1` keeps only depth-1 derived nodes; `test_build_prompt_depth_range` asserts only `zz-mid-node` passes.

### `depth>1`

Depth grows recursively through justification antecedents:

```python
max_d = 0
for j in justifications:
    for a in j.get("antecedents", []):
        max_d = max(max_d, _get_depth(a, nodes, derived, memo))
memo[node_id] = max_d + 1
```

So a derived node whose antecedent is itself derived at depth `1` becomes depth `2`, and so on.

`tests/test_derive.py:test_get_depth` confirms:
- `a`, `b` → depth `0`
- `c` from `a,b` → depth `1`
- `d` from `c` → depth `2`

The prompt also describes this composition in `reasons/derive.py:44`:

> Combine existing conclusions into higher-level claims (depth N+1 from depth N)

Important implementation detail: `build_prompt` computes depth and dependency info from the **full graph before filtering** (`reasons/derive.py:466`). So min/max depth filters do not change the computed depth of a node; they only decide which already-depth-annotated nodes appear in the prompt.

## Search depth and the PostgreSQL limitation

The search-facing `depth` parameter is different. `reasons/mcp_server.py:58` defines:

```python
def search(query: str, output_format: str = "markdown", depth: int = 1, ...)
```

and `reasons/mcp_server.py:65` documents it as:

> Hops to expand along justification chains (default 1)

It then calls:

```python
return api.search(..., depth=depth, ...)
```

For PostgreSQL, the dispatch layer explicitly rejects anything except `depth == 1`:

```python
if depth != 1:
    raise NotImplementedError("depth is not supported with PostgreSQL")
```

This is at `reasons/api.py:3124-3125`.

So for PostgreSQL:
- `depth=1` is accepted.
- `depth=0` raises `NotImplementedError`.
- `depth>1` raises `NotImplementedError`.
- The default MCP search call works because the default is `1`.

This limitation is about the **search expansion parameter**, not derivation depth. A PostgreSQL-backed network can still contain derived nodes of derivation depth `0`, `1`, or `>1`; the restriction is specifically that PostgreSQL search dispatch does not support non-default search expansion depth.

The observations do **not** show the non-PostgreSQL `api.search` expansion implementation or `PgApi.search` body, so the exact result-set behavior for `depth=0` and `depth>1` on the SQLite/in-memory backend is not directly verifiable from the provided snippets. What is clear is:
- the public contract says `depth` means hops along justification chains;
- default search depth is `1`;
- PostgreSQL only supports `depth == 1` and raises for every other value.

## Topics to Explore

- [function] `reasons/api.py:search` — Inspect the non-PostgreSQL search implementation to verify actual `depth=0` and `depth>1` expansion semantics.
- [function] `reasons/pg.py:PgApi.search` — Check how PostgreSQL search is implemented and why the dispatch layer restricts `depth` to `1`.
- [file] `reasons/mcp_server.py` — Review the MCP tool contract for `search(depth=...)` and how default arguments are exposed to callers.
- [file] `tests/test_derive.py` — Study the derivation-depth tests and min/max depth filtering cases.
- [general] `search-depth-vs-derivation-depth` — Clarify naming/documentation because both concepts are called “depth” but have different semantics.

## Beliefs

- `derivation-depth-zero-is-premise` — `_get_depth` returns `0` for any node not present in the `derived` mapping, which corresponds to a base premise.
- `derivation-depth-recurses-through-justifications` — `_get_depth` computes a derived node’s depth as the maximum antecedent depth plus one.
- `derive-depth-filtering-uses-full-graph` — `build_prompt` computes depth and dependency info from the full graph before applying min/max depth filters.
- `mcp-search-default-depth-is-one` — The MCP `search` function exposes `depth: int = 1`, documented as hops to expand along justification chains.
- `postgres-search-rejects-non-one-depth` — PostgreSQL API dispatch raises `NotImplementedError` whenever search `depth != 1`.
