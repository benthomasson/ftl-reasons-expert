---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Concrete spec for what to hit (`pypi.org/pypi/ftl-reasons/json` for the identity check, `libraries.io/api/pypi/ftl-reasons/dependents` for the list) and where to commit the output so the "external importers" claim is auditable

## Short answer

There is **no existing concrete spec or implementation** in the observed codebase for hitting:

- `https://pypi.org/pypi/ftl-reasons/json`
- `https://libraries.io/api/pypi/ftl-reasons/dependents`

The searches for `external importers`, `libraries.io`, and `pypi.org/pypi|ftl-reasons` all returned **0 matches**. So the repo does not currently contain an auditable record of the “external importers” claim.

The only `dependents` implementation in this repo is the **internal belief-network reverse index**, not external package dependents. For example:

- `reasons/__init__.py:38` defines `dependents: set[str] = field(default_factory=set)  # reverse index`
- `reasons/network.py:27` defines `Network._rebuild_dependents()`
- `reasons/network.py:34` clears `node.dependents`
- `reasons/import_agent.py:31` has `_fixup_dependents()`
- `reasons/build_wiki.py:146` and `reasons/build_wiki.py:211` read internal `dependents`
- `reasons/compact.py:44` sorts nodes by `len(n.dependents)`

Those are all about the internal reasons graph, not PyPI/libraries.io. Also, the only CI workflow observed is `.github/workflows/tests.yml`.

## Proposed concrete audit contract

To make the claim auditable, commit the raw API responses plus a manifest under a dedicated audit directory. For example:

```text
audit/external_importers/
  README.md
  manifest.json
  pypi_identity.json
  libraries_io_dependents.json
```

This directory does **not** exist in the observations; it is the missing commit target.

### 1. PyPI identity check

Hit:

```http
GET https://pypi.org/pypi/ftl-reasons/json
```

No authentication is required.

Acceptance criteria:

- HTTP `200`
- JSON response contains `info.name`
- Require `info.name == "ftl-reasons"`

Commit the full raw response as:

```text
audit/external_importers/pypi_identity.json
```

If identity fails, do not use the libraries.io result as evidence for the claim.

### 2. libraries.io dependents list

Hit:

```http
GET https://libraries.io/api/pypi/ftl-reasons/dependents
```

libraries.io requires an API key. The auditable spec should read it from an environment variable, e.g.:

```text
LIBRARIES_IO_API_KEY
```

and call:

```text
https://libraries.io/api/pypi/ftl-reasons/dependents?api_key=$LIBRARIES_IO_API_KEY
```

Do **not** commit the API key or any URL containing the API key.

Acceptance criteria:

- HTTP `200` and JSON response
- Record the raw response
- Record the response count
- If `404`, record the status and mark the result as “not found / no data returned”, not silently as “zero dependents”
- If `401`, `403`, `429`, or other auth/rate-limit failures, mark the audit as failed

Commit the raw response as:

```text
audit/external_importers/libraries_io_dependents.json
```

### 3. Commit an audit manifest

Commit:

```text
audit/external_importers/manifest.json
```

with fields such as:

```json
{
  "claim": "external importers",
  "package": "ftl-reasons",
  "fetched_at_utc": "2026-...",
  "pypi_identity": {
    "url": "https://pypi.org/pypi/ftl-reasons/json",
    "status": 200,
    "file": "pypi_identity.json",
    "sha256": "...",
    "info_name": "ftl-reasons",
    "identity_ok": true
  },
  "libraries_io_dependents": {
    "url": "https://libraries.io/api/pypi/ftl-reasons/dependents",
    "status": 200,
    "file": "libraries_io_dependents.json",
    "sha256": "...",
    "dependents_count": 3
  }
}
```

This makes the claim reproducible: another developer can re-fetch the two endpoints, inspect the raw JSON, and compare the manifest hashes.

### 4. Add verification in CI/tests

The observed CI has only:

```text
.github/workflows/tests.yml
```

There is no external-importer audit test or workflow. To make the claim stay auditable, add something like:

- `tests/test_external_importers_audit.py` — verify that `manifest.json` exists, references existing raw files, and records `info_name == "ftl-reasons"`
- optionally a CI job that regenerates the responses as artifacts, but do **not** auto-commit secrets or API-key-bearing URLs

## What is missing today

Based on the observations, the following are absent:

- No code calling `pypi.org/pypi/ftl-reasons/json`
- No code calling `libraries.io/api/pypi/ftl-reasons/dependents`
- No `LIBRARIES_IO_API_KEY` handling
- No `audit/external_importers/` output directory
- No manifest or checked-in raw API response
- No test or CI job for the external-importers claim
- No occurrence of the phrase `external importers` in the searched code

So the claim is **not auditable from the current repository state**. The internal `dependents` code in `reasons/network.py` and related files must not be confused with external package dependents from libraries.io.

## Topics to Explore

- [file] `reasons/network.py` — Implements the internal `dependents` reverse index via `_rebuild_dependents()`, which is unrelated to libraries.io external dependents
- [function] `reasons/network.py:_rebuild_dependents` — Shows exactly what `dependents` means in this repo and why it cannot be used as evidence for external importers
- [file] `tests/test_dependents_integrity.py` — Documents the internal dependents invariant and mutation coverage
- [file] `.github/workflows/tests.yml` — The only observed CI workflow; an external-importers audit job would need to be added here or in a new workflow
- [general] `external-importers-audit-artifact-layout` — Decide and document the exact committed layout for `pypi_identity.json`, `libraries_io_dependents.json`, and `manifest.json`

## Beliefs

- `external-importers-claim-has-no-code-reference` — Searching for `external importers` returned 0 matches in the observed codebase.
- `libraries-io-reference-is-absent` — Searching for `libraries.io` returned 0 matches in the observed codebase.
- `pypi-identity-check-is-not-implemented` — Searching for `pypi.org/pypi|ftl-reasons` returned 0 matches in the observed codebase.
- `repo-dependents-are-internal-belief-graph` — `dependents` is a node field in `reasons/__init__.py:38` and is rebuilt by `Network._rebuild_dependents()` in `reasons/network.py:27`.
- `ci-has-only-tests-workflow` — `.github/workflows` contains only `tests.yml` in the observations.
