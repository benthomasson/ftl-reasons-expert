---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: `git grep` across all `refs/heads` + `refs/remotes`; `FETCH_HEAD` is stale state, not a branch inventory

## Explanation

The observations do **not** show an existing `git grep` implementation: `find_git_grep_usage` has `total_count: 0`. They also show no references to `FETCH_HEAD`: `find_fetch_head_references` has `total_count: 0`. So the key idea is architectural rather than a code walkthrough:

> To search across branches, enumerate real refs under `refs/heads` and `refs/remotes`. Do not use `FETCH_HEAD` as a branch inventory.

### What the repo shows

- `.git/HEAD:1` contains `ref: refs/heads/main`, so the checked-out local branch is `refs/heads/main`.
- `.git/config:8` contains:
  ```text
  fetch = +refs/heads/*:refs/remotes/origin/*
  ```
  This refspec is what populates remote-tracking refs under `refs/remotes/origin/*`.
- `.git/refs/remotes/origin/HEAD:1` is a symbolic ref:
  ```text
  ref: refs/remotes/origin/main
  ```
- `.git/packed-refs:2-20` lists many `refs/remotes/origin/*` entries. The observation reports `118` total `refs/(heads|remotes)` matches, so packed refs are a significant part of the ref inventory.
- The other `refs/heads` / `refs/remotes` matches are in sample hooks such as `.git/hooks/pre-rebase.sample:22`, `.git/hooks/update.sample:96`, and `.git/hooks/update.sample:110`. Those are sample hook logic, not an actual branch-search implementation.

### Why `FETCH_HEAD` is the wrong source

`FETCH_HEAD` records the result of the most recent fetch/pull operation. It is transient state from one operation, not the full set of local or remote-tracking branches. It can be:

- stale if no recent fetch has happened,
- partial if only one ref or one refspec was fetched,
- incomplete relative to locally created branches,
- outside the `refs/heads` and `refs/remotes` namespaces entirely.

The observation `find_fetch_head_references.total_count: 0` means this codebase does not currently reference `FETCH_HEAD`. That is consistent with the correct design: use real refs for inventory, and use `FETCH_HEAD` only if you specifically need the last fetch result.

### How to `git grep` across branch refs correctly

`refs/heads` and `refs/remotes` are ref namespaces, not tree objects. `git grep` needs actual tree-ish arguments. Enumerate refs with `git for-each-ref`, which reads both loose refs and packed refs such as those in `.git/packed-refs:2-20`:

```sh
git for-each-ref --format='%(refname)' refs/heads refs/remotes |
  xargs -r git grep -n -e '<pattern>'
```

A portable shell-loop form is:

```sh
git for-each-ref --format='%(refname)' refs/heads refs/remotes |
while IFS= read -r ref; do
  git grep -n -e '<pattern>' "$ref" -- || true
done
```

This searches each branch/remote-tracking branch tip. It also avoids the trap of globbing `.git/refs/remotes/origin/*`, which would miss packed refs and is not the same as asking Git for the ref inventory.

### Insufficient observations

The observations do not include any actual `git grep` call, and `.claude/skills/reasons/SKILL.md` is only listed, not shown. So there is no specific function or implementation to cite. What is clear is that any implementation should enumerate `refs/heads` and `refs/remotes` through Git ref APIs, not infer branches from `FETCH_HEAD`.

## Topics to Explore

- [file] `.git/config` — Inspect line 8’s fetch refspec, which maps remote heads into `refs/remotes/origin/*`.
- [file] `.git/packed-refs` — See remote-tracking refs stored outside loose files, explaining why filesystem globs under `.git/refs/remotes` are insufficient.
- [general] `git-for-each-ref-ref-enumeration` — Learn the portable way to enumerate `refs/heads` and `refs/remotes`, including packed refs.
- [general] `fetch-head-lifecycle` — Understand when `.git/FETCH_HEAD` is written and why it is partial, transient state rather than a branch inventory.
- [file] `.claude/skills/reasons/SKILL.md` — Check whether the skill documents branch-search behavior; the observations only list it, not its contents.

## Beliefs

- `no-fetch-head-code-references` — The observed search for `FETCH_HEAD` returned zero matches.
- `fetch-refspec-maps-remote-heads-to-origin-remotes` — `.git/config:8` maps `refs/heads/*` to `refs/remotes/origin/*`.
- `head-points-to-local-main` — `.git/HEAD:1` contains `ref: refs/heads/main`.
- `packed-refs-contains-remote-tracking-branches` — `.git/packed-refs:2-20` contains multiple `refs/remotes/origin/*` entries.
- `no-git-grep-usage-in-observed-code` — The observed search for `git grep` returned zero matches.
