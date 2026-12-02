---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Decide whether to add `python: ['3.10','3.11','3.12']` and `os: [ubuntu-latest, windows-latest]` axes, and model the resulting runner-minute multiplier

## Recommendation

**Add the Python axis; treat the OS axis as a separate, later decision.**

- **`python: ['3.10','3.11','3.12']` — yes.** `pyproject.toml:11` declares `requires-python = ">=3.10"`, so supporting 3.10–3.12 is already a promise the project makes. The matrix is the cheapest way to enforce it.
- **`os: [ubuntu-latest, windows-latest]` — not yet, or only on a single Python version.** There's no sign of Windows-specific behavior in the codebase, and the only OS-sensitive test path (`tests/conftest.py`) is gated on `DATABASE_URL` and skips otherwise, so a Windows runner would exercise roughly the same pure-Python code a Linux runner already covers. Full `3 × 2` is therefore speculative spend.

## Evidence from the observations

### Python support is contractual

- `pyproject.toml:11` — `requires-python = ">=3.10"`. Three-minor-version matrix (3.10/3.11/3.12) directly tests the declared floor and the two most common interps. Low risk, high signal.

### Windows coverage is speculative

- `grep_windows_os_deps` searched `sys.platform|os.name|win32|WindowsPath|platform.system` and returned 3 "matches" at `reasons/storage.py:462`, `reasons/api.py:2332`, `reasons/api.py:2600`. Reading the matched text (`network.repos[name] = path`, `net.repos[name] = path`), **these are false positives**: the pattern `os.name` is a regex where `.` matches any char, so `os[name]` (from `repos[name]`) matched. There is **no genuine platform-branching code** surfaced.
- Consequence: the codebase likely runs on Windows, but we have no evidence it is claimed to. Adding a Windows axis tests a support surface the project hasn't asserted.

### Test suite is partially Postgres-gated

- `tests/conftest.py:12-13` — `pg_available = bool(os.environ.get("DATABASE_URL"))` and `skip_no_pg = pytest.mark.skipif(...)`. On a Windows runner without a Postgres service, the `pg` tests skip, so Windows would mostly re-verify the same non-pg logic Ubuntu already covers.
- `CLAUDE.md` "Running Tests" — `uv run --extra test pytest tests/ -v`, "211 tests". SQLite-backed tests (`reasons/storage.py`) are stdlib-only and portable, so no OS-specific risk is obvious.

### Gap in the observations

- `grep_matrix` returned `total_count: 0` for `matrix|python-version|runs-on|os:` inside `.github/workflows`. That's **implausible for a real GitHub Actions workflow** — every job requires `runs-on`. Either the workflow file wasn't indexed, the grep tool missed it, or `.github/workflows/tests.yml` is empty/malformed. The file exists per `list_workflows`, so treat the zero-match result as a **tooling artifact**, not evidence. To model the baseline we must read `.github/workflows/tests.yml` directly.

## Runner-minute model

Let `D` = wall-clock minutes of one test job (assume roughly equal across OS/Python; Python minor versions differ by <10% and can be ignored for estimation). GitHub Actions bills Windows at **2× the Linux per-minute rate**; Linux is the 1× baseline.

| Configuration | Jobs | Billed units per run | Multiplier vs 1 Linux job |
|---|---|---|---|
| Current (assumed: 1 Linux job) | 1 | `1·D` | 1× |
| Python axis only (`3.10/3.11/3.12`, Ubuntu) | 3 | `3·D` | **3×** |
| Python axis + Windows on one Python (e.g. 3.12) | 4 | `3·D + 2·D` | **5×** |
| Full matrix (`3 × 2`) | 6 | `3·D + 3·2·D = 9·D` | **9×** |

Notes on the model:

- **Wall-clock** stays near `D` for parallel jobs, but **total compute and billed minutes** scale as above. With `fail-fast: true` (default) a failure cancels siblings and caps waste; setting `fail-fast: false` makes worst-case cost approach the full multiplier on every red run.
- **Public repo**: minutes are free, and the multiplier only affects concurrency pressure. **Private repo**: billed minutes consume the plan quota; a 9× jump from a fast suite is tolerable if `D` is small, but a 9× jump on a slow suite is a real budget item.
- **Windows adds 1.5–2× per-job setup cost in practice** (uv/venv install, `psycopg[binary]` wheel availability, shell differences), so the `2×` billing rate understates real-world Windows per-job time.

**Bottom line:** if the project wants to honor its `requires-python` floor, ship the Python axis (3× multiplier, high signal). Only add Windows after either (a) a downstream user reports a Windows issue, (b) the project adds Windows to its support claim, or (c) it runs as a nightly/release-only job on a single Python version (≈5× instead of 9× on push, and none on PRs).

## Missing information (needed to finalize the model)

- The actual contents of `.github/workflows/tests.yml` — the `grep_matrix` zero result is unreliable. We need the current `runs-on`, existing steps, and whether a Postgres service is defined.
- Current job duration `D` (or a rough CI profile).
- Repo visibility (public = free minutes, private = quota).
- Whether Windows is an advertised support target in README/`pyproject` classifiers (only `requires-python` was found at `pyproject.toml:11`, no OS classifiers).

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read directly to confirm current `runs-on`, steps, and whether the earlier grep result was a scanning miss; this is the missing baseline for the multiplier.
- [general] `ci-billing-multipliers` — GitHub's documented per-OS minute rates (Linux 1×, Windows 2×, macOS 10×) and free-tier behavior for public vs private repos.
- [function] `tests/conftest.py:pytest_configure` — How the `pg` marker and `DATABASE_URL` gate works, since it determines what a Windows runner would actually execute.
- [file] `reasons/storage.py` — Verify SQLite paths and file handling are cross-platform (the 462 line was a false positive, but the surrounding code is what Windows CI would exercise).
- [general] `matrix-optimization-strategies` — Patterns like `include`/`exclude` to pin Windows to a single Python version and `fail-fast: false` trade-offs.

## Beliefs

- `python-version-matrix-tests-requires-python-floor` — `pyproject.toml:11` sets `requires-python = ">=3.10"`, so a 3.10/3.11/3.12 matrix directly enforces the declared support contract.
- `windows-matrix-axis-lacks-code-evidence` — The 3 `grep_windows_os_deps` hits at `reasons/storage.py:462`, `reasons/api.py:2332`, `reasons/api.py:2600` are regex false positives (`os.name` matching `os[name]` inside `repos[name]`), not real platform branches.
- `pg-tests-skip-without-database-url` — `tests/conftest.py:12` gates pg tests on `DATABASE_URL`, so Windows/Ubuntu runners without that env var execute identical non-pg coverage.
- `full-matrix-bills-nine-linux-minute-equivalents` — A `3 python × 2 os` matrix costs `3·D·1 + 3·D·2 = 9·D` billed Linux-minute-equivalents per run versus `1·D` for a single Linux job.
- `grep-matrix-zero-result-is-unreliable` — `grep_matrix` reported `total_count: 0` for `runs-on`, which is impossible for a valid workflow, so `.github/workflows/tests.yml` must be read directly to establish the baseline.
