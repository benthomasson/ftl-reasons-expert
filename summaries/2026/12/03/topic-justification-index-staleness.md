---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Trace all read/write sites of `supporting_justification`, `justification_index`, and `defeats_justification` to find where stale indexes could be persisted or reused.

# Tracing `supporting_justification`, `justification_index`, and `defeats_justification`

A caveat up front: the match list reports `total_count: 67` but only ~35 entries are shown, so roughly half of the sites are not in these observations. The analysis below covers what is visible; any additional read/write sites (especially in `network.py`, `export_network`/`show_node`, and migration code) could add or remove stale-index vectors.

## Semantics first

These three names mix two very different things:

- **`supporting_justification`** (`reasons/__init__.py:37`) is a persisted, **positional integer** into `node.justifications`. It is never a justification identity. Its meaning is only stable relative to the current list order.
- **`justification_index`** is the *input* positional argument to `api.defeat_justification` (`reasons/api.py:1396`), validated at call time against the live list (`reasons/api.py:1435`).
- **`defeats_justification`** is the *persisted metadata mirror* of that argument on the newly-created defeater node (`reasons/api.py:1453`).

The key architectural point: the **operative** defeat mechanism is not the index — it is outlist membership. `defeat_justification` looks up `node.justifications[justification_index]` (`reasons/api.py:1441`) and appends `defeater_id` to that justification's `outlist` (confirmed by `test_defeat_justification_added_to_outlist`). So a stale index mostly corrupts *labels*, *IDs*, and *in-bound vs. out-of-bound* lookups — not usually the propagation logic itself.

## Trace: `supporting_justification`

**Schema / persistence**
- `reasons/storage.py:22` — column `INTEGER DEFAULT NULL`.
- `reasons/storage.py:148–149` — migration `ALTER TABLE nodes ADD COLUMN ...`.
- `reasons/storage.py:235, 243` — `INSERT INTO nodes (...)` writes `node.supporting_justification` verbatim as an int.
- `reasons/storage.py:357, 362` — on load, checks for the column and `SELECT`s it (falls back to `NULL` on old DBs).
- `reasons/storage.py:417` — `Node(..., supporting_justification=supporting_j, ...)` rehydrates the int **with no bounds check** against `len(justifications_by_node[nid])`.

**Writes (in-memory)**
- `reasons/network.py:685` — `node.supporting_justification = None` (a clearing path).
- `reasons/network.py:971` — `node.supporting_justification = i` inside a loop (recompute path).
- `reasons/network.py:973` — else branch sets `None`. Together 971/973 imply "pick the first valid justification index, otherwise clear."

**Reads (in-memory)**
- `reasons/network.py:853` — `si = node.supporting_justification` (consumer code not shown).
- `reasons/merkle.py:28, 31` — guards on `None`/empty, then `j = node.justifications[node.supporting_justification]`. **Only a `None`/empty guard, no upper-bound check.**
- `reasons/api.py:965` — serializes it into the exported node.
- `reasons/build_wiki.py:109, 200`, `reasons/derive.py:126`, `reasons/export_card.py:17` — read the serialized `int` from exported dicts and use it to index the exported `justifications` list.

### Where `supporting_justification` goes stale

1. **Persisted without validation.** `Storage.save` (`reasons/storage.py:235–243`) writes whatever int is in memory. There is no `assert supporting_justification < len(node.justifications)`, no recompute, and no cross-check against `content_hash`. So a stale in-memory value is committed to disk.
2. **Trusted on load.** `Storage.load` rebuilds *dependents* canonically via `network._rebuild_dependents()` (end of `load`, `reasons/storage.py` ~line 430 area) but **does not** rebuild `supporting_justification` — it assigns `supporting_j` directly (`reasons/storage.py:417`). Any out-of-range or wrong-but-in-bounds value in the DB is silently reinstalled into the live `Network`.
3. **`merkle.py:31` will consume it.** With an out-of-range persisted index, this line raises `IndexError`; with a wrong-but-in-bounds one, it silently hashes the wrong justification into the Merkle tree.
4. **Ordering coupling.** `Storage.load` reads justifications with `ORDER BY rowid` and `Storage.save` inserts in `node.justifications` list order after `DELETE FROM justifications`, so a save→load cycle preserves order *if the list order is stable*. The moment any path **removes or reorders** `node.justifications` (as opposed to appending) without re-running the recompute at `reasons/network.py:971`, the persisted index points at a different justification. `network.py:685` covers only the "clear" case.

## Trace: `justification_index`

- `reasons/api.py:1396` — parameter; `reasons/api.py:1411` — docstring; `reasons/api.py:1420` — response schema.
- `reasons/api.py:1435` — bounds check `justification_index < 0 or >= len(node.justifications)`.
- `reasons/api.py:1441` — lookup `node.justifications[justification_index]`.
- `reasons/api.py:1444` — `defeater_id = f"{defeater_type}-{node_id}-j{justification_index}"`.
- `reasons/api.py:1446` — human text embeds the index.
- `reasons/api.py:1453` — written to `defeats_justification` metadata.

This value is validated at write time but then frozen into two durable artifacts:
- the **defeater ID string** (`...-j{index}`), and
- the **`defeats_justification` metadata** on the defeater.

Because the defeater ID is a deterministic function of `(type, node_id, index)`, index reuse after any list mutation can produce **ID collisions** on a later `defeat_justification(same_node, same_index)` — the default ID is regenerated identically and either overwrites an existing defeater or errors depending on the node-addition path (not visible here).

## Trace: `defeats_justification`

- **Write:** `reasons/api.py:1453` (`"defeats_justification": justification_index`) into the defeater node's metadata dict.
- **Read:** only in tests (`test_defeat_justification.py` asserts `metadata["defeats_justification"] == 0`). No production read site appears in the observations.
- **Serialization:** travels through generic `metadata_json` handling in `Storage.save`/`load` and `api.export_network` / `show_node`.

So `defeats_justification` is **persisted but not reconciled**. Nothing in the visible code updates or clears it when the target node's justifications change, and nothing verifies that it still indexes the intended justification. It is a pure descriptive label — a stale index that is written once and left behind.

## Consolidated stale-index vectors

| Vector | Where | Consequence |
|---|---|---|
| Unvalidated write of `supporting_justification` | `reasons/storage.py:243` | Stale ints become durable |
| Unvalidated load | `reasons/storage.py:417` | DB staleness becomes live state |
| Rebuild asymmetry | `load` calls `_rebuild_dependents()` but not a supporting rebuild | Dependents self-heal; supporting index does not |
| Raw subscript | `reasons/merkle.py:31` | `IndexError` or wrong Merkle content |
| List-order dependence | `network.py:971` vs. any remove/reorder of `justifications` | Index means a different justification after mutation |
| Defeater ID encodes index | `api.py:1444` | Reuse → ID collision / ambiguous identity |
| Un-reconciled metadata | `api.py:1453` | `defeats_justification` mislabels which justification was defeated |

## What this analysis is missing

- The bodies of the functions that **set** `supporting_justification` (`reasons/network.py:853, 971, 973`) and **clear** it (`reasons/network.py:685`). Whether `network.add_justification` / `add_node` append-only or can dedupe/reorder determines whether the risk is theoretical or reachable.
- Any code that **removes** a justification from `node.justifications` (a delete path) — that is the primary way an integer index goes stale.
- Duplicate-`defeater_id` handling inside `defeat_justification` (visible slice ends at `reasons/api.py:1453`).
- The ~32 unshown matches from the 67 total (likely more reads in export/show/migration).

## Topics to Explore

- [file] `reasons/network.py` — Lines 685, 853, 971–973 define set/clear/read of the index; the surrounding functions determine whether the index is recomputed on every justification mutation or only on some paths.
- [function] `reasons/storage.py:Storage.save` — Writes `supporting_justification` as a raw int with no bounds check or content-hash cross-check against the justifications list being written.
- [function] `reasons/storage.py:Storage.load` — Rehydrates the int verbatim while only canonicalizing dependents via `_rebuild_dependents()`, so stale DB indexes survive load.
- [function] `reasons/api.py:defeat_justification` — Builds the deterministic `defeater_id` from the index and persists it into metadata; check duplicate-ID behavior and whether justification mutations update or clear `defeats_justification`.
- [general] `justification-order-stability` — Whether any code path removes or reorders `node.justifications` (as opposed to appending) is the single factor that turns the integer index from stable to stale.

## Beliefs

- `supporting-justification-is-a-positional-index` — It is an `int` used to subscript `node.justifications` (`reasons/merkle.py:31`, `reasons/network.py:853`), so it is only valid relative to the current order of that specific list.
- `storage-load-rebuilds-dependents-not-supporting-justification` — `Storage.load` calls `network._rebuild_dependents()` but assigns `supporting_justification=supporting_j` directly (`reasons/storage.py:417`) without bounds validation.
- `defeat-operates-via-outlist-not-index` — `defeat_justification`'s operative effect is appending `defeater_id` to the target justification's `outlist` (`reasons/api.py:1441` + `test_defeat_justification_added_to_outlist`), while `justification_index`/`defeats_justification` are metadata only.
- `defeater-id-encodes-justification-index` — `defeater_id` is `f"{defeater_type}-{node_id}-j{justification_index}"` (`reasons/api.py:1444`), so index reuse after list mutation produces ID collisions.
- `defeats-justification-has-no-production-read-site` — It is written at `reasons/api.py:1453` and only read by tests, so it persists as an unreconciled positional descriptor on the defeater node.
