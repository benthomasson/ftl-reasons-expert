---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Trace how `defeater_type` values (`migrated-retraction` vs native) flow through `classify-defeaters` and whether a follow-up removal of `retract_reason` is planned

## Trace

I could not find a symbol literally named `classify_defeaters` (`locate_classify_defeaters_symbol` returned 0 matches). The observable API in this flow is `classify_defeat_reason_types` around `reasons/api.py:1725-1761`, invoked from the CLI with `defeater_type_filter=getattr(args, "type", None)` at `reasons/cli.py:329`, with the `--type` argument defined at `reasons/cli.py:3310`.

### 1. Where `defeater_type` values are created

**Native/default defeaters**

- The defeater-creation APIs default `defeater_type` to `"invalid-inference"` at `reasons/api.py:1398` and `reasons/api.py:1491`.
- They write that value into defeater metadata at `reasons/api.py:1451`, `1480`, `1578`, and `1614`.
- The defeater ID is prefixed with the type: `f"{defeater_type}-{node_id}-j{justification_index}"` at `reasons/api.py:1444` and `reasons/api.py:1542`.
- CLI calls pass `args.type or "invalid-inference"` at `reasons/cli.py:208` and `reasons/cli.py:260`, then print `result['defeater_type']` at `reasons/cli.py:217` and `reasons/cli.py:270`. Some CLI paths hardcode `"invalid-inference"` at `reasons/cli.py:2640` and `2647`.

So “native” is not a separate literal value in this code. It is just any non-migrated `defeater_type`, most commonly the default `"invalid-inference"` or another caller-supplied type.

**Migrated-retraction defeaters**

- `migrate_retract_to_defeaters` is documented at `reasons/api.py:1626` as converting string-based `retract_reason` entries into graph-native defeaters.
- It finds OUT nodes with `retract_reason` metadata at `reasons/api.py:1648-1649`.
- It creates an ID like `migrated-retraction-{nid}-j{satisfied_idx}` at `reasons/api.py:1684`.
- It writes `"defeater_type": "migrated-retraction"` at `reasons/api.py:1693`.
- The migration block also carries `"retract_reason": retract_reason` at `reasons/api.py:1677`, and the result item includes `retract_reason` at `reasons/api.py:1714`.
- The CLI migration output uses the migrated ID fallback and prints the migration reason at `reasons/cli.py:304-306`.

A key point: `migrated-retraction` is still just a metadata string. In fact, `tests/test_classify_defeaters.py:69` creates a defeater through `api.defeat_justification(..., defeater_type="migrated-retraction")`. So the label does not prove the node was produced by the migration path; the code uses the metadata value directly.

### 2. How `classify_defeat_reason_types` consumes the value

The classification flow does not branch on “native vs migrated” semantics. It uses `defeater_type` as an exact-match filter:

- `defeater_type_filter: str | None = None` is declared at `reasons/api.py:1725`.
- Its purpose is documented at `reasons/api.py:1738`.
- The filter check is:

```python
if defeater_type_filter and meta.get("defeater_type") != defeater_type_filter:
```

at `reasons/api.py:1760`, with a skip record built at `reasons/api.py:1761`:

```python
skipped.append({"id": nid, "reason": f"defeater_type '{meta.get('defeater_type')}' != '{defeater_type_filter}'"})
```

So:

- With no `--type` filter, both native/default defeaters and `migrated-retraction` defeaters are candidates for classification.
- With `--type invalid-inference`, a `migrated-retraction` defeater is skipped.
- With `--type migrated-retraction`, only defeaters whose metadata exactly equals `"migrated-retraction"` proceed.

The tests confirm this exact behavior:

- `tests/test_classify_defeaters.py:69` creates a defeater with `defeater_type="migrated-retraction"`.
- `tests/test_classify_defeaters.py:126` asserts that filtering by `invalid-inference` skips it with a skip reason containing `migrated-retraction`.
- `tests/test_classify_defeaters.py:131` asserts that filtering by `migrated-retraction` classifies it.

The classification step itself writes `defeat_reason_type` metadata, as shown by `tests/test_classify_defeaters.py::test_apply_writes_metadata`. It also skips already-classified nodes per `tests/test_classify_defeaters.py::test_skips_already_classified`.

A subtlety: `reasons/build_wiki.py:94` and `reasons/export_markdown.py:87` default missing `defeater_type` to `"defeater"` for display. `classify_defeat_reason_types` does not use that fallback; it calls `meta.get("defeater_type")` directly. Therefore, if a defeater has no `defeater_type` metadata and a non-`None` filter is supplied, it will not match.

### 3. Is a follow-up removal of `retract_reason` planned?

From the observations, removal of `retract_reason` is **already part of migration**, not a follow-up to classification:

- In `migrate_retract_to_defeaters`, after successful migration the original node’s metadata is cleared with `node.metadata.pop("retract_reason", None)` at `reasons/api.py:1708`.
- `tests/test_migrate_defeaters.py::test_basic_migration` asserts `"retract_reason" not in node["metadata"]` after a non-dry-run migration.
- `tests/test_migrate_defeaters.py::test_metadata_cleared` asserts both `retract_reason` and `_retracted` are cleared after migration.
- `tests/test_migrate_defeaters.py::test_dry_run` asserts dry-run migration preserves `retract_reason`.

The observed `classify_defeat_reason_types` code does not remove `retract_reason`. Its only observed use of `defeater_type` is the filter at `reasons/api.py:1760-1761`, and its test coverage checks writing `defeat_reason_type`, not deleting `retract_reason`.

There is no evidence in `CHANGELOG.md` or `.forge/proposed-entries.json` of a planned follow-up removal of `retract_reason`. The proposed entries file contains only file paths and hashes, not roadmap prose. Also, `retract_reason` is still read in several places outside migration:

- `reasons/compact.py:100-102`
- `reasons/export_markdown.py:54`, `103-105`
- `reasons/report_gated.py:67`, `104`, `130`
- `reasons/cli.py:570-571`

So the safest conclusion is: **`retract_reason` removal is implemented inside `migrate_retract_to_defeaters` for migrated nodes; no follow-up removal by `classify_defeat_reason_types` is shown or planned in the provided observations.** If there is a broader retirement plan for legacy `retract_reason` metadata, it is not documented in the files provided.

### What is missing

The observations do not include the full body of `classify_defeat_reason_types` beyond the filter snippet, so the exact defeater-detection predicate and all side effects are not fully visible. They also do not include issue/PR roadmap data beyond `CHANGELOG.md` and `.forge/proposed-entries.json`, so future removal plans cannot be confirmed from this evidence alone.

## Topics to Explore

- [function] `reasons/api.py:classify_defeat_reason_types` — Read the full function body to confirm how it identifies defeater nodes, writes `defeat_reason_type`, and whether it mutates any other metadata.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — Confirm exactly where `retract_reason` is copied, where the original node metadata is cleared, and how dry-run differs.
- [file] `reasons/cli.py` — Trace how `--type` maps to `defeater_type_filter` and how migration output is printed.
- [file] `tests/test_classify_defeaters.py` — Shows the concrete expected behavior for filtering `migrated-retraction` vs `invalid-inference`.
- [general] `retract_reason-removal-roadmap` — Search issues/PRs beyond `CHANGELOG.md` and `.forge/proposed-entries.json` to determine whether legacy `retract_reason` metadata is planned for wider removal.

## Beliefs

- `classify-defeat-reason-types-filters-by-exact-defeater-type` — `classify_defeat_reason_types` skips nodes whose metadata `defeater_type` does not exactly equal `defeater_type_filter` (`reasons/api.py:1760-1761`).
- `migrated-retraction-defeaters-use-migrated-retraction-defeater-type` — `migrate_retract_to_defeaters` creates IDs prefixed `migrated-retraction-` and writes metadata `defeater_type: "migrated-retraction"` (`reasons/api.py:1684`, `1693`).
- `migrate-retract-to-defeaters-removes-retract-reason-from-original-node` — Successful non-dry-run migration pops `retract_reason` from the original node (`reasons/api.py:1708`; confirmed by `tests/test_migrate_defeaters.py::test_basic_migration`).
- `classify-defeat-reason-types-does-not-remove-retract-reason` — The observed classification flow only reads `defeater_type` for filtering and writes `defeat_reason_type`; it has no observed `retract_reason` removal.
- `native-defeaters-default-to-invalid-inference` — The defeater-creation APIs default `defeater_type` to `"invalid-inference"` and store it in defeater metadata (`reasons/api.py:1398`, `1491`, `1451`, `1614`).
