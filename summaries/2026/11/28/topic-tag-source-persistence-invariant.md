---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Determine whether DB-only tags/sources must survive every `save()` and how they reconcile with `Network` state.

## Answer

`Storage.save()` is deliberately written to preserve DB-only rows in `node_tags` and `node_sources` across a save **when the referenced node still exists in the `Network` passed to `save()`**. It does **not** preserve them unconditionally: if the node is absent from `network.nodes`, the rows are dropped.

The relevant implementation is `Storage.save` in `reasons/storage.py:206`. Its strategy is:

1. Snapshot existing rows from `node_tags` and `node_sources`.
2. Clear those tables, plus the rest of the SQLite state.
3. Rewrite rows derived from the in-memory `Network`.
4. Restore the snapshotted rows only for node IDs still in `network.nodes`.

### What survives, and under what conditions

From `Storage.save` (`reasons/storage.py:206`):

- It snapshots tags:

  ```python
  ext_tags = self.conn.execute(
      "SELECT node_id, tag FROM node_tags"
  ).fetchall()
  ```

- It snapshots sources:

  ```python
  ext_sources = self.conn.execute(
      "SELECT node_id, source_type, source_ref, source_url, "
      "source_hash, pinned_sha, pinned_lines, label, added_at "
      "FROM node_sources"
  ).fetchall()
  ```

- After clearing and rewriting from `network.nodes`, it restores tags with:

  ```python
  node_ids = set(network.nodes.keys())
  for nid, tag in ext_tags:
      if nid in node_ids:
          self.conn.execute(
              "INSERT OR IGNORE INTO node_tags (node_id, tag) VALUES (?, ?)",
              (nid, tag),
          )
  ```

- It restores sources with:

  ```python
  for row in ext_sources:
      nid, src_ref = row[0], row[2]
      if nid in node_ids and (nid, src_ref) not in written_sources:
          self.conn.execute(...)
  ```

So the practical rule is:

| Case | Result |
|---|---|
| DB-only tag for a node still in `Network` | Restored with `INSERT OR IGNORE`; unioned with network-derived tags |
| DB-only source for a node still in `Network`, distinct `source_ref` | Restored |
| DB-only source with same `(node_id, source_ref)` as a network-derived source | Skipped; the `Network` version wins |
| DB-only row for a node not in `Network` | Not restored; dropped |
| DB-only tag identical to a network-derived tag | Deduplicated by primary key `(node_id, tag)` |
| Network removes a tag/source for a node that remains in `Network` | It is still in the pre-clear snapshot, so it is restored as an “external” row |

That last point is important: because `save()` snapshots **all existing rows**, not only rows known to be “externally added,” a tag or source previously written from a `Network` can become effectively DB-only if it is later removed from the in-memory `Network`. `save()` will preserve it as long as the node remains in the network.

### Reconciliation with `Network` state

`save()` does **not** merge DB-only tags/sources back into the in-memory `Network` object. It only makes SQLite contain the union needed by its own reconciliation rules:

- **Tags**: network metadata `access_tags` are written as `access:{tag}`; network metadata `tags` are written as raw tags; DB-only tags are restored as stored. Restoration uses `INSERT OR IGNORE`, so the SQL state is a union with duplicate suppression.
- **Sources**: network node `source` is written first and tracked in `written_sources`. DB-only sources with a different `source_ref` are appended. A DB-only source with the same `(node_id, source_ref)` as the network source is skipped, so the network-derived source row wins for that key.

Also, `node_tags.node_id` and `node_sources.node_id` reference `nodes(id)` in the schema, and `PRAGMA foreign_keys=ON` is enabled in `Storage.__init__`. That reinforces why rows for nodes absent from `network.nodes` cannot be restored: the `nodes` table is rebuilt only from the supplied `Network`.

So the direct answer is:

> DB-only tags/sources must survive every `save(network)` call **for nodes that remain in `network`**. They are intentionally preserved and reconciled by writing network-derived data first and then restoring snapshotted DB rows. They are not guaranteed to survive if the node itself is removed from `Network`. They also do not become part of the in-memory `Network` during `save()`; they remain SQLite-side rows unless some other code path loads them.

The observations do not include the definitions of `add_tags()` or `add_source()`, nor the full `Storage.load()` implementation beyond the first 400 lines, so the exact path by which DB-only tags/sources later re-enter a `Network` is not fully visible here.

## Topics to Explore

- [function] `reasons/storage.py:Storage.save` — Main reconciliation logic for DB-only tags/sources versus network-derived rows.
- [function] `reasons/storage.py:Storage.load` — Determines whether and how `node_tags`/`node_sources` are merged back into `Network` metadata.
- [general] `add-tags-add-source` — The referenced external writer functions that bypass `Network` and likely create the DB-only rows.
- [file] `tests/test_access_tags.py` — Covers tag persistence through storage/API, but not clearly DB-only tag survival across explicit `save()`.
- [file] `tests/test_pin_sources.py` — Covers source pinning in `Network`, but not storage-level DB-only source reconciliation.

## Beliefs

- `save-preserves-db-tags-sources-for-retained-nodes` — `Storage.save` restores snapshotted `node_tags` and `node_sources` rows only for node IDs still present in the passed `Network`.
- `save-drops-db-tags-sources-for-missing-nodes` — Rows whose `node_id` is absent from `network.nodes` are not restored after the `nodes` table is rebuilt.
- `save-uses-network-wins-for-source-ref-collisions` — For sources, a snapshotted row is skipped when `(node_id, source_ref)` is already in `written_sources`, so the network-derived source row wins for that key.
- `save-union-merges-tags` — Tag restoration uses `INSERT OR IGNORE`, so DB-only tags are unioned with network-derived tags without duplicating identical `(node_id, tag)` pairs.
- `save-does-not-remove-existing-tags-sources-for-retained-nodes` — Because `save()` snapshots all current rows, removing a tag/source from the in-memory `Network` does not delete it from SQLite on the next save if the node remains in the network.
