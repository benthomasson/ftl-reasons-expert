---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The external spec is not vendored here; fetch and compare the real required schema before making compatibility changes.

# The External Spec Is Not Vendored Here

## What the statement means

The instruction is a guardrail: **before touching anything that could break wire-level compatibility, go find the authoritative schema externally — it is not checked into this repo.** Nothing in the observations shows a vendored spec artifact (no `spec/`, no `*.schema.json`, no `openapi.yaml`, no URL constant pointing at a canonical document). So any "compatibility change" made from the code alone would be guessing at the contract.

Concretely, this repo has several surfaces that look like they encode an external contract, but none of them *are* the contract:

- **`SCHEMA_VERSION`** — referenced in `reasons/metadata.py:49`, `reasons/storage.py:195,326`, `reasons/pg.py:151`. The literal value isn't in the observations (only the reference sites), so even the local version number is unverifiable from here.
- **Import validation** — `reasons/import_beliefs.py:183`, `reasons/pg.py:2250,2398`, `reasons/api.py:2199` all enforce that imported metadata contains `("schema_version", "project_name", "created_at")`. That key set is a compatibility assumption about whatever produces the export.
- **Export shape** — `reasons/export_card.py:68` and `reasons/export_markdown.py:25` write `schema_version: "..."` headers. Those headers are what downstream consumers read.
- **MCP tool schema** — `reasons/mcp_client.py:82` forwards `t.inputSchema` as `"input_schema"`, and `reasons/ask.py:357-358` reads `schema.get("properties", {})`. The MCP tool schema is owned by the MCP server/spec, not this repo.
- **Postgres column checks** — `reasons/pg.py:135,142` query `information_schema.columns` to confirm columns exist. That's a *compare*, but against the live DB, not against a fetched spec.
- **Backwards-compat shims** — all 33 files under `reasons_lib/` (e.g. `reasons_lib/__init__.py:1`, `reasons_lib/api.py:1`) re-export from `reasons/`. `pyproject.toml` packages both names, so renaming or changing behavior in `reasons/` leaks through the shims.

## Why the observations are insufficient to make compatibility changes

The `grep_fetch_compare_mentions` result is a red herring for this task: 166 matches, essentially all of them `fetchone()`/`fetchall()` against SQLite/Postgres cursors inside `reasons/pg.py`. The only outbound network fetch found is:

```python
reasons/mind_service.py:32  def fetch_export(url: str, agent_id: str, api_key: str) -> str:
```

…which fetches a *mind export payload*, not a schema document. There is no code path here that fetches the required schema.

Also missing from the observations:

1. **The identity and URL of the external spec.** Is the "required schema" the MCP tool schema, the `beliefs.md` registry format (from `physics-pi-meta` per README), the JSON export format, or the Postgres backend's column layout? The observation set doesn't say.
2. **The actual value of `SCHEMA_VERSION`** — `reasons/metadata.py` is quoted only in fragments (`:37`, `:42`, `:49`), not in full. You'd need to read the constant's definition.
3. **Any vendored spec file** — `CLAUDE.md` and `README.md` describe behavior but do not contain a normative schema. `.forge/report.json` and `.forge/proposed-entries.json` are diary-pipeline artifacts (`propose-beliefs` / `accept-beliefs`), not a spec.
4. **A diff harness** — nothing here compares local output against a fetched spec; the `information_schema` queries in `pg.py:135,142` are the closest analogue.

## What to do before changing compatibility

1. Read `reasons/metadata.py` in full to get the literal `SCHEMA_VERSION` and any docstring constraints (`:37` mentions the returned dict keys).
2. Identify the owner of the external spec (MCP? beliefs.md? fetch-export API?) and fetch the canonical document.
3. Diff that document against the local emission sites — `export_card.py:68`, `export_markdown.py:25`, `api.py:2199`, `pg.py:2250,2398`, `import_beliefs.py:183` — and against the consumption sites — `ask.py:357-358`, `mcp_client.py:82`.
4. Only then decide whether to bump `SCHEMA_VERSION`, extend import validation, or alter `reasons_lib` shims. Note that `pyproject.toml` pins version `0.58.0` and ships both package names, so any breaking change has two import paths to consider.

## Topics to Explore

- [file] `reasons/metadata.py` — Defines `SCHEMA_VERSION` and the canonical metadata dict shape consumed by storage, pg, and import paths
- [function] `reasons/pg.py:_init_schema` — Where `information_schema.columns` is queried (lines 135, 142) and schema assumptions are enforced against the live DB
- [file] `reasons/import_beliefs.py` — Line 183 defines the required metadata keys for the beliefs.md import contract
- [file] `reasons/ask.py` — Lines 357-358 parse MCP `input_schema`, the closest thing to an externally-owned contract in this code
- [general] `external-spec-location` — Locate the authoritative schema (MCP spec, beliefs.md registry, or mind export API) that this repo should be diffed against

## Beliefs

- `metadata-py-is-schema-version-authority` — `SCHEMA_VERSION` is defined in `reasons/metadata.py` and imported/reused at `reasons/storage.py:195,326` and `reasons/pg.py:151`, making `metadata.py` the single local source of the schema version.
- `reasons-lib-is-a-thin-re-export-shim` — All 33 modules under `reasons_lib/` document themselves as backwards-compatibility shims that re-export from `reasons/`.
- `import-requires-three-metadata-keys` — `import_beliefs.py:183`, `api.py:2199`, and `pg.py:2250,2398` all enforce the presence of `schema_version`, `project_name`, and `created_at` in imported metadata.
- `exports-emit-schema-version-header` — `export_card.py:68` and `export_markdown.py:25` both emit a `schema_version: "<value>"` line derived from the metadata dict.
- `mcp-input-schema-is-passed-through` — `reasons/mcp_client.py:82` copies MCP `inputSchema` into `"input_schema"`, and `reasons/ask.py:357-358` reads its `properties` map without re-validating it locally.
- `no-schema-fetch-code-exists` — The only outbound fetch in the observations is `reasons/mind_service.py:32 fetch_export(...)`, which retrieves an export payload, not a schema document.
