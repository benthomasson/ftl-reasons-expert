---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Whether 3.13 is genuinely supported today or being added speculatively; the CI matrix and `pyproject.toml`'s `requires-python` must agree.

## Verdict

**3.13 is genuinely supported, not speculative — at least as far as static configuration can prove.** It sits in the merge-blocking CI matrix with a real interpreter install, and `requires-python = ">=3.10"` in `pyproject.toml` (line 10, 0-indexed) permits it with no upper cap. The two artifacts agree. Two caveats below: we haven't seen the *full* workflow file, and two of the grep observations are provable false negatives you should ignore.

## The two artifacts, side by side

**`pyproject.toml`** (`[project]` table):
- `requires-python = ">=3.10"` — a floor with no ceiling. Nothing like `<3.13` or `<4` capping it off.
- `dependencies = []` — the core package has **zero runtime dependencies**.
- No `classifiers` key anywhere (we have all 35 lines of the file) — there is no `Programming Language :: Python :: 3.13` advertising.

**`.github/workflows/tests.yml`** — the only workflow in the repo:
- Line 14: `python-version: ["3.10", "3.11", "3.12", "3.13"]`
- Lines 22–23: `Set up Python ${{ matrix.python-version }}` → `uv python install ${{ matrix.python-version }}`

Note the setup mechanism: `uv python install` downloads a real python-build-standalone CPython build (the standard GIL build — the matrix says `"3.13"`, not `"3.13t"`). And because the grep for `python-version` returned exactly three matches, we can confirm there's no `actions/setup-python` step hiding elsewhere — 3.13 is installed and exercised by the same path as every other version. Also, the matrix is a flat list of strings, so there's no per-version `continue-on-error` baked into the matrix definition itself; any experimental gating would have to live at the step/job level, in parts of the file we haven't read.

## Do they agree?

| Python | In CI matrix (tests.yml:14) | Satisfies `>=3.10` |
|---|---|---|
| 3.10 | ✅ | ✅ |
| 3.11 | ✅ | ✅ |
| 3.12 | ✅ | ✅ |
| 3.13 | ✅ | ✅ |
| 3.14+ | ❌ | ✅ (untested) |

Every CI version is permitted by `requires-python`, and the declared floor (3.10) is itself tested — floors that CI never runs are the ones that silently rot, so testing the floor is the healthy signal. The only asymmetry is the standard one: an open-ended `>=` formally admits future interpreters CI hasn't seen. That's normal and arguably correct. The actual disagreement patterns — a cap below a tested version, or matrix entries below the floor, or a `requires-python` bump ahead of CI — are all absent here.

## Genuine or speculative?

The speculative pattern looks like: bumping `requires-python` or adding a classifier for a version you never test. This repo is the reverse — the version is **tested but not advertised**. Three signals point to genuine support:

1. **Enforcement.** 3.13 is in the matrix and `uv python install` fetches an actual interpreter (line 23). Assuming the unread remainder of the workflow runs pytest, a 3.13 failure blocks merge.
2. **No dependency exposure.** `dependencies = []` means base-package 3.13 compatibility reduces to the pure-Python `reasons`/`reasons_lib` packages against the 3.13 stdlib. There's no compiled wheel that could make 3.13 support conditional.
3. **Extras floors are loose enough.** `psycopg[binary]>=3.1`, `scikit-learn>=1.2` etc. let the resolver pick versions with 3.13 wheels rather than pinning to pre-3.13 releases.

So: **declared ✅** (`requires-python`), **verified ✅** (CI matrix + real install), **advertised ❌** (no classifiers). Two out of three, and the two that matter mechanically — pip/uv consult `requires-python`, not classifiers.

## What the observations can't tell us

1. **The full workflow is unseen.** We have grep hits at lines 14, 22–23 but not the test step, whether extras (`test-pg`, `cluster`) are installed per leg, or any step-level `continue-on-error`. This is the biggest open question.
2. **Greenness is a runtime fact.** Static config proves intent; only the Actions run history proves the 3.13 leg actually passes.
3. **The changelog can't date the change.** CHANGELOG.md's newest entry is **0.18.0** while `pyproject.toml` declares **0.59.0** — the log is ~41 versions stale. We know CI itself landed in 0.13.0 ("GitHub Actions CI workflow for running tests on push and PR (#8)"), but not when `"3.13"` joined the matrix.
4. **Two greps are false negatives — disregard them.** `grep_313_mentions_everywhere` (`3\.13`) returned 0 matches even though tests.yml line 14 literally contains `"3.13"`. Likewise, the `requires-python|Programming Language :: Python` grep returned 0 despite `requires-python = ">=3.10"` being plainly in the file we read. Almost certainly the tool doesn't support regex metacharacters (`\.`, `|`) and searched them literally. Trust the direct file reads; the "no classifiers" conclusion still holds, but on the strength of the complete 35-line pyproject read, not that grep.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The grep only surfaced lines 14, 22–23; read the full file to confirm the test command, whether extras install per matrix leg, and whether any step/job-level `continue-on-error` or `fail-fast` setting weakens the 3.13 gate.
- [diff] `git log -S '"3.13"' -- .github/workflows/tests.yml` — The changelog is stale (0.18.0 vs pyproject's 0.59.0), so git history is the only way to date when 3.13 entered the matrix and see whether it arrived with dependency bumps or test fixes.
- [general] `ci-run-greenness` — Static config shows intent; check recent Actions runs to confirm the 3.13 leg is actually passing on pushes and PRs.
- [general] `extras-python-313-wheels` — psycopg, scikit-learn, and sentence-transformers each gained 3.13 wheels at different upstream versions; verify whether CI exercises any extras and whether their floors resolve cleanly on 3.13.
- [general] `python-trove-classifiers` — The project declares no `Programming Language :: Python :: 3.x` classifiers; decide whether to advertise the tested matrix on PyPI, which would also document the 3.10 floor.

## Beliefs

- `requires-python-admits-entire-ci-matrix` — Every entry in tests.yml's `python-version` matrix (3.10–3.13) satisfies `requires-python = ">=3.10"`, and the declared floor 3.10 is itself tested, so the two artifacts never disagree.
- `ci-matrix-enforces-python-3-13` — tests.yml installs each matrix interpreter via `uv python install` (line 23), so the 3.13 leg runs the suite on a real CPython 3.13 and its failure fails the workflow unless the unread remainder of the file opts out.
- `core-package-has-zero-runtime-dependencies` — `dependencies = []` in pyproject.toml means base-install 3.13 compatibility depends only on the pure-Python `reasons`/`reasons_lib` packages and the stdlib, with no compiled-wheel risk.
- `pyproject-omits-python-trove-classifiers` — pyproject.toml contains no `classifiers` key, making `requires-python` the sole machine-readable Python-version contract; PyPI metadata will not advertise 3.13 support.
- `requires-python-uncapped-admits-untested-versions` — `>=3.10` has no upper bound, so Python 3.14+ install cleanly today even though CI verifies only 3.10 through 3.13.
