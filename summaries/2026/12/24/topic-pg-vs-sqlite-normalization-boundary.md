---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Trace the public API through dispatch to confirm where normalization responsibility lives for each backend.

# Where Normalization Lives: Public API → Dispatch → Backends

## Short answer

Normalization responsibility is **centralized in `reasons/import_agent.py`, and it executes *before* backend dispatch**. Neither backend owns it:

- **SQLite path**: normalized claim dicts are consumed by import_agent helpers that build `Justification` objects and mutate the in-memory `Network`; `Storage` then persists whole-network state. `storage.py` contains **zero** normalization references.
- **PostgreSQL path**: `PgApi` receives the *same* normalized dicts through `_pg_dispatch`, and says so explicitly — `reasons/pg.py:2537`: *"Takes pre-normalized claim dicts from `import_agent._normalize_*`."*

The **normalized claim dict is the cross-backend contract**. The backends are symmetric consumers of it; they never parse markdown or JSON.

## 1. The dispatch seam in `api.py`

Every public function in `reasons/api.py` follows one dual-backend pattern, visible in the excerpt for `init_db`, `ensure_namespace`, and `list_namespaces`:

```python
def ensure_namespace(namespace, db_path=DEFAULT_DB, pg_conninfo=None, domain_id=None):
    if pg_conninfo:
        return _pg_dispatch(pg_conninfo, domain_id, "ensure_namespace", namespace=namespace)
    # ... SQLite path: _with_network(db_path, write=True)
```

Two things make this seam important for the normalization question:

1. **`_pg_dispatch` is a pure passthrough.** It opens `PgApi(pg_conninfo, domain_id)` as a context manager and forwards `method_name` + `**kwargs` untouched (confirmed by `test_dispatch_passes_kwargs`, which asserts `show_node` is called with exactly the forwarded kwargs). Because dispatch transforms nothing, any format conversion must happen either *before* dispatch or *inside* `PgApi`.
2. **The SQLite side is "load/operate/save."** `_with_network` materializes a full in-memory `Network` from `Storage`, mutates it, and saves it wholesale. `Storage` only ever sees `Node`/`Justification`/`Nogood` objects — it has no concept of input formats.

The tests confirm the same convention extends to the import family: `tests/test_pg_dispatch.py` imports `import_agent`, `import_json`, `import_beliefs`, and `sync_agent` **from `reasons.api`** — so those wrappers exist further down in `api.py` (beyond the 250-line excerpt) with the same `pg_conninfo`/`domain_id` kwargs.

## 2. The normalization layer: `import_agent.py`

All four normalizers live in `reasons/import_agent.py`:

| Function | Line | Role |
|---|---|---|
| `_normalize_markdown` | 95 | markdown beliefs → normalized claim dicts |
| `_normalize_json` | 131 | JSON nodes → normalized claim dicts |
| `_normalize_nogoods_markdown` | 167 | markdown nogoods → normalized dicts |
| `_normalize_nogoods_json` | 178 | JSON nogoods → normalized dicts |

The comment at line 88 is the design statement: *"Format normalization — both formats produce the same claim structure."* Format sniffing (markdown vs JSON) is resolved **here**, so everything downstream is format-agnostic. Note also that the `only_in` filter is a normalizer parameter — even *filtering* responsibility lives in the shared layer, not per-backend.

The call sites appear in two pairs of branches (lines 542–543 + 559–560, and 580–581 + 597–598) — consistent with two entry flows (likely `import_agent` and `sync_agent`), each accepting either format and branching to the right normalizer pair.

## 3. How each backend consumes the normalized dicts

```
raw input (markdown or JSON)
   │
   ▼  reasons/import_agent.py — _normalize_* (lines 95, 131, 167, 178)
normalized claim dicts + nogood dicts          ← shared contract
   │
   ├─ SQLite: build Justification objects (:219) → _import_claims (:264)
   │           / _sync_claims (:337, "remote wins") / import nogoods (:240)
   │           → in-memory Network → _with_network saves → Storage.save()
   │
   └─ PostgreSQL: _pg_dispatch → PgApi import method (pg.py:2537)
                  → SQL transactions into rms_nodes / rms_justifications / rms_nogoods
```

**SQLite** consumes the dicts via import_agent's own helpers: the function at line 219 builds `Justification` objects "from a normalized claim"; lines 240/264 import nogoods/claims into the Network; line 337 syncs claims with "remote wins" semantics. `Storage` then rewrites the whole network on save — the normalized dicts exist only transiently.

**PostgreSQL** takes a different storage approach (per `pg.py`'s module docstring: "Each operation is a SQL transaction — no full-network load/save... No in-memory Network object") but the *same* data contract. The `PgApi` import method around line 2537 documents that it takes pre-normalized dicts from `import_agent._normalize_*` — meaning the caller has already normalized, and `PgApi` does no parsing of its own. Since `_pg_dispatch` is passthrough, normalization necessarily happened upstream of it.

So the architectural contrast is real (snapshot-based Network vs row-level transactions) but **the normalization boundary is identical**: shared, pre-dispatch.

## 4. The export mirror confirms the design

`TestExportMarkdownPgPath` patches `reasons.api.export_network` and calls `export_markdown(pg_conninfo=..., domain_id=...)`, asserting the markdown contains the expected nodes. So `export_markdown` composes a **backend-dispatched data fetch** with a **shared markdown renderer** living in api.py — pg supplies network data as a dict and never renders markdown. That's the mirror image of import: parsing is shared *upstream* of dispatch; rendering is shared *downstream*. Format handling is centralized in both directions; backends speak only their native storage representation.

## 5. Two things not to conflate

- **`reasons/embeddings.py:normalize` (line 183, used at line 365) is unit-vector normalization** for cosine similarity. Unrelated to claim normalization — a grep for "normaliz" will hit it.
- **SQLite-only commands exist.** `cli.py`'s `_require_sqlite` gates commands like `hash-sources` to SQLite (raising `SystemExit` if `REASONS_PG_CONNINFO` or `--pg` is set). For those commands, the shared-normalization question doesn't arise — there is no pg path at all.

## What the observations don't pin down

- The **enclosing function names** at `import_agent.py:542–598` — the `def` lines aren't shown, so "import_agent and sync_agent entries" is inference from the call-site pattern.
- The **api.py import wrappers themselves** — the excerpt stops at line 250, before `import_agent`/`sync_agent`/`import_json`/`import_beliefs`. We therefore can't see *literally* whether the `if pg_conninfo` branch sits in the api.py wrapper or inside import_agent.py's entry functions. Functionally it doesn't matter (`pg.py:2537` proves normalization precedes the `PgApi` call either way), but the exact call chain is unread.
- The grep reported **46 total matches but only 30 were listed** — 16 matches are unaccounted for, plausibly in api.py's import/export wrappers or other modules. A full grep would make the concentration claim airtight.
- The **name and body of the `PgApi` method** near `pg.py:2537`.

## Topics to Explore

- [file] `reasons/import_agent.py` — Read lines ~200–360 (Justification builder at 219, `_import_claims` at 264, `_sync_claims` at 337) and ~530–620 (the entry functions holding the normalize call sites) to see exactly where the backend branch sits relative to normalization
- [function] `reasons/api.py:import_agent` — The public wrapper; confirm whether it normalizes before `_pg_dispatch` or forwards raw text and lets import_agent.py branch internally
- [file] `reasons/pg.py` — The `PgApi` import method around line 2537: how pre-normalized claim dicts map to inserts in `rms_nodes`/`rms_justifications`/`rms_nogoods` without an in-memory Network
- [file] `reasons/cli.py` — `_backend_kwargs` (env-var fallback, CLI override) and `_require_sqlite` define which commands have a pg dispatch path at all
- [general] `normalized-claim-dict-schema` — The exact field shape of the normalized claim dict (id, text, justifications, metadata, source fields?) that forms the cross-backend interchange contract

## Beliefs

- `import-agent-normalizes-before-dispatch` — All `_normalize_*` invocations in `reasons/import_agent.py` (lines 542–598) execute before any backend-specific code runs, so SQLite and PostgreSQL paths receive identical normalized claim dicts
- `pg-import-consumes-pre-normalized-claims` — The `PgApi` import method at `reasons/pg.py:2537` accepts claim dicts already normalized by `import_agent._normalize_*` and performs no markdown or JSON parsing itself
- `sqlite-storage-contains-no-normalization` — `reasons/storage.py` has no normalization logic; `Storage.save()` persists whole-network state from `Justification` objects built upstream in `import_agent.py:219`
- `export-markdown-renders-from-dispatched-network-data` — `api.export_markdown` composes the backend-dispatched `export_network` data fetch with a shared markdown renderer, so neither backend owns export formatting
- `embeddings-normalize-is-vector-normalization` — `reasons/embeddings.py:normalize` (line 183) computes unit vectors for cosine similarity and is unrelated to claim-format normalization
