---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: `.gitignore` line 4 ignores `*.db`, yet `reasons.db` sits at the repo root; `git status` will show whether this is tracked, ignored, or newly added.

## The short version

There's no contradiction here — it only looks like one if you assume `.gitignore` governs tracked files. It doesn't. Ignore rules apply **only to untracked paths**. Once a file is in the index, `.gitignore` is irrelevant to it. So `reasons.db` at the root can peacefully coexist with the `*.db` rule in one of three states, and the interesting question is which one you're in.

## The rule

`.gitignore` line 4 (0-indexed, matching the observation tooling's numbering — physically the 5th line, right after `.venv/`) is `*.db`. The pattern has no directory component, so it matches in every directory, including the repo root. Nothing in the remaining 20 lines negates it (no `!reasons.db`). One gotcha: git itself counts lines from 1, so `git check-ignore -v reasons.db` will report it as `.gitignore:5:*.db` — same rule, different convention.

## The file

`reasons.db` is not source — it's runtime state. CLAUDE.md's Commands section (~line 54, 0-indexed) documents `uv run reasons init  # create reasons.db`; the Project Structure maps persistence to `reasons/storage.py` ("SQLite persistence", ~line 27); and the Design Decisions section explains why: "SQLite (not markdown) for ACID transactions during propagation cascades". Anyone who runs the CLI inside the checkout gets a `reasons.db` at the root. It's exactly the artifact class the rest of `.gitignore` targets — `beliefs.md`, `network.json`, `logs/`, `*.log`, `entries/`, `proposed-beliefs.md`, `proposed-dedup.md` are all runtime data. The repo convention is unambiguous: data files never enter version control.

## The three states and what `git status` actually shows

| State of `reasons.db` | Plain `git status` shows | Definitive check |
|---|---|---|
| Untracked + ignored (expected) | **Nothing** | `git status --ignored`; `git check-ignore -v reasons.db` → `.gitignore:5:*.db` |
| Tracked (committed before the rule, or `git add -f`) | Listed under "Changes not staged" whenever it differs from HEAD; silent when unmodified | `git ls-files -- reasons.db` prints the path |
| Staged ("newly added") | "Changes to be committed: reasons.db" | `git diff --cached -- reasons.db` |
| Untracked + *not* ignored | "Untracked files: reasons.db" | Shouldn't occur — if you see this, another ignore source (`.git/info/exclude`, global `core.excludesFile`) is re-including it |

Two subtleties:

1. **Plain `git status` has a blind spot.** Ignored files are hidden by default, and a tracked-but-unmodified file also produces no output. A silent `git status` cannot distinguish row 1 from row 2-with-no-changes. One command settles it: `git ls-files -- reasons.db` — prints the path iff tracked.
2. **Git prevents accidental "newly added."** `git add reasons.db` on an ignored, untracked file refuses with "The following paths are ignored by one of your .gitignore files... Use -f if you really want to add them." So the staged state only arises from deliberate `git add -f`, or from the file having been committed before the rule existed.

## What the observations establish — and what they don't

**Established:** the rule matches; the file is normal CLI output; the test suite is very unlikely to be its author (below).

**Not established — the observations are insufficient on the actual question:**

- **No `git status`, `git ls-files`, or `git log -- reasons.db` output was collected.** The current state — tracked, ignored, or staged — is undetermined by the evidence. The framing "git status will show whether this is tracked, ignored, or newly added" is only two-thirds true: it shows tracked-with-changes and staged files clearly, but silence is ambiguous.
- **The grep for `reasons\.db` across Python returned 0 matches**, which is surprising given CLAUDE.md documents `init` creating it. The default filename must be assembled from parts (constant + `.db`), come from config, or the search scope missed it. We cannot point to the line of code that names the file or confirm whether the path is CWD-relative (which would explain why it lands at the root). Look in `reasons/cli.py` / `reasons/storage.py`.
- Docs contain zero `git add` instructions and zero `.db` mentions — no documented intent to version the database, supporting "ignored" as the intended state.

## Why it's (probably) not test pollution

`tests/conftest.py` actively defends the checkout. The comment at lines 12–14: "A test must write into its temporary directory, never into the checkout." `pytest_sessionstart` (lines 25–26) snapshots the root via `_root_entries()` (lines 20–22), and `pytest_sessionfinish` (line 29) diffs against that snapshot, failing the session with `ExitCode.TESTS_FAILED` (line 40) if anything new appeared. The allow-list `_TOOL_ARTEFACTS` (lines 16–17) covers `.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, `.coverage`, `coverage.xml`, `htmlcov` — **`reasons.db` is not on it**. So if your test run is green, the file pre-dated the session: a human ran `uv run reasons init` at the root.

## If it turns out to be tracked

`git rm --cached reasons.db && git commit` — after that, the `*.db` rule takes over and the file stays local-only. Given the CHANGELOG shows active development since 0.7.0 (2026-03-28), it's plausible the rule postdates an early commit; `git log --follow -- reasons.db` and `git log -p -- .gitignore` will show which came first.

**Bottom line:** the expected state is *untracked and ignored* — invisible in plain `git status`. The one scenario worth ruling out is "committed before the rule," which `git ls-files -- reasons.db` answers in one line.

## Topics to Explore

- [file] `reasons/cli.py` — The CLI entry point (CLAUDE.md ~line 28). Find the `init` subcommand's default database path — the grep for `reasons\.db` in Python returned zero matches, so the filename is assembled from parts somewhere; whether the default is CWD-relative explains why the file appears at the repo root.
- [file] `reasons/storage.py` — The SQLite persistence layer. Confirm how the DB file is opened/created, and how ACID transactions protect propagation cascades (the design decision that made the repo choose SQLite over markdown).
- [function] `tests/conftest.py:pytest_sessionfinish` — The session-exit guard that fails the run (`ExitCode.TESTS_FAILED`, line 40) when new files appear in the repo root; understand the baseline snapshot from `pytest_sessionstart` and why a pre-existing `reasons.db` slips through.
- [general] `gitignore-vs-index-semantics` — How ignore rules interact with the index: ignored-untracked and tracked-unmodified both produce silence in plain `git status`. Build fluency with `git ls-files`, `git check-ignore -v`, `git status --ignored`, and `git rm --cached`.
- [file] `.gitignore` — The full 21-line list encodes the "no runtime data in version control" convention. Check its history (`git log -p -- .gitignore`) to see whether `*.db` predates or postdates any commit of `reasons.db`.

## Beliefs

- `gitignore-affects-untracked-only` — The `*.db` pattern (`.gitignore` line 4, 0-indexed) hides `reasons.db` from untracked listings and blocks plain `git add`, but has no effect on the file once it is in the git index.
- `reasons-init-produces-reasons-db` — `uv run reasons init` creates `reasons.db`, the SQLite store backing belief persistence, per CLAUDE.md's Commands section and the `reasons/storage.py` module.
- `conftest-fails-session-on-new-root-entries` — `tests/conftest.py:pytest_sessionfinish` sets `ExitCode.TESTS_FAILED` when the repo root gains entries absent at session start, with only the `_TOOL_ARTEFACTS` allow-list (lines 16–17) exempted — `reasons.db` is not exempt.
- `plain-git-status-cannot-distinguish-ignored-from-clean-tracked` — Silence about `reasons.db` in plain `git status` is ambiguous between "untracked and ignored" and "tracked and unmodified"; `git ls-files -- reasons.db` or `git status --ignored` resolves it.
- `gitignore-excludes-runtime-data-artifacts` — The `.gitignore` excludes every runtime-data file (`*.db`, `beliefs.md`, `network.json`, `logs/`, `*.log`, `entries/`, `proposed-beliefs.md`, `proposed-dedup.md`), so committing `reasons.db` would violate the repo's stated convention.
