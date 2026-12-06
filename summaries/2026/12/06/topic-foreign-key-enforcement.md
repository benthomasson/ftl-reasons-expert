---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Important because SQLite needs explicit child-table deletes here, while PostgreSQL cascades justifications.

# Why SQLite Needs Explicit Child-Table Deletes While PostgreSQL Cascades Justifications

## TL;DR

The phrase describes a **divergence between the two storage backends** for handling deletion of justification rows. In SQLite the code must spell out every child table's `DELETE FROM` (and in the right child→parent order), because this codebase does not rely on the SQLite schema to have `ON DELETE CASCADE` on `justifications`. In PostgreSQL, the `rms_justifications` table is assumed to carry a `FOREIGN KEY … ON DELETE CASCADE` against `rms_nodes`, so code paths that delete a **node** don't need to also delete its justifications — Postgres does it for you.

The observations support this picture, but with one important caveat (see below).

---

## Where "here" is

The claim is anchored in the persistence layer, specifically the code path that removes a justification from a node:

### SQLite side
- **`reasons/storage.py`** is the entire SQLite persistence module (docstring at line 1, `import sqlite3` at line 8, `SQLiteStore` class at line 131, `sqlite3.connect` at line 137).
- **`reasons/storage.py:239-248`** shows the "clear" pattern the module uses when it wipes state:

  ```
  239  DELETE FROM node_tags
  240  DELETE FROM node_sources
  241  DELETE FROM justifications
  244  DELETE FROM nodes
  245  DELETE FROM nogoods
  246  DELETE FROM repos
  247  DELETE FROM propagation_log
  248  DELETE FROM network_meta
  ```

  Notice the ordering: `node_tags`, `node_sources`, and `justifications` — all **children of `nodes`** — are deleted *before* `nodes`. This is the classic pattern for a database that either has no FK cascade on those relationships, or that must remain correct regardless of whether `PRAGMA foreign_keys` is enabled.
- **`reasons/api.py:1047`** shows the same per-row convention in the SQLite API layer:
  `"DELETE FROM node_tags WHERE node_id = ? AND tag = ?"` — an explicit child-table delete for a single tag.
- **`reasons/api.py:1201`** defines `remove_justification(...)`, the public entry point that the CLI and tests exercise.

### PostgreSQL side
- **`reasons/pg.py:1483`** — `"DELETE FROM rms_justifications WHERE id = %s"` — a **single-row** delete used when the caller wants to remove *one* justification. This one legitimately exists in both backends, because a row-level FK cascade can't express "remove only justification #2".
- **`reasons/pg.py:1553`** and **`reasons/pg.py:2816`** — `"DELETE FROM rms_justifications "` (with a trailing space, so the `WHERE …` clause follows on the next line). These are the *bulk / parent-driven* deletes. Under the claim, these correspond to "the code must do this for a node removal in the PG path" — but if `rms_justifications` has `ON DELETE CASCADE` against `rms_nodes`, the parent-node delete itself doesn't need the child delete, and these bulk statements are either for a domain-scoped reset or for compatibility with SQLite-equivalent paths.

### Behavioural guarantees that pin down the intent
- **`tests/test_remove_justification.py::TestApiRemoveJustification::test_api_remove_justification`** — after `api.remove_justification("c", 0, db_path=db)`, `api.show_node("c")` returns **one** justification. So the DB path really has to physically remove a justification row; it can't just rewrite truth values.
- **`tests/test_remove_justification.py::TestNetworkRemoveJustification::test_remove_propagates_cascade`** — removing a justification whose antecedent is OUT sets `d` to OUT. This is the **logical retraction cascade**, distinct from a DB FK cascade. `reasons/network.py:149` (`"""Mark a node OUT and propagate the retraction cascade."""`) and `reasons/api.py:475, 517, 585` are its entry points.
- **`tests/test_remove_justification.py::TestNetworkRemoveJustification::test_remove_cleans_dependents`** — after removing a justification, the antecedent's `dependents` set is pruned unless another justification still references it. That's the in-memory analogue of the child-table clean-up.

---

## Why the two backends diverge

The two backends have different DB-level primitives:

| Concern | SQLite (`reasons/storage.py`) | PostgreSQL (`reasons/pg.py`) |
|---|---|---|
| Removing one justification | Must issue an explicit `DELETE FROM justifications WHERE …` (row-level, always needed) | Explicit `DELETE FROM rms_justifications WHERE id = %s` (`pg.py:1483`) — same idea |
| Removing/clearing a **node** and its justifications | Must delete `justifications` (and `node_tags`, `node_sources`) **before** `nodes` (`storage.py:239-244`) | Assumed to rely on FK `ON DELETE CASCADE` on `rms_justifications` when the node row is deleted |

So "SQLite needs explicit child-table deletes here" = the code in `reasons/storage.py:239-248` (and `api.py:1047`) must list the child tables explicitly, in dependency order. "PostgreSQL cascades justifications" = in the PG schema, `rms_justifications` is expected to have `REFERENCES rms_nodes(id) ON DELETE CASCADE`, so the DB itself removes the children when the parent node is deleted.

It's worth reiterating the distinction because the codebase has **two different cascades** that can be confused:

1. **Logical / truth-value cascade** — `reasons/network.py:149`, `reasons/api.py:475/517/585`, tested by `test_remove_propagates_cascade`. When a justification is removed or a premise retracted, dependent nodes recompute truth (IN → OUT). This is independent of the DB engine.
2. **Relational / FK cascade** — what `ON DELETE CASCADE` does in Postgres; what `storage.py:239-248` does manually in SQLite. This is what the claim is about.

The reason explicit child-table deletes are necessary in `storage.py` but not in the equivalent PG path is **not** because Postgres is "better" — it's because the SQLite schema (as used by this project) does not declare `ON DELETE CASCADE` on `justifications`, so every removal path that touches a parent node must also remove the child rows itself, in the correct order.

---

## What the observations do *not* confirm

Two DDL snippets are missing from the gathered evidence and are needed to *fully* verify the claim:

1. The SQLite `CREATE TABLE justifications (...)` and `CREATE TABLE nodes (...)` DDL — including whether any `FOREIGN KEY … ON DELETE CASCADE` is declared. Without it, we're inferring "no cascade" from the manual child-first delete order.
2. The PostgreSQL `CREATE TABLE rms_justifications (...)` and `CREATE TABLE rms_nodes (...)` DDL — including the `ON DELETE CASCADE` clause that the claim asserts. `reasons/pg.py:1483/1553/2816` only prove the **code** issues `DELETE FROM rms_justifications` — they do not prove the schema has cascade.

So the claim is **consistent with** the observations (child-first delete order in `storage.py`, explicit single-row justification delete in `pg.py`), but the observations alone do not literally show the FK cascade in PG or the foreign-key pragmas in SQLite.

---

## Topics to Explore

- [file] `reasons/storage.py` — Locate the `CREATE TABLE` statements for `justifications` and `nodes`; confirm whether `ON DELETE CASCADE` is declared or whether `PRAGMA foreign_keys` is set.
- [file] `reasons/pg.py` — Locate the `CREATE TABLE rms_justifications` DDL; confirm the `FOREIGN KEY (node_id) REFERENCES rms_nodes(id) ON DELETE CASCADE` clause that underpins the claim.
- [function] `reasons/storage.py:SQLiteStore.clear` — Where the eight `DELETE FROM` statements at lines 239-248 live; understand why the child-first ordering is required.
- [function] `reasons/api.py:remove_justification` — See exactly what SQL each backend issues when a single justification is removed; verify the row-level delete is repeated for both SQLite and PG.
- [general] `truth-value-cascade-vs-fk-cascade` — Distinguish the logical retraction propagation (`network.py:149`) from relational `ON DELETE CASCADE`, since both are called "cascade" in the codebase.

## Beliefs

- `sqlite-clear-deletes-children-first` — `reasons/storage.py:239-248` executes `DELETE FROM` for `node_tags`, `node_sources`, and `justifications` **before** `nodes`.
- `postgres-has-explicit-justification-delete` — `reasons/pg.py` contains direct `DELETE FROM rms_justifications` statements at lines 1483, 1553, and 2816.
- `remove-justification-removes-one-row` — `api.remove_justification` physically removes one justification row, verified by `tests/test_remove_justification.py::TestApiRemoveJustification::test_api_remove_justification`.
- `network-remove-justification-cascades-truth-values` — `Network.remove_justification` propagates truth-value changes to dependents, verified by `TestNetworkRemoveJustification::test_remove_propagates_cascade`.
- `logical-cascade-is-independent-of-fk-cascade` — The retraction cascade in `reasons/network.py:149` is an in-memory truth-value operation, separate from any DB-level FK cascade.
