---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Determine why Windows should be pinned to a single Python version and whether that is a permanent support constraint.

# Windows Python Pinning in ftl-reasons: What the Evidence Actually Supports

## Short answer

**The observations contain no evidence that Windows is pinned to any Python version — and at the packaging layer such a pin is structurally impossible.** The only Python constraint in the project is `requires-python = ">=3.10"` (pyproject.toml:10), which by packaging-spec semantics applies identically to every platform. The one file that could contain a Windows-specific pin — `.github/workflows/tests.yml` — was listed but **never read**, so the question can't be fully closed. And even if a pin exists there, it is a CI testing choice, not a support constraint, and it is revisable in a single PR.

## What the observations show

| Evidence | Location | Finding |
|---|---|---|
| `requires-python = ">=3.10"` | `pyproject.toml:10` | Single floor, no upper bound, no platform condition |
| `dependencies = []` | `pyproject.toml:11` | Core package has **zero** third-party runtime deps |
| Extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) | `pyproject.toml:14–23` | No `sys_platform`, `win32`, or `platform_system` markers |
| `[Ww]indows` grep | repo-wide | **0 matches** |
| `python-version\|requires-python\|sys_platform\|win32` grep | repo-wide | **0 matches** |
| CI workflow | `.github/workflows/tests.yml` | Exists (the only workflow); **contents unread** |
| CI provenance | CHANGELOG.md, `[0.13.0]` (2026-04-17) | "GitHub Actions CI workflow for running tests on push and PR (#8)" — no OS matrix mentioned |
| Dev setup | `CONTRIBUTING.md:11` | `source .venv/bin/activate` — POSIX-only activation |

Two caveats weaken the "0 matches" claims:

1. **The greps have demonstrably bounded scope.** The second grep searched for the literal string `requires-python` and returned 0 matches, yet `pyproject.toml:10` contains exactly that string. So the greps did not cover `pyproject.toml` — and possibly not `.github/workflows/tests.yml` either (where `python-version:` would be expected if `actions/setup-python` is used). Treat zero-match results as "not found in whatever scope the tool searched," not proof of absence.
2. **README.md was truncated** — 200 of 244 lines were read; the unread tail could contain platform-support notes.

## Why a Windows pin cannot live in package metadata

Per PEP 508/639, `requires-python` cannot carry environment markers — you cannot express "Python ≥3.12 on Windows, ≥3.10 elsewhere" in `pyproject.toml`. Platform-conditional Python bounds can only appear via dependency markers or CI configuration. Neither exists in the metadata: every extra installs identically on all platforms, and the core package (`packages = ["reasons", "reasons_lib"]`, pyproject.toml:30) is pure Python with no wheels to constrain.

## If a pin exists in tests.yml, what would motivate it?

Hypotheses, clearly labeled as unverified:

1. **Bundled SQLite / FTS5 variance (most project-specific).** Search is built on SQLite FTS5 (CHANGELOG.md `[0.2.0]`: "FTS5 full-text search upgrade"; the `search`/`lookup` commands). Python's stdlib `sqlite3` links against a SQLite library bundled with each Python build, and Windows installers ship a specific `sqlite3.dll` per Python release. If one Python build is the known-good FTS5 combination on Windows, a project may pin the Windows CI leg to it — leaving no trace in package metadata.
2. **Wheel availability for optional extras.** `psycopg[binary]` (pyproject.toml:15) and `sentence-transformers`/`scikit-learn` (line 17) publish wheels per platform × Python version; newest Pythons often lack Windows wheels for a window of time.
3. **CI cost.** Windows runners are slow; many projects test a single representative Python on Windows while running the full matrix on Linux. This is a budget decision, not a support statement.

## Is it permanent?

No, on every reading:

- **As packaging support:** there is no Windows constraint to be permanent. `requires-python = ">=3.10"` is the entire support surface, it is platform-agnostic, and pip will install `ftl-reasons` on Windows for any Python ≥3.10. Zero runtime dependencies (pyproject.toml:11) removes any wheel-level blocker.
- **As a CI pin:** a single-version Windows leg is one YAML edit from expansion, and the typical causes self-expire (newer Python builds bundle newer SQLite; wheel coverage fills in).
- **Soft signal:** `CONTRIBUTING.md:11` uses POSIX-only venv activation, suggesting Windows isn't a first-class *development* environment — but that constrains contributor convenience, not user support.

## What's missing to answer definitively

The decisive observation is the **contents of `.github/workflows/tests.yml`** — look for `runs-on: windows-*`, an `os × python-version` matrix, or a hardcoded Python version on a Windows leg. Secondary gaps: `reasons/storage.py` (is FTS5 feature-detected or assumed?), README lines 200–244, and tooling files (`uv.lock`, `.python-version`, `tox.ini`) that could carry an implicit pin.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only CI workflow, listed but never read; this is where any Windows-specific Python pin would live (matrix legs, `runs-on`, `setup-python` version).
- [file] `reasons/storage.py` — SQLite persistence layer; check whether FTS5 is assumed or feature-detected when opening the connection, the main technical lever that could justify a Windows Python pin.
- [general] `grep-scope-verification` — The greps returned 0 matches for `requires-python` despite it appearing in pyproject.toml:10; re-run searches with explicit paths (`.github/**`, `*.toml`, `*.yml`, `*.md`) to establish actual coverage.
- [general] `python-sqlite-bundling-policy` — How python.org installers and uv-managed builds bundle SQLite per Python release and platform; the standard reason CI pins one Python on Windows in SQLite/FTS5-dependent projects.
- [file] `README.md` — Lines 200–244 were never read; platform-support notes and install caveates would plausibly live in the missing tail.

## Beliefs

- `requires-python-is-platform-agnostic` — `pyproject.toml:10` declares `requires-python = ">=3.10"` with no upper bound or platform condition, and packaging specs forbid platform-conditional `requires-python`, so Windows support cannot be narrowed in package metadata.
- `core-package-has-zero-runtime-dependencies` — `pyproject.toml:11` sets `dependencies = []`; the installed core package (`reasons`, `reasons_lib`) is pure Python with no third-party wheels, removing the usual per-platform pin vector.
- `extras-lack-platform-markers` — All optional extras (pg, cluster, mcp, api, vertex, langfuse, openai, llm) install identically on every platform; no `sys_platform`/`win32` markers exist in `pyproject.toml:14–23`.
- `grep-coverage-excludes-packaging-and-ci-files` — The grep for `python-version|requires-python` returned 0 matches although `requires-python` appears in `pyproject.toml:10` and `.github/workflows/tests.yml` exists, so zero-match greps cannot establish absence of a Windows pin.
- `search-stack-depends-on-stdlib-sqlite-fts5` — Search and lookup run on SQLite FTS5 (CHANGELOG.md `[0.2.0]`), whose availability depends on the SQLite version bundled with each Python build — the most plausible technical reason a Windows CI leg would pin a single Python version.
