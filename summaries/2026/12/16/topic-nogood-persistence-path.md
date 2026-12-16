---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Trace the full call chain from MCP wrapper → API → storage/PG to find any lower-layer `node_ids` constraints.

# Tracing `node_ids` from MCP wrapper → API → storage/PG

## ⚠️ First, a critical caveat about the observations

The automated search returned **`"total_count": 0`** for the pattern `node_ids`. That result is **wrong**. The identifier `node_ids` appears repeatedly in the files that were read:

- `reasons/mcp_server.py`: `def nogood(node_ids: list[str])`, `def propose_nogood(node_ids: list[str], ...)`
- `reasons/api.py`: `_get_node_tags(db_path, node_ids: list[str] | None = None)`, `_filter_by_tags(node_ids: list[str], ...)`, and calls like `api.add_nogood(node_ids, ...)` / `api.propose_nogood(node_ids, ...)`

The `locate_node_ids_references` tool is therefore unusable for this analysis (likely scoped to paths that exclude the source, or a case/glob bug). Everything below is traced manually against the visible extracts. Any "no constraint found" conclusion must be re-verified with a raw grep before it's trusted.

---

## Layer 1 — MCP wrapper (`reasons/mcp_server.py`)

Two tools accept a `node_ids` list. Both are **thin pass-throughs with no runtime validation**:

| Symbol | Signature | Delegates to | Error handling |
|---|---|---|---|
| `nogood` | `def nogood(node_ids: list[str]) -> str` | `api.add_nogood(node_ids, db_path=_get_db())` | `except KeyError` → `{"error": ...}` |
| `propose_nogood` | `def propose_nogood(node_ids: list[str], reason="", ...)` | `api.propose_nogood(node_ids, ...)` | `except (KeyError, ValueError)` |

Observations:

- The only "constraint" at this layer is the Python type hint `list[str]` and, for `propose_nogood` **only**, a docstring note: *"node_ids: List of node IDs that form the contradiction (at least 2)"*.
- `nogood` has **no** docstring-level arity requirement — an asymmetry worth noting if this is the area you're auditing.
- The `except KeyError` / `except (KeyError, ValueError)` clauses are a strong signal that **the real constraints are enforced somewhere below**:
  - `KeyError` → unknown node ID (existence check)
  - `ValueError` → invalid input shape, e.g. arity < 2 (count check)
- `_get_db()` only resolves the DB path; it does not touch `node_ids`.

So the MCP layer contributes **zero** arity or existence constraints.

---

## Layer 2 — API (`reasons/api.py`)

The 500-line extract only shows the module prologue and early functions. Relevant facts we **can** establish:

1. **`add_nogood` and `propose_nogood` bodies are not in the extract.** The wrapper's `except KeyError` / `except (KeyError, ValueError)` cannot be fully accounted for until those bodies are read.
2. **The PG dispatch pattern is visible** (`_pg_dispatch`, `reasons/api.py` — `from reasons.pg import PgApi` inside the function). Functions like `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node` all start with `if pg_conninfo: return _pg_dispatch(...)`. Whether `add_nogood`/`propose_nogood` follow the same dual-backend pattern is **not visible** — a gap to close.
3. **A separate `node_ids` consumer exists inside api.py** — `_get_node_tags(db_path, node_ids=None)` and its caller `_filter_by_tags(node_ids, tag_filters, db_path)`. This is *not* the nogood list; it is a filter input. Its handling of `node_ids` **is** visible and shows an explicit lower-layer constraint:

   ```python
   if node_ids is not None and len(node_ids) > 0:
       placeholders = ",".join("?" * len(node_ids))
       rows = conn.execute(
           f"SELECT node_id, tag FROM node_tags WHERE node_id IN ({placeholders})",
           node_ids,
       ).fetchall()
   elif node_ids is not None:
       return {}   # empty list → no tags, skips SQL entirely
   else:
       rows = conn.execute("SELECT node_id, tag FROM node_tags").fetchall()  # None → all
   ```

   So there **is** a per-layer constraint here: `node_ids == []` short-circuits to `{}`, `node_ids is None` means "all nodes". This is the only place in the visible API where `node_ids` emptiness is explicitly handled.

Neither SQL nor Pydantic-style validation of `node_ids` appears at the API layer for the nogood path in the visible window.

---

## Layer 3 — Storage (SQLite, `reasons/storage.py`)

The `nogoods` table is the only place a nogood's node list is persisted:

```sql
CREATE TABLE IF NOT EXISTS nogoods (
    id TEXT PRIMARY KEY,
    nodes_json TEXT NOT NULL DEFAULT '[]',
    discovered TEXT DEFAULT '',
    resolution TEXT DEFAULT ''
);
```

Constraints actually enforced by SQLite here:

| Constraint | Present? | Detail |
|---|---|---|
| Column NOT NULL | ✅ | `nodes_json TEXT NOT NULL` |
| Default value | ✅ | `'[]'` — empty array is legal |
| Minimum arity (≥ 2) | ❌ | No `CHECK(json_array_length(nodes_json) >= 2)` |
| Per-element FK to `nodes.id` | ❌ | `nodes_json` is TEXT; SQLite does not enforce FKs inside JSON |
| Legality of IDs | ❌ | Any string array can be stored |

Compare with `justifications`:

```sql
CREATE TABLE IF NOT EXISTS justifications (
    ...
    node_id TEXT NOT NULL REFERENCES nodes(id),
    antecedents_json TEXT NOT NULL DEFAULT '[]',
    outlist_json TEXT NOT NULL DEFAULT '[]',
    ...
);
```

Here only the **owning** `node_id` has an FK. The `antecedents_json` / `outlist_json` arrays have **no** per-element FK — same pattern as `nogoods.nodes_json`.

`Storage.save` (visible) simply serializes `nogood.nodes` via `json.dumps(...)` when inserting — no validation:

```python
for nogood in network.nogoods:
    self.conn.execute(
        "INSERT INTO nogoods (id, nodes_json, discovered, resolution) VALUES (?, ?, ?, ?)",
        (nogood.id, json.dumps(nogood.nodes), nogood.discovered, nogood.resolution),
    )
```

**Conclusion for the SQLite backend: `node_ids` is unconstrained at the storage layer — arity and existence checks must live above it.**

---

## Layer 4 — PG (`reasons/pg.py`)

Schema for nogoods:

```sql
CREATE TABLE IF NOT EXISTS rms_nogoods (
    id TEXT NOT NULL,
    domain_id UUID NOT NULL,
    nodes JSONB NOT NULL DEFAULT '[]',
    discovered TEXT DEFAULT '',
    resolution TEXT DEFAULT '',
    PRIMARY KEY (id, domain_id)
);
```

| Constraint | Present? | Detail |
|---|---|---|
| NOT NULL | ✅ | `nodes JSONB NOT NULL` |
| Default | ✅ | `'[]'` |
| Arity check | ❌ | No `CHECK(jsonb_array_length(nodes) >= 2)` |
| Per-element FK | ❌ | JSONB has no relational FK capability |
| Domain scoping of list entries | ❌ | `nodes` entries are opaque JSONB; Postgres cannot enforce `domain_id` on them |

The composite `PRIMARY KEY (id, domain_id)` scopes the nogood record itself, **not** the node IDs inside `nodes`.

The only visible lower-layer reference validator is called from `PgApi.add_node`:

```python
if justifications:
    self._validate_refs(cur, justifications)
```

`_validate_refs` body is **not in the 500-line extract**, but the call site tells us:
- It runs **before** `_add_node_raw` inserts anything.
- It is applied to **SL/CP justifications** — i.e. `antecedents`/`outlist` lists.
- There is **no visible call** to `_validate_refs` from any nogood path.

One more relevant constraint pattern in PG that the SQLite backend does *not* have: **every** per-node query is composite:

```sql
SELECT ... FROM rms_nodes WHERE id = %s AND domain_id = %s
```

(`retract_node`, `assert_node`, `what_if_retract`, `what_if_assert`, `add_justification`, `add_node`). If reference validation exists for nogoods, it must replicate this `(id, domain_id)` scoping — otherwise a cross-domain reference could slip through.

`PgApi.add_nogood` / `propose_nogood` / `_validate_refs` are **not in the visible window**, so the PG-side nogood constraints are currently unverified.

---

## Summary — where `node_ids` constraints do and do not exist

| Layer | Constraint on `node_ids` |
|---|---|
| MCP wrapper (`nogood`, `propose_nogood`) | None at runtime; type hint + docstring only. Docstring arity stated only for `propose_nogood` ("at least 2"), not `nogood`. |
| API (`add_nogood`, `propose_nogood`) | Not visible — **must be confirmed**. `_get_node_tags` / `_filter_by_tags` shows explicit handling (`[]` → `{}`, `None` → all) for a different `node_ids` usage. |
| SQLite storage (`nogoods.nodes_json`) | No arity, no per-element FK, no CHECK; only `NOT NULL DEFAULT '[]'`. |
| PG storage (`rms_nogoods.nodes`) | No arity, no per-element FK, no CHECK; only `NOT NULL DEFAULT '[]'`. |
| PG (`_validate_refs`) | Applied to justification antecedents only (visible call site in `PgApi.add_node`); not seen for nogoods. |

**Net finding:** In the code we can actually see, **there is no lower-layer constraint on the `node_ids` list** — not in the SQLite schema, not in the PG schema, not in `_with_network` or `Storage.save`. The `except KeyError` / `except (KeyError, ValueError)` clauses in `mcp_server.py` project that the real validation lives in `api.add_nogood` / `api.propose_nogood` and/or `Network.add_nogood`, but those bodies are outside the 500-line windows and cannot be verified from the supplied extract.

**What's missing to finish the trace:**

1. `reasons/api.py` lines ~500–6702 — bodies of `add_nogood`, `propose_nogood`, and whether they call `_pg_dispatch`.
2. `reasons/network.py` — `Network.add_nogood` and propagation (where an arity/existence check most plausibly lives).
3. `reasons/pg.py` lines ~500–3738 — `_validate_refs`, `PgApi.add_nogood`, `PgApi.propose_nogood`, `_propagate`.
4. A working grep for `node_ids` (the tool returned 0 matches against files that clearly contain the symbol).

## Topics to Explore

- [file] `reasons/network.py` — Contains `Network.add_nogood` and the propagation loop; this is the most likely home for the arity ≥ 2 and cross-node existence checks that the MCP layer's `except KeyError/ValueError` is hedging against.
- [function] `reasons/api.py:add_nogood` — Body is outside the visible 500-line window; determines whether the SQLite and PG backends share validation or diverge, and whether `pg_conninfo` triggers `_pg_dispatch`.
- [function] `reasons/pg.py:_validate_refs` — The only visible lower-layer reference validator; its behavior (existence, domain scoping, arity) defines what PG actually enforces for SL/CP justifications and may be reusable for nogoods.
- [function] `reasons/pg.py:add_node` — Shown call site `self._validate_refs(cur, justifications)` before `_add_node_raw`; the canonical pattern any `add_nogood` PG implementation should mirror.
- [general] `node-ids-grep-strategy` — The `locate_node_ids_references` tool returned 0 hits despite obvious occurrences; audit its path/glob scope and re-run a raw `grep -rn node_ids` to get a trustworthy inventory.

## Beliefs

- `mcp-wrappers-delegate-nogood-as-node-ids-list` — Both `nogood` and `propose_nogood` in `reasons/mcp_server.py` forward the caller's `node_ids` list unchanged to `api.add_nogood` / `api.propose_nogood`, applying no arity or existence check in the wrapper.
- `storage-layer-does-not-constrain-nogood-arity` — Neither SQLite `nogoods.nodes_json` nor PG `rms_nogoods.nodes` has a `CHECK` or minimum-array-length constraint; both default to `'[]'` and only enforce `NOT NULL`.
- `nogood-node-existence-enforced-above-storage` — Because `mcp_server.nogood` catches `KeyError`, node-ID existence for nogoods must be validated in `api.add_nogood` or `Network.add_nogood`, not in either storage backend.
- `pg-add-node-validates-justification-refs` — `PgApi.add_node` calls `self._validate_refs(cur, justifications)` before inserting, so SL/CP antecedent and outlist node IDs are the only reference set PG visibly validates app-side.
- `locate-node-ids-references-search-is-unreliable` — The `node_ids` grep returned `total_count: 0` despite the identifier appearing in `reasons/mcp_server.py` and `reasons/api.py`, so any conclusion sourced from that tool is unsound.
