---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Learn the exact shape of `pytest --collect-only -q` output (per-item lines + trailing `N tests collected`) so `wc -l` doesn't silently overcount.

The repo observations do **not** contain an actual `pytest --collect-only -q` run, so we cannot prove the exact byte-for-byte output from this repository alone. What we can say is:

- There is no observed `--collect-only` usage: `find_collect_only_usage.total_count` is `0`.
- There is no observed `pytest ... -q` invocation pattern: `find_pytest_invocation_patterns.total_count` is `0`.
- The only observed `wc` use is in `.git/hooks/pre-commit.sample:32`, and it is `wc -c`, not `wc -l`.
- `.github/workflows/tests.yml` exists, but its contents were not provided, so any CI line-counting there is unchecked.
- `pyproject.toml` lines 33–34 configure only `testpaths = ["tests"]`; there is no `addopts` customizing pytest output. `pyproject.toml` line 15 declares `pytest` without a version pin, so quiet-output formatting can vary by installed pytest version.

## What `pytest --collect-only -q` typically looks like

A common shape is:

```text
tests/test_example.py::test_one
tests/test_example.py::test_two

2 tests collected in 0.01s
```

The important parts are:

1. **Per-item lines** — one line per collected test item, usually a node ID like `tests/test_example.py::test_one`.
2. **Optional blank line** — many pytest versions print a blank line before the final summary.
3. **Trailing summary line** — for example:
   - `2 tests collected in 0.01s`
   - `1 test collected in 0.01s` — note singular `test`
   - `no tests collected in 0.01s`
   - With selection filters, versions may include extra summary text such as deselected counts.

So if you run:

```bash
pytest --collect-only -q | wc -l
```

you are counting **all output lines**, not tests. In the example above, `wc -l` returns `4` if the blank line is present, or `3` without it, while the actual test count is `2`. Warnings, plugin messages, or custom terminal output add even more non-test lines.

The repository has one custom source of extra terminal output: `tests/conftest.py:30` defines `pytest_sessionfinish`, and lines `36–40` can write an additional red terminal line if collection/imports leave new entries in the repository root. Line `41` also changes the exit status to `pytest.ExitCode.TESTS_FAILED`. So even without running tests, custom session hooks can affect both line count and pipeline behavior.

To avoid silent overcounting, do not treat `wc -l` on `pytest --collect-only -q` as a test count. Either parse the trailing summary line, count only node-ID lines, or use a machine-readable pytest report.

## What is missing

To know the exact shape for this repo, we still need:

- Actual stdout from `pytest --collect-only -q` using the project’s installed pytest version.
- The installed pytest version, since `pyproject.toml:15` does not pin it.
- The contents of `.github/workflows/tests.yml`.
- Any active pytest plugins that may add output.
- Any CI script that pipes `pytest --collect-only` into `wc -l`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Check whether CI uses `pytest --collect-only -q | wc -l` or another line-counting pattern that could overcount.
- [general] `pytest-collect-only-output-format` — Run `pytest --collect-only -q` in this repo and capture exact stdout, including blank lines and singular/plural summary forms.
- [function] `tests/conftest.py:pytest_sessionfinish` — Inspect how this hook can emit an extra terminal line and alter exit status at session end.
- [file] `pyproject.toml` — Review the unpinned `pytest` dependency on line 15 and the `[tool.pytest.ini_options]` block on lines 33–34.
- [general] `robust-test-counting` — Compare parsing the `N tests collected` summary, counting node-ID lines, and using JUnit/JSON reports instead of `wc -l`.

## Beliefs

- `collect-only-usage-is-absent` — The observed repository has zero matches for `collect-only` and zero matches for `pytest ... -q` invocation patterns.
- `pytest-output-includes-non-test-lines` — `pytest --collect-only -q` writes per-item node-ID lines plus a trailing summary line, so `wc -l` counts at least one non-test line.
- `conftest-can-emit-extra-terminal-output` — `tests/conftest.py:pytest_sessionfinish` can write an additional terminal line when new repository-root entries appear during a session.
- `pytest-version-is-unpinned` — `pyproject.toml` line 15 declares `pytest` without a version constraint, so exact quiet-output formatting may vary by environment.
- `pytest-config-is-testpaths-only` — `pyproject.toml` lines 33–34 set `testpaths = ["tests"]` and do not define `addopts` or output-format overrides.
