---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Plan how to remove the `_retracted` metadata flag and rely on `truth_value`/`retracted_at` consistently.

## Plan: Remove `_retracted` and Rely on `truth_value`/`retracted_at`

### 1. Understand the current invariant the flag enforces

The flag exists for one reason: `truth_value="OUT"` conflates two states that the propagation engine must treat differently:

1. **Passively OUT** — the node is OUT because a supporting justification failed (an antecedent went OUT). Propagation may later flip it back to `IN` if a suitable justification becomes satisfiable again.
2. **Actively retracted** — a user/agent explicitly said "this is no longer believed." Even if a justification could technically support it, it must stay `OUT` (a "lock").

You can see this explicitly at `reasons/import_agent.py:402-404` and `464-466`, where the code sets `_retracted` *directly* rather than using `retract_after`, with the comment that it keeps "OUT-with-justifications nodes locked." The same semantics show up in the two propagation guards:

- `reasons/network.py:915` — `if node.justifications and not node.metadata.get("_retracted"):` (don't passively resolve an actively retracted node)
- `reasons/network.py:946` — `if dep.metadata.get("_retracted"):` (treat a dependency as locked OUT)
- `reasons/pg.py:1618` — `if meta.get("_retracted"):` (same check on the Postgres path)

**This is the critical design point**: a boolean `_retracted` is not redundant with `truth_value`; it is redundant with `retracted_at != ""` (SQLite, `storage.py:33`) or `retracted_at IS NOT NULL` (Postgres, `pg.py:37`). So the migration is really "replace the boolean alias of `retracted_at` with `retracted_at` itself."

### 2. Establish the canonical semantics

State this as a project-level invariant (worth a docstring on `Node` in `reasons/__init__.py:35`, which currently only documents `truth_value: # IN or OUT`):

- `retracted_at == ""` / `None` ⇔ **not actively retracted** (may still be OUT for propagation reasons).
- `retracted_at != ""` / `not None` ⇔ **actively retracted**, and this must imply `truth_value == "OUT"`.
- `truth_value == "IN"` ⇒ `retracted_at == ""` (an IN node can never carry a retraction timestamp).

`retracted_at` is strictly more informative than `_retracted` (it records *when*), and it is already the column persisted by both backends (`storage.py:33`, `pg.py:37`, `storage.py:411-428`, `pg.py:683-733`, `pg.py:1348-1377`). So this reduction gives you a cleaner model with zero new storage.

### 3. Replace reads (highest risk, do first)

Change every reader of `metadata["_retracted"]` to `retracted_at`:

| File:line | Current | Target |
|---|---|---|
| `reasons/network.py:915` | `not node.metadata.get("_retracted")` | `not node.retracted_at` |
| `reasons/network.py:946` | `dep.metadata.get("_retracted")` | `bool(dep.retracted_at)` |
| `reasons/pg.py:1618` | `meta.get("_retracted")` | `retracted_at IS NOT NULL` in the SQL that loads the node, or select `retracted_at` into the surrounding Python |

Note: at `network.py:915` and `946` the `Node` object already has `retracted_at` (set at `network.py:164,170,195`), so `not node.retracted_at` / `bool(dep.retracted_at)` are drop-in replacements. For `pg.py:1618`, confirm the surrounding `SELECT` includes `retracted_at`; if it currently only reads `metadata`, add the column to the projection.

### 4. Replace writes

Every place that sets or clears `_retracted` also sets/clears `retracted_at` — or should:

| File:line | Current write | Action |
|---|---|---|
| `reasons/network.py:163` | `metadata["_retracted"] = True` then `retracted_at = now` (line 164) | Delete line 163 |
| `reasons/network.py:169` | same pattern (line 170) | Delete line 169 |
| `reasons/network.py:194` | `metadata.pop("_retracted", None)` then `retracted_at = ""` (line 195) | Delete the pop, keep the timestamp reset |
| `reasons/import_agent.py:311-312` | `_retracted = True` then `truth_value = "OUT"` | Also set `retracted_at = now` in the same branch (today it appears to omit the timestamp, which is a latent bug — verify before removing the flag) |
| `reasons/import_agent.py:411-415` | `if not _retracted: _retracted = True; truth_value = "OUT"` | Merge into one guarded write: `if not node.retracted_at: node.retracted_at = now` |
| `reasons/import_agent.py:425-429` | `if _retracted: pop; if truth_value == "OUT": ...` | Replace with `if node.retracted_at: node.retracted_at = ""` |
| `reasons/import_agent.py:467-468` | `_retracted = True; truth_value = "OUT"` | Set `retracted_at = now` too |
| `reasons/import_agent.py:474-486` | mirrors of the above | Same replacement |
| `reasons/import_agent.py:498-499` | first-time retraction | Set `retracted_at = now` alongside |
| `reasons/pg.py:373,381-390` | already writes both `_retracted` and `retracted_at = now` | Drop the `metadata["_retracted"] = True` line |
| `reasons/pg.py:421,425` | pop + `retracted_at = NULL` | Drop the pop; keep `retracted_at = NULL` |
| `reasons/pg.py:2106` | `meta["_retracted"] = True` | Inspect context (not shown) and switch to setting `retracted_at = now` in the same update |

Practical tip: centralize this into two helpers on `Network` — e.g. `mark_retracted(node_id)` and `clear_retracted(node_id)` — and call those from `import_agent.py` and `pg.py`. This removes the repeated "set flag + set truth_value" pairs and guarantees the `retracted_at` invariant.

### 5. Backward compatibility for persisted data

Existing databases (SQLite rows and Postgres JSONB) may contain `metadata["_retracted"] = true` with `retracted_at = ''` / `NULL`. Two options:

- **Load-time migration** — in `reasons/storage.py:load()` (the loader past line 400) and `reasons/pg.py` node loading, after decoding `metadata_json`, if `md.pop("_retracted", False)` is truthy and `retracted_at` is empty, set `node.retracted_at = node.updated_at or now`. Then persist on next save. Lowest-effort, applies to both save/load and PgApi.
- **SQL migration** — one-shot `UPDATE`:
  - SQLite: `UPDATE nodes SET retracted_at = COALESCE(NULLIF(retracted_at,''), updated_at) WHERE json_extract(metadata_json,'$._retracted') = 1`
  - Postgres: analogous with `metadata->>'_retracted' = 'true'` and `retracted_at IS NULL`.
  Then strip the key from JSONB with `metadata = metadata - '_retracted'`.

Prefer the load-time path so no migration ordering is required, and so JSON *exports* from older clients also work.

### 6. Export / import surface

`retracted_at` is already exported and imported at `reasons/api.py:981`, `1938`, `2261`, `2305`. Keep exporting `_retracted` in JSON for one release window as a read-only compatibility field so external tools break softly, but stop *consuming* it internally. On import, treat either field as authoritative for `retracted_at` (the import code at `api.py:2261` / `2305` should prefer the timestamp, falling back to `_retracted` ⇒ `updated_at`).

### 7. Add invariant checks & tests

Wrap the new helpers with assertions:

- `assert not (truth_value == "IN" and retracted_at)` in `mark_retracted` / `set_truth_value` in `network.py`.
- Tests to add (there is no direct retraction test in `tests/test_metadata.py` / `test_metadata_extended.py` yet — those only touch `node_count`):
  - After `api.retract_node`, both `retracted_at` non-empty and `truth_value == "OUT"`.
  - Re-importing an IN remote does not clear a retracted node (`import_agent.py:425-429` behavior).
  - Loading a legacy DB with `metadata_json._retracted = true` populates `retracted_at`.
  - `network.py:915`-style guard: a retracted node with justifications is not passively flipped IN.

### 8. Verify missing observations

The plan above is mostly mechanical, but a few critical sites are not fully observed and must be inspected before editing:

- `reasons/network.py:900-950` — the full bodies of the propagation guards at 915 and 946 (context determines whether `Node.retracted_at` is guaranteed populated at that point).
- `reasons/pg.py:1600-1630` and `2100-2120` — the select and update around 1618 and 2106.
- `reasons/api.py:2240-2320` — the two import paths at 2261/2305 that currently round-trip `retracted_at`.
- `reasons/storage.py:400-482` — the `load()` body (only `save` was returned), where the load-time migration hook goes.
- `reasons/import_agent.py:290-320` and `490-515` — to confirm whether `retracted_at` is currently set on first retraction or only `truth_value` + `_retracted`, i.e. whether removing the flag exposes a latent "missing timestamp" bug.

## Topics to Explore

- [file] `reasons/network.py` — Contains both the propagation guards (`915`, `946`) and the retraction helpers (`163-195`); the invariant `truth_value=IN ⇒ retracted_at=""` should be enforced here.
- [function] `reasons/import_agent.py:import_agent` — The cluster of `_retracted` writes at `311, 411-415, 425-429, 467-486, 498` is the densest source of aliasing and needs careful mechanical replacement.
- [file] `reasons/pg.py` — The Postgres path (`retract_node` at `373-390`, guard at `1618`, write at `2106`) must be migrated in lock-step with the SQLite path to avoid divergent semantics.
- [file] `reasons/storage.py` — The `load()` method (past line 400) is where the load-time legacy-`_retracted` migration should live.
- [general] `retraction-propagation-semantics` — Trace how `_propagate()` in `network.py` and `pg.py:_propagate` decide to flip a node from OUT back to IN, to confirm `retracted_at` alone is a sufficient "lock."

## Beliefs

- `retracted-flag-is-boolean-alias-of-retracted-at` — `metadata["_retracted"]` is a boolean that denotes the same condition as a non-empty `retracted_at`; every site that sets `_retracted` (e.g. `network.py:163`, `pg.py:373`) also sets `retracted_at` in the same call.
- `truth-value-conflates-passive-out-with-retraction` — `truth_value="OUT"` encodes both propagation-driven OUT and explicit user retraction, which is why `_retracted` exists as a distinct flag (`import_agent.py:402-404, 464-466`).
- `retraction-locks-out-nodes-with-justifications` — The propagation guards at `network.py:915` and `network.py:946` check `_retracted` specifically to prevent a retracted-but-justified node from being passively flipped back to `IN`.
- `retracted-at-is-persisted-in-both-backends` — `retracted_at` is stored as `TEXT DEFAULT ''` in SQLite (`storage.py:33`) and as `TIMESTAMPTZ` in Postgres (`pg.py:37`), and is already round-tripped by `api.py` export/import (`981`, `1938`, `2261`, `2305`).
- `retraction-writes-require-truth-value-co-update` — Removing `_retracted` requires that every write path also update `truth_value` to `"OUT"` (or back to `"IN"` on un-retract) so the invariant `retracted_at != "" ⇒ truth_value == "OUT"` holds.
