---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Function: _normalize_markdown in reasons/import_agent.py

## Purpose

`_normalize_markdown` converts the markdown belief format produced by `parse_beliefs` into the shared “normalized claim” shape consumed by the import/sync machinery.

It exists because this module supports two input formats — markdown and JSON — but the rest of the import/sync pipeline should not care which format was used. Both `_normalize_markdown` and `_normalize_json` produce claim dictionaries with the same core keys:

```python
{
    "id",
    "text",
    "is_out",
    "source",
    "source_hash",
    "date",
    "metadata",
    "raw_justifications",
}
```

The markdown path intentionally has different semantics from JSON: `OUT`/`STALE` markdown claims are normalized with no justifications, while JSON can preserve full justifications on OUT nodes.

## Contract

### Preconditions

- `beliefs_text` must be valid markdown input for `parse_beliefs`.
- `parse_beliefs(beliefs_text)` must return a list of mappings containing at least:
  - `id`
  - `text`
  - `status`
  - `type`
  - `depends_on`
  - `source`
  - `source_hash`
  - `date`
- `status` is expected to use exact values such as `"IN"`, `"OUT"`, or `"STALE"`.
- `depends_on` is expected to be an iterable of claim IDs.
- `unless`, if present, is expected to be an iterable of claim IDs. If missing, it defaults to `[]`.

### Postconditions

- Returns a new list of normalized claim dictionaries.
- Each returned claim has:
  - `id`: unprefixed source claim ID.
  - `text`: claim text.
  - `is_out`: `True` iff status is exactly `"STALE"` or `"OUT"`.
  - `source`, `source_hash`, `date`: copied from parsed claim.
  - `metadata`: empty or containing `beliefs_type` when the parsed claim has a truthy `type`.
  - `raw_justifications`: either:
    - `[]` when `is_out` is `True`, or
    - a single-element list containing one `"SL"` justification with filtered `antecedents`, filtered `outlist`, and `label=None`.
- All IDs appearing in `raw_justifications["antecedents"]` and `["outlist"]` are members of the post-filter claim set.
- No agent prefixing is applied here. Prefixing happens later in `_build_justifications`.
- No agent kill-switch `outlist` is added here. That also happens later in `_build_justifications`.

### Important invariants

For every returned claim:

```python
len(claim["raw_justifications"]) == 0 if claim["is_out"] else 1
```

More precisely:

- `is_out=True` → `raw_justifications == []`
- `is_out=False` → `raw_justifications == [{"type": "SL", ...}]`

Also, when `only_in=True`, all retained claims have status exactly `"IN"`, so all returned claims have `is_out=False`.

## Parameters

### `beliefs_text`

The markdown text to parse.

Expected type: `str`.

Edge cases:

- Empty text is likely handled by `parse_beliefs` as zero claims, producing `[]`.
- `None` is not handled; it will fail inside `parse_beliefs` or earlier.
- The function does not read from disk. The caller must already have loaded the file.

### `only_in`

Boolean-ish filter.

Expected type: `bool`, default `False`.

Behavior:

- If falsy, all parsed claims are retained.
- If truthy, only claims whose `status == "IN"` are retained.
- Comparison is exact and case-sensitive.
- Any truthy non-bool value would also trigger filtering because the code uses `if only_in:`.

When filtering is active, `claim_ids` is computed after filtering. Therefore, references from retained claims to filtered-out claims are silently dropped.

## Return Value

Returns a `list[dict]`.

Example normalized claim:

```python
{
    "id": "belief-1",
    "text": "Some claim text",
    "is_out": False,
    "source": "beliefs.md",
    "source_hash": "abc123",
    "date": "2025-01-01",
    "metadata": {"beliefs_type": "fact"},
    "raw_justifications": [
        {
            "type": "SL",
            "antecedents": ["belief-0"],
            "outlist": ["belief-2"],
            "label": None,
        }
    ],
}
```

For an `OUT` or `STALE` claim:

```python
{
    "id": "belief-2",
    "text": "Some retracted claim",
    "is_out": True,
    "source": "beliefs.md",
    "source_hash": "def456",
    "date": "2025-01-02",
    "metadata": {},
    "raw_justifications": [],
}
```

The caller must handle:

- An empty list.
- The absence of `source_url`. Markdown normalization does not include it, unlike JSON normalization. Downstream callers use `claim.get("source_url", "")`, so this is tolerated.
- Unprefixed IDs. The caller must not assume `agent_name:` prefixes yet.

## Algorithm

Step by step:

1. Parse markdown beliefs:

   ```python
   claims = parse_beliefs(beliefs_text)
   ```

2. Optionally filter to only `IN` claims:

   ```python
   if only_in:
       claims = [c for c in claims if c["status"] == "IN"]
   ```

3. Build the set of claim IDs that survived filtering:

   ```python
   claim_ids = {c["id"] for c in claims}
   ```

4. For each retained claim:

   - Determine whether it is out:

     ```python
     is_out = c["status"] in ("STALE", "OUT")
     ```

   - Build metadata:

     ```python
     meta = {}
     if c["type"]:
         meta["beliefs_type"] = c["type"]
     ```

   - If `is_out` is `True`, deliberately strip justifications:

     ```python
     raw_justs = []
     ```

   - Otherwise, build one single justification:

     - Keep only antecedents whose IDs are in the current claim set:

       ```python
       antecedents = [d for d in c["depends_on"] if d in claim_ids]
       ```

     - Keep only `unless` IDs that are in the current claim set:

       ```python
       outlist = [o for o in c.get("unless", []) if o in claim_ids]
       ```

     - Wrap them in one `SL` justification with no label:

       ```python
       raw_justs = [{
           "type": "SL",
           "antecedents": antecedents,
           "outlist": outlist,
           "label": None,
       }]
       ```

5. Append the normalized dictionary, mapping parsed fields into the shared shape.

6. Return the list.

## Side Effects

The function has no network, filesystem, or global mutation side effects.

It does call `parse_beliefs`, so any side effects or exceptions from that parser propagate. It constructs new dictionaries and lists, so the returned structure is not the same object as the parser output.

It does not mutate the `Network`.

## Error Handling

There is no explicit error handling. Exceptions propagate to the caller.

Likely failure modes:

- `parse_beliefs` raises on malformed markdown.
- Missing required keys in parsed claim dictionaries cause `KeyError`, for example `c["status"]`, `c["depends_on"]`, `c["source_hash"]`, or `c["type"]`.
- `depends_on` or `unless` being `None` causes `TypeError` because the code iterates over them.
- Non-hashable claim IDs cause `TypeError` when building `claim_ids`.
- Duplicate IDs are not detected. `claim_ids` collapses duplicates, but the returned list can still contain multiple claims with the same `id`.
- References to claims outside the retained set are silently dropped, not reported.

### Assumptions not enforced by the type system

This function assumes, but does not validate:

- `parse_beliefs` always returns mappings with the exact required keys.
- `status` is one of a small set of exact strings.
- IDs are unique.
- `depends_on` is always an iterable of hashable IDs.
- `unless`, if present, is an iterable of hashable IDs and not `None`.
- `only_in` is a boolean, though any truthy value works.
- References are local to the same markdown document. External references are intentionally discarded by the `if d in claim_ids` filters.

## Usage Patterns

`_normalize_markdown` is called by:

- `import_agent(...)`
- `sync_agent(...)`

Both public functions call it near the top:

```python
claims = _normalize_markdown(beliefs_text, only_in)
nogoods = _normalize_nogoods_markdown(nogoods_text)
return _import_claims(...)  # or _sync_claims(...)
```

Typical flow:

1. Read markdown file into a string.
2. Call `import_agent` or `sync_agent` with that string.
3. `_normalize_markdown` converts parsed markdown claims into normalized claim dicts.
4. `_import_claims` or `_sync_claims` then:
   - Topologically sorts claims.
   - Prefixes IDs with `"{agent_name}:"`.
   - Adds the agent kill-switch node to each justification’s `outlist`.
   - Creates or updates network nodes.

Caller obligations:

- Do not prefix IDs before calling this function.
- Do not add the `agent:inactive` kill switch to `outlist` before calling this function.
- Be prepared for `raw_justifications == []` on `OUT`/`STALE` markdown claims.
- Use `.get("source_url", "")` if consuming the returned dicts, because markdown normalization omits `source_url`.

## Dependencies

- `parse_beliefs` from `reasons.import_beliefs`.
- No direct dependency on `Network`, `Justification`, or `Nogood`.
- Uses only Python built-ins otherwise.

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_beliefs` — Defines the markdown schema and the exact shapes of `status`, `depends_on`, `unless`, and other parsed fields.
- [function] `reasons/import_agent.py:_build_justifications` — Shows how normalized unprefixed IDs become namespaced justification IDs and how `agent:inactive` is added to every outlist.
- [function] `reasons/import_agent.py:_import_claims` — Consumes the normalized claims and explains retraction, propagation, and why empty `raw_justifications` triggers `retract_after`.
- [function] `reasons/import_agent.py:_normalize_json` — Contrasts markdown normalization with JSON normalization, especially JSON preservation of justifications on OUT nodes.
- [file] `tests/test_import_agent.py` — Contains expected behavior for markdown import/sync, filtering, retraction, and dependency handling.

## Beliefs

- `markdown-normalization-filters-to-retained-claim-ids` — `_normalize_markdown` drops any `depends_on` or `unless` reference whose ID is not present in the post-filter claim set.
- `out-and-stale-markdown-claims-have-empty-raw-justifications` — Claims with status `"OUT"` or `"STALE"` are normalized with `is_out=True` and `raw_justifications=[]`.
- `only-in-filters-exactly-in-status` — `only_in=True` retains only parsed claims whose status string is exactly `"IN"`.
- `in-markdown-claims-get-one-sl-justification` — Non-out markdown claims are normalized with exactly one `"SL"` justification whose `label` is `None`.
- `markdown-normalization-omits-source-url` — The normalized markdown claim dictionaries do not contain a `source_url` key.
