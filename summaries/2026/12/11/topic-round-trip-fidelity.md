---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: `tests/test_roundtrip.py` is the executable spec for "export-markdown → import-beliefs preserves all fields"; worth reading to see which metadata fields survive migration.

# `tests/test_roundtrip.py` — The Executable Spec for Export/Import Field Preservation

## What this file is

`tests/test_roundtrip.py` (277 lines) is the **contract test** for the core migration path:

```
api.add_node(...)  →  Storage.save/load  →  export_markdown(net)  →  Network()
                                                                    + import_into_network(net2, md)
                                                                    →  assert(net2.nodes[...])
```

It is structured as three test classes, each probing a different slice of the spec:

| Class | Coverage | Purpose |
|---|---|---|
| `TestSourceUrlRoundTrip` | 4 tests | Isolation test for `source_url` export/parse (lines 26–63) |
| `TestAcceptedPrRoundTrip` | 6 tests | Isolation test for `accepted_pr` across add → export → import → CLI display (lines 66–145) |
| `TestFullRoundTrip` | 8 tests | End-to-end: **all fields at once**, stale, unless, nogoods, double-round-trip, repos, frontmatter (lines 148–276) |

Two key helpers you should internalize before reading it:

- **`db` fixture (lines 11–15)** — spins up a fresh `api.init_db(...)` per test.
- **`_load_network(db_path)` (lines 18–22)** — uses `Storage(db_path).load()` to reload the live network, ensuring tests exercise the **persisted** representation (SQLite), not just in-memory objects.

## The `TestFullRoundTrip::test_all_fields_survive` case — read this first

Lines ~153–207 are the canonical example of the spec. It seeds one node with **every field the system knows about**, then asserts each one lands in `net2`:

```python
api.add_node("obs-1", "The API uses REST endpoints.",
             source="repo/api.py",
             source_url="https://github.com/org/repo/blob/main/api.py",
             source_type="code",
             accepted_pr="https://github.com/org/repo/pull/10",
             db_path=db)
# source_hash and date aren't API params — set them directly on the network
net.nodes["obs-1"].source_hash = "abc123"
net.nodes["obs-1"].date = "2026-06-04"
```

That comment is significant: **`source_hash` and `date` are not accepted by `api.add_node`**, so the test has to bypass the API and mutate the `Network` directly before re-saving. So the round-trip preserves them *if they're in the network*, but the CLI/API surface can't currently seed them from scratch.

## Fields that survive export → import

### Node-level (top-level attributes)

These round-trip via `export_markdown` lines in `reasons/export_markdown.py` (~lines 61–71) written as `- Field: value` bullets, and are read by `parse_beliefs` in `reasons/import_beliefs.py`:

| Field | Export (export_markdown.py) | Import (import_beliefs.py) | Test coverage |
|---|---|---|---|
| `text` | Body line after header | `current["text"]` | `test_all_fields_survive` |
| `source` | `- Source: …` | `- Source:` handler | `test_source_url_round_trip`, `test_all_fields_survive` |
| `source_url` | `- Source URL: …` | `- Source URL:` handler | `TestSourceUrlRoundTrip` |
| `source_hash` | `- Source hash: …` | `- Source hash:` handler | `test_all_fields_survive` |
| `date` | `- Date: …` | `- Date:` handler | `test_all_fields_survive` |

### Metadata dict fields

| Field | Export | Import | Test coverage |
|---|---|---|---|
| `source_type` | `- Source type: …` | `- Source type:` handler | `test_all_fields_survive` (checks `n1.metadata["source_type"] == "code"`) |
| `beliefs_type` | `### id [STATUS] TYPE` (header) | Parsed from regex group 3 | `test_beliefs_type_preserved` (export tests) |
| `accepted_pr` | `- Accepted PR: …` | `- Accepted PR:` handler | `TestAcceptedPrRoundTrip` (all 6 tests) |
| `stale_reason` | `- Stale reason: …` (when status is STALE/OUT) | `- Stale reason:` handler | `test_stale_node_round_trip`, `test_parses_stale_metadata` via `test_import_beliefs.py` |
| `superseded_by` | `- Superseded by: …` | `- Superseded by:` handler | `test_stale_metadata` (export tests) |

### Structural / Justification fields

| Field | Export | Import |
|---|---|---|
| `truth_value` (IN/OUT/STALE) | Header bracket `[STATUS]` | Regex group 2 in `parse_beliefs` |
| `justifications[].antecedents` | `- Depends on: …` | `- Depends on:` handler → `Justification(antecedents=...)` |
| `justifications[].outlist` | `- Unless: …` | `- Unless:` handler → `Justification(outlist=...)` |

The `test_unless_round_trip` (lines ~236–250) is the precise assertion of the outlist path:

```python
net2 = Network(); import_into_network(net2, md)
j = net2.nodes["c"].justifications[0]
assert j.antecedents == ["a"]
assert j.outlist      == ["b"]
```

### Network-level meta / frontmatter

`strip_frontmatter` in `import_beliefs.py` (lines ~37–58) parses simple key:value and `import_into_network` (lines ~210–215) copies `schema_version`, `project_name`, `created_at` into `network.meta`. But note:

- **`test_frontmatter_round_trip` (lines ~266–276)** only asserts `project_name`.
- `export_markdown` writes `schema_version`, `project_name`, `updated_at`, `node_count`, `generator` — **not `created_at`**. So `created_at` is readable but not written by this exporter. It's effectively a live-only meta field in the export path.

### Repos section

`parse_repos` (lines ~61–77 in `import_beliefs.py`) reads the `## Repos` block into `network.repos`. `test_repos_preserved` only checks the *export* side, but `import_into_network` calls `network.repos.update(repos)` after `parse_repos`.

## Fields that DON'T round-trip — documented gaps

This is where the file is most valuable as an **executable "known issues" list**:

### 1. Nogoods (explicitly documented in the test)

`test_nogoods_export_format` (lines ~252–262) has a docstring explaining the pre-existing gap:

> *"Verify nogoods are exported — note: parse_nogoods expects 'nogood-N: label' format but export writes 'nogood-NNN' without colon. Full nogood round-trip via markdown requires a format fix (pre-existing gap)."*

Compare the two regexes:
- `parse_nogoods` (`import_beliefs.py`): `r"^### (nogood-\S+?):\s*(.*)"` — **requires a colon**
- `export_markdown` (line ~118): `lines.append(f"### {ng.id}")` — **writes only the id, no colon, no label**

So `parse_nogoods` won't match a single exported nogood. The test intentionally only asserts the export format, not a round-trip.

### 2. `duplicate_of` — exported, never parsed

`export_markdown` writes `- Duplicate of: …` (line ~109), but `parse_beliefs` has **no branch** for it — it falls into the catch-all `elif line.startswith("- "): pass  # other metadata lines — skip`.

### 3. `Defeated by:` — exported, never parsed

`export_markdown` (lines ~89–95) produces `- Defeated by: <id> (<type>, <reason_type>)`, but `parse_beliefs` again has no branch — it's silently dropped. This means `defeater_type`, `defeat_reason_type`, and the `defeats_node` metadata are all lost across a markdown round-trip.

### 4. Status nuance: OUT vs STALE collapses

Import treats `STALE` and `OUT` identically — both call `network.retract(claim["id"])` (line ~254). Node ends up `OUT`, but `metadata["stale_reason"]` is preserved if present, which lets the exporter rewrite it as `STALE` on the next export. This is why `test_double_round_trip_stability` works even though the internal truth value is `OUT` post-import.

## The strongest invariant: double round-trip

`test_double_round_trip_stability` (lines ~264–284) is the highest-signal test:

```python
md1 = export_markdown(_load_network(db))
net2 = Network(); import_into_network(net2, md1)
md2 = export_markdown(net2)
assert [l for l in md1 if not l.startswith("updated_at")] == \
       [l for l in md2 if not l.startswith("updated_at")]
```

This asserts the export format is a **fixpoint** under import (modulo the volatile `updated_at`). Any regression in field loss will typically show up here as a diff between `md1` and `md2` — that's why it's the last test in the file.

## Reading strategy

If you only have 10 minutes:

1. `TestFullRoundTrip::test_all_fields_survive` — establishes what "preserve all fields" means concretely.
2. `TestFullRoundTrip::test_double_round_trip_stability` — establishes that the format is a fixpoint.
3. `TestFullRoundTrip::test_nogoods_export_format` — establishes a *known* non-conformance, which tells you the team has consciously scoped the round-trip.
4. Then cross-reference `parse_beliefs` (lines ~80–115 in `import_beliefs.py`) — every branch/absence there is a field-level decision you now know the coverage for.

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_beliefs` — Every `elif line.startswith(...)` branch maps to exactly one preserved field; the missing branches (duplicate_of, Defeated by) are where round-trip gaps live.
- [function] `reasons/export_markdown.py:export_markdown` — The emission order and per-field `if node.metadata.get(...)` guards define exactly what the exporter can even represent.
- [function] `reasons/network.py:add_node` — Compare against `api.add_node`; the test comment at `test_all_fields_survive` reveals which fields aren't plumbed through the API layer.
- [general] `nogood-markdown-format` — The `nogood-NNN` vs `nogood-N: label` mismatch is a latent bug; understanding whether `parse_nogoods` or `export_markdown` should change is a natural follow-up.
- [file] `tests/test_import_beliefs.py` — Provides the parser-level counterpart: field-by-field assertions on `parse_beliefs` and `parse_nogoods` independent of the export side.

## Beliefs

- `export-markdown-then-import-beliefs-preserves-source-url` — `source_url` is emitted as `- Source URL:` and consumed by a matching branch in `parse_beliefs`, verified by all `TestSourceUrlRoundTrip` tests.
- `export-markdown-then-import-beliefs-preserves-accepted-pr` — `accepted_pr` stored in `metadata` is emitted as `- Accepted PR:` and reimported into `net2.nodes[...].metadata["accepted_pr"]`.
- `import-beliefs-collapses-stale-and-out-to-out` — `import_into_network` retracts both `STALE` and `OUT` claims via `network.retract()`, so post-import truth_value is `OUT` for both; the `STALE` label is reconstructed on re-export from `metadata["stale_reason"]`.
- `nogood-round-trip-is-a-known-gap` — `export_markdown` writes `### <ng.id>` without the trailing `: <label>` that `parse_nogoods`'s regex requires, so exported nogoods are not re-parsed by `import_into_network` even when passed as `nogoods_text`.
- `source-hash-and-date-are-not-add-node-params` — `api.add_node` does not accept `source_hash` or `date`; the round-trip test sets them on the loaded `Network` and saves directly, indicating an API surface gap rather than a lossy export/import.
- `duplicate-of-and-defeated-by-fields-are-dropped-on-import` — `export_markdown` emits `- Duplicate of:` and `- Defeated by:` but `parse_beliefs` has no branch for either, so both fall through to the catch-all `elif line.startswith("- "): pass`.
