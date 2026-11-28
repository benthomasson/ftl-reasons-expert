---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Determine whether submodules like `reasons_lib.api` and `reasons_lib.network` currently exist or are only historical/proposed entries.

## Conclusion

`reasons_lib.api` and `reasons_lib.network` **currently exist in the source tree as Python modules**:

- `reasons_lib/api.py`
- `reasons_lib/network.py`

They are **not only historical/proposed entries**. However, they are not the primary implementations. They are thin re-export/compatibility modules that forward to the real `reasons.*` modules.

## Evidence

- `reasons_lib/api.py:1` contains:
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
  So `reasons_lib.api` exists, but its public names come from `reasons.api`.

- `reasons_lib/network.py:1` contains:
  ```python
  from reasons.network import *  # noqa: F401,F403
  ```
  So `reasons_lib.network` exists, but its public names come from `reasons.network`.

- `reasons_lib/__init__.py:1` contains:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  This confirms `reasons_lib` is a facade package over `reasons`.

- `pyproject.toml` includes `reasons_lib` in `[tool.setuptools]`:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
  This is consistent with `reasons_lib` being part of the packaged source tree.

- The grep for `reasons_lib\.(api|network)\b` only found one match, at `CHANGELOG.md:136`:
  ```md
  - Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers
  ```
  That low match count does **not** mean the modules do not exist. It only means there are few textual dotted references to `reasons_lib.api` or `reasons_lib.network`. The actual module files are named `reasons_lib/api.py` and `reasons_lib/network.py`, so a dotted grep will not find their filesystem paths.

- `.forge/proposed-entries.json` lists diary/proposal entries such as:
  - `entries/2026/04/23/reasons_lib-api.md`
  - `entries/2026/04/23/reasons_lib-network.md`
  - `entries/2026/04/23/reasons_lib-network-add_nogood.md`
  - `entries/2026/04/23/reasons_lib-network-challenge.md`

  These are `.md` proposal/diary entries, not Python source modules. They are metadata/documentation artifacts and do not establish that `reasons_lib/api.py` or `reasons_lib/network.py` are absent.

- `.forge/report.json` shows the `propose-beliefs` step proposed 260 items from 17 entries and `accept-beliefs` accepted 0. That further supports treating `.forge/proposed-entries.json` as a proposal/generation artifact, not as proof of current code structure.

## Caveat

The observations directly confirm that `reasons_lib/api.py` and `reasons_lib/network.py` exist as wrapper modules. They do **not** directly show the contents of `reasons/api.py` or `reasons/network.py`, nor do they prove that importing `reasons_lib.api` or `reasons_lib.network` succeeds at runtime in an installed package. To verify runtime importability and packaging, an import test or wheel build would be needed.

## Topics to Explore

- [file] `reasons_lib/api.py` — Confirm it is only a wildcard re-export shim and check whether it adds any compatibility behavior.
- [file] `reasons_lib/network.py` — Confirm the same for the network compatibility module.
- [file] `reasons/api.py` — Inspect the actual API implementation that `reasons_lib.api` re-exports.
- [file] `reasons/network.py` — Inspect the actual network implementation, including functions referenced in proposed entries like `add_nogood` and `challenge`.
- [general] `wheel-import-check` — Build/install the package and run `import reasons_lib.api` and `import reasons_lib.network` to verify runtime packaging.

## Beliefs

- `reasons-lib-api-is-reexport-module` — `reasons_lib/api.py:1` uses `from reasons.api import *`, making `reasons_lib.api` a re-export facade rather than an implementation module.
- `reasons-lib-network-is-reexport-module` — `reasons_lib/network.py:1` uses `from reasons.network import *`, making `reasons_lib.network` a re-export facade rather than an implementation module.
- `reasons-lib-package-facades-reasons` — `reasons_lib/__init__.py:1` wildcard-imports from `reasons`, so `reasons_lib` mirrors the top-level `reasons` package.
- `pyproject-includes-reasons-lib-package` — `pyproject.toml` lists `reasons_lib` in `[tool.setuptools] packages`.
- `forge-proposed-entries-are-not-source-modules` — `.forge/proposed-entries.json` contains markdown diary entry paths such as `entries/2026/04/23/reasons_lib-api.md`, not the Python source files `reasons_lib/api.py` and `reasons_lib/network.py`.
