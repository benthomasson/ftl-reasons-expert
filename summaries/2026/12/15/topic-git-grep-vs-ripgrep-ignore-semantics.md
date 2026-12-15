---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The distinction between *ignored* (`.gitignore`) and *untracked* (git status), and why `rg` keys off the former while `git grep` keys off the latter.

# Ignored vs. Untracked, and Why `rg` ≠ `git grep`

The two words describe **different axes**, not two points on one axis. Almost every confusion about search-tool behavior in this repo comes from collapsing them into "files git doesn't care about."

## 1. The two independent axes

|  | **Not ignored** | **Ignored** (matches a `.gitignore` rule) |
|---|---|---|
| **Tracked** (in the index) | Normal committed file | Normal committed file — ignore rules are *inert* for tracked paths |
| **Untracked** (not in the index) | The `??` entries in `git status` | Invisible in `git status` (unless `--ignored`) |

- **Untracked** is a statement about the **index**: `git ls-files --others --exclude-standard` lists them, `git status` prints them as `??`.
- **Ignored** is a statement about **pattern matching** against `.gitignore`, `.git/info/exclude`, and `core.excludesFile`. `git check-ignore -v <path>` tells you which rule fired.

The crucial asymmetry: **`.gitignore` only ever applies to paths that are currently untracked.** It is a filter on *future* `git add`, and on *display* in `git status`. Once a file is in the index, ignore rules do nothing — committing `*.db` before adding the `*.db` rule leaves it tracked and updated forever. Conversely `git add -f reasons.db` makes an "ignored" path tracked and permanently visible.

So:
- **untracked ⊅ ignored** — most untracked files (a new `reasons/foo.py`) are *not* ignored, and git will happily remind you about them.
- **ignored ⊅ untracked** — a force-added file is both *ignored* (path matches a rule) and *tracked*.

## 2. `git grep` keys off the index (tracked)

Bare `git grep PATTERN` walks the **tracked** set — the working-tree contents of files recorded in the index — and never consults `.gitignore`. It is, by design, a *content search over version-controlled state*, which is why it also accepts revisions (`git grep PATTERN v1.2`) and `--cached` (search the index instead of the working tree).

Its escape hatches are indexed-oriented too:
- `git grep --untracked PATTERN` — add untracked files to the walk (ignored ones still generally excluded).
- `git grep --no-index PATTERN` — bypass the index entirely and search the working directory as plain files.

Note the consequence: `git grep` sees a **force-added tracked-but-ignored** file, and misses a **brand-new untracked** file that git has never been told about.

## 3. `rg` keys off ignore rules (the filesystem)

ripgrep is not a git client. It is a directory walker that happens to *understand* gitignore syntax: when descending a tree it reads `.gitignore`, `.ignore`, and global excludes, plus skips hidden and binary files. It never asks the index a question. Therefore:

- A brand-new untracked, non-ignored file (`reasons/new_module.py`) **is** found by `rg`, **not** by `git grep`.
- A tracked file whose path matches a rule (e.g. someone `git add -f`'d `reviews/summary.md`, and `reviews` is ignored at `.gitignore` line 11) is **skipped** by `rg`, but **found** by `git grep`.
- `rg` works outside a repo at all; `git grep` cannot.

Overrides: `rg --no-ignore` (ignore rules), `-u` (also hidden), `-uu`, `-uuu` (also binary). Because ripgrep resolves ignore files *per directory as it walks*, a nested `.gitignore` changes the search surface of a subtree only.

**One-line summary:** `git grep` answers *"what did we commit?"*; `rg` answers *"what text is on disk here, excluding stuff the project declared as noise?"*

## 4. How this maps onto this repository

`.gitignore` is 21 lines and is effectively the repo's **statement of what is generated/derived**, which is exactly the set of files an agent shouldn't be grepping or editing:

- Line 5 — `*.db`. That rule is what makes `reasons.db` ignored. `reasons/api.py:31` defines `DEFAULT_DB = "reasons.db"`, and `reasons/cli.py:3396` wires `--db` to default to it, so `reasons.db` is created in the working directory by nearly every command (`CLAUDE.md` line 55: `uv run reasons init # create reasons.db`).
- The intent is documented explicitly at `reasons/export_card.py:145`: `| \`reasons.db\` | SQLite database (gitignored, regenerate with \`reasons import-json network.json\`) |`. A derived binary artifact: never tracked, therefore invisible to `git grep` *and* excluded from `rg`'s walk (and skipped as binary anyway).
- Lines 14–15 (`network.json`, `beliefs.md`), 11 (`reviews`), 10 (`.sdlc-loop/`), 16 (`entries/`), 17 (`logs/`), 19–20 (`proposed-beliefs.md`, `proposed-dedup.md`) are all *text* artifacts that are ignored. This is where the tool divergence becomes practically dangerous: if any of these were ever **force-added** (plausible for a `network.json` snapshot — `reasons/api.py:4186` and `reasons/cli.py:2408` both implement `network.json` diffing against the DB), `rg` would silently skip content that `git grep` reports, and vice versa for freshly generated ones.
- Lines 1–9 (`__pycache__/`, `*.pyc`, `.venv/`, `.pytest_cache/`, `dist/`, `build/`, `uv.lock`) are the conventional noise set — all untracked-and-ignored, hence absent from `git status` and from `rg`.

## 5. What the observations don't tell us

Two gaps to be explicit about:

1. **The repo never codifies a search-tool policy.** `grep_docs_for_search_tools` and `grep_python_for_search_tools` both returned `total_count: 0` — no doc, comment, or shell-out mentions `rg`, `ripgrep`, `git grep`, or `git-grep`. Likewise `grep_docs_for_ignore_semantics` (pattern `untracked|\.gitignore|ignored`) returned 0 matches, so even the `.gitignore` file itself is undocumented outside `reasons/export_card.py:145`. The policy exists only as an emergent property of the ignore file.
2. **We do not have `git ls-files` or `git status --ignored` output.** Without those, we cannot tell whether any ignored path here has been force-added — i.e. whether `rg` and `git grep` *currently* disagree on this exact tree. That is the one measurement that would settle it: `comm -13 <(git ls-files | sort) <(rg --files | sort)` and its inverse.

## Topics to Explore

- [file] `.gitignore` — The 21-line policy surface; lines 10–20 are the non-obvious part (`reviews`, `entries/`, `logs/`, `network.json`, `beliefs.md`), and they determine what both `rg` and any agent's context window will ever see.
- [general] `force-added-files-audit` — Run `git ls-files -i -c --exclude-standard` (tracked files that match an ignore rule) and diff `rg --files` against `git ls-files`; this turns the theoretical `rg`/`git grep` divergence into a concrete file list.
- [function] `reasons/export_card.py` — Contains the only in-repo prose explaining the ignored-artifact story (line 145), making it the closest thing to documentation for the derived-file contract.
- [file] `reasons/mcp_server.py` — Implements DB auto-discovery (line 31, "Walk up from cwd looking for reasons.db"), which deliberately searches for a file that both search tools refuse to touch.
- [general] `derived-artifact-regeneration-chain` — Trace `reasons import-json network.json` ↔ `reasons export` ↔ `check-stale`/`hash-sources` to understand why the source of truth is neither the DB nor `network.json`, both of which are gitignored.

## Beliefs

- `gitignore-declares-db-files-ignored` — Pattern `*.db` on line 5 of `.gitignore` marks `reasons.db` as ignored, which excludes it from `rg`'s default walk while leaving it untouched by `git grep` unless force-added.
- `reasons-db-is-a-derived-artifact` — `reasons/export_card.py:145` documents `reasons.db` as gitignored and regenerable via `reasons import-json network.json`.
- `default-db-path-is-reasons-db` — `reasons/api.py:31` sets `DEFAULT_DB = "reasons.db"`, and `reasons/cli.py:3396` makes `--db` default to that same value across the CLI.
- `search-tool-policy-is-undocumented` — No documentation or Python source mentions `rg`, `ripgrep`, or `git grep`; both repo greps for those tokens return zero matches, so ignore-file behavior is the sole governing contract.
- `gitignore-covers-text-artifacts-not-just-binaries` — Lines 10–20 of `.gitignore` ignore text artifacts (`reviews`, `.sdlc-loop/`, `entries/`, `logs/`, `network.json`, `beliefs.md`, `proposed-beliefs.md`, `proposed-dedup.md`), so `rg` skips readable content that `git grep` would return if those paths were ever force-added.
- `ignore-rules-are-inert-for-tracked-paths` — Because `.gitignore` only filters untracked paths, force-adding any ignored file (e.g. `reviews/` at line 11) makes it visible to `git grep` while `rg` keeps excluding it.
