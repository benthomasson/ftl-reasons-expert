---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The fully missing layer: no `import_patterns` symbol exists anywhere in the grep results, so this is greenfield.

# The `import_patterns` Layer Is Greenfield

## What the grep actually establishes

`confirm_import_patterns_absent` searched for the literal string `import_patterns` and returned `matches: []`, `total_count: 0`. That is a strong negative: no module file, no function, no CLI subcommand, no test, no import statement anywhere in the tree refers to that name. For contrast, the same sweep for the *shape* of an import layer (`import_beliefs|import_agent|def import_|class Import`) returned `total_count: 122`, 28 of which are shown above.

So the asymmetry is the point: the codebase has **two** complete, cross-layer import features (`import_beliefs`, `import_agent`) and **zero** of a third (`import_patterns`). There is nothing to refactor, rename, or deprecate — the name is unclaimed, so you are free to design it, but you are also responsible for placing it in every layer the existing ones occupy.

## Sibling layers show the shape this layer must take

Reading `reasons/import_beliefs.py` and `reasons/import_agent.py` side by side, the "import feature" is not one function — it's a seven-touchpoint chain. A new `import_patterns` has to fill all seven or it will be unreachable from the CLI.

### 1. A parser module — `reasons/import_beliefs.py`

This is the lowest layer and it is deliberately thin: `strip_frontmatter`, `parse_repos`, `parse_beliefs`, `parse_nogoods`, then `import_into_network` at line 171, which does the only non-trivial work — an iterative topological sort over `depends_on` so antecedents exist before dependents, then `network.add_node(...)` with an `SL` justification built from `depends_on` (antecedents) and `unless` (outlist). Its docstring states the mapping rule directly: `IN` + no deps → premise, `IN` + deps → SL node, `STALE`/`OUT` → retracted node, nogoods → RMS nogoods.

`reasons/import_agent.py:23` imports `parse_beliefs` and `parse_nogoods` from this module rather than re-parsing markdown. That is the reuse precedent: parsing lives in `import_beliefs`, and importer variants consume it.

### 2. An importer module with a normalization seam — `reasons/import_agent.py`

`import_agent.py` is the richer template because it supports two input formats. It splits the work into `_normalize_markdown` and `_normalize_json`, both producing the same claim dict shape (`{id, text, is_out, source, ..., metadata, raw_justifications}`) with **unprefixed** ids. Everything downstream — `_topo_sort_claims`, `_build_justifications`, `_import_nogoods`, and the shared import/sync code starting around line 260 — operates on that normalized shape and knows nothing about markdown vs JSON. If `import_patterns` has more than one source format, copy this seam; if not, `import_into_network`'s direct approach is enough.

Two invariants worth carrying over:

- **Namespacing** (`_ensure_agent_nodes`): every imported id gets a `{agent_name}:` prefix so multiple sources coexist. `import_agent` creates a premise `agent:active` and a relay `agent:inactive` whose justification is `SL(antecedents=[], outlist=[active_id])`.
- **Kill switch via outlist, never antecedent** (`_build_justifications`): `inactive_id` is prepended to the *outlist* of every imported belief rather than put in antecedents. The module docstring explains why — an antecedent would be an always-valid fallback that defeats per-belief retraction. `tests/test_import_agent.py::test_import_agent_remaps_dependencies` asserts exactly this: `"test-agent:active" not in j["antecedents"]` and `"test-agent:inactive" in j["outlist"]`.

`_import_nogoods` also encodes a validation rule: a nogood is only created if at least two of its prefixed node references resolve to existing nodes.

### 3–6. The wiring chain: `api.py` → `pg.py` → `cli.py`

Each existing importer has one entry point per backend plus a CLI wrapper:

| Layer | `import_beliefs` | `import_agent` |
|---|---|---|
| `reasons/api.py` | `def import_beliefs(` line 1960 | `def import_agent(` line 1996 |
| PG dispatch | `_pg_dispatch(..., "import_beliefs", ...)` line 1988 | `_pg_dispatch(..., "import_agent", ...)` line 2043 |
| SQLite path | `from .import_beliefs import import_into_network` line 1991 | `from .import_agent import import_agent as _import_agent` line 2062 |
| `reasons/pg.py` | `def import_beliefs(..., beliefs_text, nogoods_text=None)` line 2393 | `def import_agent(..., agent_name, claims, nogoods, source_path="")` line 2534 |
| `reasons/cli.py` | `def cmd_import_beliefs(args)` line 969 | `def cmd_import_agent(args)` line 907 |
| Dispatch table | `"import-beliefs": cmd_import_beliefs` line 4409 | `"import-agent": cmd_import_agent` line 4407 |

The CLI functions are documented as "thin wrappers around reasons.api" — `cmd_import_agent` at line 909 is a single call to `api.import_agent(...)` plus formatting. Note the api layer does *lazy* imports (`from .import_agent import ...` inside the function body, e.g. lines 2020, 2048, 2062, 2108, 2136, 2150), so a new importer module doesn't load unless the command is used.

`reasons/import_agent.py` also has `sync_agent` / `sync_agent_json` variants (api lines 2108–2150) — an idempotent re-import that patches justifications on existing nodes rather than skipping them (`_justifications_match`, `_update_node_justifications`, `_fixup_dependents`). Decide early whether `import_patterns` needs a sync mode; skipping duplicates and syncing are mutually exclusive behaviors and they share the normalization/topo-sort front end.

### 7. Tests and packaging

`tests/test_import_beliefs.py` and `tests/test_import_agent.py` define the observable contract, and it is worth reading them as the spec:

- Return dict keys: `claims_imported`, `claims_retracted`, `claims_skipped`, `nogoods_imported`; for the agent variant additionally `agent`, `prefix`, `active_node`, `created_premise`.
- Idempotency: `test_skip_duplicates` asserts a second import yields `claims_imported == 0, claims_skipped == 5`.
- Post-import cascades must work: `test_cascading_works_after_import` retracts `premise-a` and expects `derived-c` and `chain-e` to go `OUT`.
- Reverse index correctness: `test_dependents_registered` checks `"derived-c" in net.nodes["premise-a"].dependents` — hence `_rebuild_dependents()` after outlist mutations.

`pyproject.toml` declares `packages = ["reasons", "reasons_lib"]` and `dependencies = []`. A new `reasons/import_patterns.py` needs **no** packaging change and — if it only uses stdlib `re` and `pathlib` like `import_beliefs.py` does — no dependency change either. Introducing a YAML or schema library would break the `dependencies = []` invariant, which is why `strip_frontmatter` hand-rolls a `key: value` parse instead.

## Why "greenfield" changes your plan

Because there is no existing symbol, there are no back-compat constraints on naming, no callers to update, and no risk of a half-migrated state. That removes the usual two-phase work (add shim → remove old path). What remains is a **placement** exercise: pick the touchpoints listed above, decide which of the two existing templates you inherit from (`import_beliefs`'s single-function simplicity vs. `import_agent`'s normalize/topo/justify pipeline), and mirror the return-dict keys so `cli.py` formatting and any downstream consumers stay uniform.

One design decision the existing code punts on and you inherit: the topological sort is implemented **twice**, once in `import_beliefs.py` after line 171 and once as `_topo_sort_claims` in `import_agent.py`, with near-identical iterative max-pass logic. A third copy is the path of least resistance and consistent with the codebase's conventions; extracting a shared `topo` helper is a refactor of two tested modules and belongs in a separate change.

## What the observations don't tell you

- The wiring grep matched `total_count: 122` but only 28 entries are shown, so there may be additional call sites (e.g. MCP server tools, `import_json` at `api.py:2176`, `import_hf` at 2368, `import_api` at 2475) that also need a `patterns` analogue.
- The reads are truncated at line 260. You are missing `import_beliefs.py` lines 260–301 (the summary-dict construction, i.e. the exact `claims_imported`/`claims_retracted` accounting) and `import_agent.py` lines 260–600 (`import_agent` at 522, `import_agent_json` at 547, and the sync functions).
- Nothing here defines what a "pattern" is in this domain — its markdown header grammar, whether it maps to nodes at all, or whether it's metadata-only. That spec has to come from outside the code.

## Topics to Explore

- [file] `reasons/import_agent.py` — The richest template: normalization seam, namespacing, kill-switch justifications, and sync logic in lines 260–600
- [function] `reasons/import_beliefs.py:import_into_network` — The minimal importer: frontmatter, repos, topological ordering, nogood registration in one function
- [file] `reasons/api.py` — Lines 1960–2176 show the lazy-import + `_pg_dispatch` pattern every new importer must replicate for both backends
- [function] `reasons/cli.py:cmd_import_agent` — The thinnest layer; confirms CLI commands are one-call wrappers and shows the dispatch table convention at line 4407
- [general] `import-return-dict-contract` — The `claims_imported`/`claims_skipped`/`created_premise` keys asserted across both test files; any new importer should reuse them verbatim

## Beliefs

- `import-patterns-is-absent` — The string `import_patterns` has zero matches across the entire codebase, confirming the layer has no existing implementation
- `import-agent-requires-import-beliefs` — `import_agent.py:23` imports `parse_beliefs` and `parse_nogoods` from `.import_beliefs`, so markdown parsing is owned by `import_beliefs` rather than duplicated
- `import-agent-uses-inactive-outlist-not-active-antecedent` — Imported beliefs place `{agent}:inactive` in the justification outlist and never place `{agent}:active` in antecedents, asserted by `test_import_agent_remaps_dependencies`
- `import-features-require-api-pg-cli-wiring` — Each importer has an `api.py` function with `_pg_dispatch`, a matching `pg.py` method, and a `cli.py` command registered in the dispatch dict, or it is unreachable from the CLI
- `import-idempotency-produces-claims-skipped` — Re-importing an unchanged source returns `claims_imported == 0` with every claim counted in `claims_skipped`, per `test_skip_duplicates` and `test_import_agent_skip_duplicates`
- `import-layer-has-no-third-party-dependencies` — `pyproject.toml` declares `dependencies = []` and `import_beliefs.py` hand-parses frontmatter with stdlib `re`/`pathlib`, so a new importer must not introduce a runtime dependency
