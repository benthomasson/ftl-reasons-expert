---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Understand how `any_mode` expands a single SL into per-antecedent justifications in the SQLite path, since porting it to `PgApi.add_node`/`add_justification` is likely the smallest gap to close.

The `any_mode` behavior is an **API-level expansion**, not a storage-level concept. In the SQLite/non-PostgreSQL path, `reasons/api.py` takes a single `SL` justification such as `sl="a,b,c"` and, instead of storing one justification with three antecedents, stores **three separate justifications**, each with exactly one antecedent. That makes the premises behave like alternatives/OR rather than a conjunction/AND.

## How the SQLite path expands `any_mode`

### 1. `add_node`: one node, many single-antecedent justifications

`api.add_node` accepts `any_mode: bool = False` at `reasons/api.py:287`, and documents it at `reasons/api.py:306` as:

- “expand SL into one justification per antecedent (OR)”

The critical expansion branch is at `reasons/api.py:324`:

```python
if any_mode and len(antecedents) > 1:
```

So expansion only happens when:

- `any_mode=True`
- the SL parses to more than one antecedent

When that branch runs, the comma-separated SL antecedents are turned into individual justification records. The resulting node has **N justifications**, each with **one antecedent**, rather than one justification with N antecedents.

This is confirmed by `tests/test_any_mode.py:22-26`:

```python
api.add_node("x", "Conclusion", sl="a,b,c", any_mode=True, db_path=db)
node = api.show_node("x", db_path=db)
assert len(node["justifications"]) == 3
for j in node["justifications"]:
    assert len(j["antecedents"]) == 1
```

By contrast, without `any_mode`, the same SL creates one conjunctive justification with three antecedents; see `tests/test_any_mode.py:75-84`.

### 2. Semantics: node stays IN until all alternatives are out

Because each antecedent gets its own justification, retracting one premise does not necessarily retract the conclusion. If any other single-antecedent justification remains supported, the node stays `IN`.

Tests:

- Retract one of three premises: node remains `IN` — `tests/test_any_mode.py:29-38`
- Retract all premises: node becomes `OUT` — `tests/test_any_mode.py:41-48`

### 3. `unless` / outlist is copied per expanded justification

When `any_mode` expands an SL, the outlist is preserved on each generated justification. Test `tests/test_any_mode.py:60-68`:

```python
api.add_node("x", "Conclusion", sl="a,b", unless="enemy", any_mode=True, db_path=db)
...
assert len(node["justifications"]) == 2
for j in node["justifications"]:
    assert "enemy" in j["outlist"]
```

So the expansion is not just “split antecedents”; each per-antecedent justification carries the same `unless`/outlist metadata.

### 4. Single-premise SL is not expanded

If `sl="a"` and `any_mode=True`, there is still only one justification. This follows from the `len(antecedents) > 1` guard at `reasons/api.py:324`, and is verified by `tests/test_any_mode.py:51-56`.

### 5. `add_justification` performs the same expansion, limited to `SL`

`api.add_justification` also accepts `any_mode` at `reasons/api.py:413` and documents it at `reasons/api.py:426`.

Its expansion gate is at `reasons/api.py:457`:

```python
if any_mode and jtype == "SL" and len(antecedents) > 1:
```

This means `add_justification` expands only when the new justification is of type `SL` and has multiple antecedents. It does not expand non-`SL` justification types.

Test `tests/test_any_mode.py:88-96` shows the behavior:

```python
api.add_node("x", "Conclusion", sl="a", db_path=db)
api.add_justification("x", sl="b,c", any_mode=True, db_path=db)
...
# Original SL(a) + SL(b) + SL(c) = 3
assert len(node["justifications"]) == 3
```

So existing justifications are untouched; only the newly added `SL` justification is expanded into per-antecedent alternatives.

### 6. `premise_count` reflects the expanded shape

With `any_mode=True`, the returned `premise_count` is based on the expanded per-justification antecedent count, not the original comma-separated SL length. Test `tests/test_any_mode.py:127-132` expects:

```python
result = api.add_node("x", "Conclusion", sl="a,b,c", any_mode=True, db_path=db)
assert result["premise_count"] == 1
```

This also feeds CLI warning behavior: `reasons/cli.py:35-37` only warns for multi-premise SL when `not any_mode`.

### 7. Derive/apply-proposals path uses the same flag

`reasons/derive.py:664` maps a proposal mode to the API flag:

```python
any_mode=p.get("mode") == "any",
```

So when proposals are applied, `mode == "any"` flows into the same `add_node`/`add_justification` expansion semantics. A PostgreSQL port must therefore also cover derived/apply-proposal paths that pass this flag.

## Why PostgreSQL currently cannot use it

The PostgreSQL backend is blocked at the API layer before `PgApi` can do anything:

- `reasons/api.py:313-314`:

```python
if any_mode:
    raise NotImplementedError("any_mode is not supported with PostgreSQL")
```

- `reasons/api.py:432-433`:

```python
if any_mode:
    raise NotImplementedError("any_mode is not supported with PostgreSQL")
```

The observed `PgApi` methods are:

- `PgApi.add_node` at `reasons/pg.py:215`
- `PgApi.add_justification` at `reasons/pg.py:290`

The observed signatures do not show an `any_mode` parameter. So the gap is not a schema concept called `any_mode`; it is that `PgApi` has not been taught to emit multiple single-antecedent justification records from one multi-antecedent `SL`.

## Likely smallest port to `PgApi`

The smallest implementation is probably:

1. Factor the SQLite expansion logic into a helper that converts one `SL` string plus `any_mode` into a list of justification specs.
2. In `PgApi.add_node`, create the node once, then insert one justification per antecedent when `any_mode=True` and there is more than one antecedent.
3. In `PgApi.add_justification`, only expand when `any_mode=True`, `jtype == "SL"`, and `len(antecedents) > 1`, matching `reasons/api.py:457`.
4. Preserve `unless`/outlist on every expanded justification.
5. Return/calculate `premise_count` consistently with the expanded justifications, as tested for the SQLite path.
6. Remove the PostgreSQL `NotImplementedError` guards only after `PgApi` supports the behavior.

The observations do not include the full bodies of `reasons/api.py:add_node`, `reasons/api.py:add_justification`, `reasons/storage.py`, or `reasons/pg.py`, so the exact call sequence is inferred. But the branch conditions and tests are enough to establish the intended behavior.

## Topics to Explore

- [file] `reasons/api.py` — Read the full `add_node` and `add_justification` bodies around lines 277-350 and 406-470 to see the exact parsing, justification construction, and return-value logic for `premise_count`.
- [function] `reasons/pg.py:PgApi.add_node` — Inspect the PostgreSQL node-insertion path to determine where to create multiple single-antecedent justifications without duplicating the node.
- [function] `reasons/pg.py:PgApi.add_justification` — Inspect the PostgreSQL justification insertion and truth-value recomputation path so the port preserves restoration semantics.
- [file] `reasons/storage.py` — Compare how SQLite stores justification/antecedent records after `api.py` expansion.
- [general] `pg-any-mode-port` — Design a shared helper that expands `SL` into per-antecedent justification specs for both SQLite and PostgreSQL.

## Beliefs

- `any-mode-is-api-level-expansion` — `any_mode` is implemented in `reasons/api.py` by expanding one `SL` into multiple single-antecedent justifications; no `any_mode` symbol is defined in storage or `PgApi`.
- `any-mode-add-expands-only-multi-antecedent-sl` — In `add_node`, expansion runs only when `any_mode` is true and `len(antecedents) > 1` at `reasons/api.py:324`.
- `any-mode-add-justification-limits-expansion-to-sl` — In `add_justification`, expansion is gated by `any_mode and jtype == "SL" and len(antecedents) > 1` at `reasons/api.py:457`.
- `postgres-blocks-any-mode-at-api-layer` — `reasons/api.py` raises `NotImplementedError("any_mode is not supported with PostgreSQL")` at lines 313-314 and 432-433, preventing `PgApi` from receiving `any_mode`.
- `any-mode-preserves-outlist-per-justification` — Tests require each expanded justification to retain the `unless`/outlist, as shown in `tests/test_any_mode.py:60-68`.
