---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Explore how the `Nogood` dataclass in `reasons/__init__.py` is used; CP consistency may depend on contradiction detection.

## How `Nogood` is used

`Nogood` is a small dataclass at `reasons/__init__.py:53` whose docstring says it records a contradiction — "these node IDs cannot all be IN simultaneously." It has four fields:

- `id: str` — generated content ID
- `nodes: list[str]` — the conflicting belief IDs
- `discovered: str` — provenance date
- `resolution: str` — how/whether it was resolved

It sits alongside two other core dataclasses in the same file: `Justification` (with `type: "SL" | "CP"`) and `Node` (each node's `justifications: list[Justification]`).

### 1. Lifecycle: creation → storage → consumption

**Creation** happens in several places:

- `Network.add_nogood(...)` — inferred from `reasons/network.py:401` where `nogood = Nogood(...)` is constructed, and from `tests/test_nogood_id.py` which calls `net.add_nogood([...])`. IDs are content-derived: sorted node IDs joined with hyphens (`nogood-a-b`), with numeric suffixes for duplicates (`nogood-a-b-2`).
- `reasons/import_agent.py:248` — appends a `Nogood` to `network.nogoods` during agent-import.
- `reasons/import_beliefs.py:285` — builds a `Nogood` from parsed `# Nogoods` markdown, but preserves old IDs like `nogood-005` (see `test_import_nogoods_preserves_old_format_ids`).
- `reasons/api.py` at lines 2320, 2656, 2727 — API-level construction paths (likely `add_nogood`, `import_json`, `import_agent`-style entry points).

**Storage**: `Network` holds `self.nogoods: list[Nogood] = []` (`reasons/network.py:22`). The `test_id_survives_save_load` test confirms IDs round-trip through `Storage`.

**Consumption** is reporting/export heavy:
- `reasons/export_markdown.py:115-119` — renders a `## Nogoods` section.
- `reasons/compact.py:79-91` — nogoods are the **highest-priority** section of the compact view (budgeted).
- `reasons/export_card.py:58,100,119,153` — counts and summary card entries.
- `reasons/pg.py:1947` — Postgres-export section.
- `reasons/cli.py:528, 933, 966` — prints `nogood_count` / `nogoods_imported` after commands.

### 2. The contradiction-detection pipeline

`reasons/contradictions.py` is the LLM-based producer. Note carefully what it does and does **not** do:

- `detect_contradictions(nodes, ...)` (line 122) and `detect_contradictions_semantic(...)` (line 183) both call `parse_contradiction_response` (line 70), which returns **plain dicts** with `id`, `claims`, `analysis`, `severity` — *not* `Nogood` instances.
- Those dicts are flushed to a plan file via `write_contradiction_plan` (line 117).
- A later import step (`import_agent.py`, `import_beliefs.py`, or `api.py` json import) turns plan-file entries into real `Nogood` objects on `network.nogoods`.

So detection and persistence are decoupled: the LLM proposes, and the import layer commits.

### 3. CP consistency and the missing link

The stated concern — "CP consistency may depend on contradiction detection" — is plausible but **not fully visible** in these observations. Here's what the observations *do* support:

- `Justification`'s docstring (`reasons/__init__.py:13`) says CP nodes are "IN iff assumptions are consistent." That means CP validity is a *consistency check*, unlike SL which checks inlist/outlist membership.
- `Nogood`'s docstring says the listed nodes "cannot all be IN simultaneously" — i.e. it *is* the recorded prohibited configuration.
- `reasons/mcp_server.py:224-229` documents `add_nogood` as "Record a contradiction between beliefs and **trigger backtracking**. The TMS will retract the weakest premise to resolve the contradiction."

Those three pieces together strongly imply the Tarjan-style TMS loop uses `Nogood.nodes` as the set to test against CP assumptions. But the actual code that iterates `network.nogoods` during justification validation (in `derive.py` or `network.py`) is **not in the observations**. The `grep_contradiction_usage` hit at `reasons/derive.py:38` ("maintaining consistency without manual intervention") hints at that logic but doesn't show it.

If you want to confirm the CP↔Nogood dependency, you must read:
- `reasons/network.py:add_nogood` (around line 401) — the implementation, not just the constructor call.
- `reasons/derive.py` — where justifications are (re)validated.
- `Justification` validation code — wherever `type == "CP"` is branched on.

Without those, the claim "CP consistency is enforced by checking against `nogoods`" is a reasonable architectural inference but not proven here.

## Topics to Explore

- [function] `reasons/network.py:Network.add_nogood` — See how content-IDs are generated, how duplicate nogoods get suffixed, and whether `add_nogood` triggers any recursive propagation/backtracking.
- [file] `reasons/derive.py` — The TMS derivation loop; look for where CP justifications are validated against `network.nogoods` (or confirm they are not).
- [function] `reasons/contradictions.py:detect_contradictions` — Compare with `detect_contradictions_semantic` to understand the two detection strategies and how results flow to `write_contradiction_plan`.
- [file] `reasons/storage.py` — Confirm the DB schema for nogoods and how old-format IDs are preserved on round-trip.
- [function] `reasons/mcp_server.py:add_nogood` — The "trigger backtracking" surface that publicly advertises the TMS resolution behavior.

## Beliefs

- `nogood-is-a-dataclass` — `Nogood` is a Python `@dataclass` in `reasons/__init__.py` with fields `id`, `nodes`, `discovered`, and `resolution`.
- `nogood-has-sorted-content-ids` — Nogood IDs are derived from sorted node IDs (e.g., `add_nogood(["b","a"])` → `nogood-a-b`), with numeric suffixes (`-2`, …) for duplicates.
- `network-contains-nogoods` — `Network` owns the canonical collection as `self.nogoods: list[Nogood]` (`reasons/network.py:22`).
- `contradiction-detection-produces-dicts-not-nogoods` — `detect_contradictions` and `detect_contradictions_semantic` return plain dicts; `Nogood` instances are only constructed during import or via `Network.add_nogood`.
- `nogood-triggers-tms-backtracking` — `mcp_server.add_nogood` documents that recording a nogood causes the TMS to retract the weakest premise to restore consistency.
- `cp-justification-requires-consistency` — Per `Justification`'s docstring, CP-type justifications are valid iff their assumptions are consistent — the invariant a nogood is meant to falsify.
- `nogood-ids-survive-storage` — `test_id_survives_save_load` verifies nogood IDs are persisted unchanged through `Storage.save` / `Storage.load`.
