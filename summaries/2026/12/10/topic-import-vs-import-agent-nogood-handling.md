---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Compare `api.import_json` (implicit nogoods from data) against `reasons/import_agent.py` (`_normalize_nogoods_json` / `_import_nogoods` at lines 178 / 239) which is the explicit, testable merge path; this is the pattern a `--nogoods` flag would need to adopt.

# Comparing two nogood-import paths

## What each path actually is

### `api.import_json` — the implicit, data-driven path

- Declared at `reasons/api.py:2176` as `def import_json(json_file: str, db_path: str = DEFAULT_DB, ...)`.
- Its stated contract (per `tests/test_import_json.py::test_round_trip_nogoods`) is that when an export contains `nogoods`, `import_json` merges them and returns `result["nogoods_imported"] == 1`.
- Node-level dedup is confirmed by `test_skip_duplicates` (`nodes_imported == 0` on re-import), so the same "already present ⇒ skip" semantics applies to at least nodes and, by symmetry, to nogoods.
- **Crucial gap**: The observations do *not* include the body of `import_json`, and `grep_nogood_in_api` returned **0 matches** for `nogood|nogoods` in `reasons/api.py`. That is inconsistent with:
  - `test_round_trip_nogoods` calling `api.add_nogood([...])`, and
  - `import_json` returning `nogoods_imported`.

  Either the grep was scoped incorrectly, or `import_json` delegates to a helper in another module that owns the nogood strings. We cannot see which from the data provided. This is the single most important thing to resolve before designing `--nogoods`.

### `reasons/import_agent.py` — the explicit, testable path

Two clearly separated functions:

**`_normalize_nogoods_json(data)` — line 178** (pure):
```python
def _normalize_nogoods_json(data):
    return [
        {"id": ng["id"], "nodes": ng.get("nodes", []),
         "discovered": ng.get("discovered", ""), "resolution": ng.get("resolution", "")}
        for ng in data.get("nogoods", [])
    ]
```
- No DB handle, no `Network`, no side effects.
- Tolerates missing fields (`nodes` defaults to `[]`, `discovered`/`resolution` to `""`).
- Produces a canonical shape independent of the source format (there is a sibling `_normalize_nogoods_markdown` at line ~168).

**`_import_nogoods(network, prefix, nogoods)` — line 239** (side-effecting, but small):
```python
def _import_nogoods(network, prefix, nogoods):
    count = 0
    existing_ids = {n.id for n in network.nogoods}
    for ng in nogoods:
        prefixed_nodes = [f"{prefix}{n}" for n in ng["nodes"]]
        valid_nodes = [n for n in prefixed_nodes if n in network.nodes]
        nogood_id = f"{prefix}{ng['id']}"
        if len(valid_nodes) >= 2 and nogood_id not in existing_ids:
            network.nogoods.append(Nogood(
                id=nogood_id, nodes=valid_nodes,
                discovered=ng.get("discovered", ""),
                resolution=ng.get("resolution", ""),
            ))
            existing_ids.add(nogood_id)
            count += 1
    return count
```

Three things this function owns that the normalize step deliberately does not:

1. **Namespacing.** Every node id and the nogood id get `f"{prefix}{...}"` — the same `{agent}:` convention used by `_import_claims` (see `test_import_agent_namespaces_beliefs`).
2. **Validity gate.** `len(valid_nodes) >= 2` — a nogood is only meaningful if at least two of its referenced nodes actually exist after namespacing. Dangling references are silently filtered out, and the nogood is dropped if fewer than two survive.
3. **Idempotent deduplication.** `existing_ids` is seeded from `network.nogoods` and updated as new ones are appended, so re-running with the same input is a no-op (the "already present ⇒ skip" contract shared with `_import_claims`).

It returns a count, so callers can populate `nogoods_imported` in their result dict (the same key `api.import_json` uses).

## Why this split is the pattern a `--nogoods` flag should adopt

| Concern | `api.import_json` | `import_agent` |
|---|---|---|
| Parsing / shape variance | Implicit — buried in a big "read file, merge everything" function | Isolated in `_normalize_nogoods_json` (and `_normalize_nogoods_markdown`) |
| Namespacing | N/A — imports into flat namespace | Applied at merge time via `prefix`, so the same normalize output works for an agent-namespaced import **or** a top-level import (`prefix=""`) |
| Validity rules | Unknown (not visible) | Explicit: `len(valid_nodes) >= 2` |
| Idempotency | `test_skip_duplicates` proves node-level dedup; nogood dedup not separately tested | Explicit `existing_ids` set, tested via `test_import_agent_skip_duplicates` — pattern is reusable for nogoods |
| Testability | Integration-tested via `tests/test_import_json.py` | `_normalize_nogoods_json` unit-testable with a dict, `_import_nogoods` testable with a stub network |

A `--nogoods` CLI flag should follow the same shape:

1. **Parse & normalize first** (pure): read the `--nogoods` file, call `_normalize_nogoods_json` (or `_normalize_nogoods_markdown`), return canonical dicts. This gives a natural unit test: hand it a dict, assert the list.
2. **Merge second** (mutating): call `_import_nogoods(network, prefix, normalized)`. For a top-level `--nogoods` flag the caller chooses `prefix` (likely `""` so ids stay global). Return the count so it can flow into `result["nogoods_imported"]`.
3. **Keep validity and dedup in the merge step**, not the normalizer — the normalizer should stay shape-only, so callers with different validity policies can reuse it.

The important property is: *same normalize output feeds multiple merge strategies*. `import_agent` already exploits this (JSON vs markdown both funnel to the same `_import_nogoods`). A `--nogoods` flag would be the third caller, not a fourth copy of the parsing logic.

## What is missing from the observations

- **`reasons/api.py` body of `import_json` (line 2176+)** — without this we cannot state whether the implicit path duplicates normalize logic inline, delegates to `_import_nogoods`, or has its own validator. This is required to say *why* the explicit pattern is safer.
- **Why grep for `nogood` in `api.py` returns 0** while tests call `api.add_nogood` — likely a scoping/tooling artifact; confirm by viewing the file directly.
- **The rest of `_import_claims` (line ~300+)** — the code block cuts off mid-function, so we don't see where `_import_nogoods` is actually invoked in `import_agent`. That call site is the exact place a `--nogoods` flag would mirror.
- **`reasons/api.py:add_nogood`** — how does the API build `Nogood` objects today? If `import_json` and `add_nogood` share construction logic, `_import_nogoods` is the natural one to factor through.

## Topics to Explore

- [file] `reasons/api.py` — Read the body of `import_json` around line 2176 to see how it actually handles the `nogoods` key and whether it duplicates normalize logic or delegates
- [function] `reasons/import_agent.py:_import_claims` — Trace where `_import_nogoods` is called from inside the claim-import flow (lines 300+), since that's the template a `--nogoods` flag would follow
- [function] `reasons/import_agent.py:_normalize_nogoods_json` — Study the pure-normalize contract; any new `--nogoods` path should reuse this exact output shape
- [general] `nogood-validity-gate` — Understand the `len(valid_nodes) >= 2` rule and what happens to nogoods whose referenced nodes are missing; decide if a top-level `--nogoods` import should keep the same rule
- [function] `reasons/api.py:add_nogood` — Compare with `_import_nogoods`; whether `add_nogood` builds ids without namespacing reveals the "top-level" calling convention a `--nogoods` flag should use (`prefix=""` or a dedicated one)

## Beliefs

- `import-agent-separates-normalize-and-import` — `reasons/import_agent.py` splits nogood handling into a pure normalizer (`_normalize_nogoods_json`, line 178) and a mutating merger (`_import_nogoods`, line 239), enabling independent unit tests.
- `_import_nogoods-requires-two-valid-nodes` — `_import_nogoods` only appends a `Nogood` when at least two namespaced node ids exist in `network.nodes`.
- `_import_nogoods-applies-prefix` — `_import_nogoods` prefixes every referenced node id and the nogood id with `f"{prefix}{...}"`, matching the `{agent}:` convention used by `_import_claims`.
- `_import_nogoods-dedups-by-id` — `_import_nogoods` seeds `existing_ids` from `network.nogoods` and updates it on append, so re-import is idempotent per nogood id.
- `api-import-json-produces-nogoods-imported` — `api.import_json` returns a result dict containing `nogoods_imported`, per `tests/test_import_json.py::test_round_trip_nogoods`.
- `_normalize_nogoods_json-defaults-missing-fields` — `_normalize_nogoods_json` fills `nodes=""→[]` and `discovered`/`resolution`→`""`, so partial JSON entries do not raise.
