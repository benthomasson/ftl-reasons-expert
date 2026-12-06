---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: PEP 387 ("Backwards Compatibility Policy") and Python's default warning filter behavior for `DeprecationWarning` vs `FutureWarning` — deciding which one to use determines whether external consumers actually see the 0.59.0 notice.

# PEP 387 and `DeprecationWarning` vs `FutureWarning` in `ftl-reasons`

## What the observations actually tell us first

Before explaining the policy, note the gap between the question and the evidence:

- `find_warnings_warn_calls` returned **0 matches** — there is no `warnings.warn(...)` call anywhere in the codebase.
- `find_059_in_python` found only **two comments** that mention `0.59.0`: `reasons/storage.py:157` and `tests/test_api.py:353`.
- `find_059_in_markdown` returned **0 matches** — `CHANGELOG.md` has no `0.59.0` entry (its head is `## [0.18.0] - 2026-04-25`), even though `pyproject.toml` line 6 declares `version = "0.59.0"`.
- The "deprecated" hits in `reasons/api.py:4447` and `reasons/cli.py:3263,4093` are a word list and two argparse `help=` strings — not runtime warnings.

So the codebase currently has **no mechanism to surface a runtime 0.59.0 notice at all**. Choosing `DeprecationWarning` vs `FutureWarning` only becomes relevant once someone adds a `warnings.warn` call — likely in the migration path referenced by `reasons/storage.py:157`. The rest of this explains the rule you'd apply when doing so.

## PEP 387 (Backwards Compatibility Policy) in one paragraph

PEP 387 codifies Python's stance that public behaviour can be removed or changed only after a **deprecation period** spanning at least two minor releases, that the deprecated behaviour must be **documented** (docstring + changelog + docs), and that using it must **emit a warning** so callers know it's going away. The PEP explicitly distinguishes audiences:

- **DeprecationWarning** → aimed at *other Python developers* of the API being deprecated (functions, classes, imports, method signatures). The PEP's mental model is: "this is a hint for people who import me, telling them how to migrate."
- **FutureWarning** → aimed at *end users of an application* or at behaviour changes that alter observable results (semantics, output format, on-disk format). The PEP's mental model is: "the user did nothing wrong syntactically, but the result they're seeing is about to change, and they need to know."

Historically CPython itself uses `DeprecationWarning` for API removal and `FutureWarning` for behavioural/semantic changes (e.g. NumPy's dtype promotion changes ship as `FutureWarning`).

## `DeprecationWarning` vs `FutureWarning`: audience and visibility

The single most important practical difference is **what happens by default**:

| | `DeprecationWarning` | `FutureWarning` |
|---|---|---|
| Intended audience | Developers importing your library | End users of your app / library *with old data* |
| Default filter action | `ignore` (with a `__main__` exception) | `default` (shown once, per call site) |
| Visible to a typical external consumer? | **No**, unless they opt in | **Yes** |
| Exit-code effect | None | None |
| `python -W error` | Turned into an exception | Turned into an exception |
| pytest default | Shown during tests | Shown during tests |

CPython's default filters (Python 3.7+) are essentially:

```text
default::DeprecationWarning:__main__
ignore::DeprecationWarning
ignore::PendingDeprecationWarning
ignore::ImportWarning
ignore::ResourceWarning
```

`FutureWarning` is not in that list, so it falls through to the *global default action* (`default`), which prints the **first occurrence per call site** and keeps the process running normally. That is exactly the behaviour you want for "hey, please rebuild your index" — visible, once, not fatal.

Meanwhile, a `DeprecationWarning` emitted deep inside `reasons/storage.py` is invisible unless the consumer does one of:

- `python -W default`
- `PYTHONWARNINGS=default`
- `warnings.simplefilter("default", DeprecationWarning)` in their entrypoint
- an explicit `filterwarnings` section in `pyproject.toml` / `pytest.ini`

The `__main__` exception means it's visible when the user runs a one-off script, but not when the library is imported from an installed entrypoint (e.g. `reasons` console script declared at `pyproject.toml:24`).

## Applying the rule to this codebase

Given `reasons/storage.py:157`'s comment about *"an index built with another tokenizer (releases up to 0.59.0)"*, the notice concerns **on-disk format / result quality**, not an API rename. Under PEP 387 that is squarely a **`FutureWarning`** case:

```python
# reasons/storage.py, near the migration branch at ~line 157
import warnings

warnings.warn(
    "This index was built by ftl-reasons <= 0.59.0 using a different "
    "tokenizer. It will be read starting in 0.59.0 but rebuilds are "
    "recommended; this compatibility path will be removed in 0.61.0.",
    FutureWarning,
    stacklevel=2,
)
```

Why `FutureWarning` and not `DeprecationWarning`:

1. **The consumer is an end user of the CLI/library**, running `reasons search` against an old DB — see the `reasons` console script in `pyproject.toml:24` and the dataclasses in `reasons/__init__.py`. They aren't reading your import statements.
2. **The behaviour is observable in results** (search quality), which is the exact semantic PEP 387 reserves `FutureWarning` for.
3. **Default visibility** means external consumers actually see it. `DeprecationWarning` from library internals is aggressively suppressed by CPython specifically so that libraries can use it without spamming users — but that also means the notice would be lost.

If instead the notice were about, say, renaming a function in `reasons/api.py` or `reasons_lib`, `DeprecationWarning` would be appropriate — but you'd need to *tell* consumers to enable it (documented in `CHANGELOG.md`, and mentioned in the README). The CLI deprecation hints at `reasons/cli.py:3263` (`--domain-id` alias) and `reasons/cli.py:4093` (`research` → `repair` alias) are already a third mechanism — argparse help text — which works for CLI users but won't surface a `0.59.0` notice at all.

**Bottom line:** choosing `FutureWarning` is what would make an external consumer of `ftl-reasons==0.59.0` actually see the notice. But the current observations show that no notice exists yet — neither as a `warnings.warn`, nor in `CHANGELOG.md`, nor in `reasons/__init__.py`. Adding a `FutureWarning` in `reasons/storage.py` (near line 157) plus a matching `CHANGELOG.md` entry is the two-part change PEP 387 requires.

## Topics to Explore

- [file] `reasons/storage.py` — Around line 157 is where the index-migration branch lives; confirm whether the `<= 0.59.0` tokenizer path is silent and where a `FutureWarning` would belong.
- [general] `pep-0387` — Read the original PEP's "Deprecation" and "Making Incompatible Changes" sections to see the two-release minimum and documentation requirements verbatim.
- [general] `warning-filter-configuration` — Explore `python -W`, `PYTHONWARNINGS`, and `pyproject.toml [tool.pytest.ini_options] filterwarnings` so you can test the notice under default vs. opt-in filters.
- [file] `CHANGELOG.md` — The head is `0.18.0` while `pyproject.toml:6` says `0.59.0`; reconcile the release history and add the missing `0.59.0` "Deprecated" entry.
- [function] `reasons/storage.py` (migration entry point) — Identify the exact symbol that opens an existing index and would be the right `stacklevel=2` caller for the `FutureWarning`.

## Beliefs

- `no-runtime-deprecation-warnings` — The repository contains zero `warnings.warn(...)` calls; `find_warnings_warn_calls` returns `total_count: 0`.
- `version-mismatch-pyproject-vs-changelog` — `pyproject.toml:6` declares `version = "0.59.0"`, but `CHANGELOG.md` head is `## [0.18.0] - 2026-04-25` and contains no `0.59.0` entry.
- `zero-point-59-0-references-are-comments-only` — The only in-code references to `0.59.0` are comments at `reasons/storage.py:157` and `tests/test_api.py:353`.
- `deprecation-warning-emission-requires-opt-in` — Any `DeprecationWarning` emitted from library internals is ignored by CPython's default `ignore::DeprecationWarning` filter, so external consumers would not see a 0.59.0 notice unless they pass `-W default` or set filters.
- `future-warning-is-visible-by-default` — `FutureWarning` falls through the default filters to the `default` action, so a `FutureWarning` emitted from `reasons/storage.py` would be printed once per call site for external consumers.
- `cli-deprecation-notices-are-help-strings` — The word "deprecated" in `reasons/cli.py:3263` (the `--domain-id` alias) and `reasons/cli.py:4093` (the `research` alias) appears only in argparse help text, not in runtime warnings.
