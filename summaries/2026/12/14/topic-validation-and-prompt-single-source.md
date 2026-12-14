---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Check whether validation and prompt rendering can share one helper so both consume the same canonical dictionaries.

## Direct answer

**Partially yes, but the two concerns should not be fused into one helper.** The code shows prompt rendering is fragmented across at least four modules, each re-implementing a "resolve a node id into its text/justification/dependent view" traversal. Validation is a different concern: `validate_proposals` (`reasons/derive.py:622`) takes `proposals, nodes` and checks structural referential integrity, not prose. The sharable artifact is a **canonical node-view dict** (id → resolved view), not a "validation+render" monolith. Rendering helpers should consume that view; validation should consume the same raw node dict but for a different purpose.

## Evidence from the code

### 1. The validation surface is small and structural, not prose-oriented
- Exact symbol search for `validate` returned **0 definitions** — meaning there is no general-purpose `validate()` entry point, only context-specific validators.
- The real validation entry points are:
  - `validate_proposals(proposals, nodes)` — `reasons/derive.py:622`, called from `reasons/cli.py:1784` and `reasons/cli.py:1985`. It takes the proposal list and the raw `nodes` dict and returns `(valid, skipped)`.
  - `_validate_refs(cur, justifications)` — `reasons/pg.py:3654`, a DB-level referential check.
  - `apply_proposal` re-validation against live state — `reasons/api.py:6445`, documented as "Re-validates against the live network to detect drift."
- None of these require rendering a belief as prose.

### 2. The rendering surface is duplicated across four files
Each rendering site independently walks `nodes` and re-derives the same facts:
- `reasons/propose_update.py:format_belief_for_update` (~line 95+): emits `text`, `truth_value`, `source`, `source_url`, `metadata.stale_reason`, then loops `justifications[*].antecedents` and `.outlist` resolving each id through `nodes.get(ant_id)`, then appends `dependents`.
- `reasons/contradictions.py:format_beliefs_for_contradiction_check` (line 49) + `CONTRADICTION_PROMPT.format` (lines 168, 244).
- `reasons/derive.py:_build_beliefs_section` (line 189) and `_build_derived_section` (line 352), both feeding `build_prompt` (line 438).
- `reasons/ask.py:build_simple_prompt` (102), `build_ask_prompt` (130), `build_final_prompt` (156), plus the `FTS_RAG_PROMPT.format` (327) and `MERGE_PROMPT.format` (333) call sites.

The antecedent/outlist/dependent resolution logic (`nodes.get(id) → text or "(not found)"`) is identical in `propose_update.format_belief_for_update` and `contradictions.format_beliefs_for_contradiction_check`, and almost certainly in `derive._build_beliefs_section` and whatever builds `beliefs_context` in `ask.py`.

### 3. There are two competing canonical dictionary shapes
- **Import-time canonical claim** — `reasons/import_agent.py:_normalize_markdown` / `_normalize_json`. The file's own comment declares the shape explicitly: `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}` with `raw_justifications = [{type, antecedents, outlist, label}]` and **unprefixed** ids. Note the boolean `is_out` (not `truth_value`) and `raw_justifications` (not `justifications`).
- **Runtime node dict** — consumed by `propose_update`, `contradictions`, `derive`, and `ask`. Uses `truth_value`, `justifications`, `dependents`, optional `source_url`. This is the shape `validate_proposals(proposals, nodes)` and `_validate_refs` operate on (per the `nodes: {node_id: text} dict` docstring in `reasons/cluster.py:47`).

These two canonical forms are **not the same**, so a naive "one helper" would have to normalize first.

## Where a shared helper actually fits

The clean seam is a **canonical node view** — a function like `get_belief_view(node_id, nodes) -> dict` returning:

```
{
  id, text, truth_value, source, source_url, metadata,
  premises: [ {id, text} ],          # resolved antecedents per justification
  unless:   [ {id, text} ],          # resolved outlist
  justifications: [ {type, antecedents, outlist, label} ],
  dependents: [ {id, text} ],
  is_premise: bool,                  # justifications empty
  missing_refs: [id, ...],           # antecedents/outlist/dependents not found
}
```

Then:
- **Rendering** (all four prompt builders) consumes `get_belief_view` and only owns the *format* (markdown for propose_update, flat list for contradictions, compact section for derive, `beliefs_context` for ask).
- **Validation** (`validate_proposals` at `derive.py:622`, `_validate_refs` at `pg.py:3654`, `apply_proposal` drift check at `api.py:6445`) consumes `missing_refs` from the same view rather than re-walking `antecedents`/`outlist` manually.

What should **not** be unified: the prompt templates. `PROPOSE_UPDATE_PROMPT`, `CONTRADICTION_PROMPT`, `FTS_RAG_PROMPT`, `MERGE_PROMPT`, and the `derive`/`ask` builders have genuinely different output schemas (proposal JSON array, contradiction list, `format(...)` interpolation with `context`/`question`). Coupling them would force a lowest-common-denominator template.

## What the observations do not show

These are the key gaps that make a definitive answer impossible from the snapshot alone:

1. **Bodies of `validate_proposals` (`derive.py:622`), `_validate_refs` (`pg.py:3654`), and `apply_proposal` (`api.py:6445`).** Without them we cannot confirm whether validation already reads `nodes` structure or does its own id-set checks.
2. **`format_beliefs_for_contradiction_check` body (`contradictions.py:49`)** — only the docstring is visible.
3. **`_build_beliefs_section` body (`derive.py:189`)** and `_build_derived_section` (`derive.py:352`) — only docstrings visible.
4. **Whatever builds `beliefs_context` in `ask.py`** (before line 102) — not included in `grep_prompt_rendering` matches, so this is inferred.
5. **The `node.get(...)` shape used by `network.py`** — whether dependents is a `set`, `list`, or dict, and whether `justifications` are `Justification` dataclasses or raw dicts (propose_update treats them as dicts, but `import_agent._build_justifications` creates `Justification` objects).
6. **`reasons/llm.py` is irrelevant** to this question — the `read_llm_file` payload is a CLI/API invocation layer and does not participate in rendering or validation.

## Topics to Explore

- [function] `reasons/derive.py:validate_proposals` — Confirm whether it already iterates `nodes` refs or relies on an id-set membership check; determines if `missing_refs` from a shared view replaces existing logic or augments it.
- [function] `reasons/pg.py:_validate_refs` — The DB-side referential check; is it the same contract as `validate_proposals`, and could both consume a shared "unresolved refs" view?
- [function] `reasons/contradictions.py:format_beliefs_for_contradiction_check` — The flat-list renderer; compare its antecedent/outlist walk against `propose_update.format_belief_for_update` to quantify duplication.
- [file] `reasons/network.py` — Source of the runtime node dict shape (`truth_value`, `justifications`, `dependents`); needed to design the canonical view's field names before touching `import_agent._normalize_*`.
- [general] `ask-beliefs-context-builder` — The unseen code in `reasons/ask.py` (before line 102) that constructs `beliefs_context`; likely the fourth duplicator and a key consumer of the proposed shared view.

## Beliefs

- `propose-update-and-contradictions-duplicate-node-traversal` — `format_belief_for_update` (`propose_update.py`) and `format_beliefs_for_contradiction_check` (`contradictions.py:49`) both resolve antecedents/outlist ids through the same `nodes.get(...)` pattern with identical `(not found)` fallback.
- `import-agent-canonical-dict-differs-from-runtime-node-dict` — `_normalize_markdown`/`_normalize_json` emit `is_out` + `raw_justifications` with unprefixed ids, while runtime consumers (`propose_update`, `contradictions`, `derive`) read `truth_value` + `justifications` — the two "canonical" shapes are not interchangeable.
- `validate-proposals-is-structural-not-prose` — `validate_proposals(proposals, nodes)` (`derive.py:622`) is invoked with the raw `nodes` dict from `cli.py:1784` and `cli.py:1985`, and no prompt template is passed into it, so any shared helper must expose resolution data rather than formatted text.
- `prompt-templates-are-not-shareable` — Five distinct templates (`PROPOSE_UPDATE_PROMPT`, `CONTRADICTION_PROMPT`, `FTS_RAG_PROMPT`, `MERGE_PROMPT`, and the `ask`/`derive` builders) have incompatible output schemas, so unification belongs at the node-view layer, not the template layer.
- `apply-proposal-revalidates-against-live-state` — `api.py:6445` documents that accepting a pending proposal re-validates against the live network to detect drift, making it the third validation consumer of the same `nodes` shape.
