---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Compare `PgApi.what_if_retract` (lines ~440–480) against `PgApi.retract_node` to see whether the simulation's omission of `retracted_at`/`_retracted` writes produces the same cascade as a real retraction.

# `what_if_retract` vs. `retract_node`: Does the Omission of `retracted_at`/`_retracted` Change the Cascade?

## Short answer

The cascade itself is computed by the **same code** — both paths call `self._propagate(cur, node_id)` (`reasons/pg.py:396` and `reasons/pg.py:467`) on the same tables. So divergence can only come from the *state of the seed row*, not from a different algorithm. Breaking the omitted writes into two classes:

1. **`retracted_at`, `updated_at`, and the `_log` audit row** — provably inert with respect to propagation. Every one of the 44 `retracted_at` usages in the repo is a schema definition (`pg.py:37`, `storage.py:40`), a write (`pg.py:381`, `390`, `425`), a formatting loop (`pg.py:140`, `2359`), or export serialization (`pg.py:683–733`, `1348–1377`; `api.py:981`, `1938`, `2261`). Nothing in the truth-maintenance path reads them. Their omission is safe — and the rollback makes it moot anyway.

2. **`metadata["_retracted"]`** — this one is *semantically load-bearing*, and its omission is the single plausible source of divergence. Whether it actually diverges depends on `PgApi._propagate`, which the observations did not capture.

## Side-by-side

| Step | `retract_node` (real) | `what_if_retract` (simulation) |
|---|---|---|
| Guard | Already-OUT branch refreshes `metadata`/`retracted_at`/`updated_at` and returns an empty cascade (`pg.py:381–386`) | Reads `truth_value` only; already-OUT → `already_out: True` (`pg.py:443–454`) |
| Seed write | `truth_value='OUT'` **+ metadata + `retracted_at` + `updated_at`** (`pg.py:388–392`) | `truth_value='OUT'` **only** (`pg.py:462–466`) |
| Audit | `_log(cur, "retract", node_id, reason or "OUT")` (`pg.py:394`) | none |
| Cascade | `self._propagate(cur, node_id)` (`pg.py:396`) | identical call (`pg.py:467`) |
| Persistence | `commit()` (`pg.py:398`) | `finally: self.conn.rollback()` (`pg.py:473–474`) |
| Result | `{changed, went_out, went_in}` with `node_id` prepended (`pg.py:399–400`) | Snapshot diff via `_collect_what_if_results` (`pg.py:470`, def at `529`), sorted by depth (`pg.py:476–477`) |

Note the real retraction almost certainly sets `metadata["_retracted"] = True` before the UPDATE at `pg.py:389–392` — that line sits above the read window (the def of `PgApi.retract_node` is somewhere before line 380), but the inference is solid: `assert_node` pops the flag symmetrically (`pg.py:421`), clears `retracted_at` (`pg.py:425`), and the in-memory reference engine does exactly this pair (`network.py:163`/`169` set, `network.py:194` pop).

## Why `_retracted` is the risky omission

In the reference (in-memory) engine, the flag is **propagation-visible state**:

- `network.py:915`: `if node.justifications and not node.metadata.get("_retracted"):` — a justified node is only re-derived from its justifications if it isn't manually retracted. The flag is a lock that pins a manually retracted node OUT even when a justification is still satisfiable.
- `network.py:946`: `if dep.metadata.get("_retracted"):` — the flag also participates in dependent traversal.
- `import_agent.py:464–467` states the intent explicitly: `_retracted` "keep[s] OUT-with-justifications nodes locked" so `_propagate()` can't revive them.

`pg.py` maintains the same flag (set on retract, popped on assert at `pg.py:421`), so it is very likely a port of the same gate — but **the observations never show `PgApi._propagate`'s body**, so this cannot be confirmed.

**The divergence scenario:** during a real retraction, only the *seed* row gets `_retracted`; cascaded nodes get plain `truth_value='OUT'` writes. So the risk window is narrow: the simulation diverges only if (a) pg's `_propagate` gates re-derivation on `_retracted` like `network.py:915`, **and** (b) the seed is revisited during the pass (which happens in dependency cycles through the seed, or if `_propagate` is a global fixpoint), **and** (c) the seed has a still-satisfied justification. Under those conditions, the real retraction holds the seed OUT and the cascade stands; the unlocked simulation lets propagation flip the seed back IN, collapsing the cascade — and `_collect_what_if_results` would silently report `total_affected: 0` (nodes that end at their `before` value are filtered out).

For **premise nodes** (no justifications) and acyclic graphs, the cascades are identical — the omitted writes are invisible to `_propagate`.

The mirror image exists too: `what_if_assert` (`pg.py:484–527`) sets `truth_value='IN'` without clearing a pre-existing `_retracted` flag or nulling `retracted_at`, while real `assert_node` does both (`pg.py:421`, `425`). A stale lock surviving into the simulation is arguably the more likely bug, since real retractions leave the flag in the database.

## Differences that are *not* fidelity issues

- **Reporting shape:** `changed = went_out + went_in` (`pg.py:469`) never includes the seed, so the retracted node itself is absent from `retracted`/`total_affected`, whereas `retract_node` prepends it to `went_out` (`pg.py:399–400`). Callers like `api.py:5342` and `api.py:6070` (proposal cascade impact) consume this shape.
- **Transaction:** the simulation is mutate-then-rollback on the live connection. Since `retract_node` commits only *after* `_propagate` returns (`pg.py:396→398`), `_propagate` cannot commit internally, so the `finally` rollback (`pg.py:473–474`) reliably reverts every write. Side effect: the simulation holds row locks on live data until rollback.

## What the observations don't show

1. **`PgApi._propagate`** — the decisive missing piece: does it read `metadata->>'_retracted'`, and can it revisit the seed?
2. **The head of `PgApi.retract_node`** (before `pg.py:380`) — to confirm `metadata["_retracted"] = True` and the already-OUT guard condition directly.
3. **Full `_retracted` grep results** — only ~30 of 104 matches were shown; pg.py occurrences beyond line 421 are unknown.
4. **The SQLite-path `what_if_retract`** — `api.py:512` dispatches to pg only when `pg_conninfo` is set; the `storage.py` simulation path was never read, so cross-backend parity is unverified.
5. **A parity test** — `tests/test_mcp_server.py:179` and `tests/test_import_agent.py:100` only check output shape, not equivalence with a real retraction.

## Topics to Explore

- [function] `reasons/pg.py:_propagate` — The decisive unknown: whether it reads `metadata->>'_retracted'` when re-deriving justified nodes, and whether the seed can be revisited during a pass (cycles or fixpoint behavior).
- [file] `reasons/network.py` — The reference engine's lock semantics: line 915 gates recompute on `_retracted`, line 946 gates dependent traversal, and lines 163–194 show the flag lifecycle that pg.py ports.
- [file] `reasons/import_agent.py` — Comments at lines 402–404 and 464–467 document why OUT-with-justifications nodes must stay locked; explains the exact failure mode the simulation risks.
- [general] `what-if-parity-testing` — No test asserts `what_if_retract` matches a real `retract_node` cascade; a test that runs both and diffs the affected sets would settle the question empirically.
- [function] `reasons/api.py:what_if_retract` — The dispatch wrapper and its internal consumers at `api.py:5342` and `api.py:6070`, which feed proposal impact reports (`propose_update.py:229–232`) — where simulation infidelity would surface as incorrect proposals.

## Beliefs

- `what-if-and-retract-share-propagate` — Both `PgApi.retract_node` and `PgApi.what_if_retract` compute their cascade via the identical `self._propagate(cur, node_id)` call (pg.py:396 and pg.py:467), so any cascade difference can only originate from the seed row's state, not a different algorithm.
- `retracted-at-never-feeds-propagation` — All 44 observed `retracted_at` usages across the repo are schema definitions, writes, formatting loops, or export serialization; none are reads inside propagation code, so omitting it cannot change a what-if cascade.
- `what-if-rollback-reverts-simulation` — `what_if_retract` rolls back in a `finally` block (pg.py:473–474), and because `retract_node` commits only after `_propagate` returns (pg.py:396→398), `_propagate` cannot commit internally, so the rollback reliably undoes every simulation write.
- `what-if-report-omits-source-node` — The `retracted` list from `what_if_retract` excludes the retracted node itself because `changed = went_out + went_in` (pg.py:469) never includes the seed, whereas `retract_node` prepends `node_id` to `went_out` (pg.py:399–400).
- `retracted-flag-gates-derivation-in-memory-engine` — The in-memory engine re-derives a justified node's truth value only when `metadata._retracted` is unset (network.py:915), and pg.py maintains the same flag (popped in `assert_node` at pg.py:421), making its omission in the simulation the one plausible source of cascade divergence.
