---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Re-run a basename set comparison and add content diffs to distinguish filename parity from implementation parity.

## Re-running the basename set comparison and adding content diffs

### What the current comparison does

The only basename-related code in the repository is at **`tests/test_build_wiki.py:908`**:

```python
if os.path.basename(path) == name:
```

This is a **filename-level** comparison. It answers the question *"do these two files have the same leaf name?"* — nothing more. It says nothing about whether the bytes, text, or structure inside the files match.

A codebase-wide search for `difflib|unified_diff|filecmp|content diff` returns **0 matches**. So the existing test conflates two distinct notions:

| Parity kind | Question answered | Current coverage |
|---|---|---|
| **Filename parity** | Do both sides have a file with basename `X`? | ✅ (line 908) |
| **Implementation parity** | Is the content of `X` identical on both sides? | ❌ (no logic) |

This means a test at line 908 can pass even if the generated file `foo.md` and the expected `foo.md` differ in every line — it only verifies that the *name* survived the build.

### What "re-run" implies

Because the comparison lives inside a test, "re-run the basename set comparison" means:

1. Execute `tests/test_build_wiki.py` (the whole file, or the containing test) to obtain the current set of basenames that match at line 908 — i.e., the intersection of expected and produced wiki filenames.
2. Capture the complementary sets too:
   - basenames only expected (missing output),
   - basenames only produced (unexpected output).
3. For each basename in the intersection, **open both files and diff them**.

Without step 3, the run only tells you about filename parity — exactly the gap the task is calling out. Note that the observations don't give us the enclosing function name, the directories being compared, or the assertion style around line 908, so the exact harness for the re-run is not recoverable from the gathered data; only the comparison site itself is visible.

### Adding content diffs

Since no diff utility exists yet, the change should introduce one (or use the standard library). A minimal, dependency-free approach:

```python
import difflib
from pathlib import Path

def compare_contents(expected: Path, actual: Path) -> list[str]:
    """Return a unified diff between expected and actual file contents."""
    return list(difflib.unified_diff(
        expected.read_text().splitlines(keepends=True),
        actual.read_text().splitlines(keepends=True),
        fromfile=str(expected),
        tofile=str(actual),
    ))
```

Combined with the existing basename match, the classification becomes:

- **same basename + empty diff** → implementation parity ✅
- **same basename + non-empty diff** → filename parity only; differences are visible and can be asserted/printed ❌
- **basename present on only one side** → set membership problem, surfaced before the diff runs.

The diff should be emitted *only* for the basenames found by the line-908 comparison; otherwise you'll produce noise for files that were never supposed to match by name. Adding a `filecmp.cmp(..., shallow=False)` short-circuit before calling `difflib` is worth considering if the set is large enough that reading every file twice is costly.

### Discrepancy worth verifying

The search `reasons_lib` returned **0 matches**, yet:

- **`CLAUDE.md`** documents `reasons_lib/` as "backwards-compat shim — re-exports from reasons/",
- **`pyproject.toml`** lists `packages = ["reasons", "reasons_lib"]`,
- **`reasons_lib/__init__.py`** contains `from reasons import *  # noqa: F401,F403`.

Either the search was scoped to exclude the shim file itself, or the pattern was matched in a way that skipped it. Before trusting the re-run's file set, confirm the glob used for the comparison includes `reasons_lib/` — otherwise filename parity for the shim is invisible to the test.

Similarly, the search for `filename parity|implementation parity|basename set|content diff` returned 0 matches. **There is currently no documented definition of what either kind of parity means** in this repo, so the new diff logic will be the first place the distinction is made explicit — it may be worth a short docstring or README note so the semantics aren't re-derived later.

### Insufficient observations

The following are needed to complete the task but absent from the gathered data:

- The enclosing test/function name for `tests/test_build_wiki.py:908`.
- The set of paths being compared (expected wiki dir vs. generated wiki dir).
- Current test status — whether basename parity is currently passing.
- The exact search scope that produced the 0-match results for `reasons_lib` and the parity terms.

## Topics to Explore

- [file] `tests/test_build_wiki.py` — Locate the function containing line 908 to see what expected/actual directories are being compared and how matches are currently asserted
- [function] `tests/test_build_wiki.py:test_*` — Identify the specific test that owns the basename match so the re-run and diff output can be wired into its assertion flow
- [file] `reasons_lib/__init__.py` — Verify the shim packaging and why `reasons_lib` produced zero search hits despite existing
- [general] `wiki-output-parity` — Understand what the generated wiki is and which artifacts the basename comparison is meant to validate
- [general] `difflib-unified-diff-integration` — Plan where to insert the content-diff step relative to the basename set computation and how diffs should be reported on failure

## Beliefs

- `basename-comparison-exists-in-test-build-wiki` — The only `basename` match in the codebase is `tests/test_build_wiki.py:908`, which compares `os.path.basename(path) == name`
- `no-content-diff-infrastructure` — A search for `difflib|unified_diff|filecmp|content diff` returns 0 matches, so no content-level comparison utility currently exists
- `reasons-lib-is-a-shim` — `reasons_lib/__init__.py` re-exports everything from `reasons` via `from reasons import *`
- `reasons-lib-search-returns-no-usages` — A `reasons_lib` search returns 0 matches despite the shim existing and being listed in `pyproject.toml` packages
- `parity-semantics-are-undocumented` — A search for `filename parity|implementation parity|basename set|content diff` returns 0 documentation matches, so the distinction is not defined anywhere in the repo
