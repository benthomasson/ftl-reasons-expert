---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Clarify the separate taxonomies: `defeater_type` describes the defeater creation reason; `defeat_reason_type` classifies the logical failure mode.

## Clarifying the two taxonomies

The two fields are orthogonal and both live in a defeater node’s `metadata` dict. They answer different questions:

| Field | Question answered | Where it comes from | Example values |
|---|---|---|---|
| `defeater_type` | “Why/how was this defeater created?” | Set when a defeater is created or migrated; used as a classifier filter input | `migrated-retraction`, `invalid-inference` |
| `defeat_reason_type` | “What logical failure mode does this defeater identify?” | Produced by the LLM classifier from `DEFEAT_REASON_TYPES` | `unsupported-conjunct`, `scope-mismatch`, `over-generalizes` |

### Evidence for `defeater_type` as creation/provenance

In `tests/test_migrate_defeaters.py:18-30`, `api.migrate_retract_to_defeaters()` creates a defeater named `migrated-retraction-derived-j0` and the test asserts:

- `defeater["metadata"]["defeater_type"] == "migrated-retraction"`
- `defeater["metadata"]["defeats_node"] == "derived"`

So `defeater_type` records that this defeater exists because a legacy retraction was migrated. It is creation provenance, not a logical analysis.

The classifier tests reinforce this in `tests/test_classify_defeaters.py:67-69`, where the fixture creates a defeater via `api.defeat_justification(..., defeater_type="migrated-retraction")`. Then `test_filters_by_defeater_type` at `tests/test_classify_defeaters.py:116-133` shows `defeater_type_filter` is applied before classification:

- filtering by `"invalid-inference"` skips the `"migrated-retraction"` defeater
- filtering by `"migrated-retraction"` classifies it

That proves `defeater_type` is an input/filter taxonomy, not the classifier’s output.

### Evidence for `defeat_reason_type` as logical failure mode

`tests/test_classify_defeaters.py:11-40` tests `classify_defeat_reason(...)` returning values such as:

- `"unsupported-conjunct"`
- `"over-generalizes"`
- `"scope-mismatch"`

`tests/test_classify_defeaters.py:159-162` asserts `DEFEAT_REASON_TYPES` has exactly 7 values and each contains a hyphen. That is the logical-failure-mode taxonomy.

`api.classify_defeat_reason_types()` produces result entries with `defeat_reason_type`:

- dry run returns it in `result["classified"][0]["defeat_reason_type"]` but does not persist it to node metadata (`tests/test_classify_defeaters.py:72-86`)
- apply writes it into `node["metadata"]["defeat_reason_type"]` (`tests/test_classify_defeaters.py:88-100`)
- already-classified defeaters are skipped because the metadata key is present (`tests/test_classify_defeaters.py:102-114`)
- classification failure goes to `result["errors"]`, not metadata (`tests/test_classify_defeaters.py:145-154`)

### Important non-evidence

The usage searches in the observations report `defeater_type` and `defeat_reason_type` as zero matches, but the returned test contents clearly contain both strings. So those search results are incomplete or incorrectly scoped and should not be used to infer absence.

Also, `reasons/metadata.py:24-52` defines `build_meta()` for export/storage metadata such as `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`. It does **not** define either taxonomy. The tests show both taxonomy keys belong to per-node `metadata`, not to the export metadata returned by `build_meta()`.

What is missing from the observations: the actual implementations of `reasons.review.classify_defeat_reason`, `DEFEAT_REASON_TYPES`, `api.classify_defeat_reason_types`, `api.defeat_justification`, and `api.migrate_retract_to_defeaters`, plus the storage schema. Those would confirm the full allowed-value sets and persistence behavior.

## Topics to Explore

- [function] `reasons/review.py:classify_defeat_reason` — Confirms how LLM output is mapped or rejected against `DEFEAT_REASON_TYPES`.
- [function] `reasons/api.py:classify_defeat_reason_types` — Shows how defeaters are selected, how `defeat_reason_type` is written, and why dry-run does not persist.
- [general] `DEFEAT_REASON_TYPES` — The exact 7 logical-failure-mode values that define the classifier’s output taxonomy.
- [general] `defeater-type-values` — All creation-reason values such as `migrated-retraction` and `invalid-inference`, and where they are set.
- [general] `node-metadata-schema` — How per-node metadata differs from `reasons/metadata.py:build_meta` export metadata and where taxonomy keys are serialized.

## Beliefs

- `defeater-type-is-creation-provenance` — `defeater_type` records why/how a defeater was created, such as `migrated-retraction`, and is consumed by `defeater_type_filter`.
- `defeat-reason-type-is-classifier-output` — `defeat_reason_type` is the logical-failure-mode output produced by `classify_defeat_reason` / `classify_defeat_reason_types`.
- `defeat-reason-type-presence-enables-skip` — A defeater with an existing `defeat_reason_type` metadata key is skipped as `already classified`.
- `dry-run-classification-prevents-metadata-write` — `classify_defeat_reason_types(dry_run=True)` reports `defeat_reason_type` in results but does not persist it to node metadata.
- `node-metadata-has-both-taxonomy-keys` — `defeater_type` and `defeat_reason_type` coexist as independent keys in a defeater node’s `metadata` dict.
