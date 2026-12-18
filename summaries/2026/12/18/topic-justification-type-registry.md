---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Central dispatch/enum to prevent silent invalidation across explain, add, import, and export paths.

# Central Dispatch / Enum to Prevent Silent Invalidation

## What the topic is asking for

The concern is: **the same invalidation rule must be applied everywhere belief state changes**. Concretely, when a premise is retracted, a justification is superseded, or an import brings in stale data, the derived (dependent) nodes should be invalidated. If `explain`, `add`, `import`, and `export` each have their own code path, they can each implement invalidation differently — or skip it — and the divergence is invisible because nothing type-checks the coverage.

A central dispatch / enum pattern would fix this by:

1. Enumerating every operation that can trigger invalidation (`EXPLAIN`, `ADD`, `IMPORT_*`, `EXPORT_*`, `RETRACT`, …).
2. Routing each operation through **one** dispatcher that walks a single invalidation table.
3. Making the compiler/runtime reject any operation that isn't registered.

## What actually exists in this codebase

**A central dispatch already exists, but only for state-mutating PG calls.** `reasons/api.py:184` defines `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)`, and every `add_*`/`explain_*`/`assert_*`/`retract_*` helper in `api.py` routes through it (lines 315, 434, 762, 1112, 1135, 1160, 1244, 1299, 1804, 1824, 1838 …). That covers:

- **add path** → `add_node` (315), `add_justification` (434), `assert_node` (762)
- **explain path** → `explain_node` (1112), `trace_assumptions` (1135), `find_culprits` (1180)
- **retraction / invalidation-adjacent** → `retract_node` (485), `remove_justification` (1207), `supersede` (1244)

So for `add` and `explain`, the "central dispatch" half of the topic is **already in place**.

**But three things are missing:**

1. **No enum.** The grep for `class .*Enum` returned **0 matches**. `_pg_dispatch` is called with bare string literals — `"add_node"`, `"explain_node"`, `"import_beliefs"` — so nothing prevents a caller from passing a typo'd or unregistered `method_name`, and nothing forces a new operation to declare its invalidation behavior.

2. **`import` and `export` bypass `_pg_dispatch`.** `export_network` (`reasons/api.py:1886`), `import_beliefs` (1960), `import_agent` (1996), `import_json` (2176), `import_hf` (2368), `import_api` (2475), `export_api` (2512), `export_markdown` (2616), `export_card` (2682) are standalone public functions. Their PG counterparts (`pg.py:1342 export_network`, `2238 import_json`, `2393 import_beliefs`) are **not** dispatched from `api.py` the way `add_node` is. There are also separate implementations at `reasons/import_beliefs.py:171` (`import_into_network`) and `reasons/import_agent.py:522` (`import_agent`) plus a third CLI layer at `reasons/cli.py:907–1100`. That's the "many parallel paths" pattern the topic is warning about.

3. **No invalidation enum/dispatch at all.** `"invalidat"` appears in only 5 places: one docstring at `reasons/review_justifications.py:27` ("premise invalidates the conclusion.") and four lines in `tests/test_import_beliefs.py` (42, 123, 174) plus `tests/test_network_cache.py:82`. The **only** production hook is `import_into_network` in `reasons/import_beliefs.py:171` — and its behavior is asserted only by that test file.

## Why this is the exact silent-invalidation trap

The invariant the code should hold is: *"any state change that makes a dependent node's premise stale must mark that node invalidated."* Today:

- `add_node` / `explain_node` go through `_pg_dispatch`, so if invalidation lives inside `pg.add_node`, it's guaranteed.
- `import_into_network` re-implements its own `stale_reason` handling (per `tests/test_import_beliefs.py:42, 123, 174`) — this logic is not shared with the PG path.
- `export_network` / `export_markdown` / `export_card` may each project the network differently; whether they surface `stale_reason` consistently is untested by the grep.

So if a future developer adds a new import source (say, `import_csv`) at `api.py`, they'll copy one of the existing implementations and may forget the stale-reason write that only `import_beliefs.py` currently performs. Nothing in the type system, no enum, no dispatch contract will flag the omission — the import will simply produce a network where "invalidated" nodes look healthy. That is precisely **silent invalidation**.

## What the observations do not let me confirm

- Whether `pg.add_node` / `pg.assert_node` internally invoke invalidation propagation, or whether that happens elsewhere.
- Whether `export_network` at `api.py:1886` filters out invalidated nodes or serializes `stale_reason`.
- Whether `import_agent` (`import_agent.py:522`) and `import_beliefs` (`import_beliefs.py:171`) share a helper or duplicate stale-reason logic.
- Whether `Network` (`tests/test_network_cache.py:82`) has an explicit `invalidate()` method that the dispatch would call.

Those four items are what you'd need to read to know whether the pattern is "missing" or "informally present but unenumerated."

## Topics to Explore

- [file] `reasons/api.py` — `_pg_dispatch` (line 184) is the closest existing central dispatch; scan every caller (lines 315–1876) to see which invalidation-adjacent methods already go through it and which don't.
- [function] `reasons/import_beliefs.py:import_into_network` — The only production code path tied to the `stale_reason` field exercised by `tests/test_import_beliefs.py`; check whether its logic is duplicated in `import_agent.py`.
- [function] `reasons/pg.py:import_beliefs` — Line 2393; compare with `api.py:1960` `import_beliefs` to see how many wrappers sit between the CLI and the actual invalidation.
- [general] `export-path-divergence` — Diff `api.py:1886 export_network`, `api.py:2616 export_markdown`, and `api.py:2682 export_card` to check whether invalidated nodes are surfaced identically.
- [general] `invalidation-dispatch-design` — Sketch the Enum + dispatcher that would force `import_*`/`export_*` through the same invalidation contract `add_node`/`explain_node` already follow.

## Beliefs

- `pg-dispatch-is-the-central-method-router` — `_pg_dispatch` at `reasons/api.py:184` is the single routing point for add/explain/assert/retract helpers, receiving a `method_name: str` and forwarding to `reasons/pg.py`.
- `pg-dispatch-uses-string-literals-not-enums` — Every `_pg_dispatch` call site passes a bare string (e.g. `"add_node"` at line 315, `"explain_node"` at line 1112); no Enum constrains the set of valid method names.
- `import-export-bypass-pg-dispatch` — Public import/export functions in `reasons/api.py` (lines 1886, 1960, 1996, 2176, 2368, 2475, 2512, 2616, 2682) call implementations directly rather than routing through `_pg_dispatch`.
- `import-beliefs-is-the-only-production-stale-reason-writer` — The only production references to "invalidate"/`stale_reason` are `reasons/review_justifications.py:27` (docstring) and `reasons/import_beliefs.py:171`; the rest live in `tests/test_import_beliefs.py` and `tests/test_network_cache.py`.
- `no-invalidation-enum-exists` — A codebase-wide grep for `class .*Enum` returned zero matches, so there is no central invalidation taxonomy or dispatch contract to enforce coverage across explain/add/import/export.
