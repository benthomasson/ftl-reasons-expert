---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: import_beliefs in reasons/api.py

## Overview

`import_beliefs` is a top-level entry point in the Reason Maintenance System (RMS) functional API. It imports a markdown **beliefs registry** (typically `beliefs.md`) into the belief network, optionally alongside a companion **nogoods** file. It is a thin orchestration wrapper: it handles file I/O, backend dispatch, and lifecycle — but the actual markdown parsing and network mutation lives in `reasons/import_beliefs.py` (SQLite) or `PgApi` (PostgreSQL).

---

## 1. Purpose

- Provide a stable, script-friendly API for importing a whole belief registry in one call, without requiring the caller to manage `Storage`/`Network` objects.
- Serve as the shared implementation behind CLI commands, LangGraph tools, and ad-hoc Python scripts.
- Support both SQLite (local) and PostgreSQL (remote) backends with the same signature.
- Autodiscover the sibling `nogoods.md` file so the common layout "`beliefs.md` + `nogoods.md` in the same directory" works with a single argv.

---

## 2. Contract

**Preconditions**
- `beliefs_file` exists on disk and is a readable file containing valid markdown for `import_into_network`.
- If `nogoods_file` is a truthy string, that path exists and is a readable file.
- If `pg_conninfo` is provided, the caller has a valid connection string; otherwise `db_path` points to a valid or initializable SQLite DB.

**Postconditions (SQLite path)**
- On success, the network (with new/changed nodes and nogoods) is persisted to `db_path` via `Storage.save`.
- If a pubsub subscriber for `db_path` exists, truth-value change events are published after save.
- The in-memory network cache is updated to reflect the new state.
- Returned dict matches the documented shape (`claims_imported`, `claims_skipped`, `claims_retracted`, `nogoods_imported`).

**Postconditions (PG path)**
- Only `PgApi.import_beliefs` runs; SQLite cache/pubsub is irrelevant and skipped.

**Invariants**
- On an exception during `import_into_network`, the SQLite DB is **not** saved (`_with_network.__exit__` skips `store.save` when `exc_type is not None`) and the cache is **not** updated.
- The API layer does **no** markdown parsing itself — it just reads bytes and delegates.

---

## 3. Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `beliefs_file` | `str` | Path to a beliefs markdown file. | `""` is truthy-in-type but `Path("") == Path(".")`; the `exists()` check passes and `read_text()` raises `IsADirectoryError` — a footgun. |
| `nogoods_file` | `str \| None` | Explicit nogoods markdown path. | If falsy (`None` **or** `""`), the function **auto-discovers** `parents(beliefs_file)/nogoods.md`. There is no way to opt *out* of autodiscovery while leaving the parameter unset. |
| `db_path` | `str` | SQLite database path (default `"reasons.db"`). | Ignored when `pg_conninfo` is set. |
| `pg_conninfo` | any (usually str) | PostgreSQL connection info. | If truthy, routes to `_pg_dispatch`. Type is not enforced. |
| `domain_id` | str \| None | Domain scoping for the PG backend. | Only meaningful with `pg_conninfo`. |

---

## 4. Return Value

Returns a `dict` — the docstring specifies `{"claims_imported": int, "claims_skipped": int, "claims_retracted": int, "nogoods_imported": int}`. In reality, the function forwards whatever `import_into_network(...)` or `PgApi.import_beliefs(...)` returns; the API layer does not validate or reshape the result. Callers should treat the dict as an untyped report structure and rely on the docstring/underlying parsers for key names.

No `None` case. Exceptions propagate (see §7).

---

## 5. Algorithm (step by step)

1. **Build a `Path`** from `beliefs_file`.
2. **Existence check** — raise `FileNotFoundError(f"File not found: {beliefs_file}")` if it does not exist.
3. **Read text** — `beliefs_text = beliefs_path.read_text()` (encoding is `locale.getpreferredencoding(False)`, i.e. platform-dependent).
4. **Resolve nogoods text**:
   - If `nogoods_file` is truthy:
     - Build a `Path`, check `exists()`, raise `FileNotFoundError` if missing.
     - Read its text.
   - Else (falsy): look at `beliefs_path.parent / "nogoods.md"`. If it exists, read it; otherwise leave `nogoods_text = None`.
5. **Backend dispatch**:
   - If `pg_conninfo` is truthy: `_pg_dispatch(pg_conninfo, domain_id, "import_beliefs", beliefs_text=..., nogoods_text=...)`. `_pg_dispatch` opens a `PgApi` context and calls `PgApi.import_beliefs(**kwargs)`. Files were already read locally; the PG backend receives **text**, not paths.
   - Otherwise (SQLite):
     - Lazy-import `.import_beliefs.import_into_network` (deferred to avoid importing parser machinery when unused, and to keep `reasons.api` light).
     - Enter `_with_network(db_path, write=True)`:
       - `write=True` forces a fresh `Storage(db_path).load()` (cache is bypassed for writes).
       - On entry the context manager snapshots truth values if there are pubsub subscribers.
       - Return `import_into_network(net, beliefs_text, nogoods_text)`.
     - The context manager's `__exit__` saves to storage, publishes pubsub change events if subscribers existed, closes the store, and caches the network only when the write did not raise.

Note that the read happens *before* any DB work — a missing file short-circuits without touching `db_path`.

---

## 6. Side Effects

- **Reads** `beliefs_file`, and (depending on branch) `nogoods_file` or `<dir>/nogoods.md`.
- **SQLite path**:
  - May trap a `FileNotFoundError` from `Storage(db_path)` – but this function does not catch it; `Storage` will raise if the DB is invalid.
  - Mutates `net` in memory (nodes, justifications, nogoods) via `import_into_network`.
  - Persists to disk via `Storage.save`.
  - Publishes pubsub change events (if subscribers are registered).
  - Updates `_network_cache[db_path]` on success.
- **PG path**:
  - Opens a `PgApi` context; the persistence happens server-side.

No stdout/stderr output from this function itself.

---

## 7. Error Handling

**Raised to the caller**
- `FileNotFoundError` — `beliefs_file` missing, or explicit `nogoods_file` missing.
- `IsADirectoryError` (from `Path.read_text`) — the `beliefs_file` (or `nogoods_file`) is a directory. See footgun about `""`.
- Any exception from `import_into_network` (parse errors, validation errors) — propagated. Because `_with_network` checks `exc_type is None` before saving, the DB is **not** modified.
- Any exception from `PgApi` (connection, auth, SQL).
- `OSError`/`PermissionError` from `read_text`.

**Not handled / silently allowed**
- Empty strings for `beliefs_file` bypass the `FileNotFoundError` check and fall through to a different error.
- `nogoods_file=""` is silently equivalent to `None` — auto-discovery fires.
- `pg_conninfo` truthiness: any non-empty object routes to PG, even if invalid.

---

## 8. Usage Patterns

- **One-shot script / CLI**: `reasons import path/to/beliefs.md` — auto-loads `path/to/nogoods.md` if present.
- **Explicit nogoods**: pass the path to override autodiscovery.
- **Programmatic**: wrap in `try/except FileNotFoundError` to present user-friendly messages; check keys of the returned dict for summary reporting.
- **PostgreSQL**: pass `pg_conninfo=...` and `domain_id=...`. Files must be accessible to the caller's filesystem (they are read client-side).

Caller obligations:
- Provide a valid markdown file the parser understands.
- Be aware that autodiscovery means an unexpected `nogoods.md` can be silently merged in.
- Catch exceptions to avoid leaving a partially-read file / unsaved write in error state — although the transactional save guard means no partial DB writes.

---

## 9. Dependencies

- `pathlib.Path` — file path operations.
- `._with_network` / `.storage.Storage` — load/save lifecycle, cache, pubsub.
- `._pg_dispatch` / `.pg.PgApi` — PG backend.
- `.import_beliefs.import_into_network` — markdown parser + network mutator (deferred import).
- `DEFAULT_DB` — default SQLite path constant (`"reasons.db"`).

---

## Assumptions not enforced by the type system

- `beliefs_text` is valid markdown for the underlying parser — no validation happens in this wrapper.
- `db_path` and `pg_conninfo` are intended to be mutually exclusive; there is no `ValueError` if both are set (PG wins silently).
- `import_into_network` and `PgApi.import_beliefs` are assumed to return the same shape — the wrapper performs no schema validation.
- Files are assumed to be encoded in the platform default encoding; there is no explicit `encoding="utf-8"`.
- Auto-discovery of `nogoods.md` assumes the caller wants sibling-file coupling; this cannot be disabled per-call.

---

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Where the actual markdown grammar, claim parsing, and network mutations happen; understanding it explains the `claims_*` return keys.
- [function] `reasons/api.py:_with_network` — The transactional load/save/pubsub context manager this function relies on; explains rollback and caching.
- [function] `reasons/pg.py:PgApi` — The PostgreSQL counterpart to `import_into_network`; must honor the same return contract for this wrapper to be backend-agnostic.
- [file] `tests/test_import_beliefs.py` — Concrete expectations for parsing edge cases, autodiscovery, and error paths.
- [function] `reasons/api.py:import_agent` — A closely related import that adds namespacing and JSON support; comparing shows how the API generalizes across import variants.

---

## Beliefs

- `import-beliefs-auto-discovers-nogoods` — When `nogoods_file` is falsy, `import_beliefs` reads `<beliefs_dir>/nogoods.md` if it exists, with no opt-out flag.
- `import-beliefs-requires-beliefs-file-exists` — Raises `FileNotFoundError` before touching the database if `beliefs_file` does not exist.
- `import-beliefs-pg-backend-receives-text-not-paths` — With `pg_conninfo` set, files are read locally and passed as `beliefs_text`/`nogoods_text` to `PgApi`; the PostgreSQL backend performs no file I/O.
- `import-beliefs-write-rolls-back-on-exception` — `_with_network(write=True)` skips `Storage.save` when the inner call raises, so a parse failure leaves the SQLite DB unchanged.
- `import-beliefs-empty-string-misses-existence-check` — `Path("")` resolves to `.` (which exists) so `beliefs_file=""` passes the `FileNotFoundError` guard and fails later with `IsADirectoryError`.
