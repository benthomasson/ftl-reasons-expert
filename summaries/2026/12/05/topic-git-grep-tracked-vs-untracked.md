---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: How `git grep` differs from `rg`/`grep` by skipping untracked files by default.

# How `git grep` Differs from `rg`/`grep` on Untracked Files

## Scope of the Observations

Before getting into the conceptual answer, it's worth being clear about what the gathered observations do and don't show. Searches for `git grep`, `ripgrep|\brg\b`, and `untracked` all returned **zero matches** in this repository:

- `search_git_grep` → `total_count: 0`
- `search_ripgrep` → `total_count: 0`
- `search_untracked` → `total_count: 0`
- `grep_git_grep_code` (pattern `git grep|git ls-files|git status`) → `total_count: 0`

So this codebase contains **no wrapper, helper, or documentation** about these tools. The only file that speaks to file-visibility is `.gitignore` (lines 1–20), which lists ignored paths — `.venv/`, `*.pyc`, `*.egg-info/`, `*.db`, `.pytest_cache/`, `dist/`, `build/`, `uv.lock`, `.sdlc-loop/`, `reviews`, `.code-expert/`, `.coverage`, `network.json`, `beliefs.md`, `entries/`, `logs/`, `*.log`, `proposed-beliefs.md`, `proposed-dedup.md`. That file is the closest thing in this repo to a "which files are searchable" contract.

The explanation below therefore draws on the tools' documented behavior, anchored to whatever the observations tell us.

## The Core Difference

The three search tools form a strict hierarchy of file visibility:

| Tool | Scope | Respects `.gitignore`? | Includes untracked? |
|---|---|---|---|
| `grep -r` | Everything on disk | ❌ No | ✅ Yes |
| `rg` (ripgrep) | Filesystem minus ignored | ✅ Yes (by default) | ✅ Yes (if not ignored) |
| `git grep` | Git **tracked** files only | ✅ Implicitly (ignored ⇒ untracked) | ❌ **No** |

### `grep -r`

Walks the directory tree and reads every regular file. It has no concept of `.gitignore`, the index, or "tracked" state. In this repo it would happily descend into `.venv/`, `dist/`, `build/`, `.pytest_cache/`, and any `*.db` or `logs/` directory named in `.gitignore`.

### `rg` (ripgrep)

The premise in the question — "`rg` skips untracked files by default" — is a common misreading. `rg` does **not** key off "untracked." It keys off **ignored** files (`.gitignore`, `.ignore`, `.rgignore`, and a few other ignore files). Concretely:

- A brand-new file you created with `touch scratch.py` and have not `git add`ed is **untracked but not ignored**, so `rg` **will** search it.
- A file matching `.gitignore` — e.g. `network.json`, `beliefs.md`, `*.log`, `dist/` — is **ignored**, so `rg` **will not** search it unless you pass `-u`/`--no-ignore`.

For this repo that means `.gitignore`'s 20 lines are the practical driver of `rg`'s exclusions, not Git's tracking state.

### `git grep`

`git grep` searches the working tree but only for files **known to Git** — i.e. in the index (tracked, whether staged or previously committed). Consequences:

- Untracked files (including ignored ones like the `.venv/`, `dist/`, `*.db`, `network.json`, `beliefs.md` entries in `.gitignore`) are **excluded by default**.
- You opt in with `git grep --untracked` (or `-u`).
- It also supports searching history/objects directly: `git grep pattern HEAD`, `git grep pattern <tree>`, `git grep --cached` — something `rg`/`grep` cannot do.

So the "skip untracked by default" behavior is specifically a `git grep` property, not an `rg` one. `rg` *incidentally* skips many untracked files only because they are also gitignored — but an unignored scratch file will trip `rg` and not `git grep`.

## Practical Alignment Cheat-Sheet

If you want the three tools to see the same set of files:

- Make `grep` behave like `rg`: `grep -r --exclude-from=.gitignore --exclude-dir=.git .` (approximate — GNU `grep`'s `--exclude-from` uses globs, not full gitignore semantics).
- Make `rg` behave like `git grep`: `rg --tracked` isn't a flag; instead `git ls-files -z | xargs -0 rg <pattern>`, or use `rg --no-ignore -u` for the opposite direction.
- Make `git grep` behave like `rg` (untracked, unignored): `git grep -u <pattern>`.
- Make `rg`/`grep` see gitignored files: `rg -uu` (or `rg --no-ignore --hidden`) / plain `grep -r`.

## Where the Codebase Confirms This

- **`.gitignore` lines 1–20** — the definitive list of what `rg` will skip by default in this repo (`*.pyc`, `*.egg-info/`, `.venv/`, `*.db`, `.pytest_cache/`, `dist/`, `build/`, `uv.lock`, `.sdlc-loop/`, `reviews`, `.code-expert/`, `.coverage`, `network.json`, `beliefs.md`, `entries/`, `logs/`, `*.log`, `proposed-beliefs.md`, `proposed-dedup.md`).
- **`CLAUDE.md`** — the "Design Decisions" section states SQLite is used "for ACID transactions during propagation cascades," which explains why `*.db` is gitignored and, as a consequence, why `rg` will not surface the runtime database during a code search but `git grep` would also miss it (it is untracked).
- **`CLAUDE.md`** lists `network.json` and `beliefs.md` as import/export targets — both are gitignored artifacts, so neither `git grep` nor default `rg` will find them, whereas `grep -r` will.

## Missing Evidence

The observations do **not** contain:

- Any code that invokes `git grep`, `rg`, or `grep` — so there is no call site to point at for how this project uses file visibility.
- A `README.md` (only `CLAUDE.md` and `CONTRIBUTING.md` were read).
- Anything in `CONTRIBUTING.md` about search tooling — it only describes installs, tests, PR flow, and the Code of Conduct.
- Confirmation of which `.gitignore` entries are *actually* untracked (some could be force-added) — you would need `git ls-files` to verify.

## Topics to Explore

- [file] `.gitignore` — The exact set of paths both `rg` and `git grep` will omit by default in this repo; every entry is a potential blind spot in a code search.
- [general] `git-grep-vs-ripgrep-ignore-semantics` — The distinction between *ignored* (`.gitignore`) and *untracked* (git status), and why `rg` keys off the former while `git grep` keys off the latter.
- [general] `rg---no-ignore-and---hidden` — The flags that expand ripgrep's view to include gitignored and dotfile paths, useful when auditing `.venv/`, `.coverage`, or `.code-expert/`.
- [general] `git-grep--untracked-and--cached` — The flags that force `git grep` beyond the index and how `--cached` vs. working-tree search differ for staged changes.
- [file] `CLAUDE.md` — Documents the persistence and import/export artifacts (`*.db`, `network.json`, `beliefs.md`) that are excluded from default searches, which is the practical reason those paths matter here.

## Beliefs

- `gitignore-configures-rg-exclusions` — `.gitignore` lines 1–20 enumerate the patterns (`dist/`, `build/`, `.venv/`, `*.db`, `network.json`) that ripgrep skips by default and plain `grep -r` does not.
- `git-grep-skips-untracked-files` — `git grep` searches only index-tracked files unless `--untracked` is passed, so the `.gitignore`-listed artifacts (`network.json`, `beliefs.md`, `*.log`) are invisible to it by construction.
- `rg-does-not-skip-untracked-files` — `rg` includes untracked-but-not-ignored files, so its "untracked skipping" behavior is a side effect of `.gitignore`, not of Git tracking state.
- `reasons-uses-sqlite-storage` — `CLAUDE.md` states SQLite is used (not markdown) for ACID transactions during propagation cascades; `*.db` is therefore ignored and hidden from both `rg` and `git grep`.
- `reasons-has-no-grep-integration` — Search results for `git grep`, `ripgrep|\brg\b`, `untracked`, and `git ls-files|git status` all return `total_count: 0`, confirming the codebase contains no custom wrapper around these search tools.
- `reasons-has-backwards-compat-aliasing` — `CLAUDE.md` documents that the `reasons` package is also exported as `reasons_lib`, per the "Project Structure" section.
