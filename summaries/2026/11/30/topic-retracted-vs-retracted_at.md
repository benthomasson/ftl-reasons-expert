---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Disambiguate the `metadata["_retracted"]` boolean from the `retracted_at` timestamp column in `storage.py`.

In short: `metadata["_retracted"]` and `retracted_at` answer two different questions.

| Artifact | Answers | Stored as | Main purpose |
|---|---|---|---|
| `metadata["_retracted"]` | “Is this node currently marked as retracted/locked for propagation?” | A boolean inside the `metadata_json` JSON blob | Internal state flag used by propagation/import logic |
| `retracted_at` | “When was this node retracted?” | A dedicated node column / `Node.retracted_at` field | Audit/display timestamp |

They are sometimes updated together, but they are not aliases and should not be inferred from each other.

## Where each one lives

### `metadata["_retracted"]`

This is an internal metadata key on `Node.metadata`. The node row stores the whole metadata dict as JSON via `metadata_json` in `reasons/storage.py`’s `nodes` schema.

It is set in normal retraction in `reasons/network.py:retract()`:

- `reasons/network.py:163` — `node.metadata["_retracted"] = True`
- `reasons/network.py:169` — same flag on another branch
- cleared in the restore/assert path around `reasons/network.py:194` via `node.metadata.pop("_retracted", None)`

It is also set directly by import/Postgres code paths:

- `reasons/import_agent.py:311`
- `reasons/import_agent.py:412`
- `reasons/import_agent.py:467`
- `reasons/import_agent.py:478`
- `reasons/import_agent.py:498`
- `reasons/pg.py:373`
- `reasons/pg.py:2106`

Those direct writes are important: they set the operational flag without necessarily going through `Network.retract()` and therefore without necessarily setting `retracted_at`.

The flag is used by propagation logic:

- `reasons/network.py:915` — `if node.justifications and not node.metadata.get("_retracted"):`
- `reasons/network.py:946` — `if dep.metadata.get("_retracted"):`

The import comments make the intent explicit: `reasons/import_agent.py:464-466` says the flag is set directly “to keep OUT-with-justifications nodes locked,” and `reasons/import_agent.py:402-404` describes `_retracted` interacting with propagation and being cleared when the remote source says `IN`.

It is also described as internal: `CHANGELOG.md:35` says internal metadata keys such as `_retracted` are filtered from JSON export.

### `retracted_at`

This is a first-class node field, not a metadata key. It is:

- declared on the node model at `reasons/__init__.py:49` as `retracted_at: str = ""`
- passed through node construction in `reasons/network.py:85` and `reasons/network.py:113`
- set in `Network.retract()` at `reasons/network.py:164` and `reasons/network.py:170` as `node.retracted_at = now`
- cleared in the restore path at `reasons/network.py:195` as `node.retracted_at = ""`

It is persisted as a dedicated column:

- SQLite: `reasons/storage.py:33` — `retracted_at TEXT DEFAULT ''`
- migration support: `reasons/storage.py:145`
- save statement includes it: `reasons/storage.py:237`
- save value comes from `node.retracted_at`: `reasons/storage.py:254`
- load selects and unpacks it: `reasons/storage.py:364`, `reasons/storage.py:372`, `reasons/storage.py:411`
- load restores it independently: `reasons/storage.py:428` — `retracted_at=retracted_at or ""`

PostgreSQL does the same with a real timestamp type:

- `reasons/pg.py:37` — `retracted_at TIMESTAMPTZ`
- writes/clears it in `reasons/pg.py:381`, `reasons/pg.py:390`, and `reasons/pg.py:425`

It is exposed through API serialization:

- `reasons/api.py:981`
- `reasons/api.py:1938`
- imported back into the node at `reasons/api.py:2261` and `reasons/api.py:2305`

No observed propagation branch reads `retracted_at`; the propagation checks read `_retracted`.

## Key distinction in `storage.py`

`Storage.save()` does not derive one from the other:

- it writes `json.dumps(node.metadata)` into `metadata_json`
- it writes `node.retracted_at` into the `retracted_at` column

`Storage.load()` likewise restores them independently:

- `metadata=json.loads(meta_json) if meta_json else {}`
- `retracted_at=retracted_at or ""`

So a node can have `_retracted == True` while `retracted_at == ""` if the flag was set directly by an import path. That is not a storage bug; it reflects the design that `_retracted` is operational state and `retracted_at` is an audit timestamp.

## Practical rule

- Use `metadata["_retracted"]` to understand propagation/locking behavior.
- Use `retracted_at` for “when did the retraction event happen?” and for API/export user-facing timestamp reporting.
- Do not treat `retracted_at != ""` as the canonical boolean retraction state, and do not treat `_retracted == True` as proof that a timestamp was recorded.

The observed snippets are sufficient to establish the separation. The only thing not fully visible is the complete body of `reasons/network.py:retract()` and the restore/assert method around `reasons/network.py:194`, so exact branch-by-branch behavior would need that full function.

## Topics to Explore

- [function] `reasons/network.py:retract` — Shows the normal path that sets both `_retracted` and `retracted_at`, including branch-specific behavior.
- [file] `reasons/import_agent.py` — Contains direct `_retracted` writes and comments explaining why import code bypasses normal retraction.
- [function] `reasons/storage.py:Storage.load` — Confirms metadata and `retracted_at` are reconstructed independently from storage.
- [file] `reasons/pg.py` — Shows the PostgreSQL equivalent, where `retracted_at` is a `TIMESTAMPTZ` column rather than a SQLite text column.
- [general] `retraction-state-vs-audit-timestamp` — Useful concept to apply across `network.py`, `storage.py`, and import paths when deciding which field to trust.

## Beliefs

- `metadata-retracted-is-internal-propagation-state` — `_retracted` is stored inside `metadata_json` and is read by propagation checks in `reasons/network.py` lines 915 and 946.
- `retracted-at-is-a-first-class-audit-timestamp` — `retracted_at` is a node field/column (`reasons/__init__.py:49`, `reasons/storage.py:33`) and is not used in the observed propagation branches.
- `storage-saves-retracted-state-and-timestamp-independently` — `Storage.save()` writes `metadata_json` and `node.retracted_at` separately, and `Storage.load()` restores them independently.
- `network-retract-sets-both-flag-and-timestamp` — `Network.retract()` sets `metadata["_retracted"] = True` and `node.retracted_at = now` in `reasons/network.py:163-170`, while the restore path clears both around `reasons/network.py:194-195`.
- `direct-retracted-flag-writes-bypass-retracted-at` — Import/Postgres paths set `metadata["_retracted"]` directly (`reasons/import_agent.py:311,412,467,478,498`; `reasons/pg.py:373,2106`) without corresponding `retracted_at` writes in the observed snippets.
