---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: All creation-reason values such as `migrated-retraction` and `invalid-inference`, and where they are set.

## Creation-reason values vs. defeater-type values

Based on the observations, there is **no evidence of a `CreationReason` symbol, `CREATION_REASON` constant, or any `creation_reason = ...` assignment** in the codebase. The grep results for `CreationReason`, `creation[ _-]?reason`, and `creation_reason\s*=` all returned zero matches.

So, the strings `migrated-retraction` and `invalid-inference` are **not observed as formal creation-reason values**. In the current observations, they are used as **defeater types**, **defeater ID prefixes**, or **CLI defaults/choices**.

| Value | Where it appears / is set | Role in the observed code |
|---|---|---|
| `invalid-inference` | `reasons/api.py:1398`, `reasons/api.py:1491` as default `defeater_type` parameters; `reasons/cli.py:208` and `reasons/cli.py:260` as fallback default; `reasons/cli.py:2692` and `reasons/cli.py:2699` hard-coded; `reasons/cli.py:3329-3330` and `3344-3345` as allowed CLI `--type` choice and documented default | Default defeater type in both API and CLI paths; also an allowed CLI choice |
| `migrated-retraction` | `reasons/api.py:1684` builds IDs like `migrated-retraction-{nid}-j{satisfied_idx}`; `reasons/api.py:1693` writes `"defeater_type": "migrated-retraction"`; `reasons/cli.py:304` uses it as a fallback ID prefix when `defeater_id` is missing | Migration-related defeater ID prefix and metadata value |
| `over-generalizes` | Observed only in CLI `--type` choices at `reasons/cli.py:3329-3330` and `3344-3345`; exercised in `tests/test_defeat_justification.py:197` | Allowed defeater type via CLI argument parsing |
| `duplicate-of` | Observed only in CLI `--type` choices at `reasons/cli.py:3329-3330` and `3344-3345`; exercised in `tests/test_defeat_justification.py:197` | Allowed defeater type via CLI argument parsing |
| `superseded-by` | Observed only in CLI `--type` choices at `reasons/cli.py:3329-3330` and `3344-3345`; exercised in `tests/test_defeat_justification.py:197` | Allowed defeater type via CLI argument parsing |

### Where `invalid-inference` is set/defaulted

- In `reasons/api.py:1398`, a function signature defaults `defeater_type` to `"invalid-inference"`.
- In `reasons/api.py:1491`, another API path also defaults `defeater_type` to `"invalid-inference"`.
- The docstring at `reasons/api.py:1413` describes the parameter as defeater type, e.g. `invalid-inference`, `over-generalizes`, etc.
- In `reasons/cli.py:208` and `reasons/cli.py:260`, CLI command code passes `defeater_type=args.type or "invalid-inference"`.
- In `reasons/cli.py:2692` and `reasons/cli.py:2699`, `defeater_type="invalid-inference"` is hard-coded.
- In `reasons/cli.py:3329-3330` and `reasons/cli.py:3344-3345`, the CLI `--type` argument restricts allowed values to:
  - `invalid-inference`
  - `over-generalizes`
  - `duplicate-of`
  - `superseded-by`

### Where `migrated-retraction` is set

- `reasons/api.py:1684` constructs a defeater ID:
  - `defeater_id = f"migrated-retraction-{nid}-j{satisfied_idx}"`
- `reasons/api.py:1693` sets metadata:
  - `"defeater_type": "migrated-retraction"`
- `reasons/cli.py:304` falls back to building a migrated-retraction-style ID:
  - `defeater = m.get("defeater_id", f"migrated-retraction-{m['id']}-j{m['justification_index']}")`

Tests confirm the expected migrated behavior:

- `tests/test_migrate_defeaters.py:22` expects `"migrated-retraction-derived-j0"`.
- `tests/test_migrate_defeaters.py:28-29` verifies the defeater metadata type.
- `tests/test_classify_defeaters.py:69`, `126`, and `131` use/filter `migrated-retraction`.

### Important distinction

`invalid-inference` is a **normal defeater type** with API and CLI defaults. `migrated-retraction` is used more narrowly as a **migration-produced defeater type and ID prefix**. It is notably **not** one of the CLI `--type` choices at `reasons/cli.py:3329-3330` / `3344-3345`.

### Missing information

The observations do not show:

- Any actual `CreationReason` enum, constant, schema field, or assignment.
- Any dynamic construction of defeater types beyond the exact strings observed.
- Any database schema or migration file defining canonical defeater-type values.
- Whether `migrated-retraction` is intended to be a formal defeater type in the same taxonomy as `invalid-inference`, `over-generalizes`, `duplicate-of`, and `superseded-by`.

## Topics to Explore

- [file] `reasons/api.py` — Contains both `invalid-inference` default parameters and migration writes for `migrated-retraction`.
- [file] `reasons/cli.py` — Contains CLI defaults, hard-coded defeater types, and the `--type` argparse choices.
- [general] `creation-reason-vs-defeater-type` — Determine whether a separate creation-reason concept exists outside the observed grep coverage.
- [file] `tests/test_migrate_defeaters.py` — Shows expected migrated-retraction IDs and metadata assertions.
- [general] `defeater-type-taxonomy` — Clarify whether `migrated-retraction` is a formal defeater type or only a migration artifact.

## Beliefs

- `creation-reason-symbol-absent` — The observations contain no `CreationReason` symbol and no `creation_reason =` assignment.
- `invalid-inference-is-default-defeater-type` — Both API defaults and CLI fallback paths default `defeater_type` to `invalid-inference`.
- `migrated-retraction-produces-migration-defeater-ids-and-metadata` — Migration code writes IDs prefixed `migrated-retraction-` and metadata `defeater_type` value `migrated-retraction`.
- `cli-type-choices-constrain-user-supplied-defeater-types` — The CLI `--type` argument is restricted to `invalid-inference`, `over-generalizes`, `duplicate-of`, and `superseded-by`.
- `migrated-retraction-not-in-cli-type-choices` — `migrated-retraction` appears in migration/default ID code but is absent from the CLI `--type` choice list.
