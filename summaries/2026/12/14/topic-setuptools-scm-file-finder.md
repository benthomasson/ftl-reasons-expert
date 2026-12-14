---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: How an installed SCM file finder uses `git ls-files` to populate the sdist.

# How an Installed SCM File Finder Uses `git ls-files` to Populate the Sdist

## Direct answer from the observations

**The observations do not show an installed SCM file finder in this project.** In fact, every signal in the gathered data points the other way:

- `search_setuptools_scm_configuration` returned `total_count: 0` — there is no `[tool.setuptools_scm]` section, no `setup_requires`, no `setuptools_scm` dependency in `pyproject.toml`.
- `search_sdist_file_finder_configuration` returned `total_count: 0` — no `file_finder`, `find_files`, `FileFinder`, or equivalent hook.
- `search_git_ls_files_usage` returned exactly **one** match, and it is a false positive: `.git/info/exclude:1` contains the standard comment Git writes into that file when you create it:

  ```
  # git ls-files --others --exclude-from=.git/info/exclude
  ```

  That line is a hint Git auto-generates for users, not a programmatic invocation of `git ls-files` anywhere in the build.
- `pyproject.toml` (`lines 26–27`) declares the packages explicitly:

  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```

So there is no configured SCM file finder to describe. The question appears to presuppose a mechanism this repository does not use.

## What an SCM file finder actually does (context you'd need to answer the original question)

Because the observations don't contain one, the only way to explain "how an installed SCM file finder uses `git ls-files`" is to describe the general mechanism that *would* apply if `setuptools_scm` (or a similar plugin) were configured — and to be clear that this is the missing piece:

1. **Registration.** `setuptools_scm` installs itself via the `setuptools.file_finders` entry point. When `setuptools` builds an sdist, it queries every registered finder for the list of files to include.
2. **Invocation.** The finder shells out to something like `git ls-files -z` from the project root (and additionally `git ls-files -o --exclude-standard -z` for untracked, non-ignored files if configured).
3. **Filtering.** It strips paths inside `.git/`, optionally filters by `include`/`exclude` patterns from `[tool.setuptools_scm]` or `MANIFEST.in`, and returns the surviving paths as the SCM-owned file set.
4. **Merge into sdist.** `setuptools` unions that set with its default files (`setup.py`, `pyproject.toml`, package files, `README.md`, etc.) to produce the contents of the `.tar.gz` sdist.

None of steps 1–4 are implemented or enabled in this repo.

## Why this project doesn't need one

The combination of:

- `build-backend = "setuptools.build_meta"` (`pyproject.toml:3`)
- explicit `[tool.setuptools] packages = [...]` (`pyproject.toml:26–27`)
- a plain PEP 621 `[project]` table (`pyproject.toml:5–23`)
- no `MANIFEST.in` in the observations

means `setuptools` produces the sdist from its classic defaults plus the two declared packages (`reasons`, `reasons_lib`) and standard files (`README.md`, `pyproject.toml`, package `*.py`). It never needs to ask Git what's tracked, and therefore never calls `git ls-files`.

## What's missing to actually answer the question as posed

To explain the SCM-file-finder path with real references, the following would need to be added to the observations:

- The contents of `pyproject.toml` **including** a `[tool.setuptools_scm]` table (currently absent — `total_lines: 35` ends at `[tool.pytest.ini_options]`).
- Any `setup.py` / `setup.cfg` that might register a finder (not observed).
- Any `MANIFEST.in` in the repo root (not observed; searches surfaced other `MANIFEST_NAME` constants but no `MANIFEST.in`).
- `git ls-files` matches inside build/tooling code — currently only the auto-generated `.git/info/exclude` comment.
- Workflow steps that might invoke `python -m build` / `sdist` (only `tests.yml` is present; its build steps were not returned).

## Topics to Explore

- [file] `pyproject.toml` — Confirms the build backend is stock `setuptools.build_meta` with explicit `packages`, and shows there is no `[tool.setuptools_scm]` table
- [file] `.git/info/exclude` — Documents that the only `git ls-files` string in the repo is the auto-generated Git hint comment, not a build hook
- [general] `setuptools-scm-file-finder` — How `setuptools_scm` registers via the `setuptools.file_finders` entry point and translates `git ls-files` output into sdist contents
- [general] `setuptools-sdist-defaults` — What `setuptools` includes in an sdist *without* an SCM finder (packages list, README, pyproject, etc.)
- [general] `manifest-in-vs-scm-finder` — The trade-off between declaring files via `MANIFEST.in` and letting an SCM plugin derive them

## Beliefs

- `build-backend-is-setuptools-build-meta` — `pyproject.toml:3` sets `build-backend = "setuptools.build_meta"`, so the sdist is produced by plain setuptools, not a PEP 517 SCM backend.
- `setuptools-scm-is-not-configured` — No `setuptools_scm` dependency, table, or entry-point reference appears anywhere in the searched files (`total_count: 0`).
- `sdist-file-finder-is-not-configured` — No `file_finder`/`FileFinder` hook is declared, so no plugin is populating the sdist from Git.
- `packages-are-explicitly-declared` — `pyproject.toml:26–27` hardcodes `packages = ["reasons", "reasons_lib"]`, which is what drives sdist package inclusion instead of an SCM-derived file list.
- `git-ls-files-usage-is-a-false-positive` — The sole `git ls-files` match (`.git/info/exclude:1`) is Git's own explanatory comment, not executable project code.
