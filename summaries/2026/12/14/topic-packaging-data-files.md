---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Confirm whether `pyproject.toml` / `MANIFEST.in` / `setup.py` include non-Python data; if so, the absence of `importlib.resources` is a concrete packaging risk.

## Verdict

Based on the provided observations, **`pyproject.toml` does not explicitly include any non-Python package data**, and there is **no `MANIFEST.in` or `setup.py`** in the repository root. Therefore, the absence of `importlib.resources` is **not currently a concrete packaging risk** from bundled runtime resources.

However, this conclusion is limited by what was observed: the repository tree does not show the recursive contents of `reasons/` or `reasons_lib/`. If those packages contain non-Python files that runtime code expects to load as package resources, then the packaging configuration would need explicit inclusion and resource access.

## Evidence

### 1. `pyproject.toml` only declares packages, not package data

The relevant setuptools section is:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This appears at `pyproject.toml:30-31` and is the only match for package-data-related configuration. There is:

- no `[tool.setuptools.package-data]`
- no `include-package-data`
- no `data-files`
- no `MANIFEST.in`
- no `setup.py`

The top-level directory listing confirms only `pyproject.toml`, `README.md`, `LICENSE`, markdown docs, `reasons.db`, and the `reasons/`, `reasons_lib/`, and `tests/` directories. There is no `MANIFEST.in` and no `setup.py`.

So **there is no evidence that non-Python data files are intentionally packaged into the wheel**.

### 2. `README.md` is project metadata, not runtime package data

`pyproject.toml` contains:

```toml
readme = "README.md"
```

That makes `README.md` part of the project metadata / long description. It does **not** mean `README.md` is available as a package resource at runtime.

### 3. `reasons.db` is a runtime database, not packaged data

`reasons.db` exists at the repository root, but the observed CLI/MCP code treats it as a discoverable runtime database, not as a packaged resource. For example:

- `reasons/ask.py:383` has `db_path="reasons.db"`
- `reasons/mcp_server.py:31-36` walks upward from the current directory looking for `reasons.db`

That is consistent with a user/runtime database file, not a file that should be accessed via `importlib.resources`.

### 4. Observed file reads are generic filesystem reads, not package-resource loads

The search found many `read_text()` / `read_bytes()` calls, including:

- `reasons/hf.py:23` — `return token_path.read_text().strip()`
- `reasons/verify.py:65` — `content = path.read_text(errors="replace")`
- `reasons/check_quotes.py:253` — `self.raw = path.read_text(...)`
- `reasons/api.py:1974`, `1981`, `1985`, etc. — reads from `beliefs_path`, `nogoods_path`, `auto_nogoods`
- `reasons/check_stale.py:25` — `return hashlib.sha256(path.read_bytes()).hexdigest()`

These are explicit filesystem paths, not resource-handle access such as `importlib.resources.files("reasons") / "data.json"`.

The non-Python filename references are also mostly runtime/output/import filenames such as `reasons.db`, `network.json`, `beliefs.md`, and `README.md`. For example:

- `reasons/hf.py:68` — downloads `network.json`
- `reasons/import_agent.py:14-17` — documents importing `beliefs.md` / `network.json`
- `reasons/mcp_server.py:578` — exports markdown in `beliefs.md` format

None of these prove that any non-Python file is bundled inside the installed `reasons` package.

### 5. No use of `importlib.resources`

The search for:

```text
importlib\.resources|importlib_resources
```

returned **zero matches**. That is consistent with the code using ordinary filesystem paths and with the absence of configured package data.

## Bottom Line

`pyproject.toml` / `MANIFEST.in` / `setup.py` do **not** show explicit inclusion of non-Python package data. `MANIFEST.in` and `setup.py` are absent entirely. The only declared packaging configuration is a setuptools package list.

So the absence of `importlib.resources` is **not a concrete packaging risk from the observed evidence**. It would become a concrete risk only if recursive inspection of `reasons/` or `reasons_lib/` reveals non-Python files that runtime code expects to load from the installed package.

What is missing to fully confirm:

- recursive file listing of `reasons/` and `reasons_lib/`
- built wheel/sdist contents
- tests that run against an installed wheel rather than the source tree
- any code constructing paths relative to `__file__` or package directories

## Topics to Explore

- [file] `reasons/` — Inspect recursively for non-Python files such as JSON, TOML, templates, SQL, or fixture data that runtime code may expect to ship with the package.
- [file] `reasons_lib/` — Check whether this second declared package contains runtime data files or only Python modules.
- [general] `wheel-sdist-inspection` — Build a wheel and sdist, then list their contents to verify whether any non-Python files inside package directories are included or omitted.
- [file] `reasons/hf.py` — Confirm whether `token_path` at line 23 refers to a user configuration file or a package-shipped resource.
- [general] `importlib-resources-migration-patterns` — If package data is later introduced, determine whether `importlib.resources.files()` should replace direct filesystem resolution.

## Beliefs

- `pyproject-setuptools-packages-only` — `pyproject.toml` declares only `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]` and has no `package-data`, `include-package-data`, or `data-files` configuration.
- `no-manifest-or-setup-py` — The repository root contains neither `MANIFEST.in` nor `setup.py`.
- `importlib-resources-unused` — No source file matches `importlib.resources` or `importlib_resources`.
- `readme-is-project-metadata` — `README.md` is referenced by `[project].readme`, not by a package-data rule.
- `observed-runtime-reads-use-filesystem-paths` — The observed `read_text()` and `read_bytes()` calls operate on explicit filesystem path variables such as `token_path`, `path`, `beliefs_path`, `nogoods_path`, and `network_file`, rather than package-resource handles.
