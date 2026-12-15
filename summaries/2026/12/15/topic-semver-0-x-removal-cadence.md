---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Since the project is at `0.18.0`, minor bumps are legally breaking under semver; the "wait one minor" rule must be written into `CONTRIBUTING.md` rather than inferred from version numbers.

## Explanation

The codebase observations support the core point: there is no written versioning or compatibility policy, and the project’s version state is inconsistent enough that contributors cannot safely infer the rule from the version number alone.

SemVer’s `0.y.z` rule is the key. In SemVer 2.0.0, major version zero means “initial development”: *anything MAY change at any time*, and the public API should not be considered stable. So for a `0.x` project, a bump from `0.18.0` to `0.19.0` is a **minor** bump numerically, but it is allowed to contain breaking changes. That is what “minor bumps are legally breaking under semver” means here. Unlike `1.x`, where minor bumps normally imply backward compatibility, `0.x` gives consumers no such guarantee.

Because that guarantee is absent, a project-specific rule like “wait one minor” cannot be derived from the version string. It is a policy choice: it needs to say what counts as public API, what counts as a breaking change, whether the wait applies to deprecation/removal, and how long the window is. Without that text in `CONTRIBUTING.md`, contributors and downstream users have to guess.

The observations show that gap directly:

- `CONTRIBUTING.md` has 45 lines, and the returned content covers setup, tests, submitting changes, bug reporting, and the code of conduct. There is no versioning, release, deprecation, or semver section.
- A search for `semver|minor|breaking|wait one minor|semantic version` across docs returned **0 matches**.
- `CHANGELOG.md` line 7 has the top changelog entry as `## [0.18.0] - 2026-04-25`, which matches the premise that the changelog is at `0.18.0`.
- However, `pyproject.toml` line 6 declares `version = "0.59.0"`, not `0.18.0`. That is an important discrepancy: it means the authoritative current version is not consistently visible from the observations, although both `0.18.0` and `0.59.0` are `0.x` and therefore subject to the same SemVer `0.y.z` caveat.
- `CLAUDE.md` documents design decisions and commands but contains no semver or release policy.
- `.github/workflows` contains only `tests.yml`, so the observations show no release/versioning automation that might otherwise encode the policy.

So the statement is correct as a documentation requirement: because the project is in the `0.x` series, minor bumps may break consumers, and the “wait one minor” rule must be written into `CONTRIBUTING.md` rather than assumed from SemVer. It would also be worth resolving the `pyproject.toml` vs `CHANGELOG.md` version mismatch, because contributors looking for the current version get conflicting signals.

## Topics to Explore

- [file] `CONTRIBUTING.md` — Add or inspect a “Versioning and compatibility” section covering SemVer `0.x`, breaking changes, and the wait-one-minor rule.
- [file] `pyproject.toml` — Verify whether `version = "0.59.0"` is authoritative or stale relative to `CHANGELOG.md`.
- [file] `CHANGELOG.md` — Compare changelog entries against release/version policy and see whether breaking changes are already being labeled.
- [file] `.github/workflows/tests.yml` — Check whether release/version enforcement exists elsewhere or whether only tests are automated.
- [general] `semver-0x-policy` — Define the exact public API surface and what “wait one minor” means operationally.

## Beliefs

- `pyproject-declares-version-0-59-0` — `pyproject.toml` line 6 declares the project version as `0.59.0`, conflicting with the stated `0.18.0`.
- `changelog-top-entry-is-0-18-0` — `CHANGELOG.md` line 7 records the most recent changelog entry as `[0.18.0] - 2026-04-25`.
- `contributing-lacks-semver-policy` — `CONTRIBUTING.md` contains no semver, minor-version, breaking-change, or wait-one-minor policy text.
- `docs-search-finds-no-semver-policy` — A documentation-wide search for semver/minor/breaking/wait-one-minor terms returns zero matches.
- `docs-version-0-18-0-only-appears-in-changelog` — The only documentation match for `0.18.0` is `CHANGELOG.md:7`.
