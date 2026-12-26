---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Determine whether test dependencies come from workflow install steps, `actions/cache`, a container image, or preinstalled runner tooling.

# Where Do the Test Dependencies Come From?

**TL;DR:** Two of the four candidate sources are verifiably absent — there is no `actions/cache` layer and no container image. The interpreter and package manager almost certainly come from **preinstalled runner tooling**, while the actual test packages (pytest, pytest-cov, pyyaml) must be installed **fresh on every run**, most plausibly by an ephemeral `uv` sync. But there's a catch: the one file that would settle this — `.github/workflows/tests.yml` — was never actually read, and the grep evidence contains an internal contradiction you shouldn't gloss over.

*(Line numbers below are 0-indexed, matching the observation tooling's `start_line: 0` convention.)*

## Scoring the Four Hypotheses

| Source | Verdict | Evidence |
|---|---|---|
| `actions/cache` | **Ruled out** | Zero matches for `actions/cache` (or `actions/setup`) in `.github/workflows` |
| Container image / services | **Ruled out** | Zero matches for `container:`, `services:`, `image:` in workflows; zero repo-wide matches for `FROM`, `docker build`, compose patterns |
| Preinstalled runner tooling | **Likely — but only for the toolchain** | No setup actions found; `requires-python = ">=3.10"` (`pyproject.toml:10`) is satisfied by any runner Python; recent GitHub-hosted images ship `uv` preinstalled |
| Workflow install steps | **Unknown — yet something must install** | Greps for `pip install`, `uv sync`, `uv pip`, `poetry`, `apt-get` all returned zero — but so did `pytest`, which is implausible for a file named `tests.yml` |

## What `tests/conftest.py` Reveals (the Forensic Whitelist)

The strongest indirect evidence is the repo-root hygiene check. `pytest_sessionstart` (`tests/conftest.py:25-26`) snapshots the repository root via `_root_entries()` (line 20), and `pytest_sessionfinish` (lines 29–40) **fails the entire run** if any new entry appears. The whitelist of tolerated artefacts, `_TOOL_ARTEFACTS` (lines 16–17), is therefore effectively documentation of what the test tooling is *expected to produce inside the checkout*:

```python
_TOOL_ARTEFACTS = {".pytest_cache", "__pycache__", ".venv", "uv.lock",
                   ".coverage", "coverage.xml", "htmlcov"}
```

- `.venv` and `uv.lock` → a uv-managed virtualenv is created **in the workspace at run time**, not baked into an image or restored from a cache. This is the signature of `uv run` operating on a project directory.
- `.pytest_cache`, `.coverage`, `coverage.xml`, `htmlcov` → pytest runs in-place with pytest-cov active.

This lines up exactly with CLAUDE.md's "Running Tests" section: `uv run --extra test pytest tests/ -v`. A single `uv run` invocation produces every artefact in that whitelist — it syncs the environment (creating `.venv`, resolving `uv.lock`, installing the extras) before invoking pytest.

## What `pyproject.toml` Requires

- Line 11: `dependencies = []` — the package itself has zero runtime dependencies.
- Line 14: `test = ["pytest", "pytest-cov", "pyyaml"]` — the test dependencies exist **only** as the `test` extra.

This matters because GitHub-hosted runners preinstall interpreters and tooling, but not this project's test extras. So the packages *cannot* come purely from preinstalled tooling — some step must materialize them on every run. The question is whether that step is visible in `tests.yml` or hidden behind a wrapper.

## The Anomaly That Blocks a Definitive Answer

The grep pattern `...|pip install|uv sync|uv pip|poetry|apt-get|pytest` returned **zero matches**. A workflow named `tests.yml` that contains none of those strings — not even the word `pytest` — would have to delegate its entire execution to something outside the grep vocabulary (`make test`, `./scripts/ci.sh`, `tox`, `nox`). That's possible, but it's equally possible the grep was mis-scoped or silently failed. Additionally, the pattern `actions/setup` would *not* catch third-party setup actions like `astral-sh/setup-uv`, so even the "no setup steps" conclusion is weaker than it looks.

**Every negative conclusion above inherits this uncertainty.** `list_workflow_files` shows `tests.yml` is the *only* file in `.github/workflows`, so all CI behavior lives there — and we haven't seen a single line of it.

## Side Note: the `pg` Extras Are Probably Inert in CI

`tests/conftest.py:43-44` gates PostgreSQL tests on the `DATABASE_URL` environment variable (`pg_available`, `skip_no_pg`). Since no `services:` block exists anywhere in the workflows, the `pg` and `test-pg` extras (`pyproject.toml:15-16`, psycopg) are most plausibly never installed or exercised in CI — narrowing "test dependencies" for the default job to exactly `pytest`, `pytest-cov`, `pyyaml`.

## Bottom Line

The test dependencies are not cached and not baked into a container. They are installed ephemerally at job start — almost certainly by `uv` resolving the `test` extra against PyPI into a workspace-local `.venv`, using runner-preinstalled Python and uv. But this is an inference assembled from `conftest.py`'s artefact whitelist and CLAUDE.md, not from the workflow itself. Read `.github/workflows/tests.yml` before repeating any of this in a design review.

## What the Observations Don't Tell Us

1. **The literal content of `.github/workflows/tests.yml`** — steps, `runs-on`, `env`, and whether it exports `DATABASE_URL`. This is the single decisive missing artifact.
2. **Whether a Makefile, `scripts/`, `tox.ini`, or `noxfile.py` exists** that the workflow could delegate to — the grep vocabulary wouldn't catch those invocations.
3. **Whether `uv.lock` is committed** — determines whether CI resolves fresh from PyPI or installs from a locked, reproducible set.
4. **Which runner image is used** (`runs-on:`) — defines what "preinstalled" actually means for that job.
5. **Whether the greps were correctly scoped at all**, given the implausible zero-`pytest` result.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The decisive, unread artifact; its `runs-on`, `steps`, and `env` would convert every inference above into fact and resolve the zero-`pytest` grep anomaly.
- [function] `tests/conftest.py:pytest_sessionfinish` — The repo-root hygiene enforcement that turns `_TOOL_ARTEFACTS` into a CI contract; explains why the whitelist doubles as environment documentation.
- [general] `github-runner-image-toolset` — What GitHub-hosted runner images preinstall (Python versions, uv, pipx tools), to judge whether a workflow with zero setup steps is actually viable.
- [general] `build-wrapper-discovery` — Search for Makefile, `justfile`, `tox.ini`, `noxfile.py`, or `scripts/` that `tests.yml` could delegate to, since the grep vocabulary used would not have caught `make test`-style invocation.
- [file] `pyproject.toml` — The full extras matrix (`test`, `test-pg`, `cluster`, `llm`) and how `uv run --extra` selects what gets installed per job.

## Beliefs

- `ci-omits-cache-and-setup-actions` — The grep of `.github/workflows` for `actions/cache` and `actions/setup` returns zero matches, so the workflow contains no first-party caching or toolchain-pinning actions.
- `ci-runs-on-bare-runner` — No job-level `container:`, no `services:`/`image:` blocks, and no Dockerfile or compose definitions exist anywhere in the repo, so tests execute directly on the runner OS rather than inside a container.
- `conftest-whitelist-implies-uv-environment` — `tests/conftest.py:16-17` whitelists `.venv` and `uv.lock` as tolerated artefacts, meaning the supported test invocation is expected to create a uv-managed virtualenv inside the checkout at run time.
- `test-deps-require-extra-install` — `pyproject.toml:11` declares `dependencies = []` and test packages exist only in the `test` extra (line 14: pytest, pytest-cov, pyyaml), so every CI run must install that extra explicitly and cannot rely on preinstalled runner packages.
- `pg-tests-self-skip-without-database-url` — `tests/conftest.py:43` makes all PostgreSQL tests skip unless `DATABASE_URL` is set, and since no service containers are defined in CI, the `pg`/`test-pg` extras are unexercised unless the (unread) workflow exports that variable.
