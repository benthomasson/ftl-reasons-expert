---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Check GitHub Actions logs or artifacts to see the actual `python --version` used in recent test runs.

# Checking the Actual `python --version` in Recent CI Test Runs

## The Short Answer

The repo **cannot tell you the answer directly** — and the observations explain exactly why. The actual Python version used in CI is *ambient*: it's whatever the GitHub-hosted runner (or a tool the workflow delegates to) happened to provide at run time. The run logs are therefore not just a convenience — they are the **only** record of the version, and it can silently drift between runs.

## What the Observations Establish

**1. There is exactly one workflow: `.github/workflows/tests.yml`**
The directory listing shows a single file, so all CI evidence lives in one place.

**2. That workflow never mentions `python` — not even once**
The grep for `python` across `.github/workflows` returned **0 matches**. Since `grep` matches substrings, this rules out:
- `actions/setup-python` (the action name contains `python`)
- a `python-version:` input or matrix variable (`${{ matrix.python }}` would also match)
- any direct `python` / `python3` invocation, including a `python --version` step
- a `python:3.x-slim` container image

So the workflow must drive tests through something like `pip`, `pytest`, `uv`, `tox`, or `make` — none of which contain the substring `python`. There is also **no version matrix**, meaning each run tests exactly one interpreter, selected implicitly.

**3. Nothing deliberately echoes the version**
The second grep (`python --version|python-version|sys\.version`) also returned **0 matches**, confirming there's no diagnostic step printing the interpreter.

**4. The only version constraint is a floor, not a pin**
`pyproject.toml` line 11 (`[project]` table): `requires-python = ">=3.10"`. Pip enforces this at install time, so any green run *necessarily* used CPython ≥ 3.10 — but the upper bound is completely open. Notably, tools like `uv` resolve `requires-python` when picking an interpreter, so if the workflow uses `uv sync`/`uv run`, this line is what drives version selection, and the log would show `Installed Python 3.x…`.

**5. Test-side evidence won't help you**
- Zero `sys.version_info` matches → no tests skip or gate on version, so skip patterns in logs can't reveal it.
- Zero `[Pp]ython 3.\d+` matches in docs → nothing documented elsewhere either.
- `[tool.pytest.ini_options]` (pyproject.toml lines 33–34) sets `testpaths = ["tests"]`, so pytest is presumably the runner — which is good news: **pytest's session header prints the exact version** (`platform linux -- Python 3.12.3, pytest-8.x, ...`).

## What's Missing

Be explicit about the gaps:

1. **The content of `tests.yml` was never read.** We know what's *not* in it, but not `runs-on:`, the step list, the install command, or whether it uploads artifacts. All of that determines *where* in the log to look.
2. **The logs/artifacts aren't in the codebase.** They live in GitHub — Actions tab, `gh` CLI, or REST API.
3. **Case-sensitivity caveat:** the greps appear case-sensitive (note the explicit `[Pp]ython` class in the docs grep), so a capitalized `Python` in a step *name* wouldn't be caught — though a step name alone couldn't pin a version anyway.

## How to Actually Check

```bash
# List recent runs of the only workflow
gh run list --workflow tests.yml --limit 10

# Pull a run's full log and grep for interpreter fingerprints
gh run view <run-id> --log | grep -iE \
  "platform linux -- Python|lib/python3|Installed Python|Image: ubuntu"
```

What each fingerprint tells you:

| Log line | Meaning |
|---|---|
| `platform linux -- Python 3.12.3, pytest-…` | pytest session header — the **definitive** answer |
| `…/lib/python3.12/dist-packages` in pip output | which interpreter pip installed into |
| `Installed Python 3.14.0 in …` | the workflow delegates to `uv`, which fetched a managed interpreter |
| `Image: ubuntu-24.04` ("Set up job" banner) | map to preinstalled Pythons via `actions/runner-images` |

**On artifacts:** the `test` extra (pyproject.toml line 15) includes `pytest-cov`, so coverage artifacts are the most plausible upload — but whether any artifacts exist at all is unknown until `tests.yml` is read, and coverage reports record code paths, **not** the interpreter version. The log is authoritative.

**Why this check is worth doing:** because nothing is pinned, a green run today and a green run next month may have run on *different* Pythons (e.g., a runner image update bumping the default 3.12 → 3.13, or 3.13 behavior changes altering results with zero repo changes). Comparing several recent runs' logs is how you detect that drift.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The single CI workflow; reading it reveals `runs-on`, the steps that install and invoke tests, and whether artifacts are uploaded — everything needed to know where in the log the interpreter version appears.
- [file] `pyproject.toml` — `requires-python = ">=3.10"` (line 11) is the only version constraint and may drive tool-based resolution; the `test` extra (line 15) and `[tool.pytest.ini_options]` (lines 33–34) define what CI installs and how tests run.
- [general] `gh-cli-log-retrieval` — Practicing `gh run list`, `gh run view --log`, and `gh run download` to pull historical Actions logs and grep them for interpreter fingerprints.
- [general] `runner-image-python-defaults` — How `ubuntu-latest` images choose the default `python3`/`python` on PATH and how those defaults drift with image updates (`actions/runner-images` repo) — the likely mechanism selecting CI's Python here.
- [general] `ci-version-pinning` — Options to make the interpreter explicit (setup-python `python-version`, a `python:*` container, a `uv`-style `.python-version` pin) so this question stops requiring log archaeology.

## Beliefs

- `tests-yml-omits-python-string` — `.github/workflows/tests.yml` contains no lowercase occurrence of the substring `python`, so it neither pins a version via `actions/setup-python` nor invokes `python`/`python3`/`python --version` directly.
- `repo-lacks-python-version-pin` — No file observed pins the CI interpreter version; the only constraint is `requires-python = ">=3.10"` in `pyproject.toml`, leaving the actual version to the runner image or tooling.
- `ftl-reasons-requires-python-310` — Installing `ftl-reasons` fails on CPython < 3.10 (pip enforces `requires-python`), so any Actions run that installed the package and passed tests necessarily used Python ≥ 3.10.
- `tests-lack-version-gating` — No test references `sys.version_info`, so skip/xfail patterns in CI logs cannot be used to infer the interpreter version.
- `test-extra-contains-pytest-cov` — The `test` extra in `pyproject.toml` includes `pytest-cov` (alongside `pytest` and `pyyaml`), making coverage reports the most plausible CI artifact to download from a run page.
