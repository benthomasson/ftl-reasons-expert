---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Search for any validation or normalization that restricts `truth_value` to `"IN"`/`"OUT"` across loaders, importers, and mutations.

## Bottom line

The observed code does **not** contain a central validator or normalizer that enforces `truth_value ∈ {"IN", "OUT"}`. Instead, `truth_value` is treated as a plain string, written as `"IN"`/`"OUT"` by mutation methods, and compared against those exact literals in many read paths. There are a couple of partial restrictions in import paths, but they are not universal.

## What the observations show

### 1. The node model only documents the intended values

In `reasons/__init__.py:35`:

```python
truth_value: str = "IN"  # IN or OUT
```

That is a default plus a comment. No observed `__post_init__`, enum, property setter, or validation method restricts the field to those two strings.

### 2. The `beliefs.md` importer restricts claim status, not directly `truth_value`

`reasons/import_beliefs.py:parse_beliefs` parses headers with:

```python
re.match(r"^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)", line)
```

So that loader restricts the markdown claim header status to `IN`, `OUT`, or `STALE`. The module docstring says `STALE` and `OUT` claims map to OUT nodes, while `IN` claims map to premises or justified nodes. This is a partial normalization from claim status to node truth, but it is not a general `truth_value` validator.

Caveat: the returned `read_import_beliefs` content only includes the first 200 lines. The rest of `import_into_network` is not shown.

### 3. The agent importer normalizer checks exact `"IN"`/`"OUT"` values

`reasons/import_agent.py` contains:

- `_normalize_markdown` at `import_agent.py:95`
- `_normalize_json` at `import_agent.py:131`

Visible normalization logic in `_normalize_json` does:

```python
nodes = {k: v for k, v in nodes.items() if v.get("truth_value") == "IN"}  # line 135
...
is_out = ndata.get("truth_value") == "OUT"  # line 141
```

This is exact-match filtering and detection, not case-insensitive coercion or validation. A value like `"in"` or `"maybe"` would not equal `"IN"` or `"OUT"` in these checks.

Other import/mutation paths in `import_agent.py` also assume exact literals:

- `import_agent.py:312` assigns `"OUT"`
- `import_agent.py:414-415` checks `!= "OUT"` and assigns `"OUT"`
- `import_agent.py:429` checks `== "OUT"`
- `import_agent.py:468` assigns `"OUT"`
- `import_agent.py:474` checks `== "IN"`
- `import_agent.py:486` checks `== "OUT"`
- `import_agent.py:495` checks `!= "OUT"`

Again, these are not validation gates. They rely on callers already using the expected strings.

### 4. Network mutations write only `"IN"` or `"OUT"` in the visible lines

`reasons/network.py` has the expected mutation behavior:

- `network.py:140`: `node.truth_value = self._compute_truth(node)`
- `network.py:143`: `node.truth_value = "IN"`
- `network.py:168`: `node.truth_value = "OUT"`
- `network.py:193`: `node.truth_value = "IN"`

It also reads the value with exact checks:

- `network.py:162`: `if node.truth_value == "OUT":`
- `network.py:190`: `if node.truth_value == "IN":`
- `network.py:354`: `if node.truth_value != "IN":`
- `network.py:410`: `all_in = all(self.nodes[nid].truth_value == "IN" for nid in node_ids)`
- `network.py:689-690`: checks `!= "IN"` then assigns `"IN"`

The implementation of `_compute_truth` at `network.py:140` is not included in the observations, so we cannot verify whether that helper returns only `"IN"`/`"OUT"`. The visible mutation methods themselves do not validate incoming node state before setting the field.

### 5. The SQLite schema does not enforce the values

In `reasons/storage.py`, the `nodes` table schema declares:

```sql
truth_value TEXT NOT NULL DEFAULT 'IN'
```

There is no observed `CHECK (truth_value IN ('IN', 'OUT'))` constraint. So at the persistence layer, arbitrary text can be stored in that column. The full `Storage.save()` and load paths are not included in the observations, so there could be Python-side validation there, but it is not visible in the provided snippet.

### 6. Downstream code often filters by exact `"IN"` and assumes non-`"OUT"` means not retracted

Many consumers use exact equality:

- `reasons/contradictions.py:141`, `:147`, `:206`, `:212` check `== "IN"`
- `reasons/derive.py:208`, `:498` check `== "IN"`
- `reasons/derive.py:613` checks `!= "OUT"`
- `reasons/export_card.py:54` checks `== "IN"`
- `reasons/export_markdown.py:49` sorts by `truth_value != "IN"`

There are also hints that missing values are tolerated rather than validated:

- `reasons/derive.py:365`: `status = nodes[k].get("truth_value", "?")`

So malformed or missing values may silently behave as non-`"IN"` or non-`"OUT"` rather than being rejected.

## Missing evidence / caveats

- The `truth_value` search reports `total_count: 973` but only shows a small subset of matches. It is therefore likely truncated.
- The full bodies of `reasons/import_agent.py:_normalize_json`, `reasons/import_agent.py:_normalize_markdown`, `reasons/import_beliefs.py:import_into_network`, `reasons/storage.py:Storage.save`, and `reasons/network.py:_compute_truth` are not in the observations.
- The `search_in_out_literals_in_reasons` result is `0` even though explicit `"IN"`/`"OUT"` matches are shown elsewhere. That looks like a bad regex escaping/search issue and should not be treated as evidence that no literals exist.

## Topics to Explore

- [file] `reasons/import_agent.py` — Read the full `_normalize_json` and `_normalize_markdown` bodies to confirm whether they reject or coerce invalid `truth_value` values or only filter exact matches.
- [function] `reasons/import_beliefs.py:import_into_network` — Verify how `IN`/`OUT`/`STALE` claim statuses are mapped to `Node.truth_value`.
- [file] `reasons/storage.py` — Inspect `Storage.save()` and load methods for Python-side validation that the schema does not enforce.
- [function] `reasons/network.py:_compute_truth` — Confirm whether computed truth values are guaranteed to be exactly `"IN"` or `"OUT"`.
- [general] `truth-value-invariant-audit` — Search for all assignments, coercions, and tests involving `truth_value` to determine whether malformed values can enter or persist.

## Beliefs

- `truth-value-has-no-central-validator` — No observed function explicitly coerces or rejects `truth_value` values outside the exact strings `"IN"` and `"OUT"`.
- `storage-schema-allows-arbitrary-truth-value-text` — The SQLite schema declares `truth_value TEXT NOT NULL DEFAULT 'IN'` without a `CHECK` constraint restricting it to `IN`/`OUT`.
- `import-agent-normalization-uses-exact-in-out-checks` — `_normalize_json` checks exact `"IN"` and `"OUT"` values at `reasons/import_agent.py:135` and `:141`, rather than validating or coercing other spellings.
- `beliefs-importer-restricts-claim-status-not-truth-value` — `parse_beliefs` restricts markdown claim headers to `IN`/`OUT`/`STALE`, with `STALE`/`OUT` documented as mapping to OUT nodes.
- `network-mutations-write-only-in-or-out` — Visible network mutation paths assign only `"IN"` or `"OUT"` at `reasons/network.py:143`, `:168`, and `:193`.
