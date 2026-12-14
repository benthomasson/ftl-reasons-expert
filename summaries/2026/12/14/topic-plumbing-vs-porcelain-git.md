---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Git documentation on which commands and output formats are intended for scripts.

# Git documentation on script-facing commands and output formats

## Verdict: the observations do not contain this

The gathered material is entirely about **`reasons`**, a Doyle-style truth-maintenance system (`CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `reasons/*.py`). None of it documents Git's own guidance on porcelain vs. plumbing commands, `--porcelain` / `-z` output stability, or which `git` output formats are contracts for scripts.

The targeted search confirms the gap rather than filling it:

- `search_docs_for_git_script_terms` for `(?i)porcelain|plumbing|machine-readable|script|output format` returned **7 matches, all incidental**. Every hit is a false positive on the substring `script` inside the word **"description"** — e.g. `CONTRIBUTING.md:30` ("clear *description* of what changed"), `README.md:161` (`| Command | Description |`), `.claude/skills/reasons/SKILL.md:51-66`, and the `description:` front-matter at `SKILL.md:3`. No file mentions porcelain, plumbing, or a script-stability contract.

So if the task is literally "explain Git's documentation on script-intended commands," **the observations are insufficient**. What they *do* contain is one layer down and still useful: a real example of a program that consumes Git in script mode, plus the project's own convention for script-friendly output.

---

## What the observations do show

### 1. The codebase already calls Git in "script mode"

`reasons/check_stale.py` is the only module that shells out to Git, and every invocation uses a machine-readable form rather than human porcelain:

| Line | Invocation | Why it's the script form |
|---|---|---|
| `check_stale.py:406` | `["git", "log", "-1", "--format=%H", "--", filepath.name]` | `--format=%H` emits exactly the commit hash, no decoration — parse-safe. `--` terminates options so a filename can't be read as a revision. |
| `check_stale.py:424` | `["git", "log", "--format=%H", f"{since_sha}..HEAD", ...]` | Same, over a revision range. |
| `check_stale.py:436` | `["git", "diff", "--quiet", "HEAD", "--", filepath.name]` | `--quiet` suppresses output entirely and communicates through the **exit code** (0 = unchanged, 1 = differs) — the canonical scripting idiom. |
| `check_stale.py:514` | `["git", "diff", "-U0", since_sha, "--", filepath.name]` | Zero context lines so hunk headers alone give changed line ranges; nothing to strip. |
| `check_stale.py:546` | `["git", "show", f"{since_sha}:./{filepath.name}"]` | `<rev>:<path>` blob addressing prints file content with no metadata wrapper. |

The module docstring at `check_stale.py:210-215` states the intent explicitly: content "as it stood at pinned_sha (`git show`); where it stands" now. The flag is threaded from the CLI at `reasons/cli.py:1137` (`git_aware=getattr(args, "git", False)`).

**Gap worth noting:** repo discovery at `check_stale.py:180` uses `Path.home() / "git" / repo_name / rel_path` rather than `git rev-parse --show-toplevel`. That's a convention-based lookup, not Git's documented script interface — fragile if the repo isn't under `~/git`.

### 2. The project's own script-output contract is `--format`

This is the closest the repo comes to the concept the question asks about, applied to its own CLI. `reasons/cli.py` declares `--format` choices across roughly a dozen subcommands:

- **`names-only`** (with `full`/`default` as the human default) — `cli.py:3519, 3554, 3614, 3990, 4062, 4359`, and the four-way `compact|markdown|json|minimal` at `cli.py:4002`. Tests pin the exact stdout shape: `tests/test_cli.py:1750` (status), `:1760` (search), `:1770` (list), `:1780` (compact), `:1788` (trace), `:1798` (explain), and `tests/test_embeddings.py:584-615` for `similar`.
- **`json`** — `check-quotes` and `similar` at `cli.py:3885` / `4027`, `export-markdown` at `:3971`, plus `ask` at `:4262`. `tests/test_check_quotes.py:472` and `tests/test_embeddings.py:589` assert on it.

Two more script-oriented behaviours are documented in the README command table:

- `search` leaves OUT nodes out unless `--show-out`, and **writes the result count to stderr** so stdout stays parseable.
- `check-quotes` **exits 1** on a missing quotation, with `--strict` and `--format json` toggles.

---

## What's missing if you want the actual Git documentation

To answer the question as asked, you'd need sources this snapshot doesn't include:

1. `gitcli(7)` — Git's own statement of the option-parsing rules scripts should rely on (`--` separator, `-z` NUL termination, `--no-pager`).
2. `git-status(1)`, the `--porcelain[=v1|v2]` section — the explicit promise that the *porcelain* format is stable for scripts while the default long format is **not**.
3. The plumbing/porcelain taxonomy in `git(1)` / `Documentation/glossary-content.txt`, which frames "commands meant for humans" vs. "commands meant to be composed by scripts."
4. Sibling stable formats: `git log --pretty=format:` vs. `--oneline`, `git diff --raw` / `--numstat` / `-z`, `git for-each-ref --format=`, `git rev-parse --verify --quiet`, `git ls-files -z`, `git cat-file --batch-check`.
5. Git's policy on exit codes (e.g. `diff --quiet`, `rev-parse --verify`), which is the mechanism `check_stale.py:436` relies on.

The project's code is *evidence that these conventions are used*, not *documentation of them*.

## Topics to Explore

- [file] `reasons/check_stale.py` — The only module that shells out to Git; lines 406–546 enumerate exactly which `git` flags this project already treats as stable, which is the practical subset of the Git docs you actually need.
- [file] `reasons/cli.py` — All `--format` declarations sit between lines 3519 and 4359; reading them shows how `names-only` vs `json` vs `markdown` map to script consumers vs human readers.
- [general] `git-plumbing-vs-porcelain` — The upstream distinction the question is really about; contrast `git status --porcelain=v2 -z` and `git for-each-ref --format=` against their default human output.
- [general] `exit-code-contracts` — `git diff --quiet` (`check_stale.py:436`) and `reasons check-quotes` (README) both signal through exit status; worth surveying where else the codebase depends on codes rather than text.
- [general] `stderr-vs-stdout-split` — `search` sending its match count to stderr is a deliberate parseability decision; check whether other subcommands follow the same rule.

## Beliefs

- `check-stale-consumes-git-in-machine-readable-form` — `reasons/check_stale.py` invokes `git log --format=%H`, `git diff --quiet`, `git diff -U0`, and `git show <rev>:<path>` (lines 406, 424, 436, 514, 546) rather than parsing human-oriented Git output.
- `git-diff-quiet-communicates-via-exit-code` — `check_stale.py:436` uses `git diff --quiet HEAD -- <file>` and depends on the exit status, receiving no stdout to parse.
- `names-only-is-the-script-facing-output-format` — `status`, `search`, `list`, `compact`, `trace`, `explain`, `similar`, and `lookup` all accept `--format names-only`, declared at `reasons/cli.py:3519`, `3554`, `3614`, `3990`, `4002`, `4062`, and `4359`.
- `search-writes-match-count-to-stderr` — Per the README command table, `reasons search` omits OUT nodes unless `--show-out` and reports how many matched on stderr, keeping stdout machine-parseable.
- `check-quotes-uses-exit-code-as-its-script-signal` — `reasons check-quotes` exits 1 when a quoted passage is absent from its source file, with `--format json` and `--strict` modifiers.
- `repo-discovery-uses-home-git-convention-not-git-rev-parse` — `reasons/check_stale.py:180` resolves repositories as `Path.home() / "git" / repo_name / rel_path` instead of asking Git for the worktree root.
- `docs-contain-no-porcelain-or-plumbing-guidance` — A regex sweep for `porcelain|plumbing|machine-readable|script|output format` across `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, and `.claude/skills/` produced only matches on the substring `script` inside "description".
