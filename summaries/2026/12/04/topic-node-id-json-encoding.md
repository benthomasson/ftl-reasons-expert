---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Verify that every node ID stored in `antecedents` and `outlist` is encoded as a JSON string via `json.dumps`, not as a number or object, because `@>` would treat those as different JSON values.

# Verifying JSON-string encoding of `antecedents` / `outlist` for `@>` correctness

## The correctness argument

`@>` on `jsonb` compares *JSON values*, so `'["a"]'::jsonb @> '["a"]'::jsonb` is true but `'["a"]'::jsonb @> '[1]'::jsonb` is false. The `string "a"` and the `number 1` are different JSON values. For containment lookups to find stored IDs, **both sides of the comparison must agree on the JSON type** — the stored array must contain JSON strings, and the query parameter must also contain JSON strings.

`json.dumps` does **not** coerce element types. `json.dumps(["1", "2"])` → `'["1", "2"]'` (strings), while `json.dumps([1, 2])` → `'[1, 2]'` (numbers) and `json.dumps([{"id": "1"}])` → `'[{"id": "1"}]'` (objects). So the verification reduces to two facts:

1. **The storage layer wraps the whole list in `json.dumps`** (so whatever Python type is in the list becomes the JSON type).
2. **Every caller of the storage layer puts Python `str` elements into those lists** (so the JSON types come out as strings).

## Storage layer — what the code does

### `_add_node_raw` (reasons/pg.py, inside the justifications insert loop, ca. lines 195–215)

```python
cur.execute(
    "INSERT INTO rms_justifications (node_id, domain_id, type, "
    "antecedents, outlist, label) "
    "VALUES (%s, %s, %s, %s, %s, %s)",
    (node_id, pid, j["type"],
     json.dumps(j.get("antecedents", [])),
     json.dumps(j.get("outlist", [])),
     j.get("label", "")),
)
```

Both `antecedents` and `outlist` are passed through `json.dumps` *on the whole list*. Whatever Python element types are in `j["antecedents"]` will be the JSON element types in the stored `jsonb`. ✅ (if inputs are strings)

### `add_justification` (reasons/pg.py, insert loop, ca. lines 340–360)

```python
for j in justifications:
    cur.execute(
        "INSERT INTO rms_justifications (node_id, domain_id, type, antecedents, outlist, label) "
        "VALUES (%s, %s, %s, %s, %s, %s)",
        (node_id, pid, j["type"],
         json.dumps(j["antecedents"]), json.dumps(j["outlist"]), j["label"]),
    )
```

Same pattern — both fields go through `json.dumps` as a whole list. ✅

### Schema and indexes (reasons/pg.py, SCHEMA and INDEXES blocks)

```sql
antecedents JSONB NOT NULL DEFAULT '[]',
outlist     JSONB NOT NULL DEFAULT '[]',
...
CREATE INDEX ... idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents);
CREATE INDEX ... idx_rms_justifications_outlist     ON rms_justifications USING gin(outlist);
```

The columns are `JSONB` (schema-less), and both are GIN-indexed. That means PostgreSQL will use element-type-aware containment for `@>` lookups. There is **no DB-level constraint** forcing element types; correctness is entirely an application invariant.

## Type contract — where "string" is supposed to be guaranteed

`reasons/__init__.py:20-21`:

```python
antecedents: list[str] = field(default_factory=list)  # inlist: must be IN
outlist:     list[str] = field(default_factory=list)  # must be OUT
```

The `Justification` dataclass declares both fields as `list[str]`. That is the intended contract. Python does not enforce it at runtime, however, so the real guarantee comes from the code paths that *populate* these lists.

## Query side — the `@>` operator

- `reasons/pg.py:1676` — `"AND NOT outlist @> %s::jsonb",`
- `reasons/pg.py:3263` — comment: `# Use JSONB containment: antecedents @> '["node_id"]'`
- `reasons/pg.py:3270` — `"AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)",`

The comment at line 3263 explicitly documents the intended literal form: `"antecedents @> '["node_id"]'"`. That is a JSON array containing one JSON *string*. The parameter passed to `%s::jsonb` must therefore be something like `json.dumps([node_id])` where `node_id` is a Python `str`.

## Verdict

**Partially verified — the invariant holds where observed, with two concrete gaps.**

What the observations establish:

- ✅ Both INSERT sites (`_add_node_raw`, `add_justification`) wrap `antecedents` / `outlist` with `json.dumps`, so element JSON types faithfully mirror the Python list contents (`json.dumps` does not coerce).
- ✅ The `Justification` dataclass annotates both fields as `list[str]` (`reasons/__init__.py:20-21`).
- ✅ Every `Justification` in `tests/test_outlist.py` passes Python string lists (e.g. `Justification(type="SL", antecedents=["a"], outlist=["y"])`).
- ✅ `add_node`'s namespace-prefix rewrite (`f"{namespace}:{a}"`, `f"{namespace}:{o}"`) yields `str` because f-strings always produce `str`.
- ✅ `reasons/import_agent.py:223` uses `f"{prefix}{o}"` (string).
- ✅ `reasons/import_agent.py:62` uses `active_id` which is built by format string (string).

What is **not** shown, and must be checked before fully confirming:

1. **`_parse_justifications`** — called from `add_node` and `add_justification`, but its body is not in the excerpts. This is the primary choke point that turns `sl="a,b"` / `unless="y"` CLI args into the dicts that reach `json.dumps`. If it splits on commas and produces `str`, the invariant holds; if it ever `int()`s or `json.loads()`s elements, it would break. Verify it returns plain `str` elements.
2. **Arguments passed to `%s::jsonb` at `reasons/pg.py:1676` and `:3270`** — the caller isn't shown. The comment at line 3263 documents the intent (`'["node_id"]'`), but the actual param expression should be inspected to confirm it is `json.dumps([<str node_id>])` and not, say, `json.dumps([int_id])` or a raw string with a numeric literal.
3. **`reasons/import_agent.py:114-116` and `:149`** — these build `outlist` from loaded JSON (`c.get("unless", [])`, `j.get("outlist", [])`) with only an `if o in claim_ids` / `if o in node_ids` filter. If the source agent's JSON ever contained non-string IDs (e.g. integers) and `claim_ids`/`node_ids` were coerced to strings, the filter could pass an `int` through to the insert. Worth a targeted read to confirm the source format never contains non-strings (or to advocate an explicit `str(o)` cast).

So the storage encoding is correct **by construction** (`json.dumps` on the whole list is type-faithful), and the type annotations plus tests support the "all elements are strings" assumption — but the guarantee really hinges on `_parse_justifications` and the query-parameter construction, neither of which is visible in the observations.

## Topics to Explore

- [function] `reasons/pg.py:_parse_justifications` — The single conversion point from CLI strings to the dicts that feed `json.dumps`; if it ever emits an `int` or `dict`, the `@>` containment queries silently stop matching.
- [function] `reasons/pg.py:_compute_truth` and `reasons/pg.py:_propagate` — Where the `@>` queries at lines 1676 and 3263–3270 are actually issued; confirms the exact `%s::jsonb` parameter shape.
- [file] `reasons/import_agent.py` — Multiple `outlist` / `antecedents` construction sites (lines 62, 114–116, 149, 223–232) that bypass `_parse_justifications`; each is a potential source of non-string element types.
- [file] `tests/test_outlist.py` — Integration tests that exercise `add_node(..., unless="...")` round-trips; none assert on the raw `jsonb` column type, so a regression to numeric IDs could slip past.
- [general] `jsonb-containment-type-safety` — Pattern of testing `@>` with mixed string/int arrays (`'["1"]'::jsonb @> '[1]'::jsonb` is false) to see the failure mode directly in `psql`.

## Beliefs

- `antecedents-and-outlist-are-jsonb-arrays` — The `rms_justifications` table stores `antecedents` and `outlist` as `JSONB NOT NULL DEFAULT '[]'`, indexed with GIN for `@>` containment.
- `insert-paths-json-dumps-the-whole-list` — Both `_add_node_raw` and `add_justification` wrap `antecedents` / `outlist` in `json.dumps`, so the JSON element types equal the Python element types.
- `justification-fields-are-typed-list-of-str` — `reasons/__init__.py:20-21` declares `antecedents: list[str]` and `outlist: list[str]`, establishing the string-only contract that the queries depend on.
- `containment-queries-assume-string-elements` — `reasons/pg.py:3263` documents `antecedents @> '["node_id"]'`, which is only true if the stored arrays contain JSON strings (not numbers or objects).
- `import-agent-builds-ids-via-format-strings` — `reasons/import_agent.py:223` and `:62` produce string IDs via f-string / `active_id`, which the `json.dumps` in `_add_node_raw` faithfully stores as JSON strings.
