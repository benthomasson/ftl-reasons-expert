---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Compare `uv lock`, `uv sync --locked`, and `uv run --frozen` semantics for CI

# Comparing `uv lock`, `uv sync --locked`, and `uv run --frozen` for CI

## The three commands, side by side

| Command | Reads lockfile | Writes lockfile | Installs env | Failure mode relevant to CI |
|---|---|---|---|---|
| `uv lock` | optional (merges) | **yes** (creates/updates `uv.lock`) | no | Exits non-zero if resolution fails |
| `uv sync --locked` | **yes, required** | **no** — errors if it would need to | yes | Fails if `uv.lock` is missing **or** if `pyproject.toml` and `uv.lock` are out of sync |
| `uv run --frozen` | **yes, required** | **no** — never updates, even if stale | yes (plus runs a command) | Fails if `uv.lock` is missing; does **not** fail on `pyproject.toml` ↔ lock divergence |

### The key semantic distinction

`--locked` and `--frozen` are **different guarantee levels**:

- **`--locked`** means *"assert the lockfile is up to date with `pyproject.toml`."* This is the CI-appropriate integrity check: it treats the lockfile as a committed artifact and refuses to proceed if it would change. It **fails closed** on drift.
- **`--frozen`** means *"do not touch the lockfile, even if it is stale."* It is a way to guarantee hermetic installs from a known lockfile, but it will happily install *stale* dependencies if someone edited `pyproject.toml` without re-locking. It **fails open** on drift.

`uv lock` itself is the *producer* of the artifact the other two consume. It is not a verification step by itself; for verification use `uv lock --check` (exits non-zero if the lockfile would change, without writing).

### Relationship to each other

```
pyproject.toml ──uv lock──▶ uv.lock ──uv sync --locked──▶ .venv ──uv run──▶ command
                                  └──uv run --frozen──▶ .venv + command
```

`uv sync --locked` **includes** the `uv lock` freshness check (it will fail if the lockfile is stale) *and* installs. `uv run --frozen` **skips** the freshness check but installs. For CI you generally want:

```yaml
- run: uv lock --check                # hard gate: lockfile must be committed & current
- run: uv sync --locked --extra test  # install exactly what's locked
- run: uv run --frozen --no-sync pytest tests/ -v   # execute without re-resolving
```

`--no-sync` on `uv run` avoids a redundant sync after `uv sync`. If you prefer one step, `uv sync --locked --extra test && uv run --frozen --no-sync pytest tests/ -v` gives you both guarantees.

## What this repository actually does today

This is the important part — **none of the three commands are used in CI right now**, and the lockfile doesn't exist.

### 1. There is no `uv.lock`

`check_root_for_uv_lock` enumerates exactly 11 root entries: `reasons/`, `reasons_lib/`, `tests/`, and eight files including `pyproject.toml`. **No `uv.lock` is present.** That means:

- `uv lock` would *create* the file (fine locally, not a gate).
- `uv sync --locked` would **fail immediately** — there is nothing to lock against.
- `uv run --frozen` would **fail immediately** — recent uv requires an existing lockfile under `--frozen`.

So none of the proposed CI invocations would be usable until `uv.lock` is committed.

### 2. CI does not invoke uv at all

`grep_uv_commands_in_workflows` on `.github/workflows/` returns **0 matches** for `uv lock|sync|run|--locked|--frozen|uv.lock`. The single workflow file, `.github/workflows/tests.yml`, therefore installs and tests via *some other* mechanism (pip / setuptools, matching `CONTRIBUTING.md`). Whatever it does, it is **not** lockfile-driven. All three of the commands under discussion are currently **inapplicable to this CI pipeline**.

### 3. Contributor guidance is pip-based, not uv-based

`CONTRIBUTING.md` lines 11–14 (approx.) instruct:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[test]"
```

This produces an environment that is *not* governed by `uv.lock`. Even after adding a lockfile, a contributor following `CONTRIBUTING.md` would not validate it. If the goal is lockfile reproducibility, this section needs to change (`uv sync --extra test` or similar) in the same PR that introduces `uv.lock`.

### 4. Documentation uses bare `uv run`, which is *not* frozen

The 30 uv-related doc mentions are almost all `uv run reasons …` in `CLAUDE.md` (lines 55–80) — bare invocations. The two test invocations are:

- `CLAUDE.md:86` — `uv run --extra test pytest tests/ -v`
- `README.md:236` — `uv run --extra test pytest tests/ -v`

Neither uses `--frozen` or `--locked`. That means running these commands **will resolve and write `uv.lock` if it is stale** (the default behavior of `uv run`). In a local dev loop that is convenient; in CI it would defeat the purpose of a lock gate, so any of these docs promoted to CI must have `--frozen` appended (after the lockfile exists).

### 5. Extras, not dependency groups

`pyproject.toml` declares test deps in `[project.optional-dependencies].test` (line ~16 of the file: `test = ["pytest", "pytest-cov", "pyyaml"]`) and `test-pg` etc., **not** in `[dependency-groups]`. `uv lock` resolves all extras into the universal lockfile, so `uv sync --locked --extra test` and `uv run --frozen --extra test …` are the correct invocations. There is no default dev group that `uv sync` would pull automatically.

## What's missing from the observations

I could not read the actual `.github/workflows/tests.yml` body. Two things matter for a precise recommendation:

1. What the current pipeline actually runs (`pip install -e .[test]`? `pytest` directly? which Python matrix?), so the uv migration can be a mechanical swap.
2. Whether `uv` is installed via `astral-sh/setup-uv` or assumed present, and whether `UV_PYTHON` / `uv python install` handles interpreter provisioning.

Until those are known, the semantics above are correct but the "recommended invocation" is a target, not a description of the current pipeline.

## Recommended path once you decide to adopt uv

1. **Commit a `uv.lock`** generated from `pyproject.toml` (`uv lock`).
2. **Add a lock gate** to CI: `uv lock --check` (not `uv sync --locked`, so the failure is isolated to a fast step).
3. **Install** with `uv sync --locked --extra test`.
4. **Run** with `uv run --frozen --no-sync pytest tests/ -v`, and update `CLAUDE.md:86` / `README.md:236` to match.
5. **Rewrite `CONTRIBUTING.md`** setup block to `uv sync --locked --extra test`.

Never use bare `uv lock`, bare `uv sync`, or bare `uv run` inside CI — they can mutate the lockfile and silently invalidate the reproducibility guarantee you are trying to enforce.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the actual install/test commands to see what a uv migration must replace; the observations only confirm uv is absent.
- [general] `lockfile-freshness-gate` — Decide whether to wire `uv lock --check` as a separate fast CI job or fold it into `uv sync --locked`.
- [file] `pyproject.toml` — Inspect `[project.optional-dependencies]` and decide whether `test` should be migrated to `[dependency-groups].dev` for `uv sync` defaults.
- [general] `ci-matrix-with-uv` — If a Python 3.10+ matrix is in use, `uv python install` / `UV_PYTHON` will need to be set per matrix entry.
- [diff] `uv-lock-adoption` — The diff that adds `uv.lock` and rewrites `CONTRIBUTING.md` lines 11–14 plus `CLAUDE.md:86` and `README.md:236` must land atomically, or docs will point at a lockfile that doesn't exist.

## Beliefs

- `repo-root-lacks-uv-lock` — The repository root contains no `uv.lock` file; `check_root_for_uv_lock` lists only 11 entries and none is `uv.lock`.
- `ci-workflow-does-not-invoke-uv` — `.github/workflows/tests.yml` is the only workflow and contains zero matches for `uv lock|sync|run`, `--locked`, `--frozen`, or `uv.lock`.
- `contributing-uses-pip-not-uv` — `CONTRIBUTING.md` instructs `python -m venv .venv` + `pip install -e ".[test]"`, bypassing any lockfile.
- `docs-use-bare-uv-run` — All 30 uv-related doc mentions use bare `uv run`; the only test invocations (`CLAUDE.md:86`, `README.md:236`) use `uv run --extra test pytest tests/ -v` with no `--frozen`/`--locked`.
- `test-deps-are-optional-extras` — Test dependencies live in `[project.optional-dependencies].test` in `pyproject.toml`, not in a `[dependency-groups]` table, so `--extra test` is required on `uv sync`/`uv run`.
- `uv-sync-locked-requires-existing-lock` — Because `uv.lock` is absent, `uv sync --locked` and `uv run --frozen` would both fail today; only `uv lock` (which writes the lockfile) would succeed.
