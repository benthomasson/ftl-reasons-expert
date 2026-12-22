---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Search issues, design docs, and changelog entries for any planned normalization or removal of one route.

# Planned Normalization or Removal of a Route: Search Results

## Short answer

**Nothing in the repository documents a planned normalization or removal of any route.** In fact, "route" isn't a first-class concept in this codebase at all — it's a CLI tool plus a dict-returning Python API (`reasons/api.py`, exposed as `reasons_lib.api` per CHANGELOG.md line 136), with no HTTP layer or routing table. The word "route" appears exactly **twice** in the entire codebase, and both hits are incidental.

## What was searched

| Source | Coverage | Result |
|---|---|---|
| `CHANGELOG.md` | All 140 lines, releases 0.1.0 → 0.18.0 | No `### Removed` or `### Deprecated` sections; no normalization/removal language |
| `CLAUDE.md` (design doc) | All 99 lines | Zero mentions of "route" |
| Doc-wide regex for `route` | Docs only | **0 matches** |
| Regex for `normali[sz]\|deprecat\|consolidat\|unif\|remov` | Docs | **0 matches** |
| Code-wide regex for `route` | Source + tests | 2 incidental matches (below) |
| `.github/` directory | Full listing | Only `workflows/` and `workflows/tests.yml` — no issue templates or RFCs |

## The two "route" hits — and why neither is a removal candidate

### 1. `tests/test_add_justification.py:107`

```
"""Adding a justification to a premise gives it a backup route."""
```

This is **TMS domain vocabulary**, not an API route. Per CLAUDE.md's Key Concepts: *"Multiple justifications: A node is IN if ANY justification is valid."* A "backup route" here means a second justification giving a node an alternate path to IN status. It's a docstring over a test — nothing anywhere plans to touch it.

### 2. `tests/test_embeddings.py:215`

```
raise urllib.error.HTTPError(request.full_url, 404, "Not Found", {}, io.BytesIO(b"no such route"))
```

A **mocked 404 response body** in a test fixture — the error message a fake server returns, not a route definition. It does hint that the embeddings feature talks to some HTTP endpoint, but no route inventory or removal plan accompanies it.

## The nearest thing to a "normalization" — and why it isn't a route

The single normalization event in project history is the **0.3.0 rename from `rms` to `reasons`** (CHANGELOG "### Changed" — the only `Changed` section in the entire file). To keep that non-breaking, `reasons_lib/` was kept as a "backwards-compat shim — re-exports from `reasons/`" (CLAUDE.md lines 24 and 35). If any removal were planned, deprecating that shim is the *only* plausible candidate — but:

- No changelog entry marks it deprecated or slated for removal.
- CLAUDE.md describes it in the present tense with no sunset date.
- Ironically, CHANGELOG.md line 136 (the 0.1.0 entry) still calls the API layer `reasons_lib.api` — a **pre-rename reference that was never normalized**, which is evidence *against* any active normalization effort.

Similarly, the CLI command surface (27 commands per the 0.18.0 entry) only ever grows: scanning 0.1.0 → 0.18.0, commands are added, never removed.

## What these observations cannot rule out

- **GitHub issues.** Issues live in the tracker, not the repo. `.github/` contains exactly two entries — `workflows/` and `workflows/tests.yml` — so there are no issue templates, roadmap files, or RFCs to inspect. A removal planned in an issue would be invisible here.
- **Inline TODO/FIXME comments.** The regex searches covered CHANGELOG.md and CLAUDE.md, not code comments inside `reasons/` or `tests/`.
- **Other design docs.** No `docs/` directory or dev-notes files were observed; CLAUDE.md is the only design document in the dataset.

**Bottom line:** if someone told you a route was being removed, that claim did not originate from the changelog, the design doc, or any in-repo artifact. The GitHub issue tracker itself is the next place to check.

## Topics to Explore

- [general] `github-issue-tracker` — `.github/` holds only `workflows/tests.yml`, so issue-tracker plans are invisible from the repo; searching the actual issues for "route", "normalize", or "deprecate" is the only way to close this gap.
- [file] `tests/test_add_justification.py` — The "backup route" docstring at line 107 is the only domain use of the word; reading the test clarifies TMS justification semantics (a node stays IN via any valid justification).
- [file] `tests/test_embeddings.py` — Line 215's mocked 404 "no such route" implies an HTTP-facing embeddings service; worth mapping what endpoints exist and whether any have removal TODOs.
- [file] `reasons_lib/__init__.py` — The backwards-compat shim created by the 0.3.0 `rms`→`reasons` rename; checking for `DeprecationWarning`s or removal comments would reveal any implicit sunset plan.
- [general] `todo-fixme-audit` — Doc-level regexes missed inline comments; a grep for TODO/FIXME/HACK across `reasons/` and `tests/` would catch removal plans living only in code.

## Beliefs

- `no-normalization-or-removal-plan-documented` — The pattern `normali[sz]|deprecat|consolidat|unif|remov` matches zero times across the observed docs, and no `### Removed` or `### Deprecated` section appears in any of the 14 changelog releases (0.1.0–0.18.0).
- `route-mentions-are-incidental` — "route" occurs exactly twice in the codebase: a test docstring (`tests/test_add_justification.py:107`) and a mocked HTTP 404 body (`tests/test_embeddings.py:215`); neither defines a routable endpoint.
- `backup-route-means-alternate-justification` — Per CLAUDE.md's "a node is IN if ANY justification is valid," the "backup route" at `tests/test_add_justification.py:107` denotes a second justification giving a node an alternate path to IN status.
- `reasons-lib-shim-has-no-sunset-date` — `reasons_lib/` exists solely to re-export from `reasons/` after the 0.3.0 `rms`→`reasons` rename (CLAUDE.md lines 24, 35), with no documented deprecation or removal timeline.
- `github-dir-contains-only-ci-workflow` — `.github/` contains exactly `workflows/` and `workflows/tests.yml`; there are no issue templates or in-repo design RFCs, so planned work tracked in GitHub issues cannot be verified from the repository.
