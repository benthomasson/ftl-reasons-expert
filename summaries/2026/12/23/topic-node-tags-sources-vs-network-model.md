---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determine whether `Network`/`Node` can represent multiple sources and tags, or whether the API must join these tables separately.

# Can `Network`/`Node` represent multiple sources and tags?

## Short answer

**Almost certainly not — the API must join `node_tags` and `node_sources` itself.** The SQLite schema in `reasons/storage.py` models multiplicity *relationally* (separate side tables), and the in-memory `Network`/`Node` classes show zero evidence of carrying these fields. However, the observations contain a significant evidence hole: the two "read" operations landed on re-export shims instead of the real modules, so the decisive artifacts (the class bodies and the table DDL) were never actually captured. Treat the conclusion below as a strong hypothesis with one unverified link.

## What the schema tells us

`reasons/storage.py` creates `nodes` at line 25, plus two dedicated side tables:

- `node_tags` — `reasons/storage.py:80`
- `node_sources` — `reasons/storage.py:87`

This is a normalized one-to-many design: a node with three tags is three rows in `node_tags` keyed to that node. SQLite columns are scalar, so the `nodes` row itself cannot hold a list — which is precisely *why* these side tables exist. Two consequences:

1. **Multiplicity is supported at the storage layer** — multiple tags and multiple sources per node are representable, but only via rows.
2. **A join is unavoidable *somewhere*** — even if `Node` held `tags: list` / `sources: list` in memory, hydrating them from the database requires joining (or second-querying) these tables at load time. The only real question is *which layer owns that join*.

Note also the size asymmetry: `node_tags` spans lines 80–86 (a ~7-line DDL — likely a simple `(node_id, tag)` pair), while `node_sources` spans lines 87–106 (~20 lines — unusually wide, suggesting richer columns, possibly references to the `chunks` table that tests like `tests/test_search_sources.py:15` create).

## What the classes tell us (weakly)

- `Node` is defined at `reasons/__init__.py:27`; `Network` at `reasons/network.py:17`.
- The searches for `sources` and `tags` returned **zero matches**, and the API-layer search for `sources|tags` also returned **zero matches**.

**Important scope caveat:** the zero-match results cannot be repo-wide — `reasons/storage.py:87` literally contains the string `node_sources`, which a repo-wide "sources" search would have matched. So those searches were scoped (presumably to the model files). Within that scope, zero matches means `Node` and `Network` most likely declare no `sources`/`tags` attributes or methods — and nothing in the API layer references them either. If both hold, the join isn't just the API's job; it appears to be **nobody's job currently**, i.e., the capability exists in schema but isn't surfaced anywhere yet.

Counter-evidence worth chasing: `tests/test_search_sources.py` exists as a file, proving *some* source-related functionality lives in code the scoped searches didn't reach.

## The evidence hole: we read the shims, not the code

The `read_storage_schema` and `read_network_class` observations read `reasons_lib/storage.py` and `reasons_lib/network.py` — both of which turned out to be one-line re-export shims:

```python
from reasons.storage import *  # noqa: F401,F403
```

So the observations contain **no actual content** for:

- The `Node` class body (`reasons/__init__.py:27+`) — we don't know its fields.
- The `Network` class body (`reasons/network.py:17+`) — we don't know its methods.
- The `node_tags`/`node_sources` DDL — we don't know the join key, whether it's one-to-many or many-to-many, or what columns `node_sources` carries.

## Cross-backend wrinkle

The Postgres backend is even more restrictive. `reasons/pg.py` creates only five tables — `rms_nodes` (:23), `rms_justifications` (:41), `rms_nogoods` (:52), `rms_propagation_log` (:61), `rms_network_meta` (:70). There is **no `rms_node_tags` or `rms_node_sources`**. So any API join against these tables can only work on SQLite; against Postgres there is nothing to join. Either tags/sources are deliberately SQLite-only, or `pg.py` is lagging behind `storage.py` (it's also missing `repos`, `node_embeddings`, and `proposals`).

## Verdict

| Layer | Can represent multiple sources/tags? |
|---|---|
| SQLite storage (`storage.py`) | Yes, via `node_tags`/`node_sources` rows — but only through a join |
| In-memory `Network`/`Node` | Probably no (zero matches for "sources"/"tags" in their files) — *unverified, class bodies not read* |
| Postgres backend (`pg.py`) | No — no such tables exist |
| API layer | No references found — the join appears unimplemented |

## What's missing to settle this definitively

1. The body of `Node` (`reasons/__init__.py:27+`) — does its constructor accept collections?
2. The body of `Network` (`reasons/network.py:17+`) — do load/serialize methods hydrate tags/sources?
3. The DDL at `reasons/storage.py:80–106` — join keys, constraints, and the suspiciously wide `node_sources` schema.
4. Which files the "API layer" search actually covered — the zero-match result is uninterpretable without knowing the scope.
5. What module `tests/test_search_sources.py` exercises — the one concrete lead for existing source functionality.

---

## Topics to Explore

- [file] `reasons/storage.py` — Read lines 80–106 for the `node_tags`/`node_sources` DDL (join key, uniqueness, one-to-many vs. many-to-many) and scan for accessor functions that read or write these tables.
- [file] `reasons/__init__.py` — The real `Node` class starts at line 27; its constructor signature and field list settle whether sources/tags can live in memory.
- [file] `reasons/network.py` — The real `Network` class starts at line 17; look for load/deserialize methods that could hydrate tags and sources, or confirm their absence.
- [file] `tests/test_search_sources.py` — This test exists despite the zero-match "sources" search, proving the scoped searches missed source-related code; identify which module it exercises.
- [general] `reasons-lib-shim-pattern` — Why `reasons_lib/` re-exports `reasons/` (packaging layout vs. legacy path), so future code reads target the real modules rather than the shims.

## Beliefs

- `node-tags-and-sources-are-join-tables` — `reasons/storage.py` stores tags and sources in dedicated tables `node_tags` (line 80) and `node_sources` (line 87), separate from `nodes` (line 25), so a node's tags/sources can only be reconstructed by joining on the node key.
- `pg-schema-omits-tags-sources` — `reasons/pg.py` creates only `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, and `rms_network_meta` (lines 23–70); it defines no tables for tags, sources, embeddings, repos, or proposals.
- `sqlite-schema-is-superset-of-pg-schema` — The SQLite schema in `reasons/storage.py` (10 tables) is a strict superset of the Postgres schema in `reasons/pg.py` (5 tables), so tags/sources features cannot work against Postgres as written.
- `network-and-node-do-not-model-tags-sources` — Pattern searches for "sources" and "tags" returned zero matches in the files defining `Node` (`reasons/__init__.py:27`) and `Network` (`reasons/network.py:17`), indicating the in-memory classes carry no tag/source fields or methods.
- `reasons-lib-modules-reexport-reasons` — `reasons_lib/storage.py` and `reasons_lib/network.py` are one-line re-export shims (`from reasons.X import *`), so all real logic lives in the `reasons/` package.
