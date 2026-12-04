---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: The pipeline in `reasons/derive.py` that samples IN beliefs, builds `_build_derived_section`, and turns LLM proposals back into GATE/DERIVE justifications with `label`

# The derive pipeline in `reasons/derive.py`

## 30-second overview

The pipeline is a loop: **select a slice of the network → render it into a prompt → parse the LLM's `### DERIVE …` / `### GATE …` blocks back into structured proposals → validate → apply as real SL and outlist justifications**. Sampling is what makes it fit in a context window; `_build_derived_section` gives the model "what has already been built" so it stops duplicating work; `parse_proposals` / `validate_proposals` / `apply_proposals` form the trust boundary between free-text LLM output and the RMS.

---

## 1. Sampling IN beliefs — `_build_beliefs_section`

Defined just after `_sample_beliefs` in `reasons/derive.py` (~line 131). Called by `build_prompt`.

**Filtering step (always):**

```python
in_nodes = {k: v for k, v in nodes.items()
            if v.get("truth_value") == "IN" and k not in derived}
```

Only nodes that are currently `IN` and are **not** derived conclusions qualify. Derived conclusions are rendered separately by `_build_derived_section`, so this is a clean division of labor.

**Four selection strategies**, evaluated in this order:

| Trigger | Path | Helper |
|---|---|---|
| `intra_cluster=True` | one semantic cluster per round (rotates with `round_num`) | `cluster.cluster_beliefs_intra` |
| `cluster=True` | spread budget across clusters | `cluster.cluster_beliefs` |
| `sample=True` | random subset per group | `_sample_beliefs` |
| otherwise | alphabetical truncation | inline |

`_sample_beliefs(belief_ids, budget, rng)` is essentially `rng.sample(belief_ids, budget)` when `len > budget` — a uniform random subset, reproducible from `seed` (`rng = random.Random(seed)`).

**Budget allocation when agents exist:**

`_detect_agents` (line ~100) splits node IDs on `:` and skips `:<agent>:active` premise nodes. In `_build_beliefs_section`:

- Non-cluster path (the important branch): for each agent, `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))`. Agents are processed tallest-first.
- `count` accumulates **once per agent**, then locals get `remaining = max(5, max_beliefs - count)`.
- A **regression test in `tests/test_derive_budget.py`** documents why: `count += len(belief_ids)` used to sit inside the per-belief loop, making `count` grow N² and starve the local bucket down to the floor of 5. The tests pin this — e.g. `test_six_beliefs_one_agent` asserts `local_shown == 15`.

**Output format** groups the worked-on subset under `### Agent: name` / `### Local beliefs` headers with `(N beliefs, showing M)` counts. Those headers are parsed by the tests' `_count_agent_shown` / `_count_local_shown` helpers, so changes to the header format will break tests.

Return shape: `(section_text, cluster_stats)` — `cluster_stats` is `None` on the non-cluster path.

---

## 2. Building `_build_derived_section` (line 351)

Signature: `_build_derived_section(nodes, derived, max_derived=300)`. Called once from `build_prompt` at line 537:

```python
derived_section = _build_derived_section(nodes, derived, max_derived=budget)
```

Note: uses the same `budget` as the beliefs section — so the prompt's cost is roughly `2 × budget` entries (beliefs + derived).

**Depth-first ordering.** The loop iterates:

```python
for k in sorted(derived, key=lambda x: -_get_depth(x, nodes, derived, memo)):
```

`_get_depth` (line 74) memoizes and cycle-guards. Crucially, it honors `supporting_justification` — if that index is set, it uses only that justification; otherwise all justifications. This means depth reflects the *justification that is currently in play*, not the set.

**Rendering per node:**

```
#### [IN|OUT] depth-N: `belief-id`
<text truncated to 150 chars>
- Antecedents: a, b, c
- Unless: x, y                 # only if outlist non-empty
```

**Truncation:** once `count >= max_derived`, it appends `… (K more derived conclusions omitted)` and breaks — tested by `test_build_derived_section_cap` (line 448) with `max_derived=3`.

**Empty case:** returns the literal string `"(No derived conclusions yet)"`, which the prompt (`DERIVE_PROMPT` in the constants) expects.

**Caveat worth flagging:** the display reads `justs[0]` — the *first* justification regardless of `supporting_justification`. If a node has multiple justifications (e.g. from an `ANY` proposal that fanned out into N single-antecedent justifications, see below), the prompt shows only the first one's antecedents. `_get_depth` is smarter than the display here; that asymmetry is not enforced by tests but is a latent inconsistency.

---

## 3. Parsing, validating, and applying proposals

### `parse_proposals(response)`

The prompt in `DERIVE_PROMPT` documents the **new v0.10+ format**:

```
### DERIVE belief-id-in-kebab-case
<one-line claim text>
- Antecedents: <comma-separated IDs>
[ - Unless: <comma-separated IDs> ]      # GATE only
[ - Mode: ALL|ANY ]
- Label: <brief justification rationale>
```

`parse_proposals` uses a single multi-line regex:

```python
r"### (DERIVE|GATE) (\S+)\n"
r"(.+?)\n"
r"- Antecedents: (.+?)\n"
r"(?:- Unless: (.+?)\n)?"
r"(?:- Mode: (ALL|ANY)\n)?"
r"- Label: (.+?)(?:\n|$)"
```

Group map:

| Group | Field | Notes |
|---|---|---|
| 1 | `kind` | lowercased → `"derive"` or `"gate"` |
| 2 | `id` | `.strip("`")` removes optional markdown backticks |
| 3 | `text` | stripped |
| 4 | `antecedents` | `split(",")` then strip backticks |
| 5 | `unless` | optional; GATE outlist |
| 6 | `mode` | `"all"` default when absent — tested by `test_parse_proposals_mode_defaults_all` |
| 7 | `label` | free-text rationale |

`- Mode:` and `- Unless:` are optional. `- Label:` is **mandatory** — a proposal without a label won't match the regex and is silently dropped. That's a real failure mode: an LLM that omits `- Label:` produces zero proposals with no error.

**Fallback to v0.9 format.** If the new regex finds nothing, an `old_pattern` handles `### DERIVE: \`id\`` and `### GATE (outlist): \`id\`` with `- **Antecedents**:` / `- **Label**:` styled bullets. Kind is inferred by scanning ±30 chars around the match for `"GATE"` — a heuristic.

Every proposal carries `mode` on the new path (defaults to `"all"`), but the old path builds the dict *without* a `mode` key — callers downstream must treat missing `mode` as `all`.

### `validate_proposals(proposals, nodes)`

Confirmed by the tests (`test_validate_proposals_*`), it returns `(valid, skipped)` where skipped is `(proposal, reason)` pairs. Rules observed:

1. **Antecedents must exist** in `nodes` — e.g. `"nonexistent"` becomes a skip reason containing the id.
2. **At least 2 antecedents** — singles and empties are dropped with `"at least 2 antecedents"` in the reason. This matches the prompt rule "Each proposed conclusion must have at least 2 antecedents".
3. **ID must not already exist** — otherwise `"already exists"`.

### `apply_proposals(proposals, db_path)`

Returns `[(proposal, result_dict), …]`. Behavior pinned by tests:

- **DERIVE**: `api.add_node(proposal["id"], proposal["text"], sl=antecedents_joined, label=proposal["label"], …)`. Result dict has `truth_value` populated.
- **GATE**: same call plus `unless=` the outlist. `test_apply_proposals_with_gate` proves the semantics: with the blocker `fact-c` IN, the gated node is **OUT**; retracting `fact-c` flips it **IN**.
- **`mode: any`**: fans out into **N justifications, each with exactly one antecedent** — `test_apply_proposals_any_mode` asserts `len(node["justifications"]) == 2` and `all(len(j["antecedents"]) == 1 ...)`. Retracting one antecedent leaves the node IN via the other justification. That's how ANY is expressed in the underlying SL model, which natively treats multiple justifications as OR.
- **`mode: all`** (or missing): a single justification listing all antecedents — retracting any one cascades OUT.

### Where `label` goes

The `label` field parsed from group 7 is passed straight through to `api.add_node(..., label=...)` and persisted on the node. The import-agent fixture in `tests/test_derive.py` confirms this pattern by setting `label="imported from agent: agent-a"` — labels are just human-readable provenance strings on the node, not part of the reasoning itself. The prompt explicitly calls it the "justification rationale", so downstream tooling treating it as a comment-like field is intended.

---

## What the observations don't show

To go deeper than this walkthrough, you'd need the actual bodies of:

- `validate_proposals` and `apply_proposals` — only their behavior via tests is visible (implementation is past line 500 of `derive.py`).
- `_tokenize_id`, `_jaccard`, `find_similar_out` — imported by `tests/test_derive.py` but never shown. `find_similar_out` sounds like a dedup helper for near-miss OUT nodes; `_jaccard` suggests token-set similarity.
- Lines 500–697 of `derive.py` (the CLI / `main` / round-loop driver).
- The `cluster.py` module providing `cluster_beliefs_intra` / `cluster_beliefs`.

## Topics to Explore

- [function] `reasons/derive.py:apply_proposals` — The exact `api.add_node` call including how `mode: any` is decomposed into N single-antecedent justifications; the tests confirm the shape but not the implementation.
- [function] `reasons/derive.py:find_similar_out` — Purpose unclear from the observations; likely a dedup step before proposals are applied, worth reading before modifying the apply loop.
- [file] `reasons/cluster.py` — `cluster_beliefs` and `cluster_beliefs_intra` provide the semantic-clustering sampling strategies; needed if you want to debug "why did this round pick that subset".
- [file] `tests/test_derive_budget.py` — The regression story for the N² → N counting bug inside `_build_beliefs_section`; the exact proportional-budget arithmetic is documented in the docstrings.
- [general] `supporting-justification-vs-display` — `_get_depth` honors `supporting_justification` but `_build_derived_section` reads `justs[0]`; understanding whether this is deliberate (display is intentionally conservative) or a latent bug requires reading `reasons/api.py`.

## Beliefs

- `_build_beliefs_section-filters-to-IN-and-excludes-derived` — The beliefs section exclusively draws from nodes whose `truth_value == "IN"` and which are not keys in `derived`, keeping premises/conclusions separation clean in the prompt.
- `_build_derived_section-requires-_get_depth-for-ordering` — The derived section sorts by `-_get_depth(...)`, so derived conclusions appear deepest-first in the prompt, giving the model a "what is already high-level" view.
- `parse_proposals-requires-label-field` — The v0.10 regex requires a `- Label:` line; a proposal block missing it is silently dropped rather than raising.
- `mode-any-maps-to-n-single-antecedent-justifications` — When applying a `mode: any` proposal, the node is created with N justifications of one antecedent each, so retraction of any single antecedent leaves the node IN.
- `_build_derived_section-displays-justs-0-not-supporting-justification` — Unlike `_get_depth`, the display path reads `justs[0]["antecedents"]` unconditionally, so nodes with multiple justifications display the first one regardless of which is currently supporting.
