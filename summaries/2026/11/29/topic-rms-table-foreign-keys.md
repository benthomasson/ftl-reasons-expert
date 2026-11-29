---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Determines whether the cleanup delete order is valid under the actual schema constraints and cascades.

## Explanation

There is no dedicated production function named `cleanup` or `delete_order` in the observed matches. The cleanup-reference search only finds `tests/test_pubsub.py:18` (`def cleanup_subscribers():`), and the delete-order search returns zero matches. So the only cleanup-like delete sequence visible in the observations is the clear-and-rewrite block inside `Storage.save` in `reasons/storage.py`.

### SQLite schema and delete constraints

In `reasons/storage.py`:

- `nodes` is the parent table (`reasons/storage.py:18`).
- `justifications.node_id` references `nodes(id)` but has no `ON DELETE CASCADE` (`reasons/storage.py:36-38`).
- `node_tags.node_id` references `nodes(id)` but has no cascade (`reasons/storage.py:73-74`).
- `node_sources.node_id` references `nodes(id)` but has no cascade (`reasons/storage.py:80-82`).
- `Storage.__init__` enables SQLite FK enforcement with `PRAGMA foreign_keys=ON`, so these references are actually enforced.

The `Storage.save` cleanup order is effectively:

1. `DELETE FROM node_tags`
2. `DELETE FROM node_sources`
3. `DELETE FROM justifications`
4. drop/recreate `nodes_fts`
5. `DELETE FROM nodes`
6. `DELETE FROM nogoods`
7. `DELETE FROM repos`
8. `DELETE FROM propagation_log`
9. `DELETE FROM network_meta`

That order is valid for the SQLite schema: all three child tables that reference `nodes` are deleted before `nodes`. `nodes_fts` is a virtual FTS table and has no FK relationship. `nogoods`, `repos`, `propagation_log`, and `network_meta` have no foreign keys, so their position relative to `nodes` does not affect FK validity. `proposals` is not deleted here, but `proposals.target_id` is not declared as a foreign key in `PROPOSALS_SCHEMA`, so retaining proposals is not an FK violation.

### PostgreSQL schema

In `reasons/pg.py`, the relevant FK is:

- `rms_justifications` references `rms_nodes(id, domain_id)` with `ON DELETE CASCADE` (`reasons/pg.py:41-49`).

`rms_nogoods`, `rms_propagation_log`, and `rms_network_meta` have no foreign keys to `rms_nodes`. Therefore, if a PostgreSQL cleanup deletes `rms_justifications` before `rms_nodes`, it is valid; if it deletes `rms_nodes` first, PostgreSQL will cascade-delete the matching `rms_justifications` rows automatically. No actual PostgreSQL cleanup delete order is shown in the observations, so a specific PG sequence cannot be validated beyond the schema behavior.

### Verdict

The observed SQLite `Storage.save` cleanup order is valid under the actual foreign-key constraints and enabled FK enforcement. The only named cleanup function, `tests/test_pubsub.py:18 cleanup_subscribers`, cannot be evaluated because its body is not included in the observations.

## Topics to Explore

- [file] `reasons/storage.py` — Defines the SQLite schema, FK enforcement, and the clear-and-rewrite delete sequence.
- [function] `reasons/storage.py:Storage.save` — Contains the actual cleanup/delete order used when persisting a network.
- [file] `reasons/pg.py` — Shows the PostgreSQL schema where `rms_justifications` cascades from `rms_nodes`.
- [file] `tests/test_pubsub.py` — Only observed cleanup reference; the body of `cleanup_subscribers` is needed to validate its delete order.
- [general] `foreign-key-enforcement` — Important because SQLite needs explicit child-table deletes here, while PostgreSQL cascades justifications.

## Beliefs

- `sqlite-foreign-keys-are-enforced` — `Storage.__init__` executes `PRAGMA foreign_keys=ON`, so SQLite FK constraints are active.
- `sqlite-node-children-require-explicit-delete` — `justifications`, `node_tags`, and `node_sources` reference `nodes(id)` without `ON DELETE CASCADE` and must be deleted before `nodes`.
- `storage-save-cleanup-deletes-children-before-parent` — `Storage.save` deletes `node_tags`, `node_sources`, and `justifications` before deleting `nodes`.
- `pg-justifications-cascade-from-nodes` — `rms_justifications` declares `FOREIGN KEY (node_id, domain_id) REFERENCES rms_nodes(id, domain_id) ON DELETE CASCADE`.
- `proposals-target-is-not-foreign-key` — `proposals.target_id` has no declared FK, so omitting proposals from cleanup does not cause an FK validity failure.
