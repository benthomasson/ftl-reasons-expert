---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Search worktrees, installed `reasons` package, or runtime dirs for the file the prompt asserts exists; it may live outside the tracked source tree

# Searching Worktrees, Installed `reasons`, and Runtime Dirs

The instruction is an investigation task, not a code change: a prompt (or skill doc) asserts that some file exists, and that file may not be inside the tracked source tree. The observations tell us where such a file could legitimately live and where the codebase does (and does not) provide path-resolution helpers.

## Why searching the source tree for "worktree" is a dead end

`find_worktree_references` returned **0 matches** for the literal pattern `worktree` anywhere in the repo. That means:

- There is no in-code helper that enumerates git worktrees.
- Grepping the tracked tree for the word "worktree" will not reveal the file.
- The search has to happen at the filesystem level: enumerate candidate roots with `git worktree list`, then `find`/`rg` inside each.

The observations also show only one self-location idiom in the codebase — `tests/conftest.py:16`:

```python
_REPO_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
```

`find_installed_package_or_resource_access` found no `importlib.resources`, `pkg_resources`, `site-packages`, or `importlib.metadata.files()` usage. So the code does not know how to locate its own installed package; you have to discover that externally.

## Candidate root 1 — git worktrees

There is no code support, so use Git directly:

- `git worktree list --porcelain` to enumerate every checked-out worktree of `ftl-reasons` (or of sibling repos).
- Search each worktree root for the asserted filename.

The closest hint in the code that a file might live in a sibling checkout is `reasons/check_stale.py:180`:

```python
p = Path.home() / "git" / repo_name / rel_path
```

This assumes repos are cloned under `~/git/<name>`. If the asserted file belongs to another repo checked out there (or in a worktree of one), that path convention is where to look.

## Candidate root 2 — installed `reasons` package

`pyproject.toml` gives the discovery keys:

- Distribution name: `ftl-reasons` (`[project] name = "ftl-reasons"`, version `0.59.0`).
- Packaged dirs: `packages = ["reasons", "reasons_lib"]`.
- Console entry point: `reasons = "reasons.cli:main"`.

`.claude/skills/reasons/SKILL.md:25` is the only line matching the prompt-assertion language:

> `reasons $ARGUMENTS` (if installed via `uv tool install -e ~/git/ftl-reasons`)

So the likely installation modes are:

1. **Editable / dev install** (`-e ~/git/ftl-reasons`) → the package contents *are* `~/git/ftl-reasons/reasons/`, and the "installed" copy may be indistinguishable from the source tree unless the file sits in an untracked path there.
2. **uv tool install (non-editable)** → the package lives under the uv tools directory. Locate it with `uv tool dir` and then the `ftl-reasons` env, or `python -c "import reasons; print(reasons.__file__)"`.

Package resources like `SKILL.md`, templates, or data files would only be present if they are included by the setuptools config; otherwise they remain in the source/worktree copy.

## Candidate root 3 — runtime directories

`find_runtime_directory_resolution` found no use of `XDG`, `platformdirs`, `appdirs`, `data_dir`, or `cache_dir`. The only home-relative resolutions are:

- `reasons/hf.py:21` — `Path.home() / ".cache" / "huggingface" / "token"` (a HuggingFace credential, not a `reasons` data dir).
- `reasons/check_stale.py:180` — `Path.home() / "git" / repo_name / rel_path` (repo checkouts, not managed runtime state).

Tests patch `reasons.hf.Path.home` (`tests/test_hf_default_org.py:182`, `tests/test_import_hf.py:72,77`) to fake the home dir, and several tests reference `Path.home() / "git" / ...` fixture paths (`tests/test_import_beliefs.py:253,260`, `tests/test_import_json.py:148`). This confirms the only runtime home lookup the code performs is the HF token; there is no canonical `~/.local/share/reasons` or `~/.cache/reasons` convention declared anywhere in the observed files.

The database path is also caller-supplied rather than resolved centrally. `Storage.__init__` in `reasons/storage.py` takes `db_path: str | Path` and immediately does `Path(db_path)` / `sqlite3.connect(str(self.db_path))`; it does not fall back to an XDG or home default. The actual default DB location (if any) must be computed by `api.init_db` / `_backend_kwargs` in `reasons/api.py`, which was not included in the observations.

## Putting it together

A practical search order implied by the observations:

1. `git worktree list` → search each worktree root (no in-code support, so do this in shell).
2. `python -c "import reasons; print(reasons.__file__)"` and/or `uv tool dir` → search the installed package directory for `ftl-reasons`.
3. Check `~/git/*` (the `check_stale.py` convention) and `~/.cache/huggingface/token` only if the file is plausibly HF-adjacent.
4. If the file is a database or generated artifact, inspect `reasons/api.py:init_db` and `_backend_kwargs` — those were not observed and are the likely home of any default path logic.

## What is missing

The observations do not include:

- The prompt text or asserted filename, so we cannot know what to search for.
- `git worktree list` output or any filesystem listing outside the repo.
- `reasons/api.py` (especially `init_db` and `_backend_kwargs`), which likely contains the default DB path.
- Any `importlib.metadata` / `importlib.resources` usage, confirming the package cannot self-locate.

Without those, this explanation covers *where* to look and *what the code already implies*, but not *what file* is being sought.

## Topics to Explore

- [general] `git-worktree-listing` — Run `git worktree list --porcelain` and search each root; the source has zero "worktree" references, so enumeration must be external.
- [function] `reasons/storage.py:Storage.__init__` — Shows that `db_path` is a required caller-supplied argument, meaning default runtime-state resolution lives elsewhere.
- [file] `.claude/skills/reasons/SKILL.md` — The only prompt-assertion match (`line 25`); inspect the surrounding context for the referenced file/install path.
- [general] `uv-tool-install-layout` — Use `uv tool dir` plus `python -c "import reasons; print(reasons.__file__)"` to find the non-editable installed copy under `ftl-reasons`.
- [file] `reasons/api.py` — Not in the observations, but it contains `init_db`/`_backend_kwargs`, the likely place where any default DB or runtime path is resolved.

## Beliefs

- `worktree-references-absent-from-source` — The tracked source contains zero matches for `worktree`, so the asserted file cannot be found by grepping the repo for that term.
- `package-distribution-is-named-ftl-reasons` — `pyproject.toml` declares `name = "ftl-reasons"` with packages `reasons` and `reasons_lib`, so the installed distribution is discoverable under that name via `uv tool dir` or `importlib.metadata`.
- `skill-doc-asserts-editable-install-path` — `.claude/skills/reasons/SKILL.md:25` is the sole occurrence of the prompt's assertion language and points at an editable install in `~/git/ftl-reasons`.
- `storage-requires-explicit-db-path` — `Storage.__init__` accepts `db_path: str | Path` and never resolves an XDG or home-default location, so runtime state placement is decided by the caller (likely `api.init_db`).
- `home-relative-lookups-limited-to-hf-and-git` — The only `Path.home()` resolutions in non-test code are the HuggingFace token cache (`reasons/hf.py:21`) and `~/git/<repo>/<path>` lookups (`reasons/check_stale.py:180`); no `reasons`-specific runtime data dir exists in the observed files.
