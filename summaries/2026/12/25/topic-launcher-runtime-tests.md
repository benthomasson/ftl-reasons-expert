---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Search tests or fixtures asserting how the launcher finds `-script.py` and reads the appended shebang.

## Short Answer

**These tests don't exist in this codebase — the observations come back empty on every front.** No file mentions a shebang, a `-script.py` file, or a launcher, and the shared fixture file (`tests/conftest.py`) contains nothing related to script generation or launchers. The only tangentially related artifact is the `[project.scripts]` table at `pyproject.toml:26`, which is packaging metadata, not a test.

## Walking Through the Evidence

**1. All three targeted searches returned zero matches:**

| Pattern | Matches |
|---|---|
| `shebang` | 0 |
| `-script` | 0 |
| `launcher` | 0 |

No source file, test module, or fixture anywhere in the repo references the shebang, the `-script.py` naming convention, or a launcher — at least not by those terms.

**2. `tests/conftest.py` confirms the absence.** The full 71-line shared fixture file was read, and it's concerned with exactly three things, none of them packaging:

- **Marker registration** — `pytest_configure` (lines 9–10) registers a single custom marker: `pg: requires PostgreSQL (set DATABASE_URL)`.
- **Repository hygiene** — `pytest_sessionstart` (lines 26–27) snapshots the repo root entries; `pytest_sessionfinish` (lines 30–41) re-lists the root via `_root_entries()` and forces `session.exitstatus = pytest.ExitCode.TESTS_FAILED` if any new file or directory appeared, excluding the `_TOOL_ARTEFACTS` allow-list (`.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, coverage outputs).
- **A PostgreSQL fixture** — `pg_available` / `skip_no_pg` (lines 44–45) gate on `DATABASE_URL`, and `pg_api` (lines 48–70) yields a `reasons.pg.PgApi` bound to a fresh `uuid4` `domain_id`, deleting rows from the five `rms_*` tables on teardown.

There is no fixture that builds a fake install tree, writes a `<name>-script.py`, invokes an executable, or parses a `#!` line.

**3. The single "scripts" hit is a cause, not a test.** `pyproject.toml:26` declares `[project.scripts]`. When this package is installed, the packaging toolchain (pip's vendored distlib `ScriptMaker`) generates a launcher per entry point — on Windows, `<name>.exe` alongside `<name>-script.py`, where the executable locates its `-script.py` sibling and reads the shebang to select the interpreter. That mechanism — the one the question asks about — is implemented and tested in **distlib/pip**, not in application repos like this one. This repo declares entry points; it doesn't own the launcher code that consumes them, so the absence of tests here is expected rather than an oversight.

## Caveats and What's Missing

The observations are **insufficient to fully close the question**, for these reasons:

- The patterns are literal and case-sensitive. An actual shebang line is `#!...` — it contains neither the word "shebang" nor "-script", so a working shebang could exist and produce zero matches. A launcher named `shim.py`, `cli.py`, or `entry_point.py` would also slip through all three patterns.
- We only have the full contents of `conftest.py` — no inventory of other test files, so we can't see where such a test *would* live.
- No searches covered adjacent vocabulary: `#!`, `entry_point`/`entry-points`, `console_scripts`, `Scripts`/`bin/` directories, `sys.executable`, `distlib`, `ScriptMaker`.

If such tests were expected, what's missing is: any test module exercising script generation (e.g., installing into a temp venv and inspecting `Scripts/`), any fixture creating a script tree with a `-script.py` and launcher, or any in-repo code implementing shebang reading for such tests to target.

One practical note for anyone who writes these tests later: the conftest's hygiene guard (lines 13–18, 30–41) is directly relevant. Its opening comment — *"A test must write into its temporary directory, never into the checkout."* — means any launcher test must confine generated artifacts to `tmp_path`-style directories, or the whole session fails with "tests left new entries in the repository root".

## Topics to Explore

- [file] `pyproject.toml` — Read the full `[project.scripts]` table at line 26 to see which console commands this package declares; those entry points are what would generate `-script.py` files at install time.
- [repo] `distlib` — The upstream project whose `ScriptMaker` and launcher binaries implement the `<name>-script.py` convention and shebang reading; its own test suite is where assertions about this behavior actually live.
- [function] `tests/conftest.py:pytest_sessionfinish` — Understand the repo-root pollution guard before writing any test that generates launcher artifacts; the entire session fails if artifacts land in the checkout.
- [general] `search-pattern-gaps` — Re-run the searches with `#!`, case-insensitive "shebang"/"launcher", and terms like `entry_point`, `console_scripts`, `shim`, and `wrapper` to rule out differently-named implementations.
- [general] `windows-launcher-install-layout` — How a Windows venv's `Scripts/` directory pairs `<name>.exe` with `<name>-script.py` and how the executable parses the appended shebang to choose the interpreter.

## Beliefs

- `codebase-has-no-shebang-or-launcher-references` — Case-sensitive searches for "shebang", "-script", and "launcher" each return zero matches across the codebase.
- `conftest-contains-only-pg-and-hygiene-concerns` — The 71-line `tests/conftest.py` consists solely of the `pg` marker registration, the repo-root hygiene hooks, and the `pg_api` fixture; it defines nothing for scripts, launchers, or shebangs.
- `sessionfinish-prevents-checkout-pollution` — `pytest_sessionfinish` in `tests/conftest.py` forces `ExitCode.TESTS_FAILED` when tests leave new entries in the repository root outside the `_TOOL_ARTEFACTS` allow-list.
- `project-scripts-table-is-sole-console-script-reference` — `pyproject.toml:26` (`[project.scripts]`) is the only match for "scripts" in the repo and is the sole link between this project and console-script generation.
- `pg-api-requires-database-url` — The `pg_api` fixture skips when `DATABASE_URL` is unset and, on teardown, deletes rows matching its unique `domain_id` from `rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, and `rms_nodes`.
