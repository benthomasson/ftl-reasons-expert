---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explains why running Git in `filepath.parent` while passing only `filepath.name` targets the intended file.

The pattern in `reasons/check_stale.py` works because Git resolves relative pathspecs against the process working directory, not against the original Python process cwd. At lines 209–211, 227–230, 239–241, and 277–279, the subprocess is launched with:

```python
cwd=str(filepath.parent)
```

and the Git pathspec is:

```python
str(filepath.name)
```

For a `pathlib.Path`, `filepath.parent / filepath.name` reconstitutes `filepath`. So when Git runs with its cwd set to the file’s containing directory, the pathspec `filepath.name` resolves to exactly that file. For example, if `filepath` is `/repo/src/check.py`, the child process runs in `/repo/src`, and `git ... -- check.py` targets `/repo/src/check.py` within the repository.

This also explains why only `filepath.name` is passed. Since the child cwd already contains the parent directory, passing the full `filepath` could duplicate or misresolve the parent component. The `--` before `filepath.name` is important too: it marks the argument as a path rather than a revision or option. Git also discovers the repository by walking upward from `cwd`, so running in `filepath.parent` lets Git find the enclosing work tree.

The observations do not show the full surrounding function or how `filepath` is constructed, but the observed `cwd=filepath.parent` plus `filepath.name` pairing is sufficient to explain the path resolution.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains all observed Git calls using `cwd=str(filepath.parent)` and `str(filepath.name)`
- [general] `git-pathspec-relative-to-cwd` — Explains how Git resolves path arguments from subdirectories and repository roots
- [general] `pathlib-parent-name-recomposition` — Covers how `Path.parent` and `Path.name` split and reconstruct a path
- [general] `git-diff-quiet-exit-status` — Explains how `git diff --quiet` reports differences through exit status
- [file] `tests/test_pin_sources.py` — Shows related test setup where Git commands use `cwd` with relative filenames

## Beliefs

- `git-pathspec-is-relative-to-cwd` — Git resolves the relative pathspec `filepath.name` against the subprocess `cwd`, not the parent Python process’s original working directory.
- `cwd-parent-plus-name-reconstructs-filepath` — `filepath.parent / filepath.name` yields the same file path as `filepath`.
- `check-stale-git-calls-use-parent-cwd-and-name` — In `reasons/check_stale.py`, the observed Git calls at lines 209–211, 227–230, 239–241, and 277–279 pair `filepath.name` with `cwd=str(filepath.parent)`.
- `double-dash-marks-filepath-name-as-path` — The `--` argument separates revisions/options from the pathspec so `filepath.name` is treated as a path.
- `git-repository-discovery-uses-cwd` — Git locates the repository by searching upward from `filepath.parent`, so the child process operates on the containing repository.
