---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: import_agent in reasons/api.py

# `import_agent` — `reasons/api.py`

## Purpose

`import_agent` is the **public surface API** for importing another agent's belief network into the local RMS under an isolated namespace. It is the "one-shot" importer used by CLI commands, LangGraph tools, and scripts that want to grab another agent's `beliefs.md` (markdown) or `network.json` (full export) and merge it in.

The key design intent is **namespaced trust isolation**: every imported node is prefixed with `{agent_name}:` and every imported justification acquires `{agent_name}:active` as an antecedent. If trust in that agent is later revoked (by retracting the `active` premise), the entire imported belief set cascades OUT in a single operation. This makes cross-agent belief sourcing reversible and auditable.

The function itself is a **thin dispatcher** — the real parsing and merging logic lives in `reasons/import_agent.py`. The wrapper's job is:

1. Validate file existence.
2. Pick the right parser based on `beliefs_file` suffix (`.json` vs. everything else).
3. Load or auto-discover a nogoods file.
4. Route to either the PostgreSQL backend (`_pg_dispatch`) or the local SQLite backend (`_with_network`).

There is a sibling `sync_agent` in the same module that implements "remote wins" reconciliation.

---

## Contract

**Preconditions**
- `beliefs_file` must exist as a file on disk.
- If `nogoods_file` is provided and is truthy, it must exist.
- If `pg_conninfo` is provided and `beliefs_file` is not JSON-suffixed, the file must contain markdown parsable by `_normalize_markdown`.

**Postconditions**
- On success, the network in `db_path` (or the PostgreSQL domain) contains the imported nodes under the `{agent_name}:` prefix, wired to `{agent_name}:active` via SL justifications.
- The SQLite database is saved (via the `_with_network(write=True)` context manager), the network cache is refreshed, and pubsub events are emitted if there are subscribers.
- A result dict is returned to the caller describing what was imported.

**Invariants**
- File-existence checks happen *before* any backend dispatch — a missing file never hits PostgreSQL.
- The `.json` suffix is the **sole** discriminator for parser selection. A JSON file named `foo.txt` is treated as markdown, and a markdown file named `foo.json` will fail JSON parsing.
- Nogoods auto-discovery (`{beliefs_dir}/nogoods.md`) applies **only** on the markdown branch when `nogoods_file` is falsy.

---

## Parameters

| Parameter | Type | Meaning | Edge Cases |
|---|---|---|---|
| `agent_name` | `str` | Namespace/prefix for all imported nodes. Also the label on the `{agent_name}:active` premise node. | No validation — empty string would produce bizarre `:belief` prefixes. Caller is responsible for sanitization. |
| `beliefs_file` | `str` | Path to `beliefs.md` or `network.json`. | Must exist. Suffix decides parser. |
| `nogoods_file` | `str \| None` | Explicit nogoods file path. | `None` triggers auto-discovery of `{beliefs_dir}/nogoods.md` on the markdown path only (JSON carries nogoods inline). |
| `only_in` | `bool` | When `True`, only IN beliefs are imported (skips OUT beliefs in JSON exports). For markdown, only IN-marked claims are imported. | Semantics are delegated entirely to the normalizer / import function — not enforced here. |
| `db_path` | `str` | SQLite database path. Ignored when `pg_conninfo` is set. | Defaults to `"reasons.db"`. `_with_network` will create/load it. |
| `pg_conninfo` | `any` (truthy) | If set, dispatch to the PostgreSQL backend. | Presence-only check (`if pg_conninfo:`), so any falsy value routes to SQLite. |
| `domain_id` | `any` | Passed through to `_pg_dispatch` / `PgApi`. Ignored on SQLite. | No validation. |

---

## Return Value

Returns the dict produced by the underlying import implementation. Per the docstring, the shape is:

```python
{"agent": str, "claims_imported": int, "claims_skipped": int, ...}
```

The exact extra keys depend on which backend/parser ran:

- **SQLite + markdown** → whatever `reasons/import_agent.import_agent` returns.
- **SQLite + JSON** → whatever `reasons/import_agent.import_agent_json` returns (typically includes `rejections` and preserved structure info).
- **PostgreSQL** → the value returned by `PgApi.import_agent`, which receives already-normalized `claims` and `nogoods` lists.

Callers should treat the return as advisory reporting and **not** rely on any specific key existing beyond the documented three (and even those only appear on the SQLite markdown path). The function never returns `None` and never signals failure via return value — failures raise.

---

## Algorithm

```
1. Resolve beliefs_path = Path(beliefs_file).
   If not exists → FileNotFoundError.

2. If pg_conninfo:
   2a. Import the normalization helpers from reasons.import_agent:
       _normalize_json, _normalize_markdown,
       _normalize_nogoods_json, _normalize_nogoods_markdown.
   2b. If suffix == ".json":
         data = json.loads(file)
         claims = _normalize_json(data, only_in)
         nogoods = _normalize_nogoods_json(data)
   2c. Else (markdown):
         beliefs_text = file text
         nogoods_text = explicitly read, or auto-discovered from
                        {beliefs_dir}/nogoods.md
         claims = _normalize_markdown(beliefs_text, only_in)
         nogoods = _normalize_nogoods_markdown(nogoods_text)
   2d. Return _pg_dispatch(pg_conninfo, domain_id, "import_agent",
                            agent_name, claims, nogoods,
                            source_path=str(beliefs_path))

3. If suffix == ".json" (SQLite path):
   3a. Import import_agent_json from reasons.import_agent.
   3b. data = json.loads(file)
   3c. Enter _with_network(db_path, write=True) as net:
         return _import_agent_json(net, agent_name=agent_name,
                                     data=data, only_in=only_in,
                                     source_path=str(beliefs_path))

4. Else (markdown, SQLite path):
   4a. Import import_agent from reasons.import_agent.
   4b. beliefs_text = file text
   4c. nogoods_text = explicitly read, or auto-discovered from
                       {beliefs_dir}/nogoods.md
   4d. Enter _with_network(db_path, write=True) as net:
         return _import_agent(net, agent_name=agent_name,
                                beliefs_text=beliefs_text,
                                nogoods_text=nogoods_text,
                                only_in=only_in,
                                source_path=str(beliefs_path))
```

The structural decomposition (enumerate files → parse into claims/nogoods → dispatch with a namespace) is repeated almost verbatim in `sync_agent`; `import_agent` is the "additive, no reconciliation" variant.

---

## Side Effects

- **Disk I/O**: reads `beliefs_file` (and possibly `nogoods_file`).
- **Database writes** (SQLite path): `_with_network(write=True)` calls `Storage.save(net)` on context exit. New nodes and justifications are persisted.
- **Cache invalidation**: after save, `_network_cache[db_path]` is updated with the new mtime so subsequent reads reuse the in-memory network.
- **Pub/sub notification**: `_with_network.__exit__` computes truth-value changes and calls `pubsub.publish(events, db_path)` if any subscribers exist for this DB.
- **Namespace premise creation**: the actual importer is expected to ensure `{agent_name}:active` exists (mirroring `add_node`'s behavior); if it does not, imported beliefs would lose their cascade-retract anchor.
- **PostgreSQL side** (when `pg_conninfo` is set): a `PgApi` context is opened, the call is dispatched, and the context is closed — transaction semantics are owned by `PgApi`.
- **Exceptions roll back the SQLite save**: if the inner `_import_agent` raises, `_with_network.__exit__` skips `store.save(...)` and propagates the exception.

---

## Error Handling

| Error | When |
|---|---|
| `FileNotFoundError` | `beliefs_file` missing, or `nogoods_file` set but missing. |
| `FileNotFoundError` | Auto-discovered `nogoods.md` is **not** checked for existence before read — only explicitly-passed files are validated, so a stale auto-discovery path would surface as `FileNotFoundError` at `read_text()` (a bug-shaped edge case, but consistent with `import_beliefs`). Actually the code checks `if auto_nogoods.exists()` before reading, so this is safe. |
| `json.JSONDecodeError` | Suffix is `.json` but content is invalid. |
| `ValueError`, `KeyError`, etc. | Propagated from the underlying importer (malformed claims, unknown antecedent IDs, etc.). |
| Backend errors | `PgApi` errors propagate unchanged; SQLite `sqlite3` errors propagate. |

The function itself **does not** swallow errors. Anything raised by the importer, `json.loads`, or `_with_network` bubbles to the caller. The return dict is only produced on success.

---

## Usage Patterns

```python
from reasons.api import import_agent, ensure_namespace

# Bring in another agent's beliefs, all quarantined under 'alice:'
result = import_agent(
    agent_name="alice",
    beliefs_file="agents/alice/beliefs.md",
    db_path="reasons.db",
)
print(result["claims_imported"])

# Import a full JSON export but only the currently-IN beliefs
import_agent(
    agent_name="bob",
    beliefs_file="agents/bob/network.json",
    only_in=True,
)
```

**Caller obligations**
- Supply a valid `agent_name` — this is used *literally* as the prefix and the premise text, so pick identifiers that are filename-safe and unique.
- Do not describe the `{agent_name}:active` premise manually; the importer owns its creation. Retracting it is the supported "untrust this agent" operation.
- For repeated imports of the same agent, prefer `sync_agent` (reconciling) over `import_agent` (additive) to avoid duplicate or stale entries.
- For PostgreSQL callers, `beliefs_file` must be readable on the client side — the file is parsed locally, and only the normalized claim list is sent to the server.

---

## Dependencies

**Internal**
- `reasons/import_agent.py` — provides `import_agent` (markdown), `import_agent_json` (JSON), and the normalization helpers `_normalize_json`, `_normalize_markdown`, `_normalize_nogoods_json`, `_normalize_nogoods_markdown`.
- `reasons/api.py:_with_network` — SQLite lifecycle context manager.
- `reasons/api.py:_pg_dispatch` — PostgreSQL dispatch shim, opens `reasons.pg.PgApi`.
- `reasons.pg.PgApi` — remote backend implementing `import_agent`.
- `reasons.pubsub` — change event emission on save.

**External / stdlib**
- `pathlib.Path` — file existence checks and path arithmetic.
- `json` — parsing `.json` inputs (imported locally as `json_mod` inside each branch).

---

## Assumptions Not Enforced by Types

1. **Suffix determines format.** Nothing inspects file content. A `.txt` containing valid network JSON will be parsed as markdown and likely silently produce zero claims.
2. **`agent_name` is a well-formed prefix.** No sanitization, no uniqueness check against `ensure_namespace`, no collision detection with pre-existing `{agent_name}:...` nodes.
3. **Auto-nogoods discovery is markdown-only.** JSON inputs embed nogoods; the `nogoods_file` parameter is silently ignored on the JSON path. A caller passing `nogoods_file=...` alongside a `.json` file will get those nogoods **ignored with no warning**.
4. **`only_in` semantics differ per backend/format.** For JSON it filters during normalization; for markdown it filters during markdown parsing. The wrapper does not enforce uniform behavior.
5. **`pg_conninfo` is a presence flag.** Any falsy value (including `""` and `0`) routes to SQLite; there is no type check that it is a `dict`, `dsn`, or similar.
6. **`db_path` is bypassed on the PG path** — the parameter exists in the signature and is never used when `pg_conninfo` is truthy.

---

## Topics to Explore

- [file] `reasons/import_agent.py` — Contains the actual import logic (`import_agent`, `import_agent_json`) and the `_normalize_*` helpers that determine what `only_in`, belief structure, and namespace wiring actually mean.
- [function] `reasons/api.py:sync_agent` — The reconciling sibling; contrasting its dispatch flow with `import_agent` shows what "remote wins" adds (updates, retractions) versus the additive behavior here.
- [function] `reasons/api.py:ensure_namespace` — Describes the `{ns}:active` premise contract that imported beliefs anchor to; important for understanding the cascade-retract guarantee.
- [function] `reasons/api.py:_with_network` — Load/save lifecycle, network caching, and pubsub event emission that underpin every write-path API.
- [general] `pg-vs-sqlite-import-parity` — How the PostgreSQL path normalizes inputs client-side vs. what the SQLite path defers to `reasons/import_agent.py`; check `tests/test_pg_dispatch.py` and `tests/test_import_agent.py`.

---

## Beliefs

- `import-agent-requires-beliefs-file-to-exist` — `import_agent` raises `FileNotFoundError` before any backend dispatch if `beliefs_file` (or an explicitly-supplied `nogoods_file`) does not exist on disk.
- `import-agent-uses-suffix-to-select-parser` — The `.json` suffix is the sole discriminator between JSON and markdown parsing; file content is never sniffed.
- `import-agent-namespaces-imported-beliefs` — Imported nodes are prefixed with `{agent_name}:` and acquire `{agent_name}:active` as an SL antecedent, so retracting the active premise cascades the agent's beliefs OUT.
- `import-agent-auto-discovers-nogoods-on-markdown-path` — When `nogoods_file` is falsy and `beliefs_file` is not `.json`, `{beliefs_dir}/nogoods.md` is auto-loaded if it exists; the parameter is ignored on the JSON path.
- `import-agent-ignores-nogoods-file-on-json-path` — Passing `nogoods_file` alongside a `.json` beliefs file has no effect; nogoods embedded in the JSON are used instead.
- `import-agent-delegates-to-import-agent-module` — The api-level function is a dispatcher; all parsing, namespacing, and network mutation happen inside `reasons.import_agent`.
- `import-agent-dispatches-to-pg-when-pg-conninfo-truthy` — A truthy `pg_conninfo` routes the call to `PgApi.import_agent` (receiving pre-normalized `claims` and `nogoods`); otherwise the call runs through `_with_network` against SQLite.
