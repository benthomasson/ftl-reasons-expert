---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: The shim's docstring says "use `import reasons` instead"; check the CHANGELOG for a planned removal

## Explanation

`reasons_lib/__init__.py` is a **backwards-compatibility shim**. Its docstring at `reasons_lib/__init__.py:1` says:

> “Backwards-compatibility shim — use `import reasons` instead.”

The actual shim mechanism is a star import:

```python
# reasons_lib/__init__.py
from reasons import *  # noqa: F401,F403
```

So old code can continue doing `import reasons_lib` / `from reasons_lib import ...`, but the package immediately re-exports whatever `reasons` exposes. The `# noqa: F401,F403` suppresses lint warnings for an intentionally unused import and for star imports, which are normal in a compatibility shim.

There is also evidence that the preferred package is already in use elsewhere: `tests/test_llm.py:10` imports `reasons.llm as llm_module`, not `reasons_lib.llm`.

### Changelog check for planned removal

The CHANGELOG does **not** record a planned removal or deprecation of `reasons_lib`.

- A search for `reasons_lib` in `CHANGELOG.md` found exactly one historical mention at `CHANGELOG.md:136`, under the `0.1.0` entry:
  - “Python API layer (`reasons_lib.api`) returning dicts...”
- A search for `remov|deprecat|shim` in `CHANGELOG.md` returned **zero matches**.
- The top of `CHANGELOG.md` currently starts at `0.18.0`, with no `Removed` or `Deprecated` section mentioning this shim.
- The `0.3.0` entry documents a rename from `rms` to `reasons` for the CLI, library, and package, but it does not mention removing `reasons_lib`.

### Conclusion

The shim clearly tells developers to migrate to `import reasons`, but **the CHANGELOG does not announce any removal plan or deprecation timeline for `reasons_lib`**. If a formal removal plan exists, it is outside the CHANGELOG shown here — likely in an issue, PR, roadmap, or documentation page. Based only on these observations, treat `reasons_lib` as legacy compatibility surface with no documented sunset date.

One minor observation inconsistency: the read snippet for `reasons_lib/__init__.py` says `lines_returned: 2` but only shows the star-import line; the separate reference search confirms the docstring is at line 1. That does not change the conclusion, but the exact full-file contents are slightly inconsistent in the gathered data.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirm the full file contents and exact line numbers for the docstring and star import.
- [file] `CHANGELOG.md` — Verify there is no `Removed`/`Deprecated` entry near `0.18.0` and inspect the historical `reasons_lib` mention at line 136.
- [general] `reasons-lib-deprecation-search` — Search issues, PRs, docs, and release notes for `reasons_lib`, `deprecat`, and `shim`, since the CHANGELOG has no removal plan.
- [file] `tests/test_llm.py` — See how the preferred `reasons` package is imported and tested at line 10.
- [general] `reasons-package-public-api` — Inspect `reasons/__init__.py` to understand which names the shim’s `from reasons import *` actually re-exports.

## Beliefs

- `reasons-lib-is-backwards-compatibility-shim` — `reasons_lib/__init__.py:1` documents itself as a backwards-compatibility shim directing users to `import reasons`.
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py` performs `from reasons import *` to re-export the new package’s API.
- `changelog-has-no-reasons-lib-removal-entry` — A CHANGELOG search for removal/deprecation/shim terms returned zero matches.
- `changelog-mentions-reasons-lib-only-in-0-1-0` — The only `reasons_lib` mention in `CHANGELOG.md` is line 136 under the `0.1.0` entry.
- `test-llm-imports-reasons-package` — `tests/test_llm.py:10` imports `reasons.llm`, demonstrating use of the preferred package path.
