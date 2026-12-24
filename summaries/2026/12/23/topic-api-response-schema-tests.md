---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search tests for exact-key assertions or schema validation; the provided grep for extra keys found no matches.

# What the Search Was Trying to Establish

The question behind this investigation is a contract question: **do the tests pin metadata dictionaries (`meta`, node `metadata`, the SQLite `network_meta` rows) to an exact set of keys — or validate them against a schema — such that a stray or unexpected key would cause a failure?**

Five grep patterns were run against the test suite to find the *mechanisms* that would implement such enforcement, plus the vocabulary that would indicate someone wrote a test with that intent:

| Observation key | Pattern | Reported matches |
|---|---|---|
| `keys_method_assertions_in_tests` | `\.keys\(\)` | 0 |
| `set_equality_key_assertions` | `assert set` | 0 |
| `full_dict_literal_equality` | `== \{` | 0 |
| `schema_validation_references` | `schema\|jsonschema\|pydantic\|validate` | 0 |
| `extra_unknown_key_terms_in_tests` | `extra\|unknown\|unexpected` | 0 |

All five came back empty. Line numbers below are 0-indexed offsets into the returned file contents (`start_line: 0`); treat them as approximate anchors.

# Critical Caveat: Three of the Five Greps Are Provably False Negatives

The full file contents included in the observations contradict three of the zero counts:

1. **`assert set`** — `tests/test_roundtrip.py`, `TestFullRoundTrip.test_all_fields_survive` (~line 194) contains:
   ```python
   assert set(d1.justifications[0].antecedents) == {"obs-1", "obs-2"}
   ```
2. **`== {`** — `tests/test_metadata.py`, `TestStripFrontmatter.test_no_frontmatter` (~line 130) contains:
   ```python
   assert fm == {}
   ```
3. **`schema|jsonschema|pydantic|validate`** — the token `schema` appears everywhere in `tests/test_metadata.py`: the import at line 8 (`from reasons.metadata import build_meta, SCHEMA_VERSION`), plus assertions at lines 18, 42, 112, 135, and 191.

The most likely explanation is that the patterns were applied as literal/over-escaped strings or against a different scope than the files shown. The two patterns I *can* verify against all three dumped files — `\.keys\(\)` (no `.keys()` calls anywhere) and `extra|unknown|unexpected` (no such words anywhere) — happen to be consistent with the content. But given three demonstrable false negatives, none of these counts should be trusted without a re-run.

# What Manual Inspection Actually Shows

Despite the unreliable grep evidence, the substantive conclusion survives: **no test asserts an exact key set for any metadata dict, and there is no schema validation.** Here is the real assertion inventory:

**Positive, per-field assertions (check presence + value; blind to extra keys):**
- `TestBuildMeta.test_basic_fields` (`tests/test_metadata.py`, ~lines 16–23): checks exactly six keys — `schema_version`, `project_name`, `node_count`, `generator`, `created_at`, `updated_at`. Indexing like `meta["created_at"]` implicitly requires presence (KeyError otherwise), but nothing forbids a seventh key. If `build_meta()` started emitting `"revision"`, this test still passes.
- `TestJsonExportMeta` (~lines 36–56): `assert "meta" in data`, then per-field checks on `data["meta"]`.
- `TestSqliteMeta.test_init_sets_metadata` (~lines 182–194): `rows["schema_version"] == SCHEMA_VERSION` and membership checks `"created_at" in rows` — presence, not set equality.
- `tests/test_import_json.py` `test_round_trip_metadata`: `assert "challenges" in node_a["metadata"]`.

**Targeted absence checks (one key at a time, not exhaustive):**
- `assert "accepted_pr" not in n2.metadata` — `tests/test_roundtrip.py`, `TestFullRoundTrip.test_all_fields_survive` (~line 188). This is the **only key-level negative assertion in the entire shown suite**, covering one key in one context.
- Substring absences on rendered output: `"Source URL" not in md` (~line 49), `"Accepted PR" not in md` (~line 94), `"Accepted PR" not in captured.out` (~line 131), `"---" not in body` (`tests/test_metadata.py` ~line 138).

**Whole-dict equality:** exactly one instance — `assert fm == {}` (~line 130) — which asserts the *parser returns an empty dict* for frontmatter-free text, not a key-set contract on `meta`.

**Set equality:** exactly one instance — the antecedents check above — and it concerns node IDs in a justification, not dict keys.

**Closest thing to a shape check:** `test_double_round_trip_stability` (`tests/test_roundtrip.py`, ~line 239) compares two exports line-by-line after filtering out lines starting with `updated_at`. This catches export/import *asymmetry* — if the import path dropped a frontmatter line, `md2` would differ and the test fails. But an extra meta key that survives the round trip appears in both exports and passes silently.

**"Schema" is a version string, not a validator.** Every `schema` occurrence in the tests refers to the `SCHEMA_VERSION` constant (`"1.0"`) or the `schema_version` *data field* stamped into JSON, markdown frontmatter, and the `network_meta` table. Tests assert its value (e.g., `meta["schema_version"] == "1.0"` at line 18; `data["meta"]["schema_version"] == SCHEMA_VERSION` at line 42) but never validate the surrounding structure. There is no `jsonschema`, `pydantic`, or `validate(...)` anywhere in the shown files.

# Practical Implications

- **Extra keys are invisible to the suite.** A stray key introduced by `build_meta()`, `api.export_network`, or SQLite meta persistence would not fail any shown test.
- **Missing keys are partially caught** — via KeyError on indexing and `in` membership checks — so the suite enforces *presence*, never *exactness*.
- **The only guard against unwanted keys is narrow**: `accepted_pr` must not appear in a node's metadata when never set, and "Source URL"/"Accepted PR" lines must not appear in markdown when empty. Anything else is unchecked.
- **Backward compatibility is an explicit design constraint**: `test_import_without_meta_is_safe` (`tests/test_metadata.py`, ~lines 77–102) feeds hand-built JSON *without* a `meta` key into `api.import_json` and expects success. Any future schema enforcement must keep this legacy-input path working.

# What's Missing from the Observations

- The implementation of `build_meta` in `reasons/metadata.py` — we can't enumerate the keys it actually emits, so we can't say what an exact-key assertion *should* pin.
- The complete `tests/` directory listing — only three files were dumped, and given the false negatives, other test files could contain mechanisms the greps missed.
- The grep tool's semantics (regex vs. fixed-string, file scope, case sensitivity) — needed to explain the contradictions.
- `reasons/export_markdown.py` and `reasons/import_beliefs.py` — how meta keys map to frontmatter lines determines whether extra keys would even surface in output.

## Topics to Explore

- [function] `reasons/metadata.py:build_meta` — The producer of the `meta` dict; enumerating its actual emitted keys defines what an exact-key assertion or schema would need to pin down.
- [file] `reasons/export_markdown.py` — How `meta` keys serialize to YAML frontmatter lines; this determines whether an extra key would leak into exports and perturb the double-round-trip comparison.
- [function] `reasons/import_beliefs.py:strip_frontmatter` — The target of the suite's only whole-dict equality (`assert fm == {}`); understand how it handles unknown frontmatter keys on the way back in.
- [general] `metadata-exactness-strategy` — Decide between adding `assert set(meta.keys()) == {...}` tests, adopting jsonschema/pydantic for export validation, or accepting open key sets given the backward-compat requirement in `test_import_without_meta_is_safe`.
- [general] `grep-tooling-verification` — Re-run all five searches with plain-text patterns and confirmed scope; three reported zero-match counts are demonstrably false negatives, so no "no matches" claim about this suite is currently trustworthy.

## Beliefs

- `meta-tests-permit-extra-keys` — Every metadata assertion in the three shown test files is per-field or membership-based, so an extra key added to `build_meta`'s output would pass the entire suite.
- `schema-version-is-a-stamped-field` — `SCHEMA_VERSION` ("1.0") is asserted as a data value in JSON, markdown frontmatter, and the SQLite `network_meta` table; no test validates the meta structure via jsonschema or pydantic.
- `accepted-pr-is-the-only-key-absence-assertion` — The sole key-level negative assertion in the shown tests is `assert "accepted_pr" not in n2.metadata` in `tests/test_roundtrip.py` (`TestFullRoundTrip.test_all_fields_survive`).
- `double-round-trip-filters-updated-at` — `test_double_round_trip_stability` compares full markdown exports with `updated_at` lines removed, so it detects export/import asymmetry but not extra keys present in both exports.
- `grep-counts-contain-false-negatives` — The reported zero-match counts for `assert set`, `== {`, and `schema|jsonschema|pydantic|validate` are contradicted by visible file content (e.g., `assert set(...)` at `tests/test_roundtrip.py` ~line 194), so those searches must be re-run before being trusted.
