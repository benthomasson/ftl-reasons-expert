---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: If CI uses a container or prebuilt runner image, dependencies may be baked into the image rather than cached.

## Explanation

The statement is a **conditional caution**, not something the current observations prove for this repo.

The observed CI surface is minimal:

- There is exactly one GitHub Actions workflow file: `.github/workflows/tests.yml`.
- A search of `.github/workflows` for `cache|setup-python|pip install|uv|poetry|container|image|docker|actions/cache` returned **0 matches**. So there is no visible cache step, dependency-install step, container declaration, or Docker/image reference in the workflow.
- A repo-wide search for `Dockerfile|docker build|container|prebuilt|runner image|baked` found only `reasons/propose_update.py:44`, where `"baked into the claim"` is unrelated.
- CI documentation is also absent: `CHANGELOG.md:60` only records that a GitHub Actions CI workflow was added for tests on push and PR. The `cache` matches in `README.md:204` and `README.md:206` are example query strings, not CI caching notes.
- `pyproject.toml` declares no default runtime dependencies: `[project]` has `dependencies = []`. Test and integration dependencies live in `[project.optional-dependencies]`, e.g. `test = ["pytest", "pytest-cov", "pyyaml"]`, `test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`, and several LLM/cluster extras.

Therefore, if `.github/workflows/tests.yml` used a `container:` or ran on a prebuilt/self-hosted runner image, dependencies such as `pytest`, `pytest-cov`, `pyyaml`, or optional `psycopg` could be **baked into that image** instead of installed or cached by the workflow. In that model, changing `pyproject.toml` optional dependencies would not automatically change CI dependencies unless the image were rebuilt.

However, the current observations do **not** show that CI uses a container or prebuilt runner image, and they also do **not** show any cache configuration. To confirm either behavior, the actual contents of `.github/workflows/tests.yml` and any external runner/image build configuration are needed.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the actual CI definition to verify `runs-on`, any `container:` block, dependency-install commands, cache steps, and test invocations.
- [file] `pyproject.toml` — Review optional dependency extras and version ranges that CI must either install dynamically or rely on a prebuilt image to provide.
- [general] `ci-dependency-provisioning` — Determine whether test dependencies come from workflow install steps, `actions/cache`, a container image, or preinstalled runner tooling.
- [file] `CHANGELOG.md` — Check the CI introduction around line 60 and nearby changes for clues about how test dependencies are expected to be provisioned.
- [general] `runner-image-build-and-refresh` — If a prebuilt image is used, locate its build definition, registry, and rebuild triggers so dependency updates are not silently missed.

## Beliefs

- `single-github-actions-workflow` — The repo contains exactly one GitHub Actions workflow file, `.github/workflows/tests.yml`.
- `ci-search-no-cache-container-install-matches` — A search of `.github/workflows` for cache, setup-python, pip install, uv, poetry, container, image, docker, and actions/cache returned zero matches.
- `project-default-dependencies-empty` — `pyproject.toml` declares `dependencies = []` under `[project]`.
- `test-dependencies-are-optional-extras` — `pyproject.toml` defines test dependencies as optional extras, including `test = ["pytest", "pytest-cov", "pyyaml"]`.
- `no-docker-or-prebuilt-runner-usage-found` — Repo-wide search for Dockerfile/docker build/container/prebuilt/runner image/baked found only the unrelated phrase at `reasons/propose_update.py:44`.
