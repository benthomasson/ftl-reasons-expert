---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Where `metadata["beliefs_type"]` is populated (`import_beliefs`, `import_agent`) and how those values map to the static score tiers.

## Where `metadata["beliefs_type"]` is populated

`beliefs_type` is **not computed during scoring**. Import code stores a string in node metadata, and the entrenchment-scoring code later reads that string and maps it into a static additive tier via a `type_scores` dictionary.

### `import_beliefs`

- `parse_beliefs()` parses markdown claim headers with a regex like:
  `^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)`
- The third capture group becomes `claim["type"]`.
- `import_into_network()` then copies that value into metadata:
  - `reasons/import_beliefs.py:248` — `metadata["beliefs_type"] = claim["type"]`
- So the value is whatever text followed the status in the markdown header, e.g. `OBSERVATION`, `DERIVED`, `WARNING`, etc. There is no validation or normalization at import time.
- The same assignment also appears in the PostgreSQL import path:
  - `reasons/pg.py:2462` — `metadata["beliefs_type"] = claim["type"]`

### `import_agent`

- Markdown imports go through `_normalize_markdown()` in `reasons/import_agent.py`.
- For each parsed claim it does:
  - `reasons/import_agent.py:108` — `meta["beliefs_type"] = c["type"]`
- That assignment is guarded by `if c["type"]:`, so markdown agent imports only set `beliefs_type` when the parsed type is non-empty.
- JSON agent imports go through `_normalize_json()`, which does:
  - `meta = dict(ndata.get("metadata", {}))`
- So JSON imports **preserve** `beliefs_type` if it already exists in the JSON metadata; they do not synthesize it from another field.

## How those values map to static score tiers

Entrenchment scoring happens later, in the network layer.

### In-memory network scoring

`reasons/network.py` around `compute_entrenchment`:

- `reasons/network.py:321` — `btype = node.metadata.get("beliefs_type", "").upper()`
- `reasons/network.py:322` — starts a `type_scores = { ... }` dictionary
- `reasons/network.py:329` — `score += type_scores.get(btype, 20)`

So the mapping is:

1. Read `node.metadata["beliefs_type"]`.
2. Uppercase it.
3. Look it up in `type_scores`.
4. Add the matching score.
5. If missing or unknown, add the fallback value `20`.

### PostgreSQL scoring

`reasons/pg.py` has the equivalent logic:

- `reasons/pg.py:3361` — `btype = meta.get("beliefs_type", "").upper()`
- `reasons/pg.py:3362` — starts `type_scores = { ... }`
- `reasons/pg.py:3369` — `score += type_scores.get(btype, 20)`

So PostgreSQL-backed scoring uses the same pattern: uppercase the stored type, look it up in a static tier dictionary, and fall back to `20` for unknown/missing values.

## What is missing from the observations

The exact `type_scores` mappings are **not visible** in the provided snippets:

- `reasons/network.py:322` shows `type_scores = {` but not the dictionary entries before line `329`.
- `reasons/pg.py:3362` shows the same gap before line `3369`.

The observations also show that tests use `OBSERVATION`, `DERIVED`, and `WARNING` as values, but they do not show the numeric tier values for those types. To fully answer “which value maps to which score”, inspect the omitted lines in `reasons/network.py` and `reasons/pg.py`.

## Topics to Explore

- [file] `reasons/network.py` — Contains `compute_entrenchment`, the `type_scores` dictionary, and the exact type-to-tier mapping.
- [file] `reasons/pg.py` — Contains the PostgreSQL-parallel entrenchment scoring and `type_scores` dictionary.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Produces `claim["type"]` from the markdown header regex.
- [function] `reasons/import_agent.py:_normalize_markdown` — Copies parsed markdown `type` into normalized claim metadata.
- [general] `beliefs-type-score-mapping` — The exact numeric tier values and fallback behavior require inspecting the omitted `type_scores` dictionary entries.

## Beliefs

- `import-beliefs-populates-beliefs-type-from-claim-type` — `reasons/import_beliefs.py:248` assigns `metadata["beliefs_type"] = claim["type"]`.
- `import-agent-markdown-sets-beliefs-type-only-when-nonempty` — `_normalize_markdown()` in `reasons/import_agent.py` sets `meta["beliefs_type"]` only if `c["type"]` is truthy.
- `import-agent-json-preserves-existing-metadata` — `_normalize_json()` copies the existing `metadata` dict from JSON nodes.
- `entrenchment-scoring-uppercases-beliefs-type` — Both `reasons/network.py:321` and `reasons/pg.py:3361` uppercase `beliefs_type` before lookup.
- `unknown-beliefs-type-defaults-to-20` — The scoring lookup uses `type_scores.get(btype, 20)` in both network and PostgreSQL paths.
