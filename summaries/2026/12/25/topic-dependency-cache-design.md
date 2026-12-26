---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Decide whether CI caching should key on `pyproject.toml`, a generated `uv.lock`, or Python/OS dimensions.

# CI Cache Keying: `pyproject.toml` vs `uv.lock` vs Python/OS

## TL;DR

**Key the cache on `hashFiles('pyproject.toml')` plus Python version plus runner OS. Do not key on `uv.lock` — this repo doesn't have one (`uv.lock` is line 9 of `.gitignore`). And Python/OS aren't an *alternative* to the content key; they're mandatory additional dimensions, because the thing being cached (resolved wheels / an installed environment) is interpreter- and platform-specific.**

The real open question isn't which artifact to hash — it's that nobody has read `.github/workflows/tests.yml`, and the greps suggest it may not even be a populated workflow.

## Why `uv.lock` is off the table as a key

`.gitignore` line 9 ignores `uv.lock`, and the docs grep for `uv\.lock|lockfile|locked` returned zero matches anywhere in the repo. So:

- There is no committed lockfile to hash. A lockfile-based key is only possible as "run `uv lock` in CI and cache the generated file" — but that cache's key must itself derive from `pyproject.toml` (plus the uv version), so pyproject is the key either way.
- Worth knowing: a generated `uv.lock` is *universal* — it resolves for all platforms and Pythons in the `requires-python` range — so the lock artifact itself doesn't need OS/Python in its key. The wheel/build cache that consumes it does.

## Why `pyproject.toml` is the right content dimension

It's the only committed statement of the dependency set:

- Line 12: `dependencies = []` — zero runtime deps in the core.
- Lines 14–24: everything lives in optional extras — `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`.
- Every constraint is an unbounded floor (`psycopg[binary]>=3.1`, `sentence-transformers>=2.2`, `mcp>=1.0`, …). Nothing is pinned.

Two consequences:

1. **The cache becomes the de facto pin.** With floors only, two runs of the same install command can resolve differently as PyPI moves. A cache hit freezes the resolution captured when the key was first written — a feature for reproducibility within a PR, a trap if you expect fresh deps without touching pyproject.
2. **Whole-file hashing over-busts.** `hashFiles('pyproject.toml')` also covers `version = "0.59.0"` (line 7), `[project.scripts]` (lines 26–28), and `[tool.pytest.ini_options]` (lines 33–34). Every release bump and every pytest-config tweak invalidates the dependency cache even when no dependency changed. Usually acceptable. (Committing a lockfile wouldn't fully fix this — `uv.lock` also records the project's own version.)

## Why Python and OS are dimensions, not alternatives

`requires-python = ">=3.10"` (line 11) means CI is free to run 3.10 → 3.13. And the extras pull platform-specific payloads: `psycopg[binary]` (line 16), `scikit-learn` + `sentence-transformers` (line 18 — which drags in torch). Even the pure-Python `test` extra (line 15: pytest, pytest-cov, pyyaml) installs interpreter-tagged wheels. Rule of thumb: if the cached artifact is an installed environment or wheel cache, Python and OS belong in the key; sharing a venv across interpreters is the classic cache-poisoning bug.

## The three candidates, scored

| Candidate | Verdict |
|---|---|
| `pyproject.toml` hash | ✅ Content dimension — the only committed manifest |
| `uv.lock` | ❌ as a key (gitignored, `.gitignore:9`); ⚠️ as a cached artifact whose key derives from pyproject |
| Python / OS | ❌ alone (says nothing about *which* deps); ✅ required alongside the content key |

Concrete shapes — pip route (matches `CONTRIBUTING.md:13`):

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: ${{ matrix.python-version }}
    cache: pip
    cache-dependency-path: pyproject.toml
```

uv route (matches `CLAUDE.md:86`):

```yaml
- uses: astral/setup-uv@v5
  with:
    enable-cache: true
    cache-dependency-glob: pyproject.toml  # default glob targets **/uv.lock, which matches nothing here
```

DIY:

```yaml
key: ${{ runner.os }}-py${{ matrix.python-version }}-${{ hashFiles('pyproject.toml') }}
restore-keys: |
  ${{ runner.os }}-py${{ matrix.python-version }}-
```

## What the observations can't tell us

The deciding file was never read. `.github/workflows/tests.yml` is the only workflow, yet both greps against the workflows returned **zero** matches — including `runs-on`, which any valid GitHub Actions workflow must contain. So `tests.yml` is a stub, empty, or the grep scoping was wrong. Until it's read, we don't know:

1. Whether a Python/OS matrix even exists — i.e., whether those dimensions are live or hypothetical.
2. Which extras CI installs — the economic crux. The `test` extra is three pure wheels that install in seconds (caching barely pays); `cluster`/`pg` pull torch-class payloads where caching is the whole point.
3. Which installer CI uses. The docs disagree with each other: `CONTRIBUTING.md:13` says `pip install -e ".[test]"`; `CLAUDE.md:86` says `uv run --extra test pytest tests/ -v`. The pip cache and the uv cache are different artifacts with different natural keys — settle the installer before the cache format.
4. Whether any caching exists today (the `cache|setup-uv|pip install|uv run` grep also found nothing).

Also note: there's no `[tool.uv]` section in `pyproject.toml` (the build backend is setuptools, lines 1–3), so uv would run in default mode if adopted.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The deciding artifact: read it to learn the matrix, installer, extras installed, and whether caching already exists; the zero-match greps for `runs-on` suggest it may be a stub.
- [general] `ci-extras-selection` — Which optional-dependencies groups (test vs pg vs cluster) CI installs; this single choice determines whether caching is nearly worthless or saves gigabytes of torch wheels.
- [general] `lockfile-commitment-policy` — Whether to un-ignore `uv.lock` (`.gitignore:9`) to gain exact-version keys and reproducible resolution, given that every constraint in `pyproject.toml` is an unpinned floor.
- [general] `setup-uv-cache-configuration` — How `astral/setup-uv` derives cache keys and why `cache-dependency-glob` must be pointed at `pyproject.toml` when no lockfile is committed.
- [file] `CONTRIBUTING.md` — Documents a pip+venv contributor flow that contradicts CLAUDE.md's `uv run` commands; resolving this installer split determines which cache format to key.

## Beliefs

- `uv-lock-is-gitignored` — `.gitignore` line 9 ignores `uv.lock`, so the repository tracks no lockfile; any lockfile-keyed CI cache must generate the lock during the CI run itself.
- `pyproject-has-empty-core-dependencies` — `pyproject.toml` line 12 declares `dependencies = []`; all packages live in `[project.optional-dependencies]` (lines 14–24), so the installed set depends entirely on which extras the CI install command selects.
- `pyproject-constraints-are-floor-only` — Every version constraint in `pyproject.toml` is an unbounded `>=` lower bound, so the repository pins no exact dependency versions anywhere; a cache hit freezes whatever resolution was current when the key was first written.
- `requires-python-permits-3-10-plus` — `requires-python = ">=3.10"` (`pyproject.toml` line 11) admits any interpreter ≥3.10, so Python version must appear in the cache key if CI runs a version matrix.
- `contributing-and-claude-md-disagree-on-installer` — `CONTRIBUTING.md` line 13 prescribes `pip install -e ".[test]"` while `CLAUDE.md` line 86 prescribes `uv run --extra test pytest`, and no workflow file matches either installer pattern.
