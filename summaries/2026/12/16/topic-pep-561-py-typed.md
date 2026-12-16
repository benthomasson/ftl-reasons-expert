---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Understand how type checkers discover `py.typed` and when `partial` is appropriate.

# How Type-Checkers Discover `py.typed` (and When `partial` is Right)

## 1. Discovery: the PEP 561 protocol

Type checkers (mypy, Pyright, Pyre, pytype) resolve every `import reasons` to one of three sources, in this priority:

1. **A `*-stubs` companion distribution** (e.g. `ftl-reasons-stubs`) — the naming convention *is* the marker; no `py.typed` file is needed.
2. **A typeshed-bundled stub set** for stdlib / well-known third-party packages.
3. **The runtime package itself**, but only if it ships a `py.typed` marker alongside the package's `__init__.py` (e.g. `site-packages/reasons/py.typed`).

If none of these is present, the type checker treats the whole distribution as `Any` — "untyped package" — and, depending on strict-mode flags (`disallow_untyped_calls`, `disallow_untyped_defs`, `disallow_any_unimported`), emits no errors but also provides no safety.

Two important mechanics:

- **The marker must be *installed*, not just committed.** `pip install` only ships data files the build backend is told to include. With `setuptools`, that means `[tool.setuptools.package-data]` (or `include-package-data = true` + a `MANIFEST.in` that lists `py.typed`). The project observed has **neither** — `[tool.setuptools]` at `pyproject.toml:30` only declares `packages = ["reasons", "reasons_lib"]` (line 31). So even if a `py.typed` existed in the source tree, `pip install ftl-reasons` would not deliver it to consumers.
- **Namespace packages** must put the marker at the root of each concrete sub-package, not in the namespace directory.

## 2. The `partial` marker

`py.typed` is either **empty** (fully inline-typed) or contains the single line `partial` (PEP 561 "Partial Stub Packages" / "Inline-typed packages"). Semantics:

| Contents | Meaning |
|---|---|
| empty | The distribution's public surface is fully annotated; the type checker should enforce types across all of it. |
| `partial` | Only *some* modules are annotated; the checker should use those annotations but downgrade unannotated imports to `Any` and warn that a `*-stubs` companion or in-tree annotations are needed. |

`partial` is appropriate when:
- You are migrating an untyped package to typed incrementally.
- Some modules depend on untyped third-party libs you can't stub yet.
- You want to publish "best-effort" types without breaking consumers on strict mode.

`partial` is **not** appropriate when:
- The surface is fully annotated — ship an empty `py.typed` so completeness is enforced.
- There are *no* annotations — shipping `py.typed` without types is worse than shipping none, because it makes strict consumers silently receive `Any`.

## 3. What this codebase actually does

Applying the above to the observed files:

- **No `py.typed` references anywhere.** `search_py_typed_references` returned 0 matches across source, tests, config, and docs. `read_pyproject` shows no `package-data`, no `[tool.setuptools.package-data]`, no `include-package-data`, and no `[tool.mypy]` / `[tool.pyright]` section. So a consumer installing `ftl-reasons` today gets an **untyped** distribution as far as strict type checkers are concerned.
- **The source is nevertheless partially annotated.** `reasons/__init__.py` (lines 1–59) uses PEP 585/604 syntax: `antecedents: list[str]`, `justifications: list[Justification]`, `supporting_justification: int | None`, `dependents: set[str]`, and `metadata: dict`. `pyproject.toml:11` pins `requires-python = ">=3.10"`, which is what makes `X | Y` legal. That is *exactly* the situation where `py.typed` would be valuable: the annotations are real, but nobody downstream can see them. If added today, the honest choice would be `partial` — only `reasons/__init__.py` and a couple of core modules are annotated; the rest of `reasons/` (ask, cli, repair, verify, api, mcp_server, …) is not.
- **The 23 `partial` matches are unrelated to PEP 561.** They are domain terms:
  - `reasons/verify.py:25` — a `PARTIAL` verification verdict.
  - `reasons/cli.py` — `_write_derive_report(..., "partial")` and partial-result batches (lines 1781, 1805, 1825, 1835, 2736, 2961, 3062, 3137).
  - `reasons/repair.py:90` — prose.
  - `tests/test_review.py:566` — `test_partial_report_on_batch`.
  None of these touch packaging or typing.
- **No typing tooling in CI.** The only workflow is `.github/workflows/tests.yml` (listed in `list_github_workflows`); its contents are not shown, so we can't confirm whether mypy/pyright runs. Given the absence of any config for them, it almost certainly doesn't.

## 4. What's missing to answer definitively

- The `find_py_typed_files` probe **failed** (`Directory not found: repo`) — so the *absence* of `py.typed` from the source tree is an inference from the reference search, not a direct directory listing. We should confirm by listing `reasons/py.typed` and `reasons_lib/py.typed` explicitly.
- `.github/workflows/tests.yml` contents — determines whether there's a typing contract at all.
- Presence of `MANIFEST.in` — a `MANIFEST.in` with `include reasons/py.typed` would change the packaging story even without `package-data`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Tells you whether any type checker runs in CI today, which defines the actual consumer contract.
- [general] `add-py-typed-marker` — Concrete change: create `reasons/py.typed`, decide empty vs `partial`, and add `[tool.setuptools.package-data]` so it ships.
- [file] `reasons/__init__.py` — Audit annotation coverage across the rest of `reasons/` to decide whether `partial` or full `py.typed` is honest.
- [file] `tests/test_review.py` — Confirm the `partial` domain concept at line 566 so you never confuse it with the PEP 561 marker when grepping.
- [general] `PEP-561` — The normative spec for inline-typed packages, `partial`, and `*-stubs` distribution rules.

## Beliefs

- `no-py-typed-marker-references` — `search_py_typed_references` returns 0 matches across source, config, and docs.
- `setuptools-declares-only-two-packages` — `pyproject.toml:30-31` declares `packages = ["reasons", "reasons_lib"]` with no `package-data` directive for `py.typed`.
- `partial-references-are-domain-specific` — All 23 `partial` matches refer to reasoning/verification verdicts and partial reports, not to the PEP 561 `partial` marker.
- `reasons-init-uses-modern-typing-syntax` — `reasons/__init__.py` uses `list[str]`, `set[str]`, and `int | None`, requiring Python 3.10+, which `pyproject.toml:11` (`requires-python = ">=3.10"`) satisfies.
- `py-typed-absence-is-inferred-not-confirmed` — The `find_py_typed_files` probe errored with `Directory not found: repo`, so the source-tree absence of `py.typed` is inferred from the reference search, not directly verified.
