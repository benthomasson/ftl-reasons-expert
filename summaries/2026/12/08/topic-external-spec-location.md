---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Locate the authoritative schema (MCP spec, beliefs.md registry, or mind export API) that this repo should be diffed against

## Locating the authoritative schema

### Short answer

**There is no committed formal schema** (no JSON Schema file, no `schema.py` — `find_schema_symbols` returns `count: 0`). The schema is *implicit*, and it lives in three different places depending on which axis you are diffing:

| Layer | Authoritative source | What it governs |
|---|---|---|
| **beliefs.md registry** (markdown interop) | `reasons/import_beliefs.py` parser + `reasons/metadata.py:SCHEMA_VERSION` | Claims, fields, sections, frontmatter |
| **network.json** (lossless JSON round-trip) | `reasons export` / `reasons/api.py:1966` `import_into_network` | Node/justification/nogood graph |
| **MCP spec** | `mcp_client.py:82` `t.inputSchema` (protocol field) | *Tool envelopes only*, not beliefs |
| **mind export API** | `reasons/mind_service.py:fetch_export` | HTTP transport for the *same* network.json |

If the goal is "diff this repo against one authoritative schema," the right target is the **beliefs.md registry** for the on-disk/markdown format, and the **network.json** payload (what mind export returns) for the lossless form. MCP is a wrapper concern and should not be diffed against the belief model.

### Where the schema actually lives

**1. beliefs.md registry — primary markdown format**

Implementation lives entirely in `reasons/import_beliefs.py`, and the top-of-file docstring (line 1) is the closest thing to a written spec:

- `strip_frontmatter` — YAML frontmatter keys are limited to `schema_version`, `project_name`, `created_at` (copied into `network.meta` at line 183 of `import_into_network`).
- `parse_repos` (`import_beliefs.py:49`) — `## Repos` section, `- name: path` lines.
- `parse_beliefs` (`import_beliefs.py:69`) — claim header regex `^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)` (line 88). Field lines recognized: `- Source:`, `- Source URL:`, `- Source hash:`, `- Date:`, `- Depends on:`, `- Unless:`, `- Source type:`, `- Stale reason:`, `- Superseded by:`, `- Accepted PR:`.
- `parse_nogoods` (`import_beliefs.py` ~line 151) — `### nogood-{id}: {label}` plus `- Discovered:`, `- Resolution:`, `- Affects:`.

**Serializer counterpart:** `reasons/export_markdown.py` — line 1: *"Export a reasons network as beliefs.md-compatible markdown."* Line 25 writes `schema_version` from `meta["schema_version"]`.

**Version authority:** `reasons/metadata.py:49` — `"schema_version": SCHEMA_VERSION`. This constant is what `export_markdown.py:25` and `export_card.py:68` both stamp into output. It is the canonical schema version.

**Conformance tests:** `tests/test_import_beliefs.py` (per `CLAUDE.md:44`) and `tests/test_export_markdown.py` pin the actual behavior.

**2. network.json — lossless JSON round-trip**

`reasons/api.py:1966` `import_into_network` accepts *either* beliefs.md or network.json (see lines 2006 and 2098). The JSON format is what `reasons export` produces (CLAUDE.md command list) and what `tests/test_import_json.py` exercises. The two exports must stay round-trip compatible, since the JSON importer path shares the same `import_into_network` entry point.

**3. MCP spec — tool envelope, not belief schema**

- `reasons/mcp_server.py` decorates `api.*` functions (search, show, explain, list_beliefs, add, retract, assert_belief, what_if, export) with `@mcp.tool()`. The tool contract therefore *derives from* `api.py` signatures — there is no separate belief schema in MCP.
- `reasons/mcp_client.py:82` reads `t.inputSchema`, but that is MCP's own protocol field: a JSON Schema for the tool's *arguments*, obtained by reflecting a remote server's tool list. It describes the RPC envelope, not the belief graph.
- The `export` MCP tool (`mcp_server.py:578`) serializes the network as beliefs.md format — confirming MCP is a transport, not a schema owner.

**4. Mind export API — HTTP transport for network.json**

- `reasons/mind_service.py:fetch_export(url, agent_id, api_key)` issues `GET /api/agents/{agent_id}/export` and returns the full **network JSON**.
- `push_belief` issues `POST /api/agents/{agent_id}/beliefs` with a minimal body `{node_id, text, sl, source}` — a single-belief ingest contract.

Crucially, the mind export returns the *same* JSON the local `reasons export` produces. It is not a distinct schema — it is a remote copy of the local network. So diffing local export vs. mind export is a valid round-trip test, but the schema being validated is network.json, not "mind API."

### Recommendation

- **For markdown/interop with the beliefs CLI (e.g. `~/git/physics-pi-meta/beliefs.md`):** diff against the schema encoded by `reasons/import_beliefs.py`. That parser is the executable schema — the regexes and field handlers are the contract.
- **For lossless round-trips and mind sync:** diff against `reasons export` (network.json), because that is exactly what `mind_service.fetch_export` returns.
- **Do not** diff belief data against the MCP spec. MCP's `inputSchema` (`mcp_client.py:82`) is a protocol-level tool argument schema, orthogonal to the belief model.

### What the observations are insufficient to confirm

- The actual value of `SCHEMA_VERSION` is not shown — check `reasons/metadata.py` directly.
- Whether a formal JSON Schema file (`*.schema.json`, or a pydantic/`typing` `TypedDict`) exists anywhere — `find_schema_symbols` returned `count: 0`, but that only searched for the symbol name `schema`, not for JSON Schema files.
- Whether `tests/test_import_json.py` asserts round-trip parity against `export_markdown.py` or only against the JSON serializer.
- No `docs/schema.md` was found in the search results; the only prose documentation of the schema is the `import_beliefs.py` module docstring and inline comments.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — The executable definition of the beliefs.md schema (regexes and field handlers in `parse_beliefs`, `parse_nogoods`, `strip_frontmatter`)
- [file] `reasons/mind_service.py` — Shows the mind export API endpoints (`fetch_export`, `push_belief`) that carry network JSON over HTTP
- [file] `tests/test_import_beliefs.py` — Conformance tests that pin the actual beliefs.md acceptance criteria
- [general] `json-markdown-round-trip-parity` — Verify that `reasons export` (JSON) and `reasons export-markdown` describe the same network so schema drift between the two is caught
- [file] `reasons/mcp_client.py` — Confirm that `inputSchema` at line 82 describes only tool arguments, not belief data

## Beliefs

- `beliefs-md-schema-is-defined-by-import-beliefs-parser` — The beliefs.md registry schema is codified only by the regex/field handlers in `reasons/import_beliefs.py` (`parse_beliefs` line 69, `parse_nogoods`, `strip_frontmatter`); no formal JSON Schema or `schema.py` exists (`find_schema_symbols` count 0).
- `schema-version-constant-lives-in-metadata` — `reasons/metadata.py:49` exposes `SCHEMA_VERSION`, which both `reasons/export_markdown.py:25` and `reasons/export_card.py:68` serialize into the `schema_version` frontmatter field.
- `import-beliefs-frontmatter-keys-are-fixed` — `reasons/import_beliefs.py:183` copies only `schema_version`, `project_name`, and `created_at` from frontmatter into `network.meta`, so any other frontmatter key is silently dropped on import.
- `mind-service-export-is-transport-for-network-json` — `reasons/mind_service.py:fetch_export` GETs `/api/agents/{agent_id}/export` and returns the same JSON payload that `reasons export` produces locally, so the mind API is a transport for the local JSON schema rather than an independent schema.
- `mcp-input-schema-covers-tool-envelope-only` — `reasons/mcp_client.py:82` consumes MCP's `t.inputSchema` for tool-call argument validation; belief data flows through `mcp_server.py` tool bodies (e.g. the `export` tool at line 578 emits beliefs.md), so the MCP spec does not define the belief schema.
