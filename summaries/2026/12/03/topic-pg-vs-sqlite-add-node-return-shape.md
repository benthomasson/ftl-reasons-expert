---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: `PgApi.add_node` returns a `premise_count` computed as the count of premise *nodes* in the domain, while SQLite returns `max(len(j.antecedents))`; worth reconciling independent of `any_mode`, since `api.py` callers may rely on it.

## `premise_count` semantics diverge across backends

The observations confirm that `add_node` returns a field named `premise_count`, but the two backends compute it from completely different things.

### SQLite branch

`reasons/api.py:add_node` (defined at line 277) precedes the PostgreSQL dispatch at line 315 with an `any_mode` guard:

```python
# reasons/api.py:313-315
if any_mode:
    raise NotImplementedError("any_mode is not supported with PostgreSQL")
return _pg_dispatch(pg_conninfo, domain_id, "add_node", ...)
```

If we're not on the PG path, execution reaches the local network path:

- `node = net.add_node(...)` at `reasons/api.py:386`
- `max_premises = max((len(j.antecedents) for j in justifications), default=0)` at `reasons/api.py:395`
- `"premise_count": max_premises` at `reasons/api.py:400`

So on SQLite, **`premise_count` is "the largest number of antecedents across the justifications just attached to this node"**. With `any_mode=True`, the multi-antecedent SL was expanded (line 324) into N justifications each with one antecedent, so the max collapses to `1` — which is exactly what `tests/test_any_mode.py::test_add_any_returns_low_premise_count` (line 122–129) asserts, and `test_add_returns_premise_count` (line 114–120) asserts `3` for the non-`any_mode` path (`sl="a,b,c"`). This is the contract `api.py` and `cli.py` are written against.

### PostgreSQL branch

The dispatch (line 315) routes to `PgApi.add_node` (`reasons/pg.py:215`), which calls `_add_node_raw` at line 266 and then reads:

```python
# reasons/pg.py:280, 287
premise_count = cur.fetchone()[0]
...
"premise_count": premise_count,
```

Per the observation in the prompt, that scalar is the **count of premise nodes in the domain**, not the maximum antecedents of this node's justifications. That is a different unit, a different scope (domain vs node), and a different computation (aggregate over the node table vs `max(len(...))` over one node's justifications).

### Why this hurts callers

The value is consumed directly for user-facing messaging:

- `reasons/cli.py:_warn_multi_premise(premise_count, any_mode)` at line 35
- Fires when `premise_count >= 3 and not any_mode` (line 37)
- Emits `"This SL requires ALL {premise_count} premises to be IN"` (line 38)
- Called with `result.get("premise_count", 0)` at `reasons/cli.py:65` and `:87`

Under SQLite the warning is correct: a node created with `sl="a,b,c"` yields `premise_count == 3`, so the tip fires. Under PostgreSQL, the same `add_node` call would return the *domain-wide* premise-node count — so a domain that happens to contain 20 premise nodes would emit `"This SL requires ALL 20 premises to be IN"` for a node whose SL actually had `a,b,c`. Conversely, adding a new premise node into a domain of 1 other premise would report `2` and suppress a legitimate warning.

The same divergence exists in the sibling call `add_justification` (`reasons/api.py:413`): its SQLite path sets `result["premise_count"] = 1` / `= len(antecedents)` at lines 462/469, mirroring the "max antecedents per justification" contract, while the PG branch matches the `add_node` mismatch.

### Why "independent of `any_mode`" is the right framing

The `any_mode` guard at `reasons/api.py:313-314` is *not* the cause of the mismatch — it's a red herring that makes the SQLite-only rerouting invisible. Even in plain `any_mode=False` mode:

- SQLite computes `max(len(j.antecedents))` for this node's justifications.
- PostgreSQL computes a domain-wide premise-node count.

The `any_mode` path only changes the SQLite value from `N` to `1`; it never touches PG (which raises before dispatch). Reconciling the base contract — "`premise_count` = max antecedents across the justifications created for this node" — is therefore a prerequisite for, and logically prior to, deciding whether PG ever supports `any_mode`. If PG grows `any_mode` later, `premise_count` must already mean the same thing on both sides, so the fix should not be gated on `any_mode` support.

### Recommended reconciliation

1. In `PgApi.add_node` (`reasons/pg.py:215–287`), replace the domain-wide premise-node query with a per-node computation equivalent to `max(len(j.antecedents))` over the justifications just inserted. The simplest form is to `RETURNING`/`SELECT` the justifications for the new node and take the max in Python, mirroring `reasons/api.py:395`.
2. If the domain-wide premise-node count is genuinely useful to PG callers, expose it under a distinct key (e.g. `domain_premise_count`) so it can never be confused with the CLI/API contract for `premise_count`.
3. Add a backend-parity test (in the spirit of `tests/test_any_mode.py:114-120`) that asserts `add_node(..., sl="a,b,c")["premise_count"] == 3` on both backends.

### What the observations don't show

The `cur.execute(...)` that produced `cur.fetchone()[0]` at `reasons/pg.py:280` is not included, so the exact domain-wide query cannot be quoted verbatim. Similarly, the block between `reasons/api.py:386` and `:395` (construction of `justifications`) is inferred from the single line at 395. Both blocks should be read before writing the patch, to confirm that the PG query is indeed domain-wide and to copy the exact justification-deserialization logic.

## Topics to Explore

- [function] `reasons/pg.py:add_node` — Inspect the actual SQL executing before `cur.fetchone()[0]` at line 280 to confirm the domain-wide scope of `premise_count`.
- [function] `reasons/api.py:add_node` — Compare the dispatch at line 315 with the SQLite-only block at lines 386–400 to see the contract in place.
- [function] `reasons/cli.py:_warn_multi_premise` — Confirm the user-visible impact of a wrong `premise_count` (warning text at line 38, gating at line 37).
- [file] `tests/test_any_mode.py` — Lines 112–129 encode both `premise_count == 3` (default) and `== 1` (any-mode) behaviors; a backend-parity test should mirror these.
- [function] `reasons/api.py:add_justification` — The sibling of `add_node`; lines 462/469 establish the same "1 or len(antecedents)" contract that PG must match.

## Beliefs

- `premise-count-is-max-antecedents-per-justification` — In the SQLite path of `api.add_node` (`reasons/api.py:395`), `premise_count` equals `max(len(j.antecedents))` over the justifications created for that node, not the number of premise nodes in the domain.
- `any-mode-expansion-collapses-premise-count-to-one` — When `any_mode=True`, `reasons/api.py:324` expands a multi-antecedent SL into single-antecedent justifications, so `premise_count` becomes 1 (asserted by `test_add_any_returns_low_premise_count`).
- `pg-add-node-forbids-any-mode` — `reasons/api.py:313-314` raises `NotImplementedError("any_mode is not supported with PostgreSQL")` before the dispatch at line 315, so the PG branch is only ever reached with `any_mode=False`.
- `pg-premise-count-is-domain-scope-not-node-scope` — `reasons/pg.py:280` reads a scalar from `cur.fetchone()` that, per the observation, counts premise nodes in the whole domain rather than antecedents of the node's justifications.
- `cli-multi-premise-warning-depends-on-premise-count-semantics` — `reasons/cli.py:_warn_multi_premise` (line 35) gates `"This SL requires ALL {premise_count} premises to be IN"` on `result["premise_count"]`, so the backend divergence produces incorrect user-facing tips on PostgreSQL.
