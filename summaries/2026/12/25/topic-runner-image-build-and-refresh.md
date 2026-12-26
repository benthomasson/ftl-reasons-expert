---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: If a prebuilt image is used, locate its build definition, registry, and rebuild triggers so dependency updates are not silently missed.

# Prebuilt Images: Where They Live, Where They're Built, and What Refreshes Them

## Short answer

There is exactly **one** prebuilt image in this repository's CI, and it is not an image this repo builds. `.github/workflows/tests.yml:32` declares `image: postgres:16` — almost certainly a GitHub Actions *service container* spun up so the test suite can exercise the Postgres client extras in `pyproject.toml` (`pg = ["psycopg[binary]>=3.1"]` and the combined `test-pg` extra, under `[project.optional-dependencies]`). Everything else the question asks about — build definition, registry, rebuild triggers — resolves to "not in this repo," and that is exactly where the silent-update risk sits.

## Locating each piece of the triad

| Question | Finding | Evidence |
|---|---|---|
| Which prebuilt image? | `postgres:16` | `.github/workflows/tests.yml:32` (the only `image:` match in the repo) |
| Build definition | **None in this repo** — third-party official image | Zero `^FROM` matches; zero mentions of "prebuilt"/"base image"; zero docker references in Python code |
| Registry | Docker Hub (implicit) — `docker.io/library/postgres:16` | Reference has no registry prefix; zero matches for `ghcr.io`/`docker.io`/`registry.` anywhere in workflows |
| Rebuild triggers | **None** | Zero matches for `cron`, `schedule:`, `workflow_dispatch`, or `rebuild` |

**Build definition:** The absence of any `FROM` instruction, combined with `pyproject.toml` describing a pure-Python setuptools package (`ftl-reasons` 0.59.0, `dependencies = []`, packages `reasons` and `reasons_lib`), means this project never containerizes itself. The image's Dockerfile lives upstream in the `docker-library/postgres` official-images repo — its build definition is simply *not your code*, which is why no search of this repo will find it.

**Registry:** Because line 32 reads `postgres:16` with no prefix and no workflow anywhere references a registry URL, the reference resolves to Docker Hub's implicit default. A colleague reading the workflow has to *know* that convention — the provenance is invisible in the file itself.

**Rebuild triggers:** There are none. The sole workflow has no schedule, no cron, no manual dispatch. Upstream, however, the `16` tag is continuously re-pushed with new PostgreSQL 16.x patch releases.

## How updates actually flow — and how they're missed

The refresh mechanism is purely implicit: `postgres:16` is a **floating major-version tag with no digest pin**, pulled fresh on every CI run. This produces two distinct failure modes:

1. **Within-major updates are silently *applied*.** A patch push upstream can change CI behavior between two runs on identical code, with no commit, no changelog entry, and no way to bisect the failure to "the image changed under us." That's the inverse of "silently missed" — it's silently *received*.
2. **Major updates are silently *missed*.** Nothing in this repo will ever flag that newer PostgreSQL majors have shipped. The `test-pg` extra will keep validating `psycopg[binary]>=3.1` against PG 16 indefinitely — until a human remembers to edit line 32 by hand. The Python-side lower bound (`>=3.1`) drifts out of sync with what the server side is actually tested against.

## What the observations don't establish

- **The full content of `tests.yml`.** We only have line 32. The `on:` block (presumably push/PR only, given the trigger grep), whether the image sits under `services:`, port/env configuration, and which extras the install step requests are all unobserved.
- **Whether update-automation config exists.** `.github/dependabot.yml` or `renovate.json` live *outside* `.github/workflows`, so the directory listing (which covered only that subdirectory) neither confirms nor rules them out. Dependabot's `docker` ecosystem can watch `image:` lines in workflows — if it's absent, nothing at all tracks this reference.
- **Whether the image is actually exercised.** No Python code references docker, and we don't know which tests open a psycopg connection or whether they're skipped when the service is absent.
- **Scope of the `FROM` search.** If that grep was restricted to certain paths, a Dockerfile or `docker-compose.yml` in an unusual location could have slipped through.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read it end to end: the `on:` block, whether `postgres:16` sits under `services:`, and which pyproject extras the install step actually pulls.
- [general] `dependency-update-automation` — Check for `.github/dependabot.yml` or `renovate.json`; both live outside `.github/workflows`, so the observations can't rule them out, and Dependabot's `docker` ecosystem is the standard way to track `image:` references.
- [repo] `docker-library/postgres` — The real build definition (Dockerfile + entrypoint scripts) for the `postgres:16` tag lives here; its commit history is the de facto rebuild trigger.
- [general] `pg-test-coverage` — Find which tests under `tests/` open a psycopg connection and whether they skip gracefully without the service; this determines how much the image version actually matters.
- [file] `pyproject.toml` — The extras matrix (`pg`, `test-pg`, `llm`, `cluster`) defines what the CI image must stay compatible with; psycopg's supported Postgres versions bound how far `tests.yml:32` can lag.

## Beliefs

- `single-ci-image-is-postgres-16` — The only container image referenced anywhere in CI is `postgres:16`, declared at `.github/workflows/tests.yml:32`.
- `postgres-16-resolves-to-docker-hub` — The reference carries no registry prefix and no workflow contains a registry URL, so it resolves to `docker.io/library/postgres:16` on Docker Hub.
- `repo-contains-no-image-build-definition` — No file in the repository defines an image build (zero `FROM` matches), so the project never containerizes itself and the image's build definition lives upstream.
- `no-scheduled-image-refresh-triggers` — No workflow defines `schedule:`, `cron`, or `workflow_dispatch`, so image refresh occurs only implicitly when a run re-pulls the floating `postgres:16` tag.
- `postgres-16-is-not-digest-pinned` — Because the tag `16` floats without a digest, two CI runs on unchanged code can execute against different PostgreSQL 16.x patch releases, making CI outcomes non-reproducible against upstream image changes.
