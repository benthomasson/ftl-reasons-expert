---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Use deps.dev / libraries.io to enumerate packages depending on `ftl-reasons`; candidates for `from reasons_lib.* import`.

## Explanation

The observations do **not** contain an actual deps.dev or libraries.io response, so we cannot name the external packages that depend on `ftl-reasons`. What they do establish is how to frame the search and why the reverse-dependency lookup is necessary.

### What the repo tells us

- The PyPI distribution name to query is `ftl-reasons`: `pyproject.toml:6` sets `name = "ftl-reasons"`, and `pyproject.toml:7` sets `version = "0.59.0"`.
- The package ships both import packages: `pyproject.toml:31` has `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib` is explicitly a compatibility shim: `reasons_lib/__init__.py:1` says “Backwards-compatibility shim — use `import reasons` instead,” and `reasons_lib/__init__.py:2` does `from reasons import *`.
- Internally, there are no old-style imports: `grep_reasons_lib_imports` returned `total_count: 0` for `from reasons_lib|import reasons_lib`. So the in-repo callers are already using `reasons`, not `reasons_lib`.
- Do not confuse this with the node graph’s internal `dependents` field at `reasons/__init__.py:38` (`dependents: set[str] = field(default_factory=set)`), which is an in-memory reverse edge for belief nodes, not package dependency data.
- The `grep_dependency_tooling` matches are also not evidence of package-index lookups; many are docs about retraction cascades, e.g. `.claude/skills/reasons/SKILL.md:35`, or graph `dependents`, not deps.dev/libraries.io output.

### How deps.dev and libraries.io fit

deps.dev and libraries.io operate on **distribution/package names**, not Python import statements. You would query `ftl-reasons`; they can tell you which packages declare a dependency on `ftl-reasons`, but they do **not** directly tell you whether those packages contain `from reasons_lib...` or `import reasons_lib`. That second step requires scanning candidate package source.

A practical flow:

1. Confirm `ftl-reasons` is published/indexed:
   ```bash
   curl -sS "https://pypi.org/pypi/ftl-reasons/json" | jq .info.version
   ```

2. Query deps.dev for dependents, using the distribution name and the version you care about:
   ```bash
   curl -sS \
     "https://api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons/versions/0.59.0:dependents" \
     | jq
   ```
   If deps.dev does not have the version or this package is unpublished/not indexed, the result will be empty or 404. In that case the reverse-dependency answer is “unknown/not indexed,” not “no dependents.”

3. Query libraries.io for dependents. This usually requires an API key:
   ```bash
   curl -sS \
     "https://libraries.io/api/pypi/ftl-reasons/dependents?api_key=${LIBRARIES_IO_KEY}" \
     | jq
   ```

4. Deduplicate the candidate package names across both sources. Prefer candidates whose manifests actually declare `ftl-reasons`, and check version constraints: a package pinned to an older `ftl-reasons` may still use `reasons_lib`.

5. For each candidate, scan its source/wheel/sdist or repository for old imports:
   ```bash
   grep -RIn --include='*.py' -E '(^|[^[:alnum:]_])(from[[:space:]]+reasons_lib|import[[:space:]]+reasons_lib)' .
   ```
   Or use GitHub code search for `from reasons_lib language:Python` / `import reasons_lib language:Python`.

### What is missing from the observations

To produce the actual candidate list, we still need:

- The deps.dev response for `ftl-reasons`.
- The libraries.io response for `ftl-reasons`.
- Whether `ftl-reasons` is actually published to PyPI under that name.
- Candidate package source or repository contents to confirm `reasons_lib` imports.

So the current in-repo conclusion is: **no internal callers of `reasons_lib` were found, and external candidates must be discovered via reverse-dependency tooling plus source-level import scanning.**

## Topics to Explore

- [file] `pyproject.toml` — Defines the distribution name `ftl-reasons`, version, and the fact that both `reasons` and `reasons_lib` are shipped.
- [file] `reasons_lib/__init__.py` — The compatibility shim that re-exports `reasons` and is the target of old `from reasons_lib...` imports.
- [general] `deps-dev-dependents-query` — Fetch deps.dev dependents for `ftl-reasons` to build the candidate package set.
- [general] `libraries-io-dependents-query` — Cross-check reverse dependencies with libraries.io, including older/version-constrained consumers.
- [general] `candidate-source-scan` — Download or search candidate packages for actual `from reasons_lib` / `import reasons_lib` usage.

## Beliefs

- `ftl-reasons-is-distribution-name` — The package-index lookup target is `ftl-reasons`, while `reasons_lib` is an import package shipped in the same distribution.
- `reasons-lib-is-backwards-compatibility-shim` — `reasons_lib/__init__.py` contains only the deprecation guidance and `from reasons import *`.
- `reasons-lib-is-shipped` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `no-internal-reasons-lib-imports-observed` — The repository grep for `from reasons_lib` or `import reasons_lib` returned zero matches.
- `node-dependents-is-not-package-dependents` — `reasons/__init__.py:38` defines a belief-graph reverse index, not external Python package dependency data.
