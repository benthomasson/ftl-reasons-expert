---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Trace how old sequential IDs like `nogood-005` and `nogood-010` are imported and coexist with new content-derived IDs.

## Trace: old sequential nogood IDs vs. new content-derived IDs

The key behavior is that nogood IDs are treated as **opaque strings** once they enter the system. Old IDs like `nogood-005` and `nogood-010` are preserved by import paths. New IDs are generated only when a nogood is created through `add_nogood`-style logic, using the sorted node IDs, not by remapping existing imported IDs.

### 1. Legacy JSON import: `nogood-005`

`tests/test_nogood_id.py:89` constructs an old-format nogood:

```json
{"id": "nogood-005", "nodes": ["a", "b"], "discovered": "", "resolution": ""}
```

The test then imports it with:

```python
api.import_json(json_file, db_path=db)
```

and afterwards adds the same node pair through the new API:

```python
result = api.add_nogood(["a", "b"], db_path=db)
assert result["nogood_id"] == "nogood-a-b"
```

See `tests/test_nogood_id.py:89` and `tests/test_nogood_id.py:99`.

This demonstrates the coexistence behavior: the imported legacy ID `nogood-005` does **not** become the canonical ID for the node set `["a", "b"]`, and it does not block creation of the new content-derived ID `nogood-a-b`. The exact `api.import_json` implementation is not shown in the observations, so the internal insertion path cannot be fully traced, but the observable contract is clear.

### 2. Markdown import: `nogood-010`

The markdown path is explicit in `reasons/import_beliefs.py`.

`parse_nogoods()` matches lines like:

```markdown
### nogood-010: a, b
```

using the regex at `reasons/import_beliefs.py:141`:

```python
m = re.match(r"^### (nogood-\S+?):\s*(.*)", line)
```

It stores the ID exactly as written:

```python
current = {
    "id": m.group(1),
    ...
}
```

Then `import_into_network()` processes parsed nogoods by:

1. Building `existing_nogood_ids = {ng.id for ng in network.nogoods}`.
2. Skipping only if the exact same ID already exists.
3. Validating `Affects` against existing network nodes.
4. Creating `Nogood(id=ng["id"], nodes=valid_nodes, ...)` directly.
5. Appending it to `network.nogoods`.

That means `nogood-010` is inserted verbatim. No slug is computed and no content-derived ID replaces it.

The test at `tests/test_nogood_id.py:111` imports:

```markdown
### nogood-010: a, b
```

and then calls:

```python
result = api.add_nogood(["a", "b"], db_path=db)
assert result["nogood_id"] == "nogood-a-b"
```

See `tests/test_nogood_id.py:125`.

So the imported old ID `nogood-010` remains `nogood-010`, while a separately added nogood for the same two nodes becomes `nogood-a-b`.

### 3. New IDs are generated from sorted node IDs

The new-ID generation behavior is covered by `tests/test_nogood_id.py`.

Examples from the tests:

- `add_nogood(["b", "a"])` gives `nogood-a-b`, because node IDs are sorted. See `tests/test_nogood_id.py:31`.
- Different node sets produce different IDs: `nogood-a-b` and `nogood-c-d`. See `tests/test_nogood_id.py:41-42`.
- Adding the same generated ID twice produces a numeric suffix: `nogood-a-b` then `nogood-a-b-2`. See `tests/test_nogood_id.py:50-51`.
- Three nodes produce `nogood-x-y-z`. See `tests/test_nogood_id.py:59`.

The generation point is visible at `reasons/network.py:395`:

```python
nogood_id = f"nogood-{slug}"
```

and the same pattern appears in `reasons/pg.py:2053`:

```python
nogood_id = f"nogood-{slug}"
```

So "content-derived" here means derived from the sorted set of contradicting node IDs, not from a text hash. The many `sha256` references in the observations belong to other areas such as node text hashing, Merkle hashing, stale checks, and embeddings; they are not the nogood ID algorithm shown by these tests.

### 4. Persistence does not canonicalize IDs

The SQLite schema in `reasons/storage.py` defines:

```sql
CREATE TABLE IF NOT EXISTS nogoods (
    id TEXT PRIMARY KEY,
    nodes_json TEXT NOT NULL DEFAULT '[]',
    discovered TEXT DEFAULT '',
    resolution TEXT DEFAULT ''
);
```

`Storage.save()` writes each nogood using its existing ID:

```python
self.conn.execute(
    "INSERT INTO nogoods (id, nodes_json, discovered, resolution) "
    "VALUES (?, ?, ?, ?)",
    (nogood.id, json.dumps(nogood.nodes), nogood.discovered, nogood.resolution),
)
```

`Storage.load()` reads the ID back directly and constructs:

```python
Nogood(
    id=ng_id,
    nodes=json.loads(nodes_json),
    discovered=discovered,
    resolution=resolution,
)
```

There is no regeneration step, no lookup table, and no alias/canonical-ID mapping for nogoods. Therefore both `nogood-005` and `nogood-a-b` can be rows in the same `nogoods` table because their string IDs are distinct. Exact duplicate IDs are prevented by the primary key and by the import-time exact-ID check, but semantically equivalent nogoods with different IDs are allowed.

### 5. Why they coexist

The coexistence comes from three separate rules:

1. **Imports preserve the supplied ID.**  
   Markdown imports call `Nogood(id=ng["id"], ...)` inside `import_into_network()` in `reasons/import_beliefs.py`.

2. **New nogoods generate a node-set-derived ID only when created through the normal add path.**  
   `reasons/network.py:395` and `reasons/pg.py:2053` use `f"nogood-{slug}"`.

3. **Deduplication is exact-ID-based, not node-set-based.**  
   `import_into_network()` skips only when `ng["id"] in existing_nogood_ids`. The tests show that an existing old ID such as `nogood-005` for `a,b` does not prevent `add_nogood(["a","b"])` from producing `nogood-a-b`.

In practice, this means legacy sequential IDs and new content-derived IDs live side by side as different strings. The system does not rewrite old IDs into new ones, and there is no observed nogood alias/canonicalization mechanism.

### Limitation of these observations

The exact implementation of `api.import_json` is not included, so the JSON import path is inferred from its test behavior plus the explicit markdown import logic. Also, the full body of `Network.add_nogood` around `reasons/network.py:395` is not shown, so the precise duplicate-suffix algorithm is known from tests but not from the implementation snippet itself.

## Topics to Explore

- [function] `reasons/api.py:import_json` — Confirm exactly how JSON nogoods are parsed and inserted, since the implementation is not included in the observations.
- [function] `reasons/network.py:add_nogood` — Verify whether duplicate detection is purely ID-string-based or also considers existing node sets.
- [function] `reasons/import_beliefs.py:import_into_network` — Follow the direct `network.nogoods.append(...)` path and exact-ID deduplication behavior.
- [file] `reasons/storage.py` — Inspect the full `save()` / `load()` implementation to confirm there is no migration or canonicalization of nogood IDs.
- [general] `nogood-id-migration` — Search for any alias, migration, or canonicalization logic specifically for nogoods; the observations show none.

## Beliefs

- `imported-nogood-ids-are-preserved-verbatim` — Markdown imports create `Nogood(id=ng["id"], ...)` in `reasons/import_beliefs.py` without regenerating a content-derived ID.
- `add-nogood-generates-node-set-derived-ids` — Tests in `tests/test_nogood_id.py` show new IDs are `nogood-<sorted-node-ids>` with numeric suffixes for duplicate generated IDs.
- `old-sequential-nogoods-do-not-block-content-ids` — `tests/test_nogood_id.py` shows importing `nogood-005` or `nogood-010` for `a,b` still allows `api.add_nogood(["a","b"])` to return `nogood-a-b`.
- `import-dedupe-is-by-exact-id` — `import_into_network()` skips imported nogoods only when the exact string ID already exists in `existing_nogood_ids`.
- `nogood-storage-has-opaque-id-primary-key` — `reasons/storage.py` stores and loads `nogoods.id` as a primary-key string without rewriting it.
