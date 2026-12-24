---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Whether the test suite ever runs on Windows; absent that, any POSIX assumption would go undetected.

# Does the test suite ever run on Windows?

**No — every automated run of the test suite happens on Linux, so any POSIX assumption in the code or tests would pass CI undetected.** In fact, it's stronger than "undetected": POSIX-only code is *structurally invisible* to this CI setup, because Linux is the one platform where such code works.

## The evidence

### 1. CI is Linux-only, with three chances to catch nothing

The repository has exactly one workflow file, `.github/workflows/tests.yml`, and it defines three jobs — all pinned to Linux:

- Line 11: `runs-on: ubuntu-latest`
- Line 29: `runs-on: ubuntu-latest`
- Line 60: `runs-on: ubuntu-latest`

There is no `windows-latest`, no `macos-*`, and no matrix that includes them. There's also no indirect Windows coverage: GitHub's `ubuntu-latest` runners can only execute Linux containers, and even a WSL-based step would still be Linux. Whatever those three jobs do (Python version matrix, a PostgreSQL job given the `DATABASE_URL` gating in `tests/conftest.py`, coverage — the observations don't show the steps), all of it runs on Linux.

### 2. The codebase has zero platform awareness

The grep for `sys.platform | os.name | platform.system | Windows | win32` returned **zero matches** across the repo. That has two consequences:

- **No Windows adaptation exists** — nothing branches on platform to accommodate Windows differences.
- **No platform skips exist** — there is no `pytest.mark.skipif(sys.platform == "win32", ...)`. If the suite *were* run on Windows, every test would attempt to execute, so a Windows run would be maximally revealing. But that run never happens.

### 3. No *known* POSIX-only constructs — but the sweep was narrow

Both POSIX-oriented greps came back empty: no imports of `fcntl`, `pwd`, `grp`, `resource`, `termios`, `posix`, or `syslog`, and no `SIGHUP`/`SIGKILL`, `getuid`, `setsid`, `os.fork`, `/tmp/` literals, `os.symlink`, or `shell=True`. So today there is no POSIX-only construct matching those specific patterns. That lowers the risk — but the patterns are narrow. They would **miss**, for example:

- `from fcntl import ...` (only `import fcntl` was matched), or dynamic imports
- `os.kill` / signal-semantics assumptions, `select()` on non-socket fds, `AF_UNIX` sockets
- `os.chmod` with POSIX mode bits, `stat.S_*` assertions in tests
- other hardcoded paths (`/dev/`, `/var/`), subprocess code relying on POSIX exec/process-group behavior, environment-variable case-sensitivity assumptions

And crucially, the actual source packages (`reasons`, `reasons_lib`, per `[tool.setuptools] packages` in `pyproject.toml`) and the test modules themselves were never read — only swept with these narrow patterns.

### 4. The test infrastructure itself looks portable — that's not the problem

`tests/conftest.py` is clean cross-platform code: `_REPO_ROOT` uses `os.path` composition (line ~15), `_root_entries()` uses `os.listdir`, and the repo-root cleanliness guard (`pytest_sessionstart` / `pytest_sessionfinish`) is platform-neutral. The `pg_api` fixture is gated on `DATABASE_URL` (via `pg_available` / `skip_no_pg`) and uses `psycopg[binary]`, which ships Windows wheels — so even the Postgres tests aren't inherently POSIX-bound. The infrastructure *could* run on Windows; nothing ever runs it there.

### 5. Documentation and packaging both point away from Windows — while leaving it reachable

- `CONTRIBUTING.md` instructs contributors to run `source .venv/bin/activate`, which doesn't work in Windows cmd/PowerShell. The documented contributor workflow assumes POSIX.
- `pyproject.toml` declares `requires-python = ">=3.10"` with **no platform classifiers and no environment markers**. `pip install ftl-reasons` will succeed on Windows, and the `reasons` / `reasons-mcp` entry points will be created there — an untested platform that users can reach.

## Bottom line

The answer to the second half of the question is **yes**: absent a Windows run, any POSIX assumption goes undetected — and not merely undetected, it goes *green*. A PR adding `import fcntl` or `os.fork` would pass all three `ubuntu-latest` jobs without a whisper. The only current guard is the observation-time grep sweep, which is not a CI gate and covers only a handful of patterns.

## What the observations can't tell us

- The **full contents of `.github/workflows/tests.yml`** — we know the runners but not the steps, so we can't confirm what the three jobs test (or how a Postgres service is provisioned).
- Whether **other execution channels** exist (a `tox.ini`, `noxfile.py`, `Makefile`, pre-commit config, or a second CI provider) — only `.github/workflows` was enumerated.
- The **contents of the test modules and the `reasons`/`reasons_lib` packages** — only `tests/conftest.py` was read in full; everything else is covered solely by the narrow greps.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full workflow to see what the three `ubuntu-latest` jobs (lines ~11, 29, 60) actually do — Python matrix, Postgres service, coverage — and where a `windows-latest` job would slot in.
- [repo] `tests/` — Only `conftest.py` was inspected; individual test modules could contain assumptions (paths, permissions, subprocess usage) the narrow greps missed.
- [general] `posix-assumption-sweep` — Run a broader search: `signal.`, `subprocess`, `select`, `os.chmod`, `stat.S_`, `AF_UNIX`, `os.kill`, `from fcntl`, `/dev/`, and dynamic imports.
- [general] `platform-support-policy` — Decide whether Windows is a supported target; if yes, add a Windows CI job; if no, add platform classifiers to `pyproject.toml` so the unsupported platform is at least declared.
- [function] `tests/conftest.py:pg_api` — Verify whether the `DATABASE_URL`-gated Postgres tests would run cleanly on a Windows runner (psycopg binary wheels, connection-string syntax), i.e., what extra setup a Windows job would need.

## Beliefs

- `ci-runs-only-on-ubuntu` — The repository's sole CI workflow defines three jobs, all with `runs-on: ubuntu-latest` (`.github/workflows/tests.yml` lines 11, 29, 60); no job executes on Windows or macOS.
- `repo-has-no-platform-conditional-code` — Zero repo-wide matches for `sys.platform`, `os.name`, `platform.system`, `Windows`, or `win32`, so no code branches on platform and no tests are skipped per-platform.
- `no-known-posix-only-constructs` — Repo-wide greps for POSIX-only imports (`fcntl`, `pwd`, `resource`, `termios`, …) and idioms (`SIGHUP`, `getuid`, `os.fork`, `/tmp/`, `os.symlink`, `shell=True`) return zero matches, so no construct matching those narrow patterns currently exists.
- `linux-only-ci-masks-posix-assumptions` — Because all test execution happens on Linux, POSIX-only code would pass CI green; detection currently depends on grep-style review, not on any test run.
- `pyproject-permits-windows-install` — `pyproject.toml` declares `requires-python = ">=3.10"` with no platform classifiers or environment markers, so pip installs ftl-reasons on Windows despite zero Windows test coverage.
