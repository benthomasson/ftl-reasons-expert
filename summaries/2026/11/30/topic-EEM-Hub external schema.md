---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The actual external spec needed to confirm which EEM fields are required vs optional.

## Answer

The observations do **not** contain the external EEM specification. They show an implementation that generates and publishes EEM-related artifacts, but nothing that normatively defines which EEM fields are required vs optional.

### What the codebase does establish

- `reasons/export_card.py` identifies `README.md` as the EEM card:
  - line 1: “Export a reasons network as a HuggingFace-compatible EEM card (README.md).”
  - line 37: “Generate a HuggingFace EEM card from the network.”
  - line 146: “`README.md` | This EEM card”
  - line 43 also shows a `base_network` concept: “Parent EEM this was derived from.”

  This tells us the code emits a card, but the observed snippets do not show the card’s full field list or which sections are mandatory.

- `reasons/api.py` line 2424 states:
  - “Uploads network.json, beliefs.md, and README.md (EEM card).”

  That describes what this implementation uploads. It does **not** prove the external EEM spec requires all three files.

- `reasons/hf.py` line 11 sets:
  - `DEFAULT_HF_ORG = "EEM-Hub"`

  CLI help in `reasons/cli.py` lines 3611–3619 similarly refers to pulling/publishing EEMs to/from `EEM-Hub`. This confirms an external EEM-Hub convention, but not the schema.

- `reasons/metadata.py` `build_meta` returns an internal metadata dict with:
  - `schema_version`
  - `project_name`
  - `created_at`
  - `updated_at`
  - `node_count`
  - `generator`

  The function has default parameters for `project_name`, `node_count`, and `created_at`, and always includes all six keys in the returned dict. However, this is an internal metadata contract, not an external EEM required/optional schema. There are no required/optional annotations, validation rules, or JSON Schema in the observed module.

- The observation searches found no local external-spec discussion:
  - `find_eem_mentions_docs`: 0 matches
  - `find_external_spec_mentions`: 0 matches
  - `find_metadata_required_fields`: 0 matches
  - `find_metadata_extended_tests`: 0 matches

### The actual external spec needed

To confirm which EEM fields are required vs optional, you need the normative EEM specification, likely published by or alongside the `EEM-Hub` organization. Specifically:

1. **EEM model-card / README schema**  
   Defines required frontmatter, sections, metadata keys, and whether fields such as `base_network` are optional.

2. **`network.json` JSON Schema or equivalent**  
   Defines required vs optional fields inside the network payload, field types, defaults, and versioning rules.

3. **EEM repository layout/manifest spec**  
   Clarifies whether `network.json`, `beliefs.md`, and `README.md` are mandatory for an EEM repo, or simply artifacts this implementation uploads.

4. **Metadata/versioning spec**  
   Confirms whether fields like `schema_version`, `generator`, `project_name`, `node_count`, `created_at`, and `updated_at` are required by the external EEM format, and what `schema_version = "1.0"` means externally.

### Insufficient observations

The observations are insufficient because they only include snippets from `reasons/export_card.py`, `reasons/hf.py`, `reasons/api.py`, `reasons/cli.py`, and `reasons/metadata.py`. They do not include:

- the full contents of `reasons/export_card.py`
- the contents of `tests/test_export_card.py`
- any local schema file or EEM spec document
- the external EEM-Hub documentation/specification

Without one of those, you can describe what this code generates and uploads, but you cannot confirm the external EEM required/optional field contract.

## Topics to Explore

- [file] `reasons/export_card.py` — Full card-generation logic; shows which README sections and fields this implementation emits.
- [file] `tests/test_export_card.py` — Tests likely encode the de facto expected EEM card fields and sections.
- [file] `reasons/metadata.py` — Internal metadata builder; useful to compare internal fields against the external EEM schema.
- [general] `EEM-Hub external specification` — Locate the normative EEM model-card/repository/network schema outside this repo.
- [file] `reasons/api.py` — Publish/upload implementation; confirms the file bundle behavior around `network.json`, `beliefs.md`, and `README.md`.

## Beliefs

- `metadata-builder-emits-six-fields` — `reasons/metadata.py:build_meta` returns `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`.
- `external-eem-spec-is-absent-from-observed-repo` — Searches for EEM in docs and for required/optional/schema/spec returned zero matches in the observations.
- `publish-uploads-three-files` — `reasons/api.py` line 2424 states that publish uploads `network.json`, `beliefs.md`, and `README.md`.
- `readme-is-eem-card` — `reasons/export_card.py` lines 1, 37, and 146 identify `README.md` as the EEM card.
- `default-hf-org-is-eem-hub` — `reasons/hf.py` line 11 sets `DEFAULT_HF_ORG = "EEM-Hub"`.
