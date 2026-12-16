---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: How `[tool.setuptools.package-data]` interacts with `include-package-data`, `MANIFEST.in`, and non-`.py` assets.

## Short answer

In this repository, **there is no `[tool.setuptools.package-data]` configuration to interact with anything**. The observed `pyproject.toml` only declares:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

It does **not** define `[tool.setuptools.package-data]`, does **not** set `include-package-data`, and the repo root listing shows **no `MANIFEST.in`**. The only `MANIFEST`-looking symbol is the custom wiki-build manifest in `reasons/build_wiki.py:363` (`MANIFEST_NAME = ".build-wiki-manifest"`), which is unrelated to setuptools packaging.

So, based on the observed files, the distribution is configured to package only the Python packages `reasons` and `reasons_lib`. The observed files under `reasons/` and `reasons_lib/` are all `.py` files, so there are no package-internal non-`.py` assets currently being packaged as package data.

## How the mechanisms interact

These are three related but distinct layers:

| Mechanism | What it controls | Typical effect |
|---|---|---|
| `[tool.setuptools.package-data]` | Explicit non-`.py` files inside packages | Adds matching files to the wheel/package data |
| `include-package-data` | Whether setuptools reuses sdist/VCS-selected package files as package data | Can promote files selected by `MANIFEST.in` or VCS into wheels |
| `MANIFEST.in` | Source distribution file selection | Controls what goes into the sdist, not directly what is importable at runtime |

Key points:

- `[tool.setuptools.package-data]` is the explicit mechanism. For example, if you had `reasons/templates/card.html`, you would need something like:
  ```toml
  [tool.setuptools.package-data]
  reasons = ["templates/*.html"]
  ```
- `include-package-data = true` does not invent files. It only includes package files that are already selected by `MANIFEST.in` or a VCS file-finder plugin. It is additive with `package-data`, not a replacement.
- `MANIFEST.in` primarily affects the **sdist**. By itself, it does not make a file a runtime package resource in an installed wheel. To get MANIFEST-selected package files into the wheel as package data, `include-package-data` must be active.
- Files outside the declared packages, such as `reasons.db`, `.claude/skills/reasons/SKILL.md`, or root-level `README.md`, are not package data for `reasons` or `reasons_lib`. Some may be included in the sdist by default or by MANIFEST rules, but they are not installed as package resources unless configured through package-data or data-files.

## Concrete impact in this repo

- `pyproject.toml` has `readme = "README.md"` near line 8. That causes setuptools to read `README.md` for project metadata; it does not mean `README.md` is installed as package data.
- The observed `[tool.setuptools]` block declares only `reasons` and `reasons_lib` as packages. Both package listings contain only `.py` files:
  - `reasons/` has 36 observed entries, all `.py`.
  - `reasons_lib/` has 33 observed entries, all `.py`.
- Non-`.py names referenced in code are runtime/user artifacts rather than packaged resources:
  - `reasons/ask.py:383` defaults `db_path="reasons.db"`.
  - `reasons/mcp_server.py:31-36` walks up from the cwd looking for `reasons.db`.
  - `reasons/hf.py:58-68` downloads `network.json` from HuggingFace at runtime.
  - `reasons/export_card.py:129-146` writes or references `network.json`, `reasons.db`, and `README.md` as output artifacts.
  - `reasons/import_beliefs.py:1` parses `beliefs.md` and `nogoods.md` as user-provided input files.
- `.claude/skills/reasons/SKILL.md` exists outside both declared packages, so it is not covered by the current `packages = ["reasons", "reasons_lib"]` configuration.

What is missing to be 100% certain about released artifacts: there is no built sdist/wheel in the observations, and no explicit confirmation of hidden or non-listed files inside the package directories. Also, the observed `pyproject.toml` does not configure a VCS file-finder plugin such as `setuptools_scm`, so there is no observed mechanism that would pull extra files into package data automatically.

## Topics to Explore

- [file] `pyproject.toml` — Add or verify `[tool.setuptools.package-data]` and `include-package-data` if non-`.py` package assets are ever introduced.
- [file] `reasons/build_wiki.py` — Inspect the `MANIFEST_NAME` logic around line 363 to confirm it is a custom wiki-build manifest, not setuptools `MANIFEST.in`.
- [general] `built-distribution-inspection` — Build an sdist and wheel, then inspect their contents to verify exactly which files are packaged.
- [file] `reasons/hf.py` — Shows that `network.json` is downloaded at runtime rather than bundled as package data.
- [file] `.claude/skills/reasons/SKILL.md` — Outside the declared packages; decide whether it should ship via data-files or remain repo-only documentation.

## Beliefs

- `explicit-packages-limit-package-data-scope` — `pyproject.toml` declares only `reasons` and `reasons_lib`, so package data would need to be configured for those package names.
- `package-data-table-absent` — The observed `pyproject.toml` contains no `[tool.setuptools.package-data]` section.
- `include-package-data-not-set` — No `include-package-data` key appears under the observed `[tool.setuptools]` configuration.
- `setuptools-manifest-in-absent` — The observed repo root contains no `MANIFEST.in`; the only `MANIFEST`-related code is the custom `.build-wiki-manifest` in `reasons/build_wiki.py:363`.
- `package-directories-contain-only-python-files` — The observed entries under `reasons/` and `reasons_lib/` are all `.py` files.
