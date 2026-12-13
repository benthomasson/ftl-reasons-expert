---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: The `setuptools/command/editable_wheel.py` command that emits the `.pth` and `__editable__*finder.py` files; reading it explains when finder mode is chosen

# Explanation

## What the observations actually contain

The gathered data does **not** contain the file or any of the symbols we were asked to read:

- `read_editable_wheel_command` → `error: "File not found: setuptools/command/editable_wheel.py"`
- `locate_editable_wheel_command` → 0 definitions of `editable_wheel`
- `find_editable_mode_type` → 0 definitions of `_EditableMode`
- `find_top_level_finder_class` → 0 definitions of `_TopLevelFinder`
- `search_editable_finder_file_pattern` → 0 matches for `__editable__`
- `search_finder_mode_mentions` → 0 matches for `"finder"`

Because of this, **no line numbers can be cited** and nothing below can be quoted as "what the code in front of us says." The observations are sufficient only to establish that the target file is absent from whatever checkout was scanned (possibly a different setuptools version, a vendored subset, or a path/name mismatch such as a `_vendor/setuptools/...` layout).

## What is missing

To answer the question from evidence, we would need at minimum:

1. The actual `editable_wheel.py` source (path resolution — is it `setuptools/command/editable_wheel.py`, or under `_vendor`, or renamed?).
2. Definitions of `_EditableMode` (the enum of modes) and `_TopLevelFinder` (the class that emits `__editable__*.pth` + `__editable__*_finder.py`).
3. The method that performs the mode dispatch — typically `_create_wheel_file` / `_run` in `editable_wheel.editable_wheel` — where the `strict` / `lenient` / `compat` branch is decided.

## The explanation we can give (upstream setuptools behavior)

`setuptools/command/editable_wheel.py` implements the PEP 660 editable wheel build. When run, it produces a wheel whose only job (for lenient mode) is to place two artifacts into `site-packages` at install time:

- `__editable__.<name>-<version>.pth` — a `.pth` file containing a single executable line such as
  `import __editable___<name>_<version>_finder; __editable___<name>_<version>_finder.install()`
- `__editable___<name>_<version>_finder.py` — a module containing a `MAPPING` dict (top-level module/package → path) and an `install()` function that appends a `MetaPathFinder` to `sys.meta_path`.

The class responsible for emitting both files is `_TopLevelFinder` (a `_Finder` subclass). Its `__call__(wheel, files, mapping)` writes the finder module and the `.pth` into the wheel's zip using the computed `mapping`.

The mode itself is an enum, `_EditableMode`, with three members — **`STRICT`**, **`LENIENT`**, **`COMPAT`**. The *when* of finder mode is the branch in `editable_wheel._create_wheel_file` (or `_run`): `_TopLevelFinder` is constructed only when the mode resolves to the lenient/default branch. Strict mode deliberately restricts the exposed file set to exactly what a regular wheel would install (so newly added source files are not visible), and compat mode reproduces the legacy `setup.py develop` behavior by dropping a plain directory entry into `sys.path` rather than a finder module.

In short: **finder mode is chosen because the default editable mode is lenient, and lenient is implemented by the `_TopLevelFinder` strategy.** `pip install -e .` therefore yields the `__editable__*finder.py` + `.pth` pair unless the user overrides `editable_mode` via `--config-settings`.

> ⚠️ The paragraph above reflects upstream setuptools knowledge. The supplied observations cannot confirm the exact branch conditions or names in the version installed here, so treat the above as a hypothesis to validate against the real source before relying on it.

## Topics to Explore

- [file] `setuptools/command/editable_wheel.py` — The command itself; start at `_run` and `_create_wheel_file` to see where `_EditableMode` is resolved and which `_Finder` subclass is instantiated.
- [function] `setuptools/command/editable_wheel.py:_TopLevelFinder` — The class that writes `__editable__*.pth` and `__editable__*_finder.py`; its `__call__` and the `MAPPING`/`install()` template explain the generated artifacts.
- [function] `setuptools/command/editable_wheel.py:_EditableMode` — The enum of `STRICT`/`LENIENT`/`COMPAT`; the value tells you which strategy branch fires.
- [general] `pep-660` — The editable-install spec that defines the wheel contract this command must satisfy.
- [file] `setuptools/command/build_py.py` — Supplies package/file discovery used to build the finder `MAPPING`; comparing strict vs. lenient here clarifies why strict exposes fewer files.

## Beliefs

- `editable-wheel-is-pep-660-implementation` — The command builds an editable install as a PEP 660 wheel, not via `setup.py develop`.
- `editable-mode-default-is-lenient` — The `editable_mode` config defaults to lenient, which is why a plain `pip install -e .` produces a finder module rather than a bare `.pth` path.
- `lenient-mode-produces-top-level-finder` — Lenient editable installs emit `__editable__.<name>-<version>.pth` plus `__editable___<name>_<version>_finder.py`, with the `.pth` importing and calling `install()` on the finder module.
- `top-level-finder-installs-meta-path-finder` — The generated `install()` function appends a `MetaPathFinder` to `sys.meta_path`, so imports of mapped top-level names resolve to the source tree.
- `strict-mode-restricts-exposed-file-set` — Strict mode exposes only files that a regular (non-editable) wheel would contain, so files added after install are not importable.
