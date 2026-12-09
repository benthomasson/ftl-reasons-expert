---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# File: reasons/import_beliefs.py

# Explanation of `reasons/import_beliefs.py`

## Purpose

This module is the markdown-to-network adapter for the RMS. It imports the human/CLI-generated `beliefs.md` and `nogoods.md` formats into a live `Network` object.

Its responsibilities are:

- Parse YAML-like frontmatter from `beliefs.md`.
- Parse the `## Repos` section into `network.repos`.
- Parse claim headers and metadata into dictionaries.
- Convert claims into `Node`s via `Network.add_node`.
- Build `SL` justifications for `depends_on` and `unless` relationships.
- Retract claims marked `STALE` or `OUT`.
- Parse nogoods and append valid ones to `network.nogoods`.
- Return a count summary for API/CLI callers.

It deliberately does not own network semantics; it just maps the markdown format onto the `Network` API.

---

## Key Components

### `strip_frontmatter(text) -> (body, frontmatter)`

A minimal frontmatter parser.

- Requires the text to start with `---`.
- Finds the next line whose stripped value is `---`.
- Parses simple `key: value` lines.
- Strips surrounding single/double quotes from values.
- If no closing delimiter exists, returns the original text and `{}`.
- Does not support nested YAML, lists, comments, anchors, etc.

Used only for `beliefs_text`; `nogoods_text` is not frontmatter-stripped.

### `parse_repos(text) -> dict[str, str]`

Scans for a `## Repos` section and parses lines beginning with `- `.

Each repo line is split on the first `:`:

```text
- repo-name: /path/to/repo
```

Returns `{repo_name: path}`. Stops when the next `## ` heading appears.

### `parse_beliefs(text) -> list[dict]`

A line-oriented state machine over the beliefs markdown.

Recognized claim header:

```text
### claim-id [IN|OUT|STALE] TYPE
```

Each parsed claim starts with these fields:

```python
{
    "id", "status", "type", "text",
    "source", "source_url", "source_type", "source_hash",
    "date", "depends_on", "unless",
    "stale_reason", "superseded_by", "accepted_pr"
}
```

Metadata lines parsed include:

- `- Source: ...`
- `- Source URL: ...`
- `- Source hash: ...`
- `- Date: ...`
- `- Depends on: ...`
- `- Unless: ...`
- `- Source type: ...`
- `- Stale reason: ...` case-insensitive
- `- Superseded by: ...` case-insensitive
- `- Accepted PR: ...`

`depends_on` and `unless` are comma-split into lists. Unknown `- ` metadata lines are skipped. The first non-empty non-bullet non-header line after a claim header becomes the claim text; subsequent plain body lines are not accumulated.

Only `IN`, `OUT`, and `STALE` statuses are recognized by the header regex.

### `parse_nogoods(text) -> list[dict]`

Parses nogood headers of the form:

```text
### nogood-id: label
```

Each parsed nogood contains:

```python
{
    "id", "label", "discovered", "resolution", "affects"
}
```

`affects` is comma-split into a list. Only `- Discovered: ...`, `- Resolution: ...`, and `- Affects: ...` metadata lines are parsed.

### `import_into_network(network, beliefs_text, nogoods_text=None) -> dict`

The main entry point.

Steps:

1. Strip frontmatter from `beliefs_text`.
2. Copy selected frontmatter keys into `network.meta`:
   - `schema_version`
   - `project_name`
   - `created_at`
3. Parse and merge `## Repos` entries into `network.repos`.
4. Parse claims.
5. Sort claims so dependencies are imported before dependents when possible.
6. Add each claim as a node unless its ID already exists.
7. Build an `SL` justification when local dependencies exist.
8. Add metadata such as `beliefs_type`, `source_type`, `stale_reason`, etc.
9. Retract `STALE` and `OUT` claims after adding them.
10. Parse nogoods and append valid ones.
11. Return summary counts:

```python
{
    "claims_imported": imported,
    "claims_skipped": skipped,
    "claims_retracted": retracted,
    "nogoods_imported": nogoods_imported,
}
```

---

## Patterns

### Adapter / Importer

This module is an adapter between a markdown storage format and the RMS `Network` object. It does not define belief logic itself; it maps format-specific data into domain objects (`Node`, `Justification`, `Nogood`).

### Parser / Importer separation

Parsing functions (`parse_beliefs`, `parse_nogoods`, `parse_repos`) are pure-ish text transformers. Import logic (`import_into_network`) coordinates network mutation. This makes parsing individually testable.

### Lenient state-machine parsing

The parsers do not use a full markdown or YAML parser. They scan line by line and ignore unknown lines. This reduces dependencies but also means malformed input is often ignored rather than reported.

### Idempotent import behavior

Before adding a claim:

```python
if claim["id"] in network.nodes:
    skipped += 1
    continue
```

Before adding a nogood:

```python
if ng["id"] in existing_nogood_ids:
    continue
```

This makes repeated imports mostly no-op for already-known IDs.

### Best-effort topological sort

Claims are ordered by local `depends_on` relationships. Dependencies present in the same import file are added first when possible. Missing dependencies are ignored for ordering. Cyclic dependencies are appended anyway after the sort stalls.

### Direct list mutation for nogoods

Nogoods are appended directly to `network.nogoods` rather than going through a `network.add_nogood()` method. The importer therefore assumes `network.nogoods` is a mutable list of objects with an `.id` attribute.

---

## Dependencies

### Imports used by this file

- `re` — header and metadata regex parsing.
- `.` package exports:
  - `Justification` — used to build `SL` justifications.
  - `Nogood` — used to create imported nogoods.
  - `Node` — imported but not directly used in this file.
- `.network.Network` — type/contract reference for the target network.
- `pathlib.Path` — imported but not used in this file.

### Implied `Network` contract

`import_into_network` assumes `Network` exposes:

- `network.meta` — mutable mapping for frontmatter metadata.
- `network.repos` — mutable mapping for repo name/path entries.
- `network.nodes` — mapping or set-like object where `claim_id in network.nodes` works.
- `network.nogoods` — mutable list of nogood objects with `.id`.
- `network.add_node(...)` — accepts:
  - `id`
  - `text`
  - `justifications`
  - `source`
  - `source_url`
  - `source_hash`
  - `date`
  - `metadata`
- `network.retract(id)` — retracts a node.

### Imported by

Notable callers:

- `reasons/import_agent.py` — likely imports agent-generated beliefs.
- `reasons/api.py` — exposes import behavior through the API.
- `reasons/pg.py` — likely supports PostgreSQL-backed import dispatch.
- `reasons_lib/import_beliefs.py` — duplicate package implementation.
- Tests:
  - `tests/test_import_beliefs.py`
  - `tests/test_metadata.py`
  - `tests/test_metadata_extended.py`
  - `tests/test_nogood_id.py`
  - `tests/test_roundtrip.py`
  - `tests/test_source_type.py`

---

## Flow

At a high level:

```text
beliefs.md
  -> strip_frontmatter
  -> parse_repos
  -> parse_beliefs
  -> topological order claims
  -> for each claim:
       skip if existing
       build optional SL justification
       collect metadata
       network.add_node(...)
       retract if STALE/OUT
  -> parse_nogoods
  -> keep nogoods with >= 2 valid affected nodes
  -> return counts
```

More concretely:

1. `strip_frontmatter()` removes frontmatter and returns a simple key/value dict.
2. Selected frontmatter keys are written into `network.meta`.
3. `parse_repos()` extracts repo entries and updates `network.repos`.
4. `parse_beliefs()` returns claim dictionaries.
5. `claim_by_id` is built for local dependency resolution.
6. The iterative topological sort repeatedly emits claims whose in-file dependencies are already emitted. External/missing dependencies do not block emission.
7. If no progress is made, remaining claims are appended anyway, usually because of cycles.
8. Each ordered claim is imported:
   - Existing IDs are skipped.
   - `deps_in_network` is computed only from dependencies present in the same parsed claim set.
   - `unless_in_network` is computed similarly.
   - If either list is non-empty, one `SL` justification is created.
   - Metadata is assembled from claim fields.
   - `network.add_node(...)` is called.
   - `STALE` and `OUT` claims are immediately retracted.
9. If `nogoods_text` is provided:
   - Existing nogood IDs are collected.
   - Nogoods are parsed.
   - Duplicate IDs are skipped.
   - `affects` entries are filtered to nodes currently present in `network.nodes`.
   - Only nogoods with at least two valid affected nodes are appended.
10. Summary counts are returned.

---

## Invariants

- Claim headers must match:

  ```text
  ### <id> [IN|OUT|STALE] <type>
  ```

  Other statuses are ignored by `parse_beliefs`.

- `depends_on` and `unless` lists used in justifications are filtered to IDs present in the same parsed beliefs file:

  ```python
  deps_in_network = [d for d in claim["depends_on"] if d in claim_by_id]
  ```

  Therefore, dependencies on nodes that already exist in `network.nodes` but are not in the current markdown file are not represented in the generated justification.

- If a claim has no local dependencies and no local `unless` entries, it is added with `justifications=None`. In the broader RMS convention, this is how premises are created.

- Missing dependencies do not block import. They are simply omitted from the justification.

- Cyclic dependencies are not rejected. The topological sort stops making progress, appends the remaining claims in input order, and continues.

- Existing node IDs are skipped entirely. A skipped claim is not added again and is not retracted, even if the file marks it `STALE` or `OUT`.

- `STALE` and `OUT` claims are added first, then retracted.

- Nogoods are imported only if:

  - Their ID is not already present in `network.nogoods`.
  - At least two entries in `affects` correspond to existing nodes in `network.nodes`.

- Nogood `affects` entries that reference missing nodes are silently dropped before the nogood is created.

- Frontmatter keys copied to `network.meta` are limited to `schema_version`, `project_name`, and `created_at`.

- Repo entries are merged into `network.repos` before claims are imported.

---

## Error Handling

This module is intentionally lenient.

- Malformed frontmatter is not an error. If the closing `---` is missing, the original text is returned.
- Unknown claim metadata lines are ignored.
- Claims without body text are still imported.
- Missing dependencies do not raise; they are ignored during ordering and justification construction.
- Cyclic dependencies do not raise; remaining claims are appended anyway.
- Nogoods with duplicate IDs are skipped.
- Nogoods with fewer than two valid affected nodes are silently skipped.
- Unknown bogood metadata lines are ignored.

The module does not validate claim IDs, status values beyond the regex, source fields, metadata types, or nogood consistency.

Exceptions can still propagate from the `Network` layer, especially from:

- `network.add_node(...)`
- `network.retract(...)`

There is no transaction or rollback wrapper. If `add_node` or `retract` fails partway through an import, earlier network mutations may remain.

---

## Topics to Explore

- [file] `reasons/network.py` — Understand `Network.add_node`, `retract`, `nodes`, `nogoods`, and how `justifications=None` becomes a premise.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Review the line-based state machine and edge cases in claim metadata parsing.
- [file] `reasons/import_agent.py` — See how agent-generated beliefs are serialized and then imported through this module.
- [general] `markdown-format-contract` — Verify the exact beliefs/nogoods markdown emitted by the CLI against this parser’s expectations.
- [file] `tests/test_import_beliefs.py` — Inspect regression coverage for ordering, retraction, metadata, and duplicate handling.

## Beliefs

- `import-requires-network` — `import_into_network` requires a `Network` instance exposing `meta`, `repos`, `nodes`, `nogoods`, `add_node`, and `retract`.
- `import-skips-existing-node-ids` — Claims whose IDs already exist in `network.nodes` are counted as skipped and are not re-added or retracted.
- `stale-and-out-claims-are-retracted-after-add` — Claims with status `STALE` or `OUT` are added via `add_node` and then passed to `network.retract`.
- `import-justifications-only-reference-same-file-claims` — Generated `SL` antecedents and outlist entries are filtered to IDs present in the parsed beliefs file, so external dependencies are omitted from justifications.
- `nogood-import-requires-two-valid-affected-nodes` — A parsed nogood is appended only when at least two `affects` entries are present in `network.nodes` at import time.
