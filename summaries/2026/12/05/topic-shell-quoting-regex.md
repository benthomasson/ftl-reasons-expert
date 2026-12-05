---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Why `^from reasons` must be quoted when passed to `grep`, `rg`, or `git grep`.

# Why `^from reasons` must be quoted for `grep`, `rg`, or `git grep`

## Short answer

The shell tokenizes the command line **before** `grep`/`rg`/`git grep` ever sees it. Unquoted, `^from reasons` is split at the space into two separate argv tokens: `^from` and `reasons`. The tool then interprets `^from` as the regex and `reasons` as a **file operand / pathspec**. Quoting keeps the whole thing as one argument so the regex engine receives the literal pattern `^from reasons`.

A secondary reason: `^` is a shell-level metacharacter in some environments (bash interactive `histexpand`, csh/tcsh history substitution, zsh `EXTENDED_GLOB`), so quoting also stops the shell from reinterpreting the anchor before the regex engine gets it.

## What the pattern means

- `^` — regex anchor: start of line.
- `from reasons` — literal text **including the space**.
- Net effect: match lines like `from reasons import Network` or `from reasons.network import Network`.

This is why the pattern exists: `CLAUDE.md` (Project Structure) documents `reasons/` as *"importable as `import reasons` (also aliased as reasons_lib for backwards compat)"* — so `^from reasons` is the natural way to find Python imports of the package.

## Failure mode 1 — word splitting on the space (universal)

Regardless of shell:

```sh
grep ^from reasons
# argv seen by grep: ["grep", "^from", "reasons"]
```

- `grep`: pattern = `^from`, file = `reasons`
- `rg`: pattern = `^from`, path = `reasons`
- `git grep`: pattern = `^from`, pathspec = `reasons`

All three correctly match lines beginning with `from`, but only inside whatever `reasons` resolves to as a file/path — not the regex you intended.

## Failure mode 2 — silent-wrong in *this* repo

`CLAUDE.md`'s Project Structure shows `reasons/` and `reasons_lib/` as **real top-level directories**. So for `rg` and `git grep`, the unquoted invocation doesn't error — it silently narrows the search to `reasons/`:

```sh
rg '^from reasons'        # correct: whole repo
rg ^from reasons          # wrong: searches only inside reasons/ for /^from/
git grep '^from reasons'  # correct
git grep ^from reasons    # wrong: pathspec limited to reasons/
```

`grep ^from reasons` is at least loud in GNU grep (`grep: reasons: Is a directory`) unless `-r` is passed, in which case it recurses into the wrong tree. The presence of a `reasons/` directory turns a loud failure into a silent scope reduction — the worst outcome for a search command.

## Failure mode 3 — `^` as a shell metacharacter

Independent of the space, `^` is special in some shells:

- **Interactive bash** with `histexpand` (default) participates in quick-substitution history expansion starting with `^` (risk of `event not found`).
- **csh/tcsh** use `^old^new` for history substitution.
- **zsh** with `EXTENDED_GLOB` treats a leading `^` as glob negation.

Quoting (single quotes safest) passes `^` through to the regex engine verbatim.

## The fix, and a related nuance

```sh
grep -n '^from reasons'
rg      '^from reasons'
git grep -n '^from reasons'
```

Prefer **single** quotes — no `$`, backticks, or `!` inside the pattern can be re-interpreted by the shell. Also note: `^from reasons` is a *prefix* match and will also hit `from reasons_lib ...` (the shim named in `CLAUDE.md`). If you want to exclude the shim, add a word boundary: `'^from reasons\b'`.

## What the observations do and don't show

- `search_exact_phrase` for `\^from reasons` returned **0 matches** — no file in the repo literally documents this pattern.
- `search_grep_guidance_markdown` returned 24 hits (e.g. `.claude/skills/reasons/SKILL.md` lines 4, 39, 91, 93, 96, 233, 245; `CLAUDE.md` lines 17, 65; `README.md` lines 15, 113, 144, 149, 173, 174, 194), but **none** discuss quoting regexes for `grep`/`rg`/`git grep`.
- So the repo currently has no written guidance on this topic. The reasoning above comes from shell semantics plus the `reasons/` / `reasons_lib/` layout documented in `CLAUDE.md`'s Project Structure.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The observed grep/rg matches (lines 4, 39, 91, 93, 96, 233, 245) live here; audit whether any command snippets embed regexes unquoted.
- [file] `reasons/cli.py` — CLI entry point per `CLAUDE.md`; check whether `reasons search` performs its own pattern handling and whether the same quoting conventions apply to it.
- [general] `shell-quoting-and-word-splitting` — Deep dive on argv tokenization vs. regex parsing, with emphasis on bash `histexpand` and zsh `EXTENDED_GLOB`.
- [general] `git-grep-vs-rg-vs-grep-semantics` — How each tool separates pattern from pathspec, and how `--` changes option parsing.
- [file] `README.md` — The commands table (~lines 160–190) is the natural place to add a “quote your regex” note.

## Beliefs

- `from-reasons-regex-matches-package-imports` — The regex `^from reasons` targets Python lines that import the `reasons` package, which `CLAUDE.md` documents as importable via `import reasons`.
- `from-reasons-regex-is-a-prefix-match` — Because it has no trailing word boundary, `^from reasons` also matches `from reasons_lib ...` lines that begin with the same prefix.
- `reasons-lib-is-a-backwards-compat-shim` — Per `CLAUDE.md`, `reasons_lib/` re-exports from `reasons/` (documented as *"also aliased as reasons_lib for backwards compat"*).
- `unquoted-reasons-token-is-treated-as-a-path` — Because `reasons/` exists as a top-level directory in the documented project structure, an unquoted trailing `reasons` argument is parsed as a file/pathspec by `grep`, `rg`, and `git grep` rather than as regex text.
- `skill-md-has-no-grep-quoting-guidance` — The 24 grep/rg hits returned by the observation search (e.g. `.claude/skills/reasons/SKILL.md` lines 4, 39, 91, 93, 96, 233, 245) contain no advice about quoting regex patterns for these tools.
