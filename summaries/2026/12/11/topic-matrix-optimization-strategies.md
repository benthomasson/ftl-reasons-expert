---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Patterns like `include`/`exclude` to pin Windows to a single Python version and `fail-fast: false` trade-offs.

## What the observations tell us

- The only workflow file listed is `.github/workflows/tests.yml`.
- Searches for `fail-fast`, `windows`, `include:|exclude:`, and `python-version` all returned **zero matches**.
- The observations do **not** include the YAML contents or line numbers, so I cannot cite specific lines or verify the matrix configuration directly.

So: there is no observed evidence in `.github/workflows/tests.yml` that these patterns are currently used. The absence of literal matches does not prove the behavior is absent, because matrices can be built via expressions, reusable workflows, scripts, or different spelling. But based only on the gathered data, the workflow appears not to contain these literal patterns.

## Pattern: `include`/`exclude` to pin Windows to one Python version

GitHub Actions matrixes support `include` and `exclude` under `jobs.<job_id>.strategy.matrix`.

### `exclude`: remove unwanted combinations

If the base matrix intentionally covers many OS/Python combinations, `exclude` is the clearest way to pin Windows to a single Python version:

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
    python-version: ["3.10", "3.11", "3.12"]
    exclude:
      - os: windows-latest
        python-version: "3.10"
      - os: windows-latest
        python-version: "3.11"
```

This leaves `windows-latest` running only with Python `3.12`.

**Trade-offs:**

- **Pro:** Explicit and easy to audit. You can see exactly which combinations are removed.
- **Pro:** Keeps the base matrix broad and applies platform-specific exceptions in one place.
- **Con:** The exclusion list grows if you add more Python versions later.
- **Con:** It is easy to forget to update exclusions when the matrix changes.

### `include`: add a special Windows combination

Another approach is to leave Windows out of the base OS list and add one Windows job via `include`:

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest]
    python-version: ["3.10", "3.11", "3.12"]
    include:
      - os: windows-latest
        python-version: "3.12"
```

**Trade-offs:**

- **Pro:** Compact when Windows should run only one special configuration.
- **Pro:** Makes the Windows exception visible as an added job.
- **Con:** `include` semantics can be less intuitive than `exclude` because it both augments existing combinations and can create new ones depending on the matrix.
- **Con:** If Windows is later added to the base `os` list, `include` will not remove the extra Windows combinations.

## Pattern: `fail-fast: false`

By default, GitHub Actions matrix jobs use `fail-fast: true`: when one matrix job fails, GitHub cancels queued and in-progress sibling jobs. Setting `fail-fast: false` lets all matrix jobs finish.

```yaml
strategy:
  fail-fast: false
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
    python-version: ["3.11", "3.12"]
```

**Trade-offs:**

- **Pro:** You get results from every matrix cell, which is useful for platform-specific failures, version-specific failures, and flaky tests.
- **Pro:** A single early failure does not hide failures in other OS/Python combinations.
- **Con:** It consumes more CI minutes because all jobs run even after one has failed.
- **Con:** Feedback can be noisier and slower because many jobs may report failures.
- **Con:** If Windows is pinned to one Python version, the matrix is smaller, so `fail-fast: false` is less expensive than it would be in a large matrix.

In practice, `include`/`exclude` controls **which matrix jobs exist**, while `fail-fast: false` controls **what happens to sibling jobs after one fails**. They are related because reducing the matrix size via pinning makes non-fail-fast behavior cheaper.

## Observations vs. the requested pattern

There is no observed `fail-fast`, `windows`, `include:`, `exclude:`, or `python-version` in the gathered search results for `.github/workflows/tests.yml`. No line numbers are available. To confirm whether the workflow actually implements either pattern, the actual YAML content must be inspected.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the actual matrix and `strategy` configuration, including line numbers and job names.
- [general] `github-actions-matrix-include-exclude` — Learn the exact additive vs. subtractive semantics of matrix `include` and `exclude`.
- [general] `fail-fast-ci-tradeoffs` — Compare CI cost, feedback latency, and diagnostic coverage when disabling fail-fast.
- [general] `windows-python-support-policy` — Determine why Windows should be pinned to a single Python version and whether that is a permanent support constraint.
- [general] `workflow-search-scope` — Confirm whether the searches covered the full workflow YAML and any expression-generated matrix logic.

## Beliefs

- `tests-workflow-is-only-workflow` — `.github/workflows/tests.yml` is the only workflow file listed under `.github/workflows`.
- `fail-fast-literal-not-found` — The search for `fail-fast` returned zero matches.
- `windows-literal-not-found` — The search for `windows` returned zero matches.
- `matrix-include-exclude-literal-not-found` — The search for `include:|exclude:` returned zero matches.
- `python-version-literal-not-found` — The search for `python-version` returned zero matches.
