---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: The spec defining what `py.typed` means, when `partial` applies, and how stub-only packages (`-stubs`) differ.

# What the Codebase Tells Us About PEP 561 — and What It Doesn't

## The short answer

**The observations do not contain a PEP 561 spec, nor any example of `py.typed`, `partial`, or `-stubs` packages.** Three searches explicitly came back empty:

| Search | Result |
|---|---|
| `py\.typed` | `total_count: 0` |
| `PEP 561\|PEP561` | `total_count: 0` |
| `stubs\|-stubs` | `total_count: 0` |

The `partial` matches in `find_partial_mentions` (23 hits) are **all unrelated to typing**: they refer to a verification status (`reasons/verify.py:25`, `reasons/cli.py:1781`, `reasons/cli.py:2566-2602`), a derive-report batch status (`reasons/cli.py:2736`, `reasons/cli.py:2961`, `reasons/cli.py:3062`), and tests like `tests/test_review.py:566` (`"on_batch callback writes partial report after each batch"`). None of them are PEP 561 partial stub packages.

The `pyproject.toml` (35 lines total, seen in `inspect_pyproject_packaging`) confirms:
- Line 3: build backend `setuptools.build_meta` with `setuptools>=68.0`
- Line 9: `requires-python = ">=3.10"`
- Line 30: `packages = ["reasons", "reasons_lib"]` — no `package_data`, no `*.pyi` inclusion, no `-stubs` distribution referenced
- Lines 12–25: optional dependency groups are all runtime/feature extras (`pg`, `cluster`, `mcp`, `api`, `langfuse`, `openai`, `llm`) — none is a typing/stub extra

So: **this repository neither ships nor consumes `py.typed` markers or stub packages.** To explain what the spec means, I have to rely on canonical PEP 561 rather than the code — but I'll flag that clearly.

---

## The canonical PEP 561 definitions (not demonstrated here)

### 1. What `py.typed` means

`py.typed` is a **marker file** that a distribution places at the root of its importable package. PEP 561 defines its meaning as: *"the package includes inline type annotations and the distributions supporting them are packaged and distributed in a way that a type checker will find those annotations."*

Key rules from the spec:
- **The marker carries the entire semantic.** A package that has full, correct annotations but no `py.typed` file is *not* considered type-informative by a conforming type checker.
- **The marker must be installed** — i.e., it must be included in the wheel/sdist via `package_data` / `include-package-data` / `MANIFEST.in`. If `pyproject.toml` only lists `packages` (as this repo does at line 30, with no `package-data` matching `py.typed`), the file would not ship even if added to the tree.
- **Presence grants `Any`-safety.** When a type checker finds `py.typed`, it will read the inline annotations of every module in that package and *trust them*.
- **Absence is also meaningful.** PEP 561 says a package *without* a `py.typed` marker must be treated by a type checker as fully untyped — annotations are ignored and every symbol is `Any`. This prevents "unannotated typing" from causing type errors downstream.

For `ftl-reasons` specifically: since no `py.typed` exists anywhere in the tree (`total_count: 0`), a type checker installed against this package would treat every import from `reasons` and `reasons_lib` as `Any`, *even if the sources are annotated*, because the marker is the contract that makes the annotations authoritative.

### 2. When `partial` applies

`partial` is a **value written on the first line of the `py.typed` file**, not a Python keyword, not a decorator, not a `pyproject.toml` key. The spec says:

> "A `py.typed` file may contain the string `partial` to indicate that the package is a partial stub package."

The semantics:
- A `py.typed` file whose content begins with `partial` (whitespace-trimmed) tells the type checker: *"the stubs shipped here cover only a portion of the runtime API. For anything not stubbed, treat as `Any` rather than reporting 'missing attribute' errors."*
- It is designed almost exclusively for **stub-only packages** (see below) that want to ship incrementally — e.g., a stubs package that has only typed `logging` but not yet `handlers`.
- It is **not** applicable to inline-typed packages in a meaningful way — an inline package that is 30% typed would just be a package whose untyped modules get `Any` anyway. `partial` is essentially a declaration that the stub set is incomplete by design, so type checkers must not require exhaustive coverage.
- A blank `py.typed` (or one with any other content) means the package claims full coverage of its public API.

**In this repo, none of the 23 `partial` hits are this.** They are all business-domain strings (verification statuses, derive report statuses, batch callbacks). Grepping for `partial` in a typing context (i.e., paired with `py.typed` or `PYI`) would find nothing because `py.typed` doesn't exist here.

### 3. How stub-only packages (`-stubs`) differ

A "stub-only" distribution is a package whose **entire purpose is to ship `.pyi` files** for a runtime library that does not ship them itself. Distinguishing facts:

| Aspect | Inline-typed package | Stub-only `-stubs` package |
|---|---|---|
| Distribution name | `<pkg>` (same as import) | `<pkg>-stubs` (suffix, not importable as that name) |
| Import name | `<pkg>` | `<pkg>` (same as runtime — shadows it for type checkers) |
| Contents | `.py` with annotations + `py.typed` | `.pyi` only + `py.typed` |
| Runtime import | Real code | No real code (not importable at runtime) |
| Install command | `pip install <pkg>` | `pip install <pkg>-stubs` |
| Purpose | Author owns annotations | Third party adds annotations to an unannotated project |
| `partial` allowed? | Technically yes, but meaningless | Yes — this is its primary use case |
| Interaction with runtime | — | If runtime also had `py.typed`, the `-stubs` package must not conflict; conventions say the stub package wins |

The `ftl-reasons` `pyproject.toml` at line 5 (`name = "ftl-reasons"`) and line 30 (`packages = ["reasons", "reasons_lib"]`) describe **inline packages only**. There is no `ftl-reasons-stubs` distribution, no `.pyi` tree, no `setup.py`/`pyproject.toml` section declaring a stub-only wheel. The search `find_stubs_package_mentions` returning 0 is consistent with this — the project has not shipped a `-stubs` companion.

Also relevant: `find_typing_docs_in_markdown` returned 0, so the repo's markdown (README, `SKILL.md` at `.claude/skills/reasons/SKILL.md`) does not document its own typing posture either. The only typing-adjacent signal is `requires-python = ">=3.10"` at line 9, which *enables* modern typing syntax (`X | Y`, `list[int]`, `ParamSpec`) — but `requires-python` does not declare type coverage, only interpreter compatibility.

### 4. What is missing from the observations to fully ground this

To make these concepts *provable* from the code, you would need to see:
1. **The absence of a `py.typed` file in the wheel** — `inspect_pyproject_packaging` only reads `pyproject.toml`, not the built artifact. A `pip wheel . && unzip -l` would confirm.
2. **`package-data` in `[tool.setuptools]`** — currently line 30 is the only setuptools key, so if `py.typed` were added under `reasons/`, it would be silently excluded from wheels.
3. **A `MANIFEST.in`** — not mentioned in the observations.
4. **`mypy`/`pyright` configuration** — no `[tool.mypy]` or `[tool.pyright]` section in the 35-line `pyproject.toml`, so even the maintainers' CI does not type-check with a stable config.
5. **A comparison baseline** — what a `reasons/__init__.pyi` would contain, if one existed.

## Topics to Explore

- [file] `pyproject.toml` — The full 35-line file is shown; lines 30 (`packages`) and 9 (`requires-python`) are the only typing-relevant settings, and neither declares a `py.typed` artifact. Read in full to confirm the absence of `[tool.mypy]`, `[tool.pyright]`, and `package-data`.
- [general] `pep-561-marker-shipping` — Determine whether adding `reasons/py.typed` would actually land in a wheel given the current `[tool.setuptools] packages` list (it would **not**, without `package-data` or `include-package-data = true`).
- [function] `reasons/cli.py:2566` — `confirmed, stale, partial, inconclusive = [], [], [], []` — the canonical example of why `partial` here is a report bucket, not a PEP 561 flag; useful to disambiguate when grepping.
- [file] `.claude/skills/reasons/SKILL.md` — The only markdown in the repo, and `find_typing_docs_in_markdown` found no typing references; check whether the project documents any typing/stub posture at all.
- [diff] `pyproject.toml` — Add a `py.typed` marker + `[tool.setuptools.package-data] reasons = ["py.typed"]` in a branch and diff the resulting wheel listing; this is the fastest way to *show* the PEP 561 contract rather than just describe it.

## Beliefs

- `ftl-reasons-has-no-py-typed-marker` — The repository contains zero occurrences of `py.typed` (`find_py_typed_mentions.total_count == 0`), so type checkers will treat all `reasons.*` and `reasons_lib.*` imports as `Any`.
- `ftl-reasons-has-no-stub-only-distribution` — `find_stubs_package_mentions.total_count == 0` and `pyproject.toml` line 5 declares only `ftl-reasons`; there is no `ftl-reasons-stubs` wheel or `.pyi` tree.
- `partial-hits-are-domain-strings-not-pep561-flags` — All 23 `partial` matches are business logic (verification statuses, batch report statuses, test names), never paired with `.pyi`, `py.typed`, or `PyI` constructs.
- `tool-setuptools-packages-omits-package-data` — `pyproject.toml` line 30 sets `packages = ["reasons", "reasons_lib"]` with no `[tool.setuptools.package-data]` or `include-package-data` key, so any future `py.typed` would be dropped from wheels unless packaging is extended.
- `requires-python-is-not-a-type-coverage-declaration` — `pyproject.toml` line 9 (`requires-python = ">=3.10"`) constrains the interpreter version but, per PEP 561, does not assert anything about inline annotations or stub completeness.
- `repo-does-not-document-its-typing-posture` — `find_typing_docs_in_markdown.total_count == 0` and `find_pep561_mentions.total_count == 0` together mean neither the README nor `SKILL.md` explains whether annotations are shipped or ignored.
