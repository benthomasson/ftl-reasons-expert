---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Using `--follow` to keep `-S`/`-G` searches working after a directory rename

## Codebase finding

The observations are **not sufficient** to explain a codebase implementation of this workflow. The repository search results show:

- `find_follow_flag_mentions` found **0** occurrences of `--follow`.
- `find_git_log_search_flags` found **0** occurrences of `git log ... -S` / `-G`.
- `find_s_and_g_flag_mentions` found **0** occurrences of `-S` or `-G`.
- The `follow` matches are ordinary prose or identifiers, e.g. `reasons/ask.py:352` says `"You have the following tools available:"`, and `reasons/repair.py:92` says `"Choose this when weakening the text would make it follow from"`. None are Git history commands.
- The only directory-rename-pattern hit is `CLAUDE.md:5`, whose observed text describes the Reasons belief-tracking system, not Git rename handling.
- `.claude/skills/reasons/SKILL.md` exists, but its content was not inspected in the observations.

So there is no observed code, script, alias, or documentation in the searched paths that implements `--follow` with `-S`/`-G`.

## Generic explanation of the technique

In Git, `--follow` tells `git log` to continue history for a **single file** across detected renames. That matters when a directory rename moves a file from an old path to a new path, and you still want history searches to include commits before the rename.

For a file that is now at `new/dir/file.py`, a pickaxe search would look like:

```bash
git log --follow -S'needle' -- new/dir/file.py
git log --follow -G'needle-regex' -- new/dir/file.py
```

Without `--follow`, adding `-- new/dir/file.py` makes Git consider only commits where that path exists. After a directory rename, that can exclude the pre-rename history under `old/dir/file.py`. With `--follow`, Git attempts to detect the rename and walk backward through the old path as well.

Important caveat: `--follow` works for **one file path**, not a directory. For a directory rename, you typically enumerate the files under the new directory and run the command per file, or perform a repo-wide `-S`/`-G` search without a path filter if that is acceptable.

## What is missing from the observations

To explain this as a codebase behavior, we would need at least one of:

- A script, Makefile target, shell alias, CI job, or documentation invoking `git log --follow`.
- The contents of `.claude/skills/reasons/SKILL.md`.
- The actual Git history or commit whose directory rename motivated the search.
- A wrapper function around `git log`, `-S`, or `-G`.
- Any repository-specific convention for handling renamed paths.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The only skill doc under `.claude/skills/reasons/`; inspect whether it documents Git history-search conventions.
- [general] `git-log-pickaxe-usage` — Search Makefiles, CI configs, shell scripts, and aliases for `git log`, `-S`, `-G`, and `--follow` outside the observed paths.
- [general] `rename-detection-in-history` — Inspect real commits with rename detection enabled to confirm whether a directory rename occurred and how Git reports it.
- [general] `per-file-follow-loop` — Explore how to enumerate files under a renamed directory and run `git log --follow` per file, since `--follow` accepts only one path.
- [file] `CLAUDE.md` — Check the line 5 context; the observed rename-pattern hit is unrelated to Git but may contain repository conventions.

## Beliefs

- `no-follow-flag-in-observed-code` — The observed repository searches found zero occurrences of `--follow`, so no searched code or docs use that Git flag.
- `no-pickaxe-command-in-observed-code` — The observed searches found zero matches for `git log.*-[SG]` and zero matches for `\b-S\b|\b-G\b`, so no observed command uses `-S` or `-G`.
- `follow-matches-are-unrelated-to-git` — The 24 `follow` hits are prose or identifiers such as `reasons/ask.py:352` and `reasons/repair.py:92`, not Git history invocations.
- `rename-search-hit-does-not-describe-git-rename` — The only directory-rename-pattern hit is `CLAUDE.md:5`, whose observed text describes the Reasons belief-tracking system and does not mention a Git directory rename.
- `skill-file-contents-not-observed` — `.claude/skills/reasons/SKILL.md` exists, but its contents are absent from the observations and cannot support claims about `--follow`.
