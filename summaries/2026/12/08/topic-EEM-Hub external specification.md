---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Locate the normative EEM model-card/repository/network schema outside this repo.

# Locating the Normative EEM Schema Outside This Repo

## Short answer

This repository **consumes and produces** EEM artifacts but does **not** define, vendor, or link to the normative schema. The only external anchor the code exposes is the **`EEM-Hub` organization on HuggingFace** (`https://huggingface.co/EEM-Hub`), defined in `reasons/hf.py:11` (`DEFAULT_HF_ORG = "EEM-Hub"`) and `reasons/hf.py:10` (`HF_BASE = "https://huggingface.co"`). To find the actual normative spec, the codebase tells you *where the artifacts live*, not *where the spec lives*.

## What the code does reveal

**The card is generated locally, not loaded from a spec.**

- `reasons/export_card.py:1` — "Export a reasons network as a HuggingFace-compatible EEM card (README.md)." This is a *producer* of the format.
- `reasons/export_card.py:69` — emits `"type: eem"` as YAML frontmatter; `tests/test_export_card.py:49-53` (`test_type_is_eem`) pins this.
- `reasons/export_card.py:52` — `project_name = meta["project_name"] or "eem"` is a local fallback; nothing validates it against an external schema.
- `reasons/export_card.py:43` — `base_network: Parent EEM this was derived from` is the provenance field; again, written by convention, not looked up.
- `reasons/export_card.py:146` — the card lists itself (`| README.md | This EEM card |`), so the "model-card" is literally the README with frontmatter.

**The repository/network payload is also local convention.**

- `reasons/api.py:2424` — "Uploads network.json, beliefs.md, and README.md (EEM card)." So the triple `{network.json, beliefs.md, README.md}` is the *repository* layout the tool assumes.
- `reasons/api.py:2470` — `"url": f"https://huggingface.co/{parsed_id}"` — points the user at the HF repo, not at any spec.
- `reasons/cli.py:3802-3815` (`pull`, `publish`) and `reasons/cli.py:3846-3851` (`export-card`) surface the same three files to the CLI, with `base_network` as a provenance option.

**A schema version is expected, but only in a fixture.**

- `tests/test_hf_default_org.py:20` — `"meta": {"schema_version": "1.0", "project_name": "test-eem"}`. This is the *only* place `schema_version` appears, and it's test data. There is no constant, JSON Schema, or validation code for it anywhere in the search results. That implies version 1.0 exists elsewhere and this repo is just echoing it.

**The backwards-compat shims add nothing.**

- `reasons_lib/export_card.py:1-3`, `reasons_lib/network.py:1-3`, `reasons_lib/hf.py:1-3` are pure `from reasons.X import *` re-exports — no schema logic there either.

## What the observations do *not* contain

The search results are explicit about the absence:

- `search_docs_for_eem_schema_references` returned only **false positives** in `CODE_OF_CONDUCT.md` (matches on the word "deem", lines 43/72/76). No docs page references a spec.
- `read_readme_for_spec_links` — 244 lines of `README.md`; **zero** EEM or HuggingFace mentions. No "Spec" or "Conformance" section.
- `read_claude_guidance_for_spec_links` — 99 lines of `CLAUDE.md`; **zero** EEM mentions. Even the project structure list omits `export_card.py` and `hf.py`.
- `search_for_external_urls_in_related_files` — every URL is either the HF hub base, an HF repo URL, a GitHub *blob* URL used for source-pinning (`reasons/check_stale.py:577`), or a localhost test endpoint. **No link to a spec repository, JSON Schema file, or normative document.**

So the code cannot be followed to a normative definition. It is a client implementation of a format whose definition lives in a separate `EEM-Hub` project (or sibling repo) that this repository neither vendors nor points at.

## How you would actually locate it

Given only this codebase, the defensible path is:

1. Start at `https://huggingface.co/EEM-Hub` (the org named as the default in `reasons/hf.py:11`). Look for a pinned spec repo or an org-level README — that is where the `type: eem` / `schema_version: "1.0"` contract most plausibly lives.
2. Cross-reference the fields this repo emits (`type`, `project_name`, `base_network`, and `meta.schema_version`) against whatever the org publishes; those four names are the de facto test vectors this code will satisfy.
3. Check whether a sibling directory or monorepo contains the schema; the code gives no hint either way, so this must be done outside the evidence.

## Why this matters for a colleague

If you change `export_card.py` (e.g., add a frontmatter field, bump `schema_version`), you are **not** protected by any in-repo contract — the only guardrails are `tests/test_export_card.py` (asserts `type == "eem"`, `base_network`, etc.) and `tests/test_hf_default_org.py`. Any conformance change has to be coordinated with the external `EEM-Hub` spec owner, because this repo has no copy of the normative rules to diff against.

## Topics to Explore

- [repo] `https://huggingface.co/EEM-Hub` — The default org from `reasons/hf.py:11`; the most likely home of the normative EEM spec and any `schema_version` reference
- [file] `reasons/export_card.py` — The only EEM producer; read it in full to enumerate every field the code claims conformance to
- [file] `tests/test_hf_default_org.py` — Contains the sole `schema_version: "1.0"` assertion (line 20); the closest thing to a conformance test in-repo
- [function] `reasons/hf.py:resolve_repo_id` — Defines how bare names map to `EEM-Hub/<name>`, i.e. the repository-naming convention the schema presumably fixes
- [general] `eem-schema-versioning` — The repo echoes `schema_version` but never validates it; worth tracing where version negotiation is actually enforced

## Beliefs

- `normative-schema-not-vendored-in-repo` — No EEM spec file, JSON Schema, or spec URL exists in the codebase; `README.md` and `CLAUDE.md` contain zero EEM references.
- `export-card-implements-eem-frontmatter` — `reasons/export_card.py` writes `type: eem` and provenance fields as YAML frontmatter; no external validator is called.
- `eem-publishing-defaults-to-EEM-Hub` — `reasons/hf.py:11` sets `DEFAULT_HF_ORG = "EEM-Hub"`, and `resolve_repo_id` maps bare names there.
- `eem-repository-contains-three-artifacts` — `reasons/api.py:2424` uploads exactly `network.json`, `beliefs.md`, and `README.md` (the EEM card).
- `schema-version-1.0-is-asserted-only-in-tests` — `tests/test_hf_default_org.py:20` is the only occurrence of `schema_version`, indicating the versioned contract lives outside this repo.
