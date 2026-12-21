---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Consider adding a CHECK constraint, a Pg trigger, or a load-time reconciliation in `Storage.load` / `PgApi` row loader to enforce lockstep between `_retracted` and `retracted_at`.

# Enforcing `_retracted` ⇔ `retracted_at` Lockstep

This suggestion is a defense-in-depth proposal: "retracted" is currently represented **twice** on every node, the two representations are written by **different code paths**, and nothing at the persistence layer verifies they agree. Let's walk through what the invariant is, where it already holds, where it silently breaks, and what each enforcement option would look like in this codebase.

## The two fields and the intended invariant

1. **`metadata["_retracted"] = True`** — a boolean inside the JSON metadata blob (SQLite: `nodes.metadata_json`, serialized by `Storage.save` at `reasons/storage.py:271-288`; Postgres: `rms_nodes.metadata` JSONB).
2. **`retracted_at`** — a dedicated column: SQLite `TEXT DEFAULT ''` (`reasons/storage.py:40`), Postgres nullable `TIMESTAMPTZ` (`reasons/pg.py:37`), surfaced on the `Node` dataclass with default `""` (`reasons/__init__.py:49`).

The intended invariant — *lockstep* — is: **flag present ⇔ timestamp set**. Note that `retracted_at` is *current-state*, not an audit trail: the core code clears it on restore (`reasons/network.py:195`), so the two fields are exact mirrors.

## Where lockstep is already maintained

The hand-written retract/assert paths keep the pair in sync:

- `reasons/network.py:163-164` and `169-170` — set `metadata["_retracted"] = True` and `node.retracted_at = now` together, in both branches.
- `reasons/network.py:194-195` — pop the flag and reset `node.retracted_at = ""` together.
- `PgApi.retract_node` (`reasons/pg.py:381, 390`) — writes `metadata` and `retracted_at = %s` in the same UPDATE.
- `PgApi.assert_node` (`reasons/pg.py:425`) — pops the flag and sets `retracted_at = NULL` in the same UPDATE.

## Where it breaks

The flag and the timestamp have different write surfaces, and several writers touch only one:

1. **`reasons/import_agent.py` never touches `retracted_at`.** It sets the flag at lines 311, 412, 467, 478, 498 and pops it at 426, 485 — the file has *zero* occurrences of `retracted_at`. Every belief it marks retracted is persisted (via `Storage.save`) with an empty timestamp, even though its result dict reports `claims_retracted` (`import_agent.py:330`). `reasons/import_beliefs.py` has the same shape (counts retracted at line 298, never assigns the timestamp).
2. **`reasons/api.py:1709`** pops `_retracted` with no `retracted_at` assignment anywhere near it — the file's other `retracted_at` hits (981, 1938, 2261, 2305, 4274, 4410, 4480) are all in other regions. This looks like a restore path leaving a stale timestamp, but it's unconfirmed (see gaps below).
3. **Dict-hydration paths** (`reasons/api.py:2261, 2305, 4480`) do `node.retracted_at = ndata.get("retracted_at", "")` while trusting the metadata blob as-is — imported snapshots carrying the flag but no timestamp bake divergence in.
4. **Late migrations added the column without backfill** (`reasons/pg.py:140`, `reasons/storage.py:169`): rows retracted before the upgrade permanently have flag-without-timestamp.

And `Storage.save` is a *faithful conduit*: it serializes `node.metadata` and `node.retracted_at` verbatim (`storage.py:271-288`), so in-memory divergence becomes on-disk divergence.

## Why it matters

The two fields have **disjoint consumers**:

- **Logic reads the flag**: `reasons/network.py:915` (a retracted node with justifications is not auto-revived by propagation), `reasons/network.py:946` (dependencies on retracted nodes), `reasons/build_wiki.py:134` (wiki rendering).
- **Presentation reads the timestamp**: API payloads (`reasons/api.py:981, 1938, 4274`) and CLI rendering (`reasons/cli.py:578`).

Divergence means a node that *behaves* retracted but shows no retraction record, or one displaying "retracted at \<time\>" while propagating normally. Also note `truth_value = 'OUT'` is a related but separate facet — OUT can be *derived* (defeated), whereas `_retracted` marks *manual* retraction. Any constraint should relate metadata↔timestamp, not truth_value↔timestamp.

## The three enforcement options

### A — CHECK constraint (Postgres)

```sql
-- Backfill first, or every UPDATE to those rows fails:
UPDATE rms_nodes SET retracted_at = updated_at
WHERE metadata->>'_retracted' = 'true' AND retracted_at IS NULL;

ALTER TABLE rms_nodes ADD CONSTRAINT retracted_lockstep
  CHECK (COALESCE((metadata->>'_retracted')::boolean, false) = (retracted_at IS NOT NULL));
```

Installed via the `SCHEMA`/migration block of `PgApi.init_db` (`reasons/pg.py`, near the column-add loop at line 140). Loudest option — bad writes fail at the transaction boundary — but it **turns today's import_agent behavior into hard errors**, so it's only viable after fixing writers and running the backfill. SQLite can't `ALTER TABLE ... ADD CONSTRAINT`; it would need a table rebuild (precedent exists: `_init_schema` rebuilds `nodes_fts`).

### B — Postgres trigger (auto-repair)

```sql
CREATE OR REPLACE FUNCTION rms_sync_retracted() RETURNS trigger AS $$
BEGIN
  IF NEW.metadata->>'_retracted' = 'true' AND NEW.retracted_at IS NULL THEN
    NEW.retracted_at := now();
  ELSIF NEW.metadata->>'_retracted' IS DISTINCT FROM 'true' AND NEW.retracted_at IS NOT NULL THEN
    NEW.retracted_at := NULL;
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_retracted_lockstep
BEFORE INSERT OR UPDATE ON rms_nodes
FOR EACH ROW EXECUTE FUNCTION rms_sync_retracted();
```

Also installed from `PgApi.init_db`, which already re-runs idempotent DDL, so existing databases pick it up. Unlike the CHECK, it *repairs* rather than rejects, tolerating imperfect writers. Downsides: mutation invisible from Python, no SQLite equivalent.

### C — Load-time reconciliation

```python
# Per node in Storage.load / per row in the PgApi loaders:
if node.metadata.get("_retracted") and not node.retracted_at:
    node.retracted_at = node.updated_at   # best available proxy
elif node.retracted_at and not node.metadata.get("_retracted"):
    node.retracted_at = ""
```

Placement: the node-hydration loop of `Storage.load` (`reasons/storage.py` — the captured excerpt truncates mid-SELECT, so the loop itself wasn't captured), and the PgApi row loaders that build `"retracted_at": _fmt_ts(retracted_at)` dicts at `reasons/pg.py:683-733` and `1348-1377`. Ideally centralized in the `Node`/`Network` layer so the hydration at `api.py:2261/2305/4480` inherits it too.

The reconciliation **direction** should be flag → timestamp: the flag is what all logic reads (`network.py:915/946`, `build_wiki.py:134`); the timestamp is display-only. Both retract paths stamp `updated_at` (`pg.py:381/390`), making it a defensible backfill source.

| | Rejects bad writes | Repairs stored data | Breaks current writers | SQLite support |
|---|---|---|---|---|
| CHECK | ✅ at write | ❌ (needs backfill first) | ⚠️ yes (import_agent) | needs table rebuild |
| Trigger | repairs at write | on next write | no | n/a |
| Load reconcile | ❌ | at read time | no | ✅ |

**A backend asymmetry worth noting:** SQLite's load → mutate → save cycle is a full rewrite, so a load-time repair **persists itself** on the next `Storage.save`. `PgApi` has no in-memory `Network` and no full save — per-read reconciliation there is cosmetic, which is why the trigger (or backfill + CHECK) fits Postgres better.

## Suggested sequencing

1. Fix the writers (`import_agent.py`, and `api.py:1709` if confirmed) to set/clear both fields together.
2. One-time backfill on both backends.
3. Add trigger (Pg) and/or load-time reconciliation (SQLite) as defense-in-depth.
4. Only then consider the strict CHECK.

## Gaps in the observations

- The full body of `Storage.load` — the excerpt cuts off at the node SELECT, so we can't confirm there's no existing reconciliation.
- The function containing `reasons/api.py:1709` — can't confirm whether it clears `retracted_at` when popping the flag.
- `reasons/pg.py` beyond line 500 — Pg-side import/sync code (e.g., the timestamp-column loop at `pg.py:2359`) may have its own flag-without-timestamp writes.
- Whether any consumer wants `retracted_at` as a permanent historical record — `network.py:195` says no, but that's a product-semantics question to confirm before adding a strict CHECK.

## Topics to Explore

- [file] `reasons/import_agent.py` — The primary divergence source: sets/pops `_retracted` in ~13 places with zero `retracted_at` writes; its remote-sync protocol determines where the timestamp should come from.
- [function] `reasons/storage.py:Storage.load` — The SQLite reconciliation point; the captured excerpt truncates mid-SELECT, so the node-hydration loop is unread.
- [function] `reasons/pg.py:PgApi.init_db` — The idempotent DDL/migration home where a trigger, backfill, or CHECK would be installed for both new and existing databases.
- [file] `reasons/api.py` — Line 1709 (flag pop with no visible timestamp clear) and the dict-hydration cluster at 2261/2305/4480 need reading to confirm divergence sources.
- [general] `retraction-vs-defeat-semantics` — `_retracted` marks manual retraction while `truth_value='OUT'` can be derived from justifications; deciding whether `retracted_at` is current-state or historical determines both the reconciliation direction and CHECK strictness.

## Beliefs

- `import-agent-sets-retracted-flag-without-timestamp` — `reasons/import_agent.py` writes or pops `metadata["_retracted"]` at lines 311, 412, 426, 467, 478, 485, and 498 but contains no reference to `retracted_at` anywhere in the file.
- `network-retract-maintains-lockstep` — The retraction paths in `reasons/network.py` set `_retracted` and `retracted_at` together (lines 163-170) and clear both together (lines 194-195), establishing lockstep as the intended invariant.
- `pgapi-retract-assert-maintain-lockstep` — `PgApi.retract_node` updates `retracted_at` in the same statement as the `_retracted` metadata (`reasons/pg.py:381, 390`), and `PgApi.assert_node` sets `retracted_at = NULL` while popping the flag (`reasons/pg.py:425`).
- `retracted-flag-gates-propagation` — Propagation logic consults `metadata["_retracted"]` (`reasons/network.py:915, 946`) and never `retracted_at`; the timestamp is read only for display (`reasons/api.py:981`, `reasons/cli.py:578`).
- `retracted-at-has-backend-specific-sentinels` — SQLite stores `retracted_at` as TEXT with `''` as the empty sentinel (`reasons/storage.py:40`) while Postgres uses nullable TIMESTAMPTZ (`reasons/pg.py:37`), so any reconciliation must handle both `''` and NULL.
