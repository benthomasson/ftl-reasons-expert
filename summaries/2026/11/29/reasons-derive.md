---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: reasons/derive.py

# `reasons/derive.py` — Explanation

## Purpose

This module owns the **"derive deeper reasoning chains"** capability of the reason-maintenance system: it constructs an LLM prompt that proposes *new derived beliefs* (and *outlist-gated* beliefs) from an existing belief network, parses the LLM's structured response, validates proposals against the graph, and either applies them to the database or writes them to a reviewable Markdown file.

It sits between the **data layer** (`api.py`, `storage.py`, `pg.py` export `nodes` dicts) and the **CLI/orchestration layer** (`cli.py` calls `build_prompt` → sends it to an LLM → calls `parse_proposals` → `validate_proposals` → `apply_proposals` / `write_proposals_file`). It also has awareness of **agent-namespaced beliefs** (imported via `import_agent.py`) and reuses **semantic clustering** (`cluster.py`) to distribute the prompt budget across topic clusters rather than truncating alphabetically.

A near-identical copy exists at `reasons_lib/derive.py` (this repo keeps `reasons/` and `reasons_lib/` as a mirrored pair — likely package vs. installable lib).

---

## Key Components

### Constants

| Name | Role |
|---|---|
| `DERIVE_PROMPT` | The main f-string template. Contains sections for domain context, RMS background, task rules (ALL/ANY modes, outlist semantics), output format, and placeholders for `beliefs_section`, `derived_section`, and stats. Called via `template.format(...)`. |
| `CROSS_AGENT_TASK` | Injected as `{cross_agent_task}` **only** when agent namespaces are detected. Adds a rule asking for cross-agent derivations. |

Note the prompt defines a strict output grammar:
```
### DERIVE <kebab-id>\n<claim>\n- Antecedents: a,b\n- Mode: ALL|ANY\n- Label: ...
### GATE   <kebab-id>\n...\n- Unless: c,d
```

### Graph helpers

- **`_get_depth(node_id, nodes, derived, memo)`** — recursive depth computation. A node is depth 0 iff it has no justifications (base premise); otherwise `max(antecedent depths) + 1`. Two subtleties:
  1. It honors `supporting_justification` (the currently active justification index) — **not** all justifications — when that index is valid.
  2. It uses `memo[node_id] = 0` before recursion as a **cycle guard**, then overwrites with the real depth. The memo dict is threaded through the callers (`build_prompt`, `_build_derived_section`) so the graph is traversed once per prompt build.

- **`_detect_agents(nodes)`** — returns `{agent_name: [node_ids]}` by splitting IDs on `:`. Explicitly skips `:active` premise nodes (those are bookkeeping markers, not real beliefs).

- **`_filter_by_topic(nodes, topic)`** — OR-keyword substring match on `"<id> <text>"` lowercased. Applied *before* depth/derived computation.

### Prompt-section builders

- **`_sample_beliefs(belief_ids, budget, rng)`** — reservoir-sampling-style uniform subset (`rng.sample`). Deterministic when `seed` is passed.

- **`_build_beliefs_section(...)`** — the most complex function (~150 lines). Branches:
  - `intra_cluster=True` → `cluster_beliefs_intra(...)` (focus on one cluster per round, rotating by `round_num`).
  - `cluster=True` → `cluster_beliefs(...)` (sample across clusters).
  - Otherwise → plain alphabetical + prefix grouping.
  - If `agents` present, allocates budget **proportionally** by agent size (with a floor of `max(5, ...)`), and separately renders agent groups + a `Local beliefs` group.
  - Returns `(section_text, cluster_stats_or_None)`. `cluster_stats` includes `n_clusters`, `cluster_sizes`, `embedding_model`, and optionally `focus_cluster` — these are forwarded into the final `stats` dict of `build_prompt`.

- **`_build_derived_section(nodes, derived, max_derived=300)`** — sorts derived nodes by *descending depth* so the deepest chains appear first, then truncates. For each node prints status (`[IN]`/`[OUT]`), depth, text, antecedents, and outlist (from `justifications[0]`, not the supporting index — a subtle inconsistency worth knowing).

### Parsing

- **`parse_proposals(response)`** — returns `list[dict]` with keys `kind` (`"derive"`/`"gate"`), `id`, `text`, `antecedents`, `unless`, `mode` (defaults `"all"`), `label`.
  - **New format first** (`### DERIVE id` with plain hyphen bullets, mode optional). If any matches, returns immediately.
  - **Old v0.9 format fallback** (`### DERIVE: \`id\`` with `**Antecedents**:` bold bullets). Kinds are inferred by looking near the header for the string `"GATE"` — a bit hacky but pragmatic.
  - Mode is *case-normalized to lowercase* (`"ALL"` → `"all"`); later `apply_proposals` converts to `any_mode = (mode == "any")`.

### Validation / application

- **`find_similar_out(proposal_id, nodes, threshold=0.5)`** — tokenizes the proposal ID and any `OUT` node ID on `-`/`:`, computes Jaccard overlap, returns matches ≥ threshold sorted desc. Used to **prevent re-proposing conclusions that were already derived and then retracted** — the system trusts retraction as an authoritative negative signal.

- **`validate_proposals(proposals, nodes)`** — returns `(valid, skipped)` where `skipped` is `list[(proposal, reason_str)]`. Rejects if:
  - any antecedent or `unless` ID is missing
  - ID already exists in the network
  - fewer than 2 antecedents
  - ID is too similar to any retracted belief (from `find_similar_out`)

- **`apply_proposals(valid, db_path="reasons.db")`** — calls `api.add_node(...)` per proposal with `source_type="derived"` and `any_mode` derived from `mode`. Returns `[(proposal, result_or_error_string), ...]` — **does not raise**; errors are stringified into the results list.

- **`write_proposals_file(valid, output_path)`** — writes Markdown in the exact `### DERIVE`/`### GATE` format that `parse_proposals` understands, so `reasons accept proposed-derivations.md` can re-parse it.

### `build_prompt(...)` — the public entry point

The main contract: given a `nodes` dict from `export_network`, produce `(prompt_text, stats_dict)`.

Pipeline:
1. `_filter_by_topic` if `topic`.
2. Compute `all_derived` (any node with justifications), `max_depth` via memoized `_get_depth`.
3. Pre-compute `referenced` set (all antecedents + outlists).
4. Apply flags: `premises_only` (drop nodes with justifications), `has_dependents` (keep only referenced nodes), `min_depth`/`max_depth_filter` (compute depth per node).
5. Recompute `derived` and `in_nodes` on the filtered set; recompute `max_depth` if filtering occurred (to avoid stale depth from pruned parents).
6. `_detect_agents`, build `domain_context` (explicit `domain` > agent list > empty), attach `cross_agent_task` if agents exist, build agent stats.
7. Build both sections with `_build_beliefs_section` / `_build_derived_section`.
8. `template.format(...)` — wraps `KeyError` (unknown placeholder) and `ValueError` (unbalanced braces) in clear user-facing `ValueError`s *only when a custom `prompt_template` was supplied*.

`stats` mirrors input flags plus actual counts larger than budget: `total_in`, `total_derived`, `max_depth`, `agents`, `agent_names`, and conditional keys `topic`, `min_depth`, `max_depth_filter`, `budget`, `sample`, `cluster`-related (`n_clusters`, `cluster_sizes`, `embedding_model`, optional `focus_cluster`).

---

## Patterns

- **Template + renderer separation**: `DERIVE_PROMPT` and optional `prompt_template` are pure strings; `build_prompt` is the only thing that `format`s them. Custom templates fail fast with descriptive errors.
- **Lazy imports** for heavy optional deps: `from .cluster import ...` is inside `_build_beliefs_section`, so `derive` can be imported without `sentence-transformers` installed.
- **Memoized DAG walk**: `_get_depth` receives a shared `memo` dict from callers; cycle-guarded by pre-inserting `0`.
- **Budget allocation**: proportional-to-population split per agent (with a `max(5, …)` floor), then leftover to non-agent nodes.
- **Fail-soft application**: `apply_proposals` returns per-item results, never raises; `validate_proposals` returns structured skip reasons rather than exceptions.
- **Backward-compatible parser**: two output formats supported; graceful degradation from new → old.
- **Round-robin via `round_num` / `focus_cluster`** — enables iterative derive loops where each round nudges the LLM toward a different domain cluster.
- **Symmetry with `reasons_lib/derive.py`** — mirrored module; changes here typically need mirroring there.

---

## Dependencies

**Imports from within the package:**
- `from . import api` → `api.add_node(...)` (the only write path)
- Inside functions: `.cluster.cluster_beliefs`, `.cluster.cluster_beliefs_intra`

**Standard library:** `random`, `re`, `defaultdict`, plus `subprocess`, `sys`, `pathlib.Path` which are **imported but not referenced in this file** (likely leftovers; worth pruning).

**Imported by** (`imported_by`):
- `reasons/api.py` — re-exports / wraps `build_prompt`/`parse_proposals` for the public API
- `reasons/cli.py` — orchestrates the derive/accept subcommands
- `reasons_lib/derive.py` — the mirrored copy
- `tests/test_derive.py`, `tests/test_derive_budget.py`, `tests/test_source_type.py`

---

## Flow

Typical CLI flow (`reasons derive`):

```
api.export_network(db)  →  nodes
    │
    ▼
build_prompt(nodes, domain=..., budget=..., sample=..., seed=..., cluster=...)
    │  filters + memoized depth + agent detection
    │  _build_beliefs_section(...) + _build_derived_section(...)
    │  template.format(...)
    ▼
(prompt, stats)  →  LLM (via reasons/llm.py)
    │
    ▼
parse_proposals(llm_response)  →  proposals
    │
    ▼
validate_proposals(proposals, nodes)
    ├─► valid   ──► apply_proposals(valid, db_path)     # auto-apply path
    │                └─► api.add_node(..., source_type="derived", any_mode=...)
    └─► skipped ──► (report)                              # logged, not fatal
                │
                └─► OR: write_proposals_file(valid, path) # human-review path
                        └─► marked format re-readable by parse_proposals,
                            then `reasons accept <file>`
```

`build_prompt` produces **two categories of prompt content simultaneously**: base/derived beliefs (for context) and the already-derived chains (so the LLM can propose depth N+1 chains). The LLM is instructed to only propose conclusions whose antecedents are existing belief IDs — the prompt primes this by emitting them as `` `belief-id` `` in backticks.

---

## Invariants

- **Every proposal must have ≥ 2 antecedents.** Enforced in `validate_proposals`. This is the definition of "derivation" in this codebase — anything with one antecedent is not allowed by the derive path.
- **Proposal IDs must be globally new.** `p["id"] in nodes` → skip `"already exists"`.
- **Antecedent IDs must resolve.** Missing antecedent or `unless` node → skip `"missing nodes: ..."`.
- **No conclusions whose ID overlaps an `OUT` belief.** `find_similar_out` Jaccard ≥ 0.5 → reject. This respects the retraction cascade as a deliberate negative signal, preventing thrashy re-derivation.
- **`_get_depth` returns 0 for non-derived nodes**; depth ≥ 1 for any node in `derived`. Cycle-safe via memo pre-insert.
- **`supporting_justification` is honored by `_get_depth`** but *ignored* by `_build_derived_section` (which uses `justifications[0]`). If they diverge, the printed depth and printed antecedents can refer to different justifications.
- **`mode` is stored lowercase internally** (`"all"` default). `apply_proposals` maps `mode == "any"` → `any_mode=True`.
- **Custom templates must be `str.format`-compatible.** Available placeholders: `beliefs_section`, `derived_section`, `total_in`, `total_derived`, `max_depth`, `domain_context`, `cross_agent_task`, `agents_stats`. Literal braces must be escaped as `{{`/`}}`.
- **Empty derived set renders as `"(No derived conclusions yet)"`**, not `""` — so the prompt always has that section populated.

---

## Error Handling

- **`build_prompt` custom-template errors** are wrapped: `KeyError` → descriptive `ValueError` listing all placeholders; `ValueError` (braces) → `ValueError` with a hint to escape braces. **Only when `prompt_template` is passed** — the default template silently trusts its own formatting.
- **`apply_proposals` never raises.** Per-proposal `try/except Exception` yields `(proposal, error_string)` on failure. Callers must inspect results.
- **`validate_proposals` never raises.** Returns `(valid, skipped)` with reason strings; the CLI decides whether to warn or abort.
- **`_get_depth` guards cycles** by temporarily writing `0` into `memo` before recursion — a cycle therefore reports depth 0 rather than blowing the stack.
- **Clustering failures bubble up** from `cluster.py` — `derive.py` does not catch them. If `sentence-transformers` is missing at call time, import errors surface; callers must ensure `cluster`/`intra_cluster` are only set when clustering deps are installed.
- **`parse_proposals` returns `[]` silently** on no matches — no exception, which is intentional (LLM output is untrusted).

---

## Topics to Explore

- [file] `reasons/cli.py` — Where `build_prompt` / `parse_proposals` / `apply_proposals` are wired together for the `derive` and `accept` subcommands; also shows how `prompt_template` and budget flags are surfaced.
- [function] `reasons/cluster.py:cluster_beliefs` — The semantic sampler invoked by `_build_beliefs_section`; understanding its `cluster_stats` shape and caching is required to debug budget distribution.
- [file] `reasons/api.py` — `api.add_node` and `api.export_network` are the read/write boundary; the shape of the `nodes` dict (fields `text`, `truth_value`, `justifications[*].antecedents/outlist`) is defined there.
- [diff] `reasons/derive.py` vs `reasons_lib/derive.py` — These are mirrored; confirm structural drift before changing either.
- [general] `outlist-gate-semantics` — How GATE conclusions flip IN/OUT as their `unless` nodes change; essential for understanding why `find_similar_out` rejects proposals.

---

## Beliefs

- `derive-requires-cluster-module-for-clustering` — When `cluster` or `intra_cluster` is true, `_build_beliefs_section` lazily imports `reasons/cluster.py`; the module must be installed or the derive call fails at runtime.
- `parse-proposals-favors-new-format` — If any `### DERIVE <id>` line matches the new regex, `parse_proposals` returns those matches and never falls back to the old v0.9 format.
- `validate-proposals-rejects-ids-similar-to-out-beliefs` — A proposal whose ID has Jaccard ≥ 0.5 token overlap with any `OUT` node is skipped, preventing re-derivation of retracted conclusions.
- `apply-proposals-never-raises` — `apply_proposals` catches every exception per proposal and returns it as a string in the results list; callers must inspect results to detect failures.
- `build-prompt-uses-supporting-justification-for-depth` — `_get_depth` consults `supporting_justification` when valid, while `_build_derived_section` prints `justifications[0]`, so displayed antecedents may differ from the ones that determined depth.
