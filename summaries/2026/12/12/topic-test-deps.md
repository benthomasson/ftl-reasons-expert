---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: `pyproject.toml` test extras currently lack `pytest-timeout`; decide whether to add it or standardize on `join(timeout=…)` assertions before landing any deadlock regression test.

## Recommendation

**Decision: standardize on explicit `join(timeout=...)` + liveness assertions for the deadlock regression test first. Do not treat `pytest-timeout` as a substitute for a bounded join, and do not add it as a prerequisite unless you also configure a suite-wide timeout.**

The current config shows no timeout infrastructure at all:

- `pyproject.toml:15` defines the `test` extra as `["pytest", "pytest-cov", "pyyaml"]`; `pytest-timeout` is absent.
- `pyproject.toml:17` defines `test-pg` without `pytest-timeout` as well.
- `pyproject.toml:33-34` contains only `testpaths = ["tests"]` under `[tool.pytest.ini_options]`; there is no `timeout = ...` setting.
- Searches found **zero** existing references to `pytest-timeout` / `pytest.mark.timeout`.
- Searches found **zero** existing `join(... timeout=...)` assertions.
- Searches found **zero** existing deadlock/hang/threading tests.

So if you add `pytest-timeout` to `pyproject.toml:15` alone, it would be inert unless you also configure it in `[tool.pytest.ini_options]` or pass `--timeout` in CI. It also would not be installed by the `test-pg` extra unless you add it there too.

A deadlock regression test should fail deterministically and locally. The minimum pattern should be:

```python
thread = threading.Thread(target=worker, daemon=True)
thread.start()
thread.join(timeout=1.0)
assert not thread.is_alive(), "worker did not finish; possible deadlock"
```

Using a daemon thread or an isolated subprocess matters because a failing `is_alive()` assertion can otherwise leave a non-daemon thread alive and hang the test process at exit. A bare `join()` is exactly the wrong primitive for a deadlock regression test.

`pytest-timeout` is still useful as a **suite-level safety net** for hangs that occur outside the explicit join, but it is a separate policy decision. If you want that guard, add it to both relevant extras and configure it, for example:

```toml
test = ["pytest", "pytest-cov", "pyyaml", "pytest-timeout"]
test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov", "pytest-timeout"]

[tool.pytest.ini_options]
testpaths = ["tests"]
timeout = 30
```

I cannot verify whether CI already has a job-level timeout because `.github/workflows/tests.yml` exists but its contents were not returned, and the CI pytest-invocation search returned no matches. That should be checked before deciding to add a new plugin dependency.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm how pytest is invoked and whether CI already enforces job-level timeouts.
- [file] `pyproject.toml` — Decide whether to add `pytest-timeout` to `test` and `test-pg` and configure `timeout` under `[tool.pytest.ini_options]`.
- [general] `deadlock-regression-test-pattern` — Establish the required `join(timeout=...)`, `is_alive()`, daemon-thread, and cleanup pattern before adding the test.
- [function] `tests/conftest.py:pytest_sessionfinish` — Understand how session failures and cleanup interact with a test that may leave a thread or artifact behind.
- [general] `pytest-timeout-ci-policy` — Decide whether a suite-wide timeout is required policy or only optional defense-in-depth.

## Beliefs

- `pyproject-test-extra-lacks-pytest-timeout` — The `test` extra at `pyproject.toml:15` contains `pytest`, `pytest-cov`, and `pyyaml`, but not `pytest-timeout`.
- `pytest-config-has-no-timeout-setting` — `[tool.pytest.ini_options]` at `pyproject.toml:33-34` defines only `testpaths`, with no timeout configuration.
- `no-existing-deadlock-tests` — Searching for `deadlock|hang|threading.Thread|Thread\(` found zero matches in the observed codebase.
- `no-existing-join-timeout-assertions` — Searching for `join(... timeout=...)` found zero matches.
- `conftest-has-no-timeout-fixture` — `tests/conftest.py` defines PostgreSQL marker/session hooks at lines 9-10 and 26-41, but no timeout-related fixture or hook.
