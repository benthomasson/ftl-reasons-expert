---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Compare the dataclass default, SQLite default, and any loader/constructor behavior for `truth_value`.

## Comparison of `truth_value` defaults and propagation

There are three relevant layers, and they are independent even though the default literals currently agree.

| Layer | Where defined | Behavior | Practical effect |
|---|---|---|---|
| Dataclass default | `reasons/__init__.py:35` | `truth_value: str = "IN"` | `Node(...)` uses `"IN"` when `truth_value` is omitted. No validation that the value is only `"IN"` or `"OUT"`. |
| SQLite default | `reasons/storage.py`, `SCHEMA` for `nodes` | `truth_value TEXT NOT NULL DEFAULT 'IN'` | Applies only when an `INSERT` omits the `truth_value` column. Also rejects `NULL`. |
| Save path | `reasons/storage.py:Storage.save` | Explicitly inserts `node.truth_value` into the `truth_value` column | Normal saves bypass the SQLite default; the in-memory `Node.truth_value` wins. |
| Load path | `reasons/storage.py:Storage.load` | Selects `truth_value` from SQLite and constructs `Node(... truth_value=truth_value ...)` directly | Load preserves the persisted value exactly. It does not reapply the dataclass default, and it intentionally bypasses `add_node`. |
| Constructor/add path | `reasons/network.py:140-145` | `Network.add_node` assigns `node.truth_value = self._compute_truth(node)` or falls back to `"IN"`, then logs it | This can override a pre-set value when adding a node through the normal network API. The exact branch conditions for `_compute_truth` are not shown in the observations. |

Key points:

- The dataclass default at `reasons/__init__.py:35` is only a Python-level default. It applies when code calls something like `Node(id=..., text=...)` without a `truth_value`.
- The SQLite default at `reasons/storage.py` is only a database-level default. It would matter for an `INSERT` that omits `truth_value`, but `Storage.save()` explicitly includes `truth_value` in its insert statement, so this default is not normally exercised through `Storage.save()`.
- `Storage.load()` in `reasons/storage.py` deliberately builds nodes directly instead of calling `add_node`; the comments say this is to preserve exact state. That means the loader trusts the stored `truth_value` and passes it straight into the `Node` constructor.
- Because neither the dataclass nor SQLite schema enforces `truth_value IN ('IN', 'OUT')`, an empty string or other string could persist if some code writes it explicitly. SQLite `NOT NULL` prevents `None` in the normal schema, but the dataclass itself has no such runtime enforcement.
- The exact behavior of `Network.add_node` and `_compute_truth` is partially observed only. `reasons/network.py:140` and `:143` show assignment to either `_compute_truth(node)` or `"IN"`, but the surrounding condition is not included in the observations.

So the practical rule is: normal `Node()` construction defaults to `"IN"`; normal `Storage.save()` writes the in-memory value explicitly; normal `Storage.load()` restores whatever was stored. The SQLite default is a backstop for inserts that omit the column, not the main source of truth in this code path.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Determines the initial truth value during `add_node`; the observations do not include the full computation logic.
- [function] `reasons/storage.py:save` — Confirms that `truth_value` is explicitly written and therefore that the SQLite column default is bypassed on normal saves.
- [function] `reasons/storage.py:load` — Shows how persisted `truth_value` is loaded directly into `Node` without `add_node` recomputation.
- [file] `reasons/pg.py` — Contains PostgreSQL table creation for `rms_nodes`; the observed snippet does not show whether its `truth_value` default/constraints match SQLite.
- [general] `truth-value-invariants` — Search for any validation or normalization that restricts `truth_value` to `"IN"`/`"OUT"` across loaders, importers, and mutations.

## Beliefs

- `node-dataclass-defaults-truth-value-to-in` — The `Node` dataclass declares `truth_value: str = "IN"` at `reasons/__init__.py:35`.
- `sqlite-nodes-defaults-truth-value-to-in` — The SQLite `nodes` table declares `truth_value TEXT NOT NULL DEFAULT 'IN'` in `reasons/storage.py`.
- `storage-save-explicitly-writes-truth-value` — `Storage.save()` includes `truth_value` in its `INSERT` column list and writes `node.truth_value`, bypassing the SQLite default on normal saves.
- `storage-load-preserves-persisted-truth-value` — `Storage.load()` selects `truth_value` from SQLite and passes it directly into `Node(...)`, bypassing `add_node` recomputation.
- `network-add-node-assigns-truth-value` — `Network.add_node` assigns `node.truth_value` from `_compute_truth(node)` or `"IN"` and logs the result at `reasons/network.py:140-145`.
