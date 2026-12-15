---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Decide whether the project follows SemVer-like `0.x` rules and whether deprecation windows are release-based, time-based, or both.

## SemVer `0.x` and Deprecation Window Assessment

**Short answer:** The project *acts like* a SemVer `0.x` library and is compatible with 0.x rules, but it does **not** declare a policy. Deprecations exist only as inline aliases with no removal version or date, so neither type of window (release-based nor time-based) is defined.

### 1. Versioning: `0.x`-style in practice, but no written policy

**Signals it follows `0.x` semantics:**

- `pyproject.toml` line 7 declares `version = "0.59.0"` — the project is firmly in the `0.x` line, so under SemVer §4 "major version zero" everything is potentially breaking and there is no public API stability commitment.
- `CHANGELOG.md` line 5 states: *"The format is based on [Keep a Changelog]"* — a changelog discipline, not a versioning discipline.
- The changelog shows breaking changes landing in **minor** bumps, which is exactly what `0.x` SemVer permits:
  - `0.3.0` — `"Renamed from rms to reasons (CLI, library, package)"` (a hard rename of the package/CLI, from `0.2.0`) — breaking, done in a minor.
  - `0.17.0` / `0.18.0` — behavioral additions (`--any`, access-tag inheritance) also in minors.
- Several entries jump straight to a new minor for *pure* fixes (e.g., `0.13.0`, `0.14.0`, `0.15.0`, `0.16.0` are almost all `### Fixed`). Under strict SemVer those would be patches, but `0.x` allows it.

**Signals there is *no* declared policy:**

- `grep_version_policy_docs` for `SemVer|semantic version|0\.x|breaking change|versioning|version policy` returns **0 matches**. Neither `README.md` (lines 1–243, checked in full), `CONTRIBUTING.md` (lines 1–45, checked in full), nor `CHANGELOG.md` contains a versioning statement.
- `CONTRIBUTING.md` covers setup, tests, and PR process but says nothing about version numbers, branching for releases, or breaking-change rules.
- The only release-related file is `.github/workflows/tests.yml` (`list_release_workflows` shows one file); there is no release/publish workflow encoding a bump rule.
- **Evidence of version drift:** `CHANGELOG.md` stops at `[0.18.0] - 2026-04-25` (line 7), but `pyproject.toml` says `0.59.0`. Either the changelog is not kept current with the version bump, or versions are bumped without changelog entries. That alone argues against a disciplined, documented versioning policy.

**Verdict:** The project is *semantically* in the `0.x` regime (breaking changes are permitted in minors, no 1.0 guarantee), but there is no documented commitment. A consumer cannot point at a file and say "the maintainer promised X."

### 2. Deprecation windows: neither release-based nor time-based

**Deprecation policy docs:** `grep_deprecation_policy_docs` for `deprecat|Deprecat|removal|window` returns **0 matches** across all files. No `DEPRECATION.md`, no section in `README.md`/`CONTRIBUTING.md`, no `CHANGELOG.md` block describing deprecation cadence.

**Deprecations in code** (`grep_deprecation_code`, 3 matches):

| Location | Text | What it means |
|---|---|---|
| `reasons/api.py:4735` | `'outdated', 'deprecated', 'fragile', ...` | A heuristic keyword list (e.g., for stale/quality detection), **not** a deprecation mechanism. |
| `reasons/cli.py:3402` | `help="(deprecated alias for --domain-id)"` | An argparse flag kept backwards-compatible. |
| `reasons/cli.py:4300` | `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")` | A stale subcommand alias retained for compatibility. |

Note:
- **No `DeprecationWarning` is ever emitted** — the grep for `DeprecationWarning` returns nothing. Users of the deprecated alias are not warned at runtime.
- **No removal version or date** is attached to either alias. The help string says "(deprecated)" but not "removed in 0.x" or "removed after DATE".
- Both aliases are still registered as fully functional parsers, so they have no expiry.

**Verdict:** Deprecations are **indefinite compatibility shims**, not windows. There is:
- **no release-based window** (nothing says "removed in a future minor/major"), and
- **no time-based window** (no dates, no warnings with deadlines).

If anything, they are "kept forever until someone manually deletes them," which is the absence of a policy, not a policy.

### 3. What's missing / what would change the answer

The observations are sufficient to say "no documented policy, 0.x semantics in practice, no deprecation windows," but the following would strengthen or overturn that conclusion:

- **A release/publish GitHub Action** — only `tests.yml` was listed; if a publish workflow exists elsewhere (e.g., `pyproject`-driven, tag-driven), it might implicitly enforce bump rules. Not observed.
- **The gap between `0.18.0` (changelog) and `0.59.0` (pyproject)** — 41 versions of changelog entries are missing from the observed file. It's possible the missing history contains a stated breaking-change policy or removal schedule; it's also possible it confirms the absence of discipline. Worth reading the full `CHANGELOG.md` beyond the returned 139 lines if it exists.
- **Any `SECURITY.md` / `SUPPORT.md` / issue templates** — standard places where deprecation cadence sometimes gets declared, not observed here.
- **How the deprecated aliases were introduced** — check git blame for `reasons/cli.py:3402` and `:4300` and cross-reference the PR/changelog entry to see whether a removal plan was ever recorded in a PR description (outside the codebase).

## Topics to Explore

- [file] `CHANGELOG.md` — The observed content stops at `0.18.0` while `pyproject.toml` declares `0.59.0`; reading the real file end-to-end would show whether a versioning/deprecation policy is stated in the missing 41 releases.
- [function] `reasons/cli.py:_build_parser` (or wherever `sub.add_parser` is called) — Confirms whether deprecated parsers (`research`, `--domain-id` alias) are wired as true aliases or as separate code paths, and whether they route through a warner.
- [general] `deprecation-cadence` — Search for any `DeprecationWarning`, `warnings.warn`, `FutureWarning`, or `RemovedIn` patterns across the repo to verify the "no runtime warning" finding; the grep only covered `deprecat` spellings.
- [general] `release-automation` — Check whether any tag-driven publish workflow (PyPI, `uv publish`, `setuptools` release) exists outside `.github/workflows/tests.yml`, since that's where a bump rule would live.
- [diff] `0.2.0..0.3.0` — The `rms` → `reasons` rename is the clearest example of a breaking change in a minor bump; inspecting the diff confirms whether compatibility shims were provided or the break was clean.

## Beliefs

- `project-is-in-0-x-line` — `pyproject.toml` line 7 declares `version = "0.59.0"`, so the package is on the `0.x` SemVer line and has no 1.0 API-stability guarantee.
- `no-version-policy-is-documented` — `grep_version_policy_docs` for `SemVer|semantic version|0\.x|breaking change|versioning|version policy` returns 0 matches; neither `README.md`, `CONTRIBUTING.md`, nor `CHANGELOG.md` contains a versioning statement.
- `minor-bumps-contain-breaking-changes` — `CHANGELOG.md` records the `rms` → `reasons` package/CLI rename under `0.3.0` (a minor bump from `0.2.0`), consistent with `0.x` SemVer where breaking changes are permitted in minors.
- `deprecations-have-no-removal-window` — Both deprecated CLI aliases (`reasons/cli.py:3402` `--domain-id`, `reasons/cli.py:4300` `research`) are plain `argparse` aliases with no removal version or date, and no `DeprecationWarning` is emitted anywhere in the repo.
- `changelog-lags-declared-version` — `CHANGELOG.md` stops at `[0.18.0]` while `pyproject.toml` declares `0.59.0`, indicating the changelog is not synchronized with the version bump.
- `api-deprecated-token-is-not-a-mechanism` — The `'deprecated'` string at `reasons/api.py:4735` is an entry in a keyword heuristic list, not a deprecation API.
