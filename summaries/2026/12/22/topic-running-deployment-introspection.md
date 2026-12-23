---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: If deployment is external, inspect the running container/pod or image and record `python -V` plus the image tag/digest.

# "If deployment is external, inspect the running container/pod or image and record `python -V` plus the image tag/digest"

## The headline finding: this instruction is not from this codebase

Before explaining what the instruction *means*, the most important thing the observations tell you: **nothing in this repo implements or references it.** All three targeted searches came back empty:

- `locate_python_V_instruction` (`python -V`) — **0 matches**
- `find_container_pod_image_refs` (`container|pod|image tag|digest|docker`) — **0 matches**
- `find_deployment_external_mentions` (`deployment`) — **0 matches**

So this sentence is a step from an operational runbook / deployment-verification checklist, not a piece of this project. The repo (`ftl-reasons`, a belief-tracking CLI based on Doyle's TMS) contains no Dockerfile, no Kubernetes manifests, and no CI deployment config in anything the observations surfaced. What the repo *does* contain are exactly the two anchors such a runbook step verifies against:

- `pyproject.toml:11` — `requires-python = ">=3.10"` (the declared interpreter floor)
- `pyproject.toml:27-28` — the two installable entry points, `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`

## What the instruction is asking for, and why

The instruction captures **two independent facts** about an externally deployed runtime:

**1. `python -V` — the interpreter actually running inside the container.**
Not the one on your laptop, not the one CI used, and not the one `pyproject.toml` *asks for*. `requires-python = ">=3.10"` is a constraint enforced at package *install* time; it says nothing about what's actually executing in production. Note there's **no upper bound** — `>=3.10` permits 3.13, 3.14, etc., and patch versions differ in ways that matter (bundled `sqlite3`, dataclass behavior, deprecations). `python -V` gives you the exact patch version, e.g. `Python 3.12.3`, which an image tag like `python:3.12-slim` cannot.

**2. The image tag and digest — exactly which image the container is running.**
The tag (e.g., `ftl-reasons:0.59.0`) is human-readable but **mutable** — it can be re-pushed with different content. The digest (`sha256:...`) is a content address and **immutable**. Record both; trust the digest. Together, *(interpreter version + image digest)* is the minimal reproducibility fingerprint for a deployed Python service.

## What "inspect the running container/pod" looks like in practice

```bash
# Docker
docker exec <container> python -V
docker inspect <container> --format '{{.Config.Image}} {{.Image}}'

# Kubernetes
kubectl exec -it <pod> -- python -V
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].image}'              # tag as requested
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].imageID}'   # digest actually running
```

Two practical gotchas: in Kubernetes, `spec.containers[].image` (requested tag) and `status.containerStatuses[].imageID` (resolved digest) can differ if a tag was re-pushed — that drift is exactly why you record the digest *from the running pod*. And when scripting the capture, use `python -V 2>&1`: in Python 2, `-V` printed to stderr, and some slim images only ship a `python3` binary, so `which python` is worth recording too.

## How it would map onto ftl-reasons *if* it were deployed

- The recorded `python -V` must satisfy the floor at `pyproject.toml:11` (`>=3.10`). An image built on `python:3.9` would fail at install time.
- A natural image tag would derive from `version = "0.59.0"` (`pyproject.toml:7`), e.g., `ftl-reasons:0.59.0` — but nothing in the repo creates or enforces that mapping.
- The only component plausibly worth deploying externally is the MCP server (`reasons-mcp = "reasons.mcp_server:main"`, `pyproject.toml:28`) — a long-running process, unlike the interactive CLI.
- Which optional extras were installed (`pg`, `mcp`, `llm`... `pyproject.toml:14-24`) changes image contents and therefore the digest — the digest implicitly encodes the dependency profile.
- Locally, none of this applies: every command in CLAUDE.md's `## Commands` section (~lines 52-81) runs through `uv run`, which provisions an interpreter satisfying `requires-python` itself. That's precisely why the instruction is **conditional** — "if deployment is external" is the else-branch of the runbook, covering the case where you can't read the version off your own machine and must inspect the actual runtime.

## Gaps in the observations

Be honest about what these zero-match searches can and can't prove:

- The pattern `container|pod|image tag|digest|docker` would **miss** a minimal Dockerfile like `FROM python:3.12-slim` — none of those words appear in it. However, `deployment` returning 0 argues strongly against Kubernetes manifests (a `kind: Deployment` would match).
- `.claude/skills/reasons/SKILL.md` was listed but **never read** — it's the one unread document and could contain operational guidance.
- No lockfile (`uv.lock`) or CI config (`.github/workflows`) surfaced. Without a lockfile, an image digest is the *only* reproducibility fingerprint available.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — Listed but never read; the one place deployment or operational guidance could hide, which determines whether the "external deployment" branch ever applies to this project.
- [function] `reasons/mcp_server.py:main` — The `reasons-mcp` console script (`pyproject.toml:28`); a long-running server is the only component worth containerizing, so its runtime requirements define what an image must contain.
- [function] `reasons/cli.py:main` — The `reasons` entry point (`pyproject.toml:27`); check whether it assumes a local TTY and `reasons.db` to confirm the CLI is local-only and not a deployed surface.
- [general] `image-build-strategy` — No Dockerfile or k8s manifests surfaced; decide whether deployment artifacts live in another repo and which base image (≥ 3.10) plus extras an image would target.
- [general] `dependency-reproducibility` — No lockfile appeared in the observations; without `uv.lock`, the image digest is the only reproducibility fingerprint available for a deployed build.

## Beliefs

- `package-requires-python-gte-310` — `pyproject.toml:11` declares `requires-python = ">=3.10"` with no upper bound, so any externally deployed image's recorded `python -V` must be ≥ 3.10 to be a supported runtime.
- `codebase-lacks-deployment-references` — Repo-wide searches for `python -V`, `container|pod|image tag|digest|docker`, and `deployment` all returned `total_count: 0`, so the codebase contains no container, pod, or image references to inspect.
- `reasons-mcp-enables-server-deployment` — `pyproject.toml:28` declares a second entry point, `reasons-mcp = "reasons.mcp_server:main"`, a long-running server distinct from the interactive CLI, making it the only component plausibly deployed as an external container.
- `uv-commands-manage-interpreter-selection` — Every command documented in CLAUDE.md's `## Commands` section runs via `uv run`, so local interpreter selection is delegated to uv rather than to a system or container Python.
- `pg-extra-enables-postgres-storage` — The `pg` optional dependency (`pyproject.toml:16`, `psycopg[binary]>=3.1`) provides a non-default storage backend, contrasting with CLAUDE.md's Design Decisions naming SQLite as the persistence choice — hinting at a server deployment profile beyond local CLI use.
