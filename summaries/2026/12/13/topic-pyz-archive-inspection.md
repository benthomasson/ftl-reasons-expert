---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: If a `.pyz` exists elsewhere, inspect it with `zipinfo` or `unzip -l` to verify whether `*.dist-info/` is included.

# Explanation: Verifying `*.dist-info/` Inside a `.pyz`

## What the instruction says

`If a .pyz exists elsewhere, inspect it with zipinfo or unzip -l to verify whether *.dist-info/ is included.` is a **manual verification recipe**, not a behavior encoded in this repository. It describes how a human should check that a distribution's packaging metadata survived bundling into a single-file Python archive.

## Why it doesn't appear in the codebase

The codebase scan returned zero matches for every relevant pattern:

| Pattern searched | Total matches |
|---|---|
| `\.pyz\|pyz` | 0 |
| `dist-info` | 0 |
| `zipinfo\|unzip -l` | 0 |
| `zipapp\|shiv\|pex\|__main__\.py` | 0 |

That means:

- No code in `reasons/` (per `CLAUDE.md`, the package layout is `reasons/`, `reasons_lib/`, `tests/`) reads, writes, or inspects `.pyz` archives.
- `pyproject.toml` (lines 1–34) declares `build-backend = "setuptools.build_meta"` and `packages = ["reasons", "reasons_lib"]` — a normal wheel build. There is **no** `zipapp`, `shiv`, or `pex` dependency in `[project.optional-dependencies]` (lines 8–17) and **no** custom build script.
- The only executable surface declared is `[project.scripts]` (lines ~28–30): `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. Entry points like these are baked into `*.dist-info/entry_points.txt` during a normal wheel/sdist build, but a plain `python -m zipapp reasons/` build copies the source tree verbatim — it does **not** synthesize (or copy) a `*.dist-info/` directory.

So this instruction is a **safeguard you must run yourself** whenever someone hands you a `.pyz` that was produced "elsewhere" (by `zipapp`, `shiv`, `pex`, or a hand-rolled zip) — because the repo gives you no programmatic guarantee either way.

## What the commands actually do

A `.pyz` file is just a ZIP archive whose `__main__.py` is the entry point. Any ZIP lister will read it:

```bash
# Full, verbose listing (permissions, sizes, paths)
zipinfo reasons.pyz

# Short listing of just the names
zipinfo -1 reasons.pyz

# Alternative, no Info-ZIP required
unzip -l reasons.pyz
```

Verify metadata is present with a one-liner:

```bash
zipinfo -1 reasons.pyz | grep '\.dist-info/'
# or
unzip -l reasons.pyz | grep '\.dist-info/'
```

### Interpreting the result

- **A line like `ftl_reasons-0.59.0.dist-info/METADATA` appears** → the archive bundles distribution metadata. Inside the `.pyz`, `importlib.metadata` will be able to answer `version("ftl-reasons")`, list `entry_points()`, and enumerate `Requires-Dist` in the metadata.
- **No `.dist-info/` entry** → the archive contains only `reasons/`, `reasons_lib/`, and `__main__.py`. `importlib.metadata` will raise `PackageNotFoundError`, `pip` cannot see it, and version/dependency introspection breaks. This is the default outcome for a plain `python -m zipapp reasons` bundle.
- **Partial `.dist-info/` (e.g. only `RECORD`, missing `METADATA`)** → corrupted metadata; treat as absent for `importlib.metadata` purposes.

## Why the mtime/`-Z` flags matter (optional nuance)

`zipinfo` by default shows offsets and modes, which is useful for confirming `__main__.py` sits at the archive root (required by PEP 441). `unzip -l` prints the same names but omits Unix mode bits, so use `zipinfo` if you also want to verify `__main__.py` has the execute bit read back correctly.

## What's missing

The observations are **insufficient to verify the outcome** for any given artefact — they only prove that the codebase contains no code that would create or contradict the instruction. To actually answer "is `*.dist-info/` included?" you would need:

1. The `.pyz` file itself (or its SHA-256) to run `zipinfo -1` against.
2. The build provenance of that `.pyz` (which tool produced it — `zipapp`, `shiv`, `pex`, `pip install --target` then zipped?).
3. If metadata is expected at all, the source `pyproject.toml` for that build (line 3 confirms name `ftl-reasons`, line 4 version `0.59.0`, but that version would only appear in `ftl_reasons-0.59.0.dist-info/METADATA` if the builder ran setuptools).

## Topics to Explore

- [file] `pyproject.toml` — Confirms `setuptools.build_meta` backend and no zipapp/shiv/pex dependency; establishes that any `.pyz` in the wild was built out-of-band.
- [function] `reasons/cli.py:main` — The `reasons` console entry point; entry points live in `*.dist-info/entry_points.txt`, so its presence inside a `.pyz` depends on dist-info bundling.
- [general] `pyz-metadata-bundling` — How `shiv`/`pex` synthesize `*.dist-info/` versus `python -m zipapp`, which copies only `__main__.py` and package directories.
- [general] `pep-441-zipapp` — The spec defining `.pyz` layout; explains why `__main__.py` must be at the zip root and why dist-info is optional.
- [general] `importlib-metadata-in-zip` — How `importlib.metadata` discovers distributions on `sys.path` when the path is a zip archive, and why a missing `*.dist-info/` causes `PackageNotFoundError`.

## Beliefs

- `pyproject-uses-setuptools-backend` — `pyproject.toml` line 2 sets `build-backend = "setuptools.build_meta"`, so the project's standard build produces wheels/sdists, not `.pyz` archives.
- `no-pyz-tooling-in-dependencies` — `pyproject.toml` `[project.optional-dependencies]` (lines 8–17) contains no `zipapp`, `shiv`, or `pex` entries, confirming `.pyz` creation is out-of-scope for this repo.
- `no-pyz-or-dist-info-references-in-source` — Codebase searches for `\.pyz\|pyz`, `dist-info`, `zipinfo\|unzip -l`, and `zipapp\|shiv\|pex\|__main__\.py` all returned 0 matches.
- `reasons-cli-is-a-console-script` — `pyproject.toml` `[project.scripts]` (lines ~28–30) declares `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`; these entries end up in `*.dist-info/entry_points.txt` when built via setuptools.
- `pyz-is-a-zip-archive` — A `.pyz` produced by `python -m zipapp` is a ZIP archive, so `zipinfo -1 <file>.pyz` enumerates its members including any bundled `*.dist-info/` entries.
