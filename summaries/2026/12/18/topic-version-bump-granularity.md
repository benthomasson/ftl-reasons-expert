---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide and document whether versions increment per PR or per release; every other ambiguity in the process follows from this one.

## Decision

There is **no explicit written versioning policy** in the observed docs: `find_versioning_policy_mentions_in_docs` returned `total_count: 0`. Based on the repository artifacts, the intended/observed model is **versions increment per release, not per PR**.

Evidence:

- `CONTRIBUTING.md` lines 26–30 describe the PR flow — fork, add tests, run tests, open a PR — with **no instruction to bump the version**.
- `CONTRIBUTING.md` line 32 emphasizes “one logical change per PR,” which is about review scope, not release numbering.
- `CHANGELOG.md` line 4 states the format is based on Keep a Changelog. The changelog then groups many changes under one version heading:
  - `CHANGELOG.md` line 6: `## [0.18.0] - 2026-04-25`
  - `CHANGELOG.md` lines 9–18: many added features/fixes, including PR references such as `(#38, PR #42)` on line 9.
  - `CHANGELOG.md` line 20: `## [0.17.0] - 2026-04-18`
  - `CHANGELOG.md` line 32 includes `(#16, PR #17)` under `0.16.0`
  - `CHANGELOG.md` line 50 includes `(#11, PR #14)` under `0.14.0`
- `pyproject.toml` line 6 contains the package version: `version = "0.59.0"`.

So the changelog behaves like a **release log**: multiple PRs and multiple changes roll into one version. That is incompatible with “bump the version in every PR” as the primary policy.

However, the process is **not consistently enforced**:

- `pyproject.toml` line 6 says `0.59.0`.
- `CHANGELOG.md` line 6 tops out at `0.18.0`.
- The only GitHub workflow is `.github/workflows/tests.yml`, and the workflow search for `version|bump|release|tag|publish` returned `total_count: 0`.
- There is no observed release automation or documented source of truth for the current version.

## Recommended documentation

Adopt and document **per-release versioning**. A short `CONTRIBUTING.md` or `RELEASING.md` section should say:

```md
## Versioning

Versions increment per release, not per pull request.

- PR authors do not modify `version` in `pyproject.toml`.
- Maintainers bump `pyproject.toml` and add/update the corresponding
  `CHANGELOG.md` version section at release time.
- PRs should add tests for behavior changes, as described in the PR workflow.
```

The missing piece is the **source of truth**: resolve `pyproject.toml` line 6 (`0.59.0`) against `CHANGELOG.md` line 6 (`0.18.0`) before relying on either as authoritative.

## Topics to Explore

- [file] `CHANGELOG.md` — Confirm how multiple PR references and changes are grouped under single release headings.
- [file] `pyproject.toml` — Inspect line 6 and reconcile `0.59.0` with the changelog top entry `0.18.0`.
- [file] `.github/workflows/tests.yml` — Verify that CI only runs tests and does not perform version bumps, tags, or publishing.
- [general] `release-policy` — Decide whether to add an explicit `RELEASING.md` or a `CONTRIBUTING.md` versioning section.
- [general] `version-source-of-truth` — Determine whether `pyproject.toml`, `CHANGELOG.md`, or a Git tag is authoritative.

## Beliefs

- `changelog-groups-multiple-prs-under-single-version` — `CHANGELOG.md` places multiple changes and PR references such as `PR #42` under one version heading (`0.18.0`).
- `contributing-guide-omits-version-bump` — `CONTRIBUTING.md` lines 26–30 describe PR submission without instructing contributors to bump `pyproject.toml`.
- `pyproject-version-mismatches-changelog` — `pyproject.toml` line 6 declares `0.59.0`, while `CHANGELOG.md` line 6 top entry is `0.18.0`.
- `release-automation-absent` — The only GitHub workflow is `.github/workflows/tests.yml`, and workflow search for version/release/tag/publish returned zero matches.
- `changelog-follows-keep-a-changelog` — `CHANGELOG.md` line 4 states the format is based on Keep a Changelog.
