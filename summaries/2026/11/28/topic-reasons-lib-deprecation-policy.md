---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search git history and prior CHANGELOG entries for a formal deprecation of `reasons_lib`; absence indicates it is still intended.

## What the observations show

The question is whether `reasons_lib` has been formally deprecated. Based on the provided search results and CHANGELOG contents, there is **no evidence of a formal deprecation**, and several signals indicate it is still intentionally maintained as a backwards-compatibility package.

### 1. Deprecation search found no `reasons_lib` mention

The broad `deprecat` search returned only 3 matches:

- `reasons/api.py:4349` — part of a generic word list: `'outdated', 'deprecated', 'fragile', ...`
- `reasons/cli.py:3211` — a deprecated CLI alias for `--domain-id`
- `reasons/cli.py:4027` — a deprecated alias parser for `research`

None of these mention `reasons_lib`, and none indicate that the `reasons_lib` package itself is deprecated.

### 2. CHANGELOG mentions `reasons_lib` as an addition, not a deprecation

`CHANGELOG.md:136` records:

> `- Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers`

That line is under the `0.1.0` **Added** section. There is no corresponding “Deprecated” or “Removed” entry for `reasons_lib` in the provided CHANGELOG.

However, note that the CHANGELOG only goes through `0.18.0`, while `pyproject.toml` declares version `0.58.0`. So the provided CHANGELOG appears incomplete relative to the current package version. This means absence from the visible CHANGELOG is supporting evidence, but not absolute proof that no later release ever deprecated it.

### 3. Packaging still includes `reasons_lib`

`pyproject.toml:31` explicitly packages both modules:

```toml
packages = ["reasons", "reasons_lib"]
```

If `reasons_lib` were formally deprecated or scheduled for removal, packaging configuration would be a likely place to see a warning, optionalization, or removal plan. Instead, it is still a first-class installed package.

### 4. `reasons_lib` is implemented as a compatibility shim

`reasons_lib/__init__.py:1` contains:

```python
from reasons import *  # noqa: F401,F403
```

This confirms `reasons_lib` is currently a thin re-export layer over `reasons`. That is consistent with a backwards-compatibility alias, not an actively developed parallel library.

`CLAUDE.md:24` and `CLAUDE.md:35` also describe it explicitly:

- `CLAUDE.md:24` — importable as `import reasons` / “also aliased as reasons_lib for backwards compat”
- `CLAUDE.md:35` — “backwards-compat shim — re-exports from reasons/”

### 5. Documentation tooling still proposes `reasons_lib` entries

`.forge/proposed-entries.json:2-14` lists proposed documentation entries for multiple `reasons_lib` modules, including `reasons_lib-api.md`, `reasons_lib-network.md`, and `reasons_lib-storage.md`. These are proposed entries, not proof of published documentation, but they show that tooling and repository metadata still recognize `reasons_lib` as part of the codebase.

## Conclusion

Within the provided observations, there is **no formal deprecation of `reasons_lib`**:

- no `deprecat` hit mentioning `reasons_lib`
- no CHANGELOG entry deprecating it
- it remains packaged in `pyproject.toml`
- it is documented as a backwards-compat shim
- repository metadata still references its modules

So the evidence supports the inference that `reasons_lib` is still intended to exist as a compatibility alias for `reasons`.

The main caveat is that the observations do **not include an actual git history search**. To make the claim fully conclusive, one would need results from commands such as `git log --all -- reasons_lib` and `git log -S reasons_lib`, plus CHANGELOG entries newer than `0.18.0`.

## Topics to Explore

- [repo] `reasons-lib-history` — Search `git log --all -- reasons_lib` and `git log -S reasons_lib` to confirm whether any commit ever introduced or discussed a deprecation.
- [file] `CHANGELOG.md` — Check for entries after `0.18.0`, since `pyproject.toml` is already at version `0.58.0`.
- [file] `pyproject.toml` — Verify whether `reasons_lib` remains intentionally packaged or is scheduled for removal in a future distribution change.
- [file] `CLAUDE.md` — Compare the documented “backwards-compat shim” description with any project deprecation policy.
- [general] `deprecation-policy` — Look for project conventions around warning periods, removal criteria, and whether shims are ever formally deprecated.

## Beliefs

- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` executes `from reasons import *`, making `reasons_lib` a re-export shim.
- `pyproject-packages-reasons-lib` — `pyproject.toml:31` lists both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `no-deprecation-mention-for-reasons-lib` — The `deprecat` search has 3 matches, all in `reasons/api.py:4349` or `reasons/cli.py:3211,4027`, and none mention `reasons_lib`.
- `changelog-records-reasons-lib-addition` — `CHANGELOG.md:136` records `reasons_lib.api` under the `0.1.0` Added section, not under a deprecation section.
- `changelog-version-lags-pyproject` — The provided `CHANGELOG.md` latest entry is `0.18.0`, while `pyproject.toml` declares version `0.58.0`.
