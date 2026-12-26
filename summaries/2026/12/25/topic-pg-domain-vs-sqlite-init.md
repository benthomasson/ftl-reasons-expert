---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The semantic difference between "domain" in PostgreSQL mode and a SQLite database file, including how `project_name` maps to each.

# "Domain" in PostgreSQL mode vs. a SQLite file

## The one-sentence version

Both backends have to answer the same question for every row — *which belief network does this belong to?* — but they answer it at different layers: **SQLite answers it physically (the file *is* the network), PostgreSQL answers it logically (`domain_id` is a partition key stamped on every row inside a shared database)**. A SQLite file therefore corresponds to a PG `(conninfo, domain_id)` pair, not to a PG database.

## What "domain" means in PostgreSQL mode

`reasons/pg.py`'s module docstring states the intent outright: *"Enables concurrent writers and multi-tenant deployment."* The mechanism:

- **Every table carries `domain_id UUID NOT NULL`** — `rms_nodes` (pg.py:25), `rms_justifications` (pg.py:44), `rms_nogoods` (pg.py:54), `rms_propagation_log` (pg.py:63), and `rms_network_meta`.
- **Uniqueness is scoped to the domain**, not the database: `PRIMARY KEY (id, domain_id)` for nodes (pg.py:38) and nogoods (pg.py:58), `PRIMARY KEY (key, domain_id)` for meta (pg.py:74). Two tenants can both have a node called `P1`.
- **Referential integrity can't leak across domains**: the composite foreign key `FOREIGN KEY (node_id, domain_id) REFERENCES rms_nodes(id, domain_id)` (pg.py:49).
- **Every query is domain-filtered**, because `PgApi` binds one domain at construction (`__init__(self, conninfo, domain_id)`, pg.py:104; `self.domain_id = str(domain_id)`, pg.py:112) and threads it through every statement (e.g., pg.py:208, 232, 275).

So in PG mode the address of a network is **two-level**: `conninfo` picks the store, `domain_id` picks the network inside it. From Python's perspective `domain_id` is an opaque string — it's `str()`-ified at pg.py:112.

## What plays that role in SQLite mode

Nothing in `reasons/storage.py`'s schema. There is no tenant column anywhere:

- `nodes` has `id TEXT PRIMARY KEY` — unique across the whole file.
- `network_meta` is keyed by `key TEXT PRIMARY KEY` alone — no domain dimension.
- No composite keys, no domain-filtered queries.

The isolation boundary **is the file**. `Storage.__init__(db_path, project_name)` (storage.py:149) opens one file, and that file holds exactly one network. The address is **one-level**: just `db_path`.

## The correspondence

| Concept | SQLite (`storage.py`) | PostgreSQL (`pg.py`) |
|---|---|---|
| Where data lives | `db_path` (a file) | `conninfo` (a database) |
| Which network | implicit — the file itself | explicit — `domain_id` UUID |
| Isolation mechanism | filesystem boundary | `WHERE domain_id = %s` + composite keys |
| Node ID uniqueness | per file | per domain |
| Meta table | `network_meta(key)` | `rms_network_meta(key, domain_id)` |
| `project_name` default | `db_path.stem` (storage.py:227) | `str(domain_id)` (pg.py:149) |
| Schema creation vs. network init | one shot, per file | `init_db` does global DDL *plus* per-domain meta seeding |

## How `project_name` maps to each

`project_name` is **display metadata, never an address**, in both backends. It's stored under the literal key `"project_name"` in the meta table (storage.py:230; pg.py:152, 157-160), as part of the fixed meta set built by `metadata.py:build_meta` (metadata.py:25, 50): `schema_version`, `project_name`, `created_at`, `updated_at`.

The **defaults** are the interesting part, because each backend falls back to its own identity token:

- **SQLite**: `project_name = self._project_name or self.db_path.stem` (storage.py:227) — e.g., `reasons.db` → `"reasons"`. Documented in api.py:199: *"defaults to DB filename stem"*. There's also a load-side fallback for legacy files: `meta.setdefault("project_name", self.db_path.stem)` (storage.py:361).
- **PG**: `pname = project_name or self.domain_id` (pg.py:149) — the **raw UUID string**.

Everything else only *consumes* it: exporters (`export_card.py:47, 52` — with a further `"eem"` fallback; `export_markdown.py:18, 26`), CLI plumbing (`cli.py:22`, `api.py:192, 211`), and import paths that preserve the fixed meta key set across round trips (`pg.py:2252, 2400`; `api.py:2199`; `import_beliefs.py:183`).

**Seeding semantics differ in mechanism but agree in outcome.** PG's `init_db` runs the meta insert on *every* call with `ON CONFLICT (key, domain_id) DO NOTHING` (pg.py:159) — so re-initializing an existing domain is safe and preserves `created_at`/`project_name`. SQLite gates seeding on `self._is_new` (storage.py:151). Both are "first writer wins." One quirk: `init_db` returns `"created": True` unconditionally (pg.py:163) — the flag reflects schema creation, not whether the domain was actually new.

## Gotchas that fall out of this

- **PG domains default to inhuman names.** If nobody passes `project_name`, exports carry a UUID as the title — and `export_card.py:107` does `project_name.replace("-", " ").title()`, which turns a hyphenated UUID into something like `"550E8400 E29B 41D4..."`. In PG mode, always name your domains.
- **Renaming never moves data.** Changing `project_name` (or renaming a SQLite file after creation — the stem is only a *default*) doesn't change addressing in either backend.
- **Duplication semantics differ.** Copying a network in SQLite is `cp file.db file2.db`; in PG you'd need a row-copy keyed on `domain_id`, and no such function appears in the observations.

## What the observations don't establish

- **No call site for `PgApi` appears.** We can't tell where `domain_id` comes from — deployment config, a CLI flag, or (conceivably) a UUID derived from a project name. All 257 `domain` matches are essentially inside `pg.py` itself.
- We only read pg.py's first 300 lines; the `project_name` references at pg.py:1434, 2252, 2400 are in unread contexts (meta construction, import/export).
- The `domain_in_docs` search returned **zero matches** — CLAUDE.md never mentions domains, so this entire semantic model is reconstructed from the schema and code, not from documentation.

## Topics to Explore

- [general] `pg-domain-id-provenance` — Find the call sites that construct `PgApi(conninfo, domain_id)` (none appear in these observations) to learn whether domain_id comes from config, CLI, or is derived from a project name — this determines whether PG networks are human-addressable at all.
- [file] `reasons/storage.py` — Lines 250-516 hold save()/load() and the round trip; note the load-side fallback `meta.setdefault("project_name", self.db_path.stem)` at line 361, which re-derives identity from the filename for pre-existing DBs.
- [function] `reasons/pg.py:init_db` — Compare its two-level initialization (global DDL + per-domain seeding with `ON CONFLICT DO NOTHING`) against Storage's `_is_new`-gated seeding, and against whatever api.py's SQLite init returns for `created` on an existing file.
- [diff] `reasons/storage.py SCHEMA vs reasons/pg.py SCHEMA` — SQLite has `repos`, `node_tags`, `node_sources`, `node_embeddings`, and `proposals` tables that the PG schema lacks; PG keeps access_tags inside the `metadata` JSONB column while SQLite extracts them into `node_tags`. Check which features silently degrade in PG mode.
- [general] `import-export-meta-preservation` — Trace the fixed meta key set (`schema_version`, `project_name`, `created_at`) through pg.py:2252/2400, api.py:2199, and import_beliefs.py:183 to determine when an imported `project_name` overwrites the stored one.

## Beliefs

- `pg-domain-scopes-all-rows` — Every table in pg.py's SCHEMA carries `domain_id UUID NOT NULL`, and the composite keys (pg.py:38, 58, 74; FK at :49) make node, nogood, and meta IDs unique per domain rather than per database.
- `sqlite-file-is-a-network` — storage.py's schema has no tenant column (`nodes.id TEXT PRIMARY KEY`; `network_meta` keyed by `key` alone), so one file holds exactly one network, with the filesystem as the isolation boundary.
- `sqlite-file-maps-to-pg-domain` — A SQLite database file and a PG `(conninfo, domain_id)` pair play the same semantic role — each identifies exactly one belief network — while a whole PG database hosts many.
- `project_name-defaults-to-identity-token` — pg.py:149 defaults `project_name` to `str(self.domain_id)` (a UUID) while storage.py:227 defaults it to `self.db_path.stem`, so each backend's display-name fallback is its own addressing token.
- `pg-init-seeds-meta-idempotently` — pg.py's `init_db` upserts meta with `ON CONFLICT (key, domain_id) DO NOTHING` (pg.py:159) so re-initializing an existing domain preserves `created_at`/`project_name` and returns `"created": True` unconditionally (pg.py:163), whereas Storage seeds meta only when the file is new (storage.py:151).
