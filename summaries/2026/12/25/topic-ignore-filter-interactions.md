---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Test `branches-ignore` and `paths-ignore` behavior, including what happens if positive and ignore variants for the same filter type are combined.

# Testing `branches-ignore` / `paths-ignore` — What the Repo Actually Contains

## The short version

**The behavior this task asks us to test does not exist in this codebase yet.** Every probe came back empty: there is no filter-evaluation code, no tests for it, and no workflow file that even mentions `branches-ignore` or `paths-ignore`. The only concrete artifact is `.github/workflows/tests.yml`, whose contents we don't have. So this task is greenfield work. Below I cover (1) what the empty results establish, (2) the GitHub Actions semantics the tests are meant to pin down — including the combined positive+ignore case, which is the crux of the task — and (3) what's missing before the tests can be written.

## What the observations establish

| Observation | Pattern | Result |
|---|---|---|
| `find_branches_ignore_references` | `branches-ignore` | 0 matches |
| `find_paths_ignore_references` | `paths-ignore` | 0 matches |
| `list_github_workflows` | — | `.github/workflows` contains exactly one file: `tests.yml` |
| `find_branches_filter_logic_in_python` | `"branches"` / `'branches'` | 0 matches |
| `find_paths_filter_logic_in_python` | `"paths"` / `'paths'` | 0 matches |
| `find_workflow_or_glob_matching_code` | `fnmatch` / `workflow` | 0 matches |

Three conclusions, in increasing strength:

1. **The ignore keys are used nowhere.** `branches-ignore` and `paths-ignore` return zero matches in the searched scope — no code, YAML, docs, or fixtures. These two searches carry no `_in_python` qualifier (unlike the next two), suggesting they were repo-wide; if so, `.github/workflows/tests.yml` doesn't use ignore filters either — its triggers are either unfiltered or positive-only, and we can't tell which without its contents.
2. **No Python code touches these keys.** The `"branches"`/`"paths"` string-literal searches found nothing, so nothing reads these keys out of a parsed workflow document. There is no evaluator to test.
3. **The strongest signal:** `fnmatch|workflow` → 0 matches. Not only is there no glob-matching implementation (`fnmatch`, `pathspec`, `wcmatch`, or otherwise), no Python in the searched scope even contains the word "workflow". This rules out the charitable reading "the implementation exists but the tests are missing" — *neither half exists*.

Because every search returned `total_count: 0`, there are no functions or line numbers to cite — that absence **is** the finding. The task title reads as planned work, almost certainly paired with (or dependent on) an implementation task for the trigger-filter evaluator itself. A less likely but possible reading: these are characterization tests against an external dependency or GitHub's live behavior, in which case the glue code also hasn't been written.

## The semantics the tests must encode

Since there's no code to read, precision about the spec is what matters. GitHub Actions trigger-filter behavior:

1. **Ignore-only filters default to running.** With only `branches-ignore: [docs/**]` (or `paths-ignore`), the workflow runs for *everything* that doesn't match the patterns — an ignore filter never restricts to a whitelist, it carves out a blacklist.
2. **`paths-ignore` is all-or-nothing per push.** The run is suppressed only when *every* changed file matches an ignore pattern. A push touching both `docs/readme.md` and `src/main.py` still triggers a workflow with `paths-ignore: [docs/**]`, because one file escaped the patterns.
3. **Same-type positive + ignore is invalid — the crux of this task.** GitHub explicitly disallows defining both `branches` and `branches-ignore` for the same event (likewise `paths`/`paths-ignore`, `tags`/`tags-ignore`). There is no precedence rule — the workflow file fails validation and never runs. The supported way to mix inclusion and exclusion is negation *inside the positive list*: `branches: [releases/**, !releases/**-alpha]`. So the test the task asks for must assert that the evaluator **rejects the combination with a validation error** rather than silently preferring one filter. That is the design decision embedded in the task, and since no code exists, whoever writes the test is also choosing the contract.
4. **Cross-type combination is legal and AND-ed.** A `branches`-family filter and a `paths`-family filter on the same event must *both* be satisfied. Only mixing positive and ignore variants of the *same* type is forbidden.
5. **Negation ordering inside a positive filter.** Documented as order-sensitive: a negative pattern after a positive match excludes, a positive pattern after a negative match re-includes. Doc wording on edge cases has shifted over time, so tests should pin exact expectations explicitly.

## What's missing before the tests can be written

1. **Contents of `.github/workflows/tests.yml`** — the observation only lists the directory. We don't know whether it has any filters, or whether it could serve as a fixture (probably not for ignore-filter tests, per point 1 above — inline YAML fixtures will be needed).
2. **Search scope** — the zero-match results are only conclusive if the greps covered YAML, tests, and docs directories, not just Python sources. The observation names imply broad scopes for the first two searches, but that's an inference, not a recorded fact.
3. **The implementation target** — no module exists to test. Is the evaluator meant to be written in this repo (a sibling task), or wrapped from a dependency? That determines whether these tests drive development or characterization.
4. **Test conventions** — framework (pytest?), fixture layout, and existing test files were not captured.
5. **Spec source of truth** — GitHub's current docs vs. a reference implementation (e.g., `act` in Go). They agree on the headline rules but can diverge on pattern syntax (`**` semantics, `!` handling), which directly changes what the tests should assert.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow file in the repo; read it to see whether it uses any branch/path filters and whether it can double as a fixture, or whether fixtures must be authored from scratch.
- [repo] `tests-and-fixtures-layout` — Locate any existing test files, framework config, or YAML samples elsewhere in the repo that the zero-match searches may have missed due to scope.
- [general] `github-actions-filter-semantics` — The upstream spec the tests must encode: ignore-defaults-to-run, the all-changed-files-ignored skip rule, same-type positive+ignore rejection, `!` negation ordering, and AND across filter types.
- [general] `glob-engine-selection` — Decide between `fnmatch`, `pathspec`, and `wcmatch` for pattern matching; handling of `**` and `!` differs across engines and will dictate what the tests can assert.
- [diff] `git log -- .github/workflows/` — Check whether `tests.yml` ever used branch/path filters that were removed, which would reveal prior art and intended semantics.

## Beliefs

- `ignore-filter-references-are-absent` — Searches for the literal strings `branches-ignore` and `paths-ignore` returned zero matches, so no code, config, or fixture in the searched scope exercises these filter keys today.
- `filter-evaluation-is-unimplemented` — No Python code contains `branches`/`paths` string literals or any `fnmatch`/`workflow` reference, so trigger-filter evaluation has not been implemented — not merely untested.
- `same-type-positive-and-ignore-is-invalid` — GitHub Actions disallows defining both `branches` and `branches-ignore` (or `paths` and `paths-ignore`) for one event; a conforming evaluator must treat the combination as a validation error, not apply precedence.
- `paths-ignore-skips-only-when-all-files-match` — A `paths-ignore` filter suppresses a run only when every changed file matches an ignore pattern; a push touching both an ignored and a non-ignored file still triggers the workflow.
- `cross-type-filters-are-anded` — `branches`-family and `paths`-family filters on the same event are legal together and combine with logical AND: the trigger fires only when both filter groups are satisfied.
