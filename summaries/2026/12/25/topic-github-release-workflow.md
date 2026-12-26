---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Look at repository Releases/tags and GitHub Environments to see if tag-push or `release: published` events trigger an external uploader

# Does a tag-push or `release: published` event trigger the external uploader?

**Short answer: No.** Nothing in this repository's GitHub Actions configuration reacts to tag pushes or `release: published` events, and no workflow touches the external uploader. The uploader *does* exist — `reasons/hf.py` — but everything in the code points to it being a **manually-invoked local tool**, not a CI job.

## Evidence from the workflow side

The `.github/workflows` directory contains exactly one file: `tests.yml` (`list_github_workflows_dir` reports `total_entries: 1`). So whatever CI exists lives entirely in that single file.

All four greps came back empty:

| Grep | Pattern | Matches | What a hit would have meant |
|---|---|---|---|
| `grep_release_published_triggers` | `release\|published` | 0 | An `on: release: types: [published]` trigger |
| `grep_tag_push_triggers` | `tags` | 0 | An `on: push: tags:` trigger or a `refs/tags/` conditional |
| `grep_github_environments` | `environment` | 0 | A job-level `environment:` key |
| `grep_external_upload_refs` | `upload\|huggingface\|HF_\|hf_token` | 0 | An upload step or HF credential plumbing |

Since `tests.yml` is the *only* workflow file, these zero-match results are effectively statements about `tests.yml`: it declares no release trigger, no tag trigger, no GitHub Environment, and no upload/HF references. This also rules out sneakier variants — a step guarded by `if: startsWith(github.ref, 'refs/tags/')` or `github.event.release` would contain the literal strings `tags`/`release` and would have been caught.

**Scope caveat:** these greps cannot have been repo-wide. `reasons/hf.py` contains `HF_TOKEN` (line 17), `HF_BASE` (line 9), "HuggingFace" throughout, and even the word "environment" in `resolve_repo_id`'s docstring (line 34) — yet all greps returned zero. So the searches were scoped to `.github/workflows/` (or otherwise excluded the module). That's fine for the trigger question, but read the results as "no *workflow* references these strings," not "no code does."

## The uploader exists — but it's not CI-wired

`reasons/hf.py` (167 lines total; first 100 shown) opens with `"""Download and publish belief networks on HuggingFace."""` (line 0). The relevant pieces:

- **`_resolve_token` (lines 13–23):** resolves the HF token as **explicit argument → `HF_TOKEN` env var → `~/.cache/huggingface/token`** (line 20). That last fallback is the on-disk cache written by `huggingface-cli login` — an interactive, per-user local convention. A CI job would need `HF_TOKEN` injected as a secret; no workflow does.
- **`resolve_repo_id` (lines 26–45):** the publish *destination* — bare names map to `EEM-Hub/<name>` (`DEFAULT_HF_ORG`, line 10) unless `REASONS_HF_ORG` overrides (line 44); `org/repo` IDs and full HF URLs pass through.
- **`download_network` (lines 56–88):** fetches `{repo}/resolve/main/network.json` via raw `urlopen` (URL built at line 67). Its 401 handler (lines 79–83) raises *"Run 'huggingface-cli login' or pass --token"* — a message written for a human at a terminal, not CI logs.
- **`create_repo` (lines 91–99+):** creates the HF repo over the HTTP API; the JSON payload construction starts at line 99 and is cut off mid-expression.
- **Lines ~100–167 are unobserved.** The docstring promises "publish," and `create_repo` is only half the story — the actual upload/publish function almost certainly lives in that tail.

Also note the implementation: stdlib `urllib` (imports at lines 5–6), not the `huggingface_hub` SDK — dependency-light and consistent with a local CLI utility.

## What the observations can't tell us

1. **We never read `tests.yml` itself.** The greps let us infer it lacks release/tag/environment/upload references, but we haven't confirmed its actual `on:` block (almost certainly `push`/`pull_request` running tests, given the name).
2. **Releases, tags, and Environments are GitHub server-side objects.** They live in repo settings and Git refs, not the code tree — greps can't confirm whether any *exist*. Check `gh release list`, `git tag -l`, and `gh api repos/{owner}/{repo}/environments`. But even if they exist, no workflow in this repo consumes those events, so they can't fire the uploader.
3. **The publish function's signature** (lines ~100–167 of `reasons/hf.py`) — does it upload `network.json`? Does it take a token or file paths?
4. **Who calls `create_repo`/publish** — presumably a CLI entrypoint; finding the caller would confirm the manual invocation path.
5. **Out-of-repo triggers** — a separate repo's workflow, GitHub App, or webhook could react to this repo's releases; that's invisible to these observations, though it would be unusual.

## Bottom line

Releases and tag pushes trigger nothing here. There's exactly one workflow (`tests.yml`), it has no `release`/tag triggers, no GitHub Environments, and no HF plumbing. The HuggingFace publisher in `reasons/hf.py` is reached some other way — almost certainly a manual/local command, judging by its token-resolution order and its terminal-facing error messages.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole workflow; read its `on:` block and job steps to confirm CI is test-only and close the loop on the grep-based inferences.
- [file] `reasons/hf.py` — The unobserved tail (lines ~100–167) almost certainly contains the publish/upload function; confirm its name, signature, and what it uploads.
- [function] `reasons/hf.py:_resolve_token` — The arg → `HF_TOKEN` → `~/.cache/huggingface/token` fallback chain is the strongest evidence that publishing targets local interactive use rather than headless CI.
- [general] `publish-callers` — Find the CLI entrypoint or script that invokes `create_repo` and the publish function, to confirm how the uploader is actually run today.
- [general] `github-server-side-state` — Releases, tags, and Environments live in GitHub settings, not the code tree; verify their existence with `gh release list`, `git tag -l`, and `gh api repos/{owner}/{repo}/environments`.

## Beliefs

- `ci-contains-single-workflow` — The repository's GitHub Actions configuration consists of exactly one workflow file, `.github/workflows/tests.yml`.
- `release-and-tag-events-trigger-no-workflow` — No workflow declares a `release` trigger or a `push: tags:` trigger, so neither publishing a GitHub Release nor pushing a tag can start a CI job in this repo.
- `workflows-do-not-declare-environments` — No workflow uses the `environment:` job key, so GitHub Environments (if any exist in repo settings) are not consumed by this repo's CI.
- `ci-does-not-invoke-hf-uploader` — No workflow references HuggingFace, `HF_TOKEN`, or upload steps, so the publishing logic in `reasons/hf.py` must be invoked outside CI.
- `hf-token-falls-back-arg-then-env-then-cache` — `reasons/hf.py:_resolve_token` resolves the HuggingFace token in strict order: explicit argument, then the `HF_TOKEN` environment variable, then `~/.cache/huggingface/token`.
