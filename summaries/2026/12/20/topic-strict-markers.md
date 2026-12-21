---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Evaluate adding `--strict-markers` (or `filterwarnings = ["error::pytest.PytestUnknownMarkWarning"]`) to turn typos like `@pytest.mark.pgg` into collection errors in CI.

# Evaluation: `--strict-markers` for this repo

## Verdict

Yes — add it, and do it via `addopts` in `pyproject.toml` rather than on the CI command line. Prefer `--strict-markers` over the `filterwarnings` variant. The repo has exactly **one** custom marker (`pg`), registered dynamically in `tests/conftest.py`, so the blast radius is tiny — and the grep for `pgg` returned zero matches, so there is no existing typo to fix. This is cheap, preventive hardening that matches the fail-loud conventions already present in `conftest.py`.

## What happens today: a typo'd marker fails silently

1. The pytest configuration in `pyproject.toml` (the `[tool.pytest.ini_options]` section, lines 33–34) contains **only** `testpaths = ["tests"]`. There is no `addopts`, no `filterwarnings`, no `markers` — nothing that escalates warnings into errors.
2. The only registered custom marker is `pg`, registered at runtime in `tests/conftest.py:9–10` (`pytest_configure` → `config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")`).
3. So `@pytest.mark.pgg` evaluates during module import at collection, finds `pgg` unregistered, emits a `PytestUnknownMarkWarning`, and the run still **exits 0**. CI stays green; the typo is a one-line entry in a warnings summary nobody reads.

The concrete damage here is *selection*, not skipping. Postgres gating is enforced by `skip_no_pg` (a `skipif` keyed on `DATABASE_URL`, `tests/conftest.py:44–45`) and the `pytest.skip` inside the `pg_api` fixture (`tests/conftest.py:51–52`) — the `pg` marker is purely declarative. A typo'd marker therefore doesn't break skip logic; it breaks `pytest -m pg` (silently deselects the test) and `pytest -m "not pg"` (silently includes it). Given the `pg`/`test-pg` extras at `pyproject.toml:16–17`, CI plausibly has a database leg that selects with `-m pg` — a typo there silently drops tests from that leg while the build stays green.

## The change and its mechanics

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--strict-markers"]
```

With `--strict-markers`, the unknown-mark check stops warning and hard-fails at decoration time. Since `pytest.mark.pgg` is evaluated while pytest imports the test module, the failure surfaces during collection: pytest reports the offending file/line, prints "errors during collection", and exits non-zero — exactly the CI failure mode you want. The error message also points at marker registration docs, so the fix is obvious to whoever trips it.

Putting it in `addopts` matters because **we cannot currently see how CI invokes the suite**. The only workflow is `.github/workflows/tests.yml`, and a grep for `"pytest"` inside it returned zero matches — it presumably runs through a wrapper (a Makefile target, script, or runner). `addopts` from `pyproject.toml` applies to every pytest invocation rooted at this repo regardless of wrapper, so that unknown doesn't block the change.

## Why `--strict-markers` over `filterwarnings = ["error::pytest.PytestUnknownMarkWarning"]`

- `--strict-markers` is the purpose-built switch: a deterministic `fail()` with an actionable message. Its enforcement doesn't depend on the warnings subsystem at all — `-W` overrides, `-p no:warnings`, or a broader `filterwarnings` list can't mask it.
- The `filterwarnings` route is entirely a warnings-filter mechanism, and `PytestUnknownMarkWarning` is issued through pytest's config-time warning channel; how that interacts with ini `filterwarnings` (which pytest applies around collection and test execution) has shifted across pytest versions. Since this project doesn't pin pytest (`test = ["pytest", "pytest-cov", "pyyaml"]`, `pyproject.toml:15`), version-insensitive behavior is worth paying for. Also note `filterwarnings` is first-match-wins, so the entry would have to stay ahead of any broader rules added later.
- Avoid the deprecated `--strict` alias; use `--strict-markers` (supported since pytest 4.5).

## Risk assessment for this codebase

- **Registered after the change:** `pg` (`conftest.py:10`) plus builtins (`skip`, `skipif`, `parametrize`, `usefixtures`, `xfail`). `skip_no_pg` at `tests/conftest.py:45` uses builtin `skipif`, so it's unaffected.
- **Timing nuance:** `pytest_configure` completes before collection, so `@pytest.mark.pg` in test modules passes strict validation. The only theoretical trap is a mark accessed at module scope inside `conftest.py` itself (executed at import, before its own `pytest_configure` fires) — but conftest's only module-level mark is builtin `skipif`, so this repo is safe.
- **The provided inventory is not trustworthy:** it reports zero `pytest.mark.<name>` matches, yet `tests/conftest.py:45` visibly contains `pytest.mark.skipif`. The search clearly excluded conftest (and can't see markers applied via imported decorators like `@skip_no_pg`). Before flipping the flag, grep `tests/` recursively for `pytest\.mark\.` — or just enable it locally; strict mode will enumerate every violation with file and line.
- **Philosophy fit:** `pytest_sessionfinish` (`tests/conftest.py:30–41`) already rewrites `session.exitstatus` to `pytest.ExitCode.TESTS_FAILED` when tests pollute the repo root. Strict markers is the same "fail loud, fail early" policy applied to test metadata.

## Gaps in the observations

- **The CI test command is unknown.** We know `.github/workflows/tests.yml` exists but have no content — and the "pytest" grep returning nothing is odd on its face. The workflow needs to be read to confirm it doesn't override ini config (e.g., `-o addopts=...`, a custom `-c`) and whether it has a `-m pg` leg.
- **Full marker usage is unknown.** Only `conftest.py` was shown; any ad-hoc marks (`slow`, `integration`, …) in test modules would become collection errors the moment the flag lands — desired, but you want to discover them locally, not from a red CI run.

## Suggested diff

```diff
 [tool.pytest.ini_options]
 testpaths = ["tests"]
+addopts = ["--strict-markers"]
+# Optional: make the marker self-documenting via `pytest --markers`;
+# if added, drop the addinivalue_line at tests/conftest.py:10 to avoid
+# a duplicate entry.
+markers = ["pg: requires PostgreSQL (set DATABASE_URL)"]
```

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow in the repo; reading it is required to confirm how CI invokes the suite (a grep for "pytest" found nothing, suggesting a wrapper) and whether a `-m pg` database leg exists.
- [file] `pyproject.toml` — Where the change lands (`[tool.pytest.ini_options]`, lines 33–34); also shows the unpinned `test`/`test-pg` extras that determine which pytest version actually enforces the flag.
- [function] `tests/conftest.py:pytest_configure` — The dynamic `pg` marker registration (line 10) that strict mode must honor; compare against declaring `markers` statically in pyproject.toml.
- [general] `marker-audit` — A full recursive grep of `tests/` for `pytest.mark.` and imported decorators like `@skip_no_pg`; the provided inventory contradicts conftest.py:45, so its scope is incomplete.
- [general] `warnings-policy` — Whether the project wants a broader `filterwarnings` strategy (e.g., erroring on DeprecationWarnings) and how `--strict-markers` composes with `-W` overrides and `-p no:warnings`.

## Beliefs

- `conftest-registers-pg-marker` — The only custom pytest marker, `pg`, is registered at runtime by `pytest_configure` in `tests/conftest.py` (line 10) via `config.addinivalue_line`, and `[tool.pytest.ini_options]` in pyproject.toml declares no `markers` list.
- `unregistered-marks-warn-only-today` — Because the observed config has no `addopts`, no `filterwarnings`, and no `-W error`, a typo such as `@pytest.mark.pgg` currently emits only a `PytestUnknownMarkWarning` and the run exits 0.
- `skipif-implements-pg-gating` — PostgreSQL gating is enforced by `skip_no_pg` (tests/conftest.py:44–45, a `skipif` on `DATABASE_URL`) and the `pytest.skip` inside `pg_api` (lines 51–52), so the `pg` marker exists only for `-m` selection and documentation.
- `strict-markers-satisfied-by-conftest-registration` — `pytest_configure` completes before collection begins, so enabling `--strict-markers` will not flag `@pytest.mark.pg`; only marks registered nowhere (true typos) fail.
- `no-pgg-typo-exists` — A codebase-wide search for `pgg` returned zero matches, so adding strict markers is preventive hardening rather than a fix for an existing typo.
