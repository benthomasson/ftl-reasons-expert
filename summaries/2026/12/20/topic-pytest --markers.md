---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Run it from the repo root and compare its output against the expected set (`pg`, `no_cover`, built-ins) to confirm conftest loading at config time.

# Confirming conftest loading via `pytest --markers`

*(All line numbers below are 0-indexed to match the observation output.)*

## What "it" is

The sentence's antecedent isn't in the repo. The greps prove it: zero matches for `conftest` anywhere in the docs, zero for `pytest_plugins`, zero for `no_cover`, and the only `--trace` hit is `reasons/cli.py:4109` — the product CLI's own flag (`uv run reasons trace NODE`, per CLAUDE.md's command list), which is a red herring. So "it" has to be reconstructed from what the expected output *is*: a **marker list** containing `pg`, `no_cover`, and pytest's built-ins. That pins it to `pytest --markers`, the flag whose documented job is to print "markers (builtin, plugin, and per-project ones)" and exit before collection. The concrete invocation, following CLAUDE.md's "Running Tests" convention (~line 86):

```bash
# from the repo root
uv run --extra test pytest --markers
```

The `--extra test` matters: `pyproject.toml:14` declares `test = ["pytest", "pytest-cov", "pyyaml"]`, and pytest-cov is one of your two expected non-builtin markers. A companion command, `pytest --trace-config`, gives *direct* evidence of loading by listing the conftest files and entry-point plugins pytest considers at startup.

## Where each expected entry comes from

Expected output — compare as a **set of names**, since ordering and prose vary by pytest/pytest-cov version:

```
@pytest.mark.filterwarnings(filter_warning): ...         # pytest core
@pytest.mark.no_cover: disable coverage for this test.   # pytest-cov plugin
@pytest.mark.parametrize(argnames, argvalues, ...): ...  # pytest core
@pytest.mark.pg: requires PostgreSQL (set DATABASE_URL)  # tests/conftest.py
@pytest.mark.skip(reason=None): ...                      # pytest core
@pytest.mark.skipif(condition, ..., reason=...): ...     # pytest core
@pytest.mark.usefixtures(fixturename1, ...): ...         # pytest core
@pytest.mark.xfail(*args, ...): ...                      # pytest core
```

- **`pg`** — registered by `tests/conftest.py:pytest_configure` (lines 8–9):
  ```python
  config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
  ```
- **`no_cover`** — registered by pytest-cov's own `pytest_configure`, loaded via the `pytest11` setuptools entry point. The grep result (0 matches in-repo) is evidence *for* this: the repo never defines it, so its appearance is purely a plugin-availability signal.
- **Built-ins** (`filterwarnings`, `parametrize`, `skip`, `skipif`, `usefixtures`, `xfail`) — registered by pytest core modules during the same configure phase.

## Why "from the repo root"

Two discovery chains must fire, both rooted in the invocation directory:

1. `pyproject.toml:32–33` — `[tool.pytest.ini_options]` with `testpaths = ["tests"]` — must be picked up as the configfile. With no path args, `testpaths` becomes the initial args.
2. Those initial args drive **initial conftest loading**: `tests/conftest.py` is imported and registered as a plugin during configuration.

Run pytest from somewhere that can't see `pyproject.toml` and both chains break *silently*: `testpaths` doesn't apply, the conftest never loads, `pg` vanishes from the output — the check fails in exactly the shape of the failure it's built to detect. Similarly, a bare `pytest` from PATH may resolve to an interpreter without pytest-cov, dropping `no_cover`. (The project itself treats root invocation as canonical: conftest's `_TOOL_ARTEFACTS` whitelist at lines 16–17 tolerates exactly the pytest/pytest-cov/uv artefacts — `.pytest_cache`, `.coverage`, `coverage.xml`, `htmlcov`, `uv.lock` — that root runs produce.)

## Why this confirms loading *at config time*

pytest's startup order is fixed: entry-point plugins load → initial conftests import → `pytest_configure` runs for every registered plugin → collection → session. The `pg` marker only enters the config's ini store during step 3, inside the conftest's `pytest_configure`. `--markers` prints the accumulated value and exits *before* collection. So `pg` in the output is a causal fingerprint: it can only exist if conftest was imported **and** its configure hook ran — config time, not session time.

Note what this check deliberately does *not* exercise — the rest of conftest runs later: `pytest_sessionstart`/`pytest_sessionfinish` (lines 25–40, the repo-root hygiene guard that flips `exitstatus` to `ExitCode.TESTS_FAILED`) and the `pg_api` fixture (lines 47–70) only execute during a session. Also, marker registration is **unconditional** — `pg_available` (line 43) and `skip_no_pg` (line 44) read `DATABASE_URL`, but only for collection-time skipping and the fixture — so this verification needs no PostgreSQL and no environment variables.

## Reading a mismatch

| Symptom | Diagnosis |
|---|---|
| `pg` missing | Conftest never *found* — wrong cwd, configfile missed, or args bypassing `tests/`. (A conftest that *crashed* errors loudly; silent absence means discovery failed.) |
| `no_cover` missing | pytest-cov absent — bare `pytest` or wrong venv; rerun via `uv run --extra test`. |
| Extra markers | An uninvited plugin auto-registered — the documented CI use of `--trace-config`. |
| All 8 present | Conftest loads at config time; safe to run the full 211-test suite. |

## What's missing from the observations

The command itself is inferred, not quoted; no test-file contents were observed, so we can't confirm where `@pytest.mark.pg`/`skip_no_pg` are actually consumed — and CLAUDE.md's test listing (lines ~36–49) names no PG test file despite `pg_api` and the `pg`/`test-pg` extras existing, suggesting stale docs. Installed pytest/pytest-cov versions are also unknown, which affects exact output wording.

## Topics to Explore

- [function] `tests/conftest.py:pytest_configure` — The `config.addinivalue_line` call that injects the `pg` marker, how ini-value accumulation works, and why config-time registration is what satisfies `--strict-markers` validation.
- [file] `pyproject.toml` — The `test`/`pg`/`test-pg` extras and the `[tool.pytest.ini_options]` block that jointly determine which plugins load and whether `tests/conftest.py` is discovered at all.
- [function] `tests/conftest.py:pytest_sessionfinish` — The session-time counterpart to this config-time check: the repo-root hygiene guard that forces `ExitCode.TESTS_FAILED` when tests leak files.
- [general] `pytest-startup-order` — The fixed sequence (entry-point plugins → conftest import → `pytest_configure` → collection → session) that makes `--markers` output a reliable fingerprint of config-time behavior.
- [repo] `tests/` — Finding where `@pytest.mark.pg`, `skip_no_pg`, and `pg_api` are consumed; CLAUDE.md's structure listing names no PG test file, so the marker's actual consumer is unverified.

## Beliefs

- `pg-marker-registration-is-config-time` — `tests/conftest.py` registers the `pg` marker via `config.addinivalue_line` inside `pytest_configure`, which runs during configuration, before any collection or session start.
- `no-cover-maps-to-pytest-cov` — The `no_cover` marker is registered by the pytest-cov plugin (installed via the `test` extra in pyproject.toml), not by any file in this repository.
- `no-cover-requires-test-extra` — `no_cover` disappears from `pytest --markers` output when pytest-cov is missing from the environment, e.g. when a bare `pytest` runs instead of `uv run --extra test pytest`.
- `pg-marker-requires-repo-root-invocation` — `pg` appears only when pytest resolves the repo's `pyproject.toml` as its configfile, because `testpaths = ["tests"]` is what triggers loading of `tests/conftest.py`.
- `pg-marker-registration-ignores-database-url` — The `pg` marker is registered unconditionally; only `skip_no_pg` and the `pg_api` fixture consult the `DATABASE_URL` environment variable.
