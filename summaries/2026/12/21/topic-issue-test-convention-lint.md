---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Whether any CI, pre-commit, or pytest plugin enforces the `_issue<N>.py` / docstring shape; absent that, drift like #16 is expected.

# Is the `_issue<N>.py` / docstring convention enforced anywhere?

**Short answer: no.** Nothing in CI, pre-commit config, or the pytest setup inspects test filenames or module docstrings. The convention exists only as an exemplar — `tests/test_check_stale_issue25.py` — plus (presumably) prose in agent-guidance docs. Every layer where enforcement *could* live is either absent or busy enforcing something else. Drift like #16 is therefore the expected outcome, not an anomaly.

## Walking each enforcement surface

**CI.** There is exactly one workflow: `.github/workflows/tests.yml`. Its contents weren't read, so I can't quote its steps — but three facts make a hidden naming check very unlikely:

1. The 11-entry repo root listing contains no `scripts/` directory, Makefile, or any script such a workflow could invoke for a naming check.
2. `CONTRIBUTING.md:16–19` defines the gate as bare `pytest`.
3. No lint tooling is configured anywhere for a workflow to run (see below).

**Pre-commit.** No `.pre-commit-config.yaml`. One honest caveat: the root listing omits `.github` and `.claude` even though both demonstrably exist (we found `tests.yml` and `.claude/skills/reasons/SKILL.md` separately), so that listing filters hidden paths and can't *by itself* prove a dotfile's absence. The stronger evidence is `CONTRIBUTING.md:9–14`: the "Setting up" section is `venv` → `pip install -e ".[test]"` → done. There is no `pre-commit install` step, which any repo using pre-commit would have. And `pyproject.toml` — all 35 lines of it — contains no `[tool.ruff]`, `[tool.flake8]`, `[tool.mypy]`, or any other lint section.

**pytest config.** `[tool.pytest.ini_options]` (`pyproject.toml:33–34`) sets exactly one key: `testpaths = ["tests"]`. Default collection patterns (`test_*.py`) still apply. Note what this means: `test_check_stale_issue25.py` is collected *because* it starts with `test_`, not because of the `issue25` token. The `_issue<N>` substring is collection-inert — a file for #16 named `test_whatever.py` runs identically.

**pytest hooks.** `tests/conftest.py` is the only place with hook logic, and it enforces two things, neither of which is naming or docstrings:

- `pytest_configure` (line 9) registers the `pg` marker.
- `pytest_sessionstart` / `pytest_sessionfinish` (lines 26–41) enforce filesystem hygiene: if a run leaves *new* entries in the repo root, `session.exitstatus` is forced to `ExitCode.TESTCode.TESTS_FAILED` — the project's one opinionated, mechanically-enforced convention, and it's about checkout cleanliness, not issue tags.

There is no `pytest_collect_file`, `pytest_itemcollected`, or collection-modification hook anywhere that could read a module's `__doc__`.

**Plugins.** `CONTRIBUTING.md:22–23` states it outright: *"The project uses pytest with no additional plugins beyond pytest-cov."* The `test` extra at `pyproject.toml:15` (`["pytest", "pytest-cov", "pyyaml"]`) agrees. No docstring linter (flake8-docstrings, ruff `D` rules) appears in any dependency group.

## Grep corroboration

The only two `_issue` matches in the entire codebase are substrings of unrelated test *function* names:

- `tests/test_api.py:945` — `def test_issue_false_positive_excluded(self, db_path)`
- `tests/test_review.py:520` — `def test_displays_flags_for_issues(self, db_path)`

No code reads, generates, or validates the `_issue<N>.py` pattern. A convention with zero references outside its own exemplar has no enforcement path.

## The convention is real — but purely exemplar-based

`tests/test_check_stale_issue25.py` demonstrates the intended shape: the issue number embedded in the filename, and a module docstring (lines 1–4) opening *"Tests for issue #25: check_stale reports missing source files."* But an exemplar is not a contract. `CONTRIBUTING.md:28` tells contributors only to *"Add tests for any new behaviour or bug fix"* — it never mentions the per-issue filename or docstring shape. The convention apparently lives in tribal knowledge plus `CLAUDE.md` / `.claude/skills/reasons/SKILL.md`, which are advisory prose, not checks.

## Consequence

Everything that can fail a build here is satisfied by a drifted test: pytest collects any `test_*.py`, the tests pass, no new root entries appear. A #16 fix with conventionally-named tests and no issue docstring is fully green through CI. Drift is the default state of an unenforced convention — it will recur until a `pytest_collect_file` hook, a docstring lint in CI, or a documented rule in CONTRIBUTING.md makes the shape load-bearing.

## Gaps in the observations

1. **`.github/workflows/tests.yml` contents** — unread. I'm inferring it runs pytest (possibly plus the `pg` suite). If it contained a custom naming check, the answer would change — though nothing in the repo suggests such a script exists to be called.
2. **`CLAUDE.md` / `.claude/skills/reasons/SKILL.md` contents** — unread. These may be where the convention is *specified*, which would tell us it's documented-but-unenforced rather than purely implicit.
3. **The #16 artifact itself** — I haven't seen the test file (or its absence) for issue #16, so I can confirm nothing would have caught the drift, but not characterize the specific deviation.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole CI workflow; read its steps to confirm it only runs pytest (and optionally the pg suite) with no naming or docstring checks.
- [file] `CLAUDE.md` — Likely the prose source of the `_issue<N>.py` / docstring convention; determines whether the rule is written down anywhere a human contributor would see it.
- [file] `.claude/skills/reasons/SKILL.md` — The agent skill doc may codify the per-issue test shape; shows whether enforcement was ever planned for AI-assisted contributions.
- [file] `CHANGELOG.md` — Locate the #16 entry to identify the drifting fix, then compare its tests against the `test_check_stale_issue25.py` exemplar.
- [general] `enforcement-hook-design` — Sketch a `pytest_collect_file` hook in `tests/conftest.py` (or a CI grep step) that fails collection for bug-fix test modules lacking an issue-numbered docstring.

## Beliefs

- `pyproject-defines-only-testpaths` — `pyproject.toml`'s only tool configuration is `[tool.pytest.ini_options]` with `testpaths = ["tests"]` (lines 33–34); no lint or docstring-tool sections exist anywhere in the file.
- `conftest-enforces-repo-root-cleanliness` — `tests/conftest.py`'s `pytest_sessionfinish` hook (lines 30–41) forces `ExitCode.TESTS_FAILED` when a run leaves new entries in the repo root, the repo's only mechanically enforced test convention, unrelated to filenames or docstrings.
- `issue-pattern-has-no-code-references` — The codebase's only `_issue` string matches are incidental substrings of test function names at `tests/test_api.py:945` and `tests/test_review.py:520`; nothing references or validates the `_issue<N>.py` convention.
- `test-check-stale-issue25-exemplifies-convention` — `tests/test_check_stale_issue25.py` encodes the per-issue test shape by example only: issue number in the filename and a module docstring opening "Tests for issue #25: check_stale reports missing source files."
- `missing-enforcement-causes-convention-drift` — Because no CI job, pre-commit hook, or pytest plugin validates the per-issue test shape (and CONTRIBUTING.md never documents it), a #16-style fix that skips the shape still produces a fully green CI run.
