---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Install options (Go, Docker image `rhysd/actionlint:latest`, Homebrew) and how to interpret its exit codes.

# Install Options and Exit Codes — With an Important Caveat Up Front

## 1. The observations are from a different project than actionlint

The codebase captured in these observations is **Reasons** (`ftl-reasons`) — a Python implementation of Doyle's 1979 Truth Maintenance System (README.md, lines 1–3; CLAUDE.md "What This Is"). It is not actionlint, and it contains no reference to actionlint anywhere. Every probe confirms this:

| Probe | Pattern searched | Matches |
|---|---|---|
| `find_actionlint_mentions` | `actionlint` | **0** |
| `find_docker_image_usage` | `rhysd/actionlint` | **0** |
| `find_install_command_docs` | `go install\|brew install\|docker run\|docker pull` | **0** |
| `find_exit_code_references` | `exit code\|exitcode\|exit_code` | **0** |

This repo's actual install story (README.md §Install, ≈ lines 17–33 of 244) is Python-native: `pip install ftl-reasons`, `uv tool install ftl-reasons`, or `uvx ftl-reasons <command>` to run without installing. None of the three options in your question — Go, the `rhysd/actionlint:latest` Docker image, or Homebrew — appear here, because they belong to **actionlint**, rhysd's standalone Go linter for GitHub Actions workflow files.

**What's missing to answer this from source:** the actionlint repository itself — its README (installation matrix), `docs/usage.md` (exit-status table), `cmd/actionlint/main.go` (exit constants), and its `Dockerfile`. Also missing: the *contents* of `.github/workflows/tests.yml` (we only know it exists), so I can't tell you what actionlint would flag in it.

## 2. The actionlint answer (general knowledge — verify against your pinned version)

### Install options

**Go** — requires a Go toolchain on the host:
```bash
go install github.com/rhysd/actionlint/cmd/actionlint@latest
```
The binary lands in `$(go env GOPATH)/bin` (usually `~/go/bin`). Pin a version tag (`@v1.7.x`) instead of `@latest` for reproducibility. Note: shellcheck and pyflakes are optional external tools that actionlint shells out to — installing via Go does not bring them along.

**Docker** — zero-install, host-isolated; good for CI:
```bash
docker pull rhysd/actionlint:latest
docker run --rm -v "$(pwd)":/repo -w /repo rhysd/actionlint:latest
```
The mount plus `-w` lets the container see your repo so actionlint auto-discovers `.github/workflows/` and prints repo-relative paths. Arguments after the image name pass through to actionlint. `:latest` is mutable — pin a version tag for reproducible pipelines. (Prebuilt release binaries, aqua, and an official GitHub Action wrapper also exist if none of these three fit.)

**Homebrew** — simplest for local macOS/Linux:
```bash
brew install actionlint
```

### Exit codes

| Exit | Meaning | Your action item |
|---|---|---|
| `0` | Tool ran; **no problems found** in any workflow | none |
| `1` | Tool ran and **found problems** in workflow files (bad `${{ }}` expressions, invalid `uses:` refs, shellcheck findings in `run:` blocks, deprecated syntax, …) | fix the **workflow** |
| `2` | **Operational failure** — bad flags, unreadable paths, broken config | fix the **invocation** |

The distinction matters in CI: both `1` and `2` fail a plain `run:` step, but they mean completely different things:

```bash
actionlint; code=$?
case $code in
  0) ;;                                      # clean
  1) echo "workflows have problems"          # fix .github/workflows/*
  2) echo "actionlint itself failed to run"  # fix flags/mounts/paths
esac
```

Two nuances worth knowing:
- `docker run` **propagates the container's exit status**, so the 0/1/2 contract survives the Docker boundary — unless Docker itself fails (125/126/127), which is a separate failure layer (e.g., a bad mount can turn "lint findings" into "operational error").
- Newer releases have refined the statuses (e.g., around findings that were suppressed or ignored), so treat 0/1/2 as the stable core and read `docs/usage.md` for your exact tag. The constants live in `cmd/actionlint/main.go` upstream.

## 3. How any of this applies to *this* repo

- `list_ci_workflow_files` shows exactly one entry: `.github/workflows/tests.yml`. A bare `actionlint` at the repo root would lint that single file.
- **Exit-code collision to watch**: this repo's own CLI documents one exit code — `reasons check-quotes` "exits 1 on a missing one" (README.md §Commands table, ≈ line 185). If you ever chain `reasons check-quotes` and `actionlint` in one CI script, both exit `1` for entirely different reasons. Attribute failures per named step, not per exit code.
- Incidental lesson about the recon itself: `find_exit_code_references` returned 0 matches because it grepped `exit code|exitcode|exit_code`, while the README documents its one exit code with the phrasing *exits 1*. A pattern like `exits? \d` would have caught it — pattern-based searches miss phrasing variants.

---

## Topics to Explore

- [repo] `rhysd/actionlint` — The upstream project your question is actually about; its README (install options), `docs/usage.md` (exit-status table), `cmd/actionlint/main.go` (exit constants), and `Dockerfile` are the authoritative sources for everything flagged as general knowledge above.
- [file] `.github/workflows/tests.yml` — This repo's only workflow file and therefore the sole thing an actionlint scan would cover; its `uses:` refs, expressions, and `run:` scripts determine what an exit-1 would mean here.
- [function] `cmd/actionlint/main.go:main` — Where actionlint parses flags, discovers workflows, and maps outcomes to exit statuses; the ground truth behind the 0/1/2 contract and any newer refinements (lives in the actionlint repo, not this one).
- [general] `shellcheck-pyflakes-integration` — actionlint shells out to shellcheck and pyflakes for `run:` blocks; their presence differs by install method and shifts findings (exit 1) versus a clean run (exit 0).
- [general] `ci-exit-code-attribution` — Keeping failure signals distinct when one CI job mixes this repo's own `check-quotes` (exit 1 = missing quote) with actionlint (exit 1 = workflow findings).

## Beliefs

- `repo-contains-zero-actionlint-references` — Repo-wide searches for `actionlint` and `rhysd/actionlint` return zero matches, so this project neither installs, configures, nor invokes actionlint anywhere.
- `reasons-installs-via-python-packaging` — The project is distributed as the Python package `ftl-reasons` and installed via `pip`, `uv tool install`, or run without installing via `uvx`; it has no Go, Homebrew, or Docker distribution path.
- `tests-yml-is-the-sole-workflow-file` — `.github/workflows/` contains exactly one entry, `tests.yml`, making it the only file an actionlint scan would cover in this repo.
- `check-quotes-exits-1-on-missing-quote` — The repo's only documented exit code belongs to `reasons check-quotes`, which exits 1 when a quotation in belief text is missing from its source file (README.md §Commands).
- `actionlint-exit-1-maps-to-lint-findings` — In actionlint's exit contract, 0 means no problems, 1 means problems found in workflows, 2 means the tool failed to run, and `docker run` propagates these statuses through the container boundary.
