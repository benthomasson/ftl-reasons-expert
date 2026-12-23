---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: How key prefixes (`repo:`, `schema_version`, `project_name`, etc.) partition the single kv table and how collisions are avoided.

# How key prefixes partition the kv table — and where collisions can't happen

## First, untangle the premise

The question groups `repo:`, `schema_version`, and `project_name` together as "key prefixes," but they actually play three different roles in this codebase:

1. **`schema_version`, `project_name`, `created_at`, `updated_at`** — bare keys (no prefix) forming a *closed, fixed namespace*. The canonical definition is `reasons/metadata.py:build_meta` (keys at lines 49–50); the in-memory home is `Network.meta` (`reasons/network.py:25`).
2. **`repo:` as a kv key prefix** — exists *only in the PostgreSQL backend*, where it namespaces repo registrations inside the kv table (`reasons/pg.py:1050`).
3. **`repo:` as a provenance scheme** — source strings like `source="repo:file.py"` (`tests/test_storage.py:107`, CLI help "Provenance (repo:path)" at `reasons/cli.py:3419`). These are *values* stored in `nodes.source` / `node_sources.source_ref` and have nothing to do with the kv table. Most of the `repo:` grep hits are this kind — a red herring for this question.

## The two kv tables

There is one kv table per backend, same shape:

```sql
-- reasons/storage.py:73
CREATE TABLE IF NOT EXISTS network_meta (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
```

PostgreSQL has `rms_network_meta` (`reasons/pg.py:70`). Its full DDL isn't in the observations, but `pg.py:1067` — `"WHERE domain_id = %s AND key LIKE 'repo:%%'"` — tells us it carries a `domain_id` column: one PG database serves multiple networks, so the *real* key space is `(domain_id, key)`. The SQLite analog of that outer partition is simply one file per network (`db_path`).

## SQLite: partitioning by table, not by prefix

In the SQLite backend, `network_meta` just mirrors `Network.meta` — the four metadata keys plus anything else in that dict. **Repos never enter it.** They get a dedicated table (`storage.py:60`):

```sql
CREATE TABLE IF NOT EXISTS repos (
    name TEXT PRIMARY KEY,
    path TEXT NOT NULL
);
```

So in SQLite there is no prefix partitioning at all; the namespaces are separated *structurally*, by table. No `repo:` key ever appears in `network_meta` — confirmed by the grep, which finds zero `repo:` hits in `storage.py`.

## PostgreSQL: partitioning by key prefix

pg.py's `CREATE TABLE` grep surfaces exactly five tables — `rms_nodes` (line 23), `rms_justifications` (41), `rms_nogoods` (52), `rms_propagation_log` (61), `rms_network_meta` (70). **There is no `rms_repos`.** Instead, repos are folded into the kv table:

- `pg.py:1050`: `key = f"repo:{name}"` — repo name → key, path → value.
- `pg.py:1067`: repos are enumerated by prefix scan (`LIKE 'repo:%%'`; the doubled `%` is psycopg escaping so SQL sees the wildcard `repo:%`).

So within one domain's partition of `rms_network_meta` there are two logical namespaces: bare metadata keys (written at init in `pg.py:128`–`153`, where `project_name` defaults to `domain_id` at line 149 — the parallel of SQLite's `db_path.stem` default at `storage.py:227`) and `repo:`-prefixed keys. Metadata is fetched by exact key; repos by prefix scan. **The prefix is the partition.**

## Collision avoidance, mechanism by mechanism

1. **PRIMARY KEY on `key`** (`storage.py:73–76`). Duplicate keys are structurally impossible. The code still picks explicit conflict semantics: `INSERT OR IGNORE` when initializing a fresh DB (the `if self._is_new:` block around `storage.py:225–237`, anchored by lines 227/229/230), and `INSERT OR REPLACE` in `save()` (`storage.py:~362–368`).

2. **Namespace disjointness by construction.** The metadata keys are a fixed set of colon-free identifiers (`storage.py:229–232`, `pg.py:151–152`, `metadata.py:49–52`); repo keys *always* begin `repo:` (`pg.py:1050`). Consequence: a repo literally named `schema_version` becomes key `repo:schema_version` — no collision with the metadata key, and no match against the `LIKE 'repo:%'` scan.

3. **Table separation (SQLite).** The `repos` table and `network_meta` never share a namespace, so there's nothing to collide.

4. **Identity triple on import.** `(schema_version, project_name, created_at)` is special-cased in `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, and `reasons/pg.py:2252`/`2400` — these three keys are treated as the network's identity and handled outside bulk metadata merges. The loop bodies aren't in the observations, so which side wins on import is unverified.

## Behavioral consequences worth knowing

**`save()` is clear-and-rewrite** (its own comment: "simple strategy for small networks"). It `DELETE`s every `network_meta` row in the transaction's preamble, then rebuilds from `Network.meta` (`storage.py:357–368`): `setdefault` guarantees `schema_version`, `project_name` (from `db_path.stem`), and `created_at`; `updated_at` is always overwritten; values are stringified (`str(val)`). Two implications:

- A fresh `Network()` saved over an existing DB **resets** `project_name` to the file stem and `created_at` to now — identity survives only by round-tripping `load()` → `Network.meta` → `save()`.
- There's an asymmetry: init uses `self._project_name or self.db_path.stem` (`storage.py:227`) but the save-time `setdefault` uses only `self.db_path.stem` (`storage.py:361`). The constructor's `project_name` argument participates only when the DB file is first created.

**The prefix partition constrains PG's write strategy.** SQLite can safely `DELETE` all of `network_meta` because nothing else lives there. PG *cannot* do the same without wiping `repo:` rows — which is likely why the special-cased key loops exist at `pg.py:2252`/`2400`. That's the hidden cost of funneling multiple namespaces into one kv table.

**The partition is conventional, not enforced.** Nothing schema-level stops a future `repo:`-prefixed key in `Network.meta` from being misclassified as a repo by the `LIKE` scan. The PK prevents duplicates; it does not prevent misclassification.

## What the observations can't tell us

- `reasons/pg.py` around lines 1050/1067: function names, the upsert verb for `repo:` keys, whether single-repo lookups use `=` or `LIKE` (matters if repo names can contain `%`/`_`), and the delete-repo path.
- `rms_network_meta`'s full DDL — whether the PK is composite `(domain_id, key)` is inferred only from the `WHERE` clause.
- `reasons/storage.py:load()`'s metadata half — the read truncates at line 400 of 516, mid-`SELECT`; how `network_meta` rows return to `Network.meta` is presumably the mirror of `save()` but unseen.
- Whether `rms_network_meta` hosts other prefixed families — pg.py has no `node_tags`/`node_sources`/`proposals` tables per the grep, so where those live in PG (JSON columns on `rms_nodes`? more kv prefixes?) is unknown.

---

## Topics to Explore

- [file] `reasons/pg.py` — The full PG backend story: `rms_network_meta`'s DDL (line 70), the `repo:` write/read/delete paths around lines 1050–1067, and where tags/sources/proposals live given the absence of dedicated tables.
- [function] `reasons/storage.py:load` — The observations truncate at line 400; confirm how `network_meta` rows round-trip into `Network.meta` and whether unknown keys survive a save/load cycle.
- [function] `reasons/metadata.py:build_meta` — Defines the canonical metadata key set and `SCHEMA_VERSION` constant — the contract both backends write into their kv tables.
- [general] `import-identity-precedence` — The `(schema_version, project_name, created_at)` loops at `import_beliefs.py:183`, `api.py:2199`, and `pg.py:2252`/`2400`: which side wins when importing over an existing network, and how PG avoids clobbering `repo:` rows.
- [function] `reasons/api.py:add_source` — The *other* `repo:` convention: provenance strings in `node_sources.source_ref`, deliberately kept separate from kv keys.

## Beliefs

- `pg-network-meta-contains-repo-keys` — The PostgreSQL backend persists repos as `repo:{name}` rows in the `rms_network_meta` kv table (`pg.py:1050`) because pg.py's CREATE TABLE statements define no dedicated repos table.
- `sqlite-repos-table-prevents-kv-collisions` — In the SQLite backend, repos live in a dedicated `repos` table (`storage.py:60`), so `network_meta` only ever holds `Network.meta`'s colon-free metadata keys and never `repo:`-prefixed entries.
- `network-meta-has-key-primary-key` — Both kv tables declare `key TEXT PRIMARY KEY` (`storage.py:73`), making duplicate keys structurally impossible; conflict winners are chosen by verb — `INSERT OR IGNORE` at init, `INSERT OR REPLACE` in `save()`.
- `metadata-keys-disjoint-from-repo-prefix` — The fixed metadata keys (`schema_version`, `project_name`, `created_at`, `updated_at`) contain no colon, so a repo literally named `schema_version` produces the key `repo:schema_version` and still cannot collide with the metadata key or match the `LIKE 'repo:%'` scan.
- `repo-prefix-has-two-meanings` — `repo:` is both a kv key namespace (`pg.py:1050`) and a provenance scheme in source strings like `repo:file.py` stored in `nodes.source` (`test_storage.py:107`); only the former touches the kv table.
