---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Reconcile the boolean `_retracted` metadata flag with the `retracted_at` timestamp column; find who writes the timestamp and whether they can drift.

## Reconciling `_retracted` with `retracted_at`

### The two fields

There are two parallel representations of "this node is retracted":

| Field | Location | Type | Purpose |
|---|---|---|---|
| `metadata["_retracted"]` | `reasons/__init__.py:49`, `reasons/network.py:85` (via `Node`), `pg.py:37` (`metadata JSONB`) | boolean | **Operational flag** used by propagation and dependent gating |
| `node.retracted_at` / `retracted_at` column | `network.py:85`, `pg.py:37` (`TIMESTAMPTZ`), `storage.py:40` (`TEXT DEFAULT ''`) | timestamp string | **Audit timestamp** — recorded, persisted, exported; never consulted for logic |

The intended relationship is that they are written together: the flag says "retracted," the timestamp says "when." The rest of this answer is about whether the code actually keeps that promise.

### Who writes the timestamp

Only two canonical mutators, plus the JSON import path:

1. **`Network.retract` (`reasons/network.py:148`)** — for an in-memory `Network`:
   - `network.py:163` sets `metadata["_retracted"] = True`; `network.py:164` sets `node.retracted_at = now`.
   - `network.py:169–170` repeats both in the "not-yet-OUT" branch.
   - Restoration (`Network.assert_node` equivalent) at `network.py:194–195` pops the flag and resets `node.retracted_at = ""`.
   Both updates are adjacent — consistent.

2. **`PgApi.retract_node` (`reasons/pg.py:357`)** — PostgreSQL-native:
   - `pg.py:373` sets `metadata["_retracted"] = True`.
   - `pg.py:381` (already-OUT branch) issues `UPDATE … retracted_at = %s, updated_at = %s`.
   - `pg.py:390` (goes-OUT branch) does the same and additionally flips `truth_value = 'OUT'`.
   - Restoration in `PgApi.assert_node` at `pg.py:421` pops `_retracted`, and `pg.py:425` runs `retracted_at = NULL`.
   Again the two are written inside the same transaction — consistent.

3. **JSON import (`reasons/api.py:2261` and `reasons/api.py:2305`)** — `node.retracted_at = ndata.get("retracted_at", "")`. This hydrates the timestamp from the incoming JSON payload; the `_retracted` flag is populated independently from `metadata` in the same blob. Nothing checks that the two agree.

### Writers of `_retracted` that skip the timestamp

Searching `_retracted` shows several write sites whose surrounding code has **no matching `retracted_at` write**:

- `reasons/import_agent.py` — `lines 311, 412, 426, 467, 478, 485, 498` all assign `metadata["_retracted"]` directly during claim/agent synchronization. None of the surrounding snippets sets `retracted_at`. Line 464 even has a comment ("Set _retracted directly instead of using retract_after…") that flags this is an intentional bypass of the canonical mutator — but it also bypasses the timestamp.
- `reasons/pg.py:2106` — `meta["_retracted"] = True`. There is no adjacent `retracted_at` update in the observations; we can't confirm without the enclosing function.
- `reasons/api.py` import path — as noted, `node.metadata` and `node.retracted_at` come from independent payload fields, so a client can send `metadata._retracted = true` without a `retracted_at` and produce drift at load time.

The `claims_retracted` counts (`import_agent.py:330`, `import_beliefs.py:298`) are just tallies and don't touch either field.

### Where each field is read

`_retracted` is the **decision-making** side:

- `reasons/network.py:915` (`if node.justifications and not node.metadata.get("_retracted")`)
- `reasons/network.py:946` (`if dep.metadata.get("_retracted")`) — dependent gating
- `reasons/pg.py:1618` (`if meta.get("_retracted"):`)
- `reasons/import_agent.py:411, 425, 477` — idempotence checks

`retracted_at` is the **audit** side only:

- Persistence: `storage.py:254, 271, 381–445` (SQLite save/load), `pg.py:140, 683–733, 1348–1377, 2357` (schema migration and PG load)
- API surface: `api.py:981, 1938` (export), `api.py:2261, 2305` (import)
- No branch in propagation, gating, or truth computation reads `retracted_at`.

### Can they drift?

Yes — multiple ways, in increasing severity:

1. **Import drift.** `import_agent.py` (and by extension the JSON import path) can set `_retracted = True` on a node whose `retracted_at` stays empty. After such an import, `Storage.save` (`storage.py:254–271`) persists both as-is; `Storage.load` (`storage.py:381–445`) reads both columns independently and never derives one from the other. The drifted state survives round-trips.

2. **Refresh on idempotent retraction.** In both `Network.retract` and `PgApi.retract_node`, the "already OUT" branch still updates `retracted_at = now` (`network.py:164`, `pg.py:381`) while `_retracted` was already `True`. So the timestamp is not "when it first went OUT," it's "the last time `retract` was called." Repeated retracts advance the timestamp while the boolean stays constant — a semantic drift relative to what the column name implies.

3. **No invariant enforcement.** There is no CHECK constraint tying `(metadata->>'_retracted')::bool` to `retracted_at IS NOT NULL`, no trigger in `SCHEMA` (`pg.py:17–55`), and no load-time reconciliation in `Storage.load` or in the row loader (`pg.py:683–733`, `1348–1377`). Both fields are just read back from their columns and trusted.

4. **Asymmetric clearing.** Clearing is symmetric only in the two canonical mutators (`network.py:194–195`, `pg.py:421–425`). Any other code that pops `metadata["_retracted"]` without also clearing `retracted_at` (or vice versa) produces a node that reads as "not retracted" but has a stale timestamp.

### Reconciliation rule of thumb

The safest mental model is: **`_retracted` is authoritative for behavior; `retracted_at` is a parallel audit field that the canonical mutators keep in sync, but other paths do not.** If you need an invariant, either (a) route every retract/un-retract through `Network.retract`/`Network.assert_node` or `PgApi.retract_node`/`PgApi.assert_node`, or (b) derive one from the other at load time — e.g., treat `metadata["_retracted"]` as the source of truth and set `retracted_at = ""` whenever the flag is absent, and treat `retracted_at != ""` as a retraction event whose flag should be backfilled. Pick one direction; the current code has neither.

## Topics to Explore

- [function] `reasons/pg.py:retract_node` — Confirm every branch of `PgApi.retract_node` writes `retracted_at`, and check whether the `already-OUT` branch at line 381 should refresh the timestamp at all.
- [function] `reasons/network.py:retract` — Verify where `now` is defined and whether `Network.assert_node` (around line 194) is the only restore path.
- [file] `reasons/import_agent.py` — Enumerate every `metadata["_retracted"] = True` site (lines 311, 412, 426, 467, 478, 485, 498) and decide how the corresponding `retracted_at` should be populated or whether these nodes should route through `Network.retract`.
- [function] `reasons/pg.py:<line 2106>` — Identify the enclosing function for `meta["_retracted"] = True` and check for a paired `retracted_at` update; the observations don't include the surrounding code.
- [general] `retraction-schema-invariant` — Consider adding a CHECK constraint, a Pg trigger, or a load-time reconciliation in `Storage.load` / `PgApi` row loader to enforce lockstep between `_retracted` and `retracted_at`.

## Beliefs

- `retracted-flag-drives-propagation` — Propagation and dependent-gating logic (`network.py:915`, `network.py:946`, `pg.py:1618`, `import_agent.py:411/425/477`) reads `metadata["_retracted"]` and never `retracted_at`.
- `retracted-at-is-audit-only` — `retracted_at` is only written by the retract/assert mutators and read by persistence and export layers; it never participates in truth-value computation.
- `network-retract-writes-flag-and-timestamp-together` — `Network.retract` and the restore path set both `metadata["_retracted"]` and `node.retracted_at` in adjacent statements (`network.py:163–170`, `194–195`).
- `pg-retract-writes-flag-and-timestamp-together` — `PgApi.retract_node` and `PgApi.assert_node` update the `metadata._retracted` boolean and the `retracted_at` column inside the same SQL transaction (`pg.py:373/381/390`, `421/425`).
- `import-agent-writes-retracted-flag-without-timestamp` — `reasons/import_agent.py` sets `metadata["_retracted"]` at multiple sites (311, 412, 426, 467, 478, 485, 498) without any paired write to `retracted_at`, so imported retractions can silently leave `retracted_at` empty.
