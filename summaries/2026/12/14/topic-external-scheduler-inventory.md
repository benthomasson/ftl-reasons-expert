---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Check crontab, systemd timers, Kubernetes CronJobs, and cloud scheduler configs outside the repo

## Finding: the repo does not ship a scheduler

**Nothing in the repo schedules anything.** Every scan that would surface a timer, cron, Kubernetes, or cloud scheduler came back empty:

- `scheduling_terms_in_python` — 0 matches for `cron|systemd|systemctl|timer|kubernetes|cronjob|scheduler|gcloud|launchd` across Python sources.
- `scheduling_terms_in_docs` — 0 matches across documentation.
- `scheduled_or_periodic_code` — 0 matches for `schedule|periodic|interval|daily|weekly|hourly|nightly|every`.
- `README.md` (244 lines) and `CLAUDE.md` (99 lines) never mention a daemon, timer, or periodic job.
- `pyproject.toml` (35 lines) declares **no runtime dependencies** (`dependencies = []`) — so no APScheduler, Celery beat, `croniter`, or equivalent is bundled — and exposes only two entry points under `[project.scripts]` (`pyproject.toml`, near the end): `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main`.
- `reasons/cli.py` (4,468 lines; first 300 sampled, lines 1–300) is a flat `argparse` dispatcher of one-shot commands (`cmd_init`, `cmd_add`, `cmd_retract`, …) that each open the DB, mutate, print, and exit. There is no loop, no `while True`, no backoff.

So the answer to "check crontab, systemd timers, CronJobs, cloud scheduler configs outside the repo" is: **those are the only place a `reasons` job could exist, because the package itself is inert.** The binary is invoked (`pip install ftl-reasons`, `uvx ftl-reasons <command>` per README) and returns. Any periodic maintenance has to be driven from outside.

## What the repo *does* imply about periodic work

Although the code has no scheduler, four commands in the README are clearly designed to be run on a cadence — they are idempotent-ish maintenance passes, not one-off authoring steps:

| Command | Why it wants a cadence |
|---|---|
| `reasons check-stale` | Compares stored source-file hashes against current text. Without periodic runs, drift between beliefs and source goes unnoticed. CLAUDE.md's "Design Decisions" states there is deliberately **no** STALE status — staleness triggers retraction — so detection must be external. |
| `reasons hash-sources` / `reasons pin-lines` | Backfill the hashes that `check-stale` consumes. A cron entry for `check-stale` is useless until `hash-sources` has run. |
| `reasons propagate` | "Recompute all truth values" — a reconciliation pass; safe to run after external edits. |
| `reasons embed` | "vectors for new nodes and changed texts only" — explicitly incremental, i.e. it assumes regular invocation to keep embeddings fresh. |

These are the commands your crontab/CronJob/Cloud Scheduler entry would call. They all operate on the SQLite `reasons.db` created by `reasons init` (`reasons/cli.py:cmd_init`), which matters operationally: **a scheduled writer must not run concurrently with another writer**, because SQLite is the chosen store ("SQLite (not markdown) for ACID transactions during propagation cascades", CLAUDE.md).

## Checklist to run outside the repo

The observations do not include any of the following, so these are the places to look:

**User / system cron**
```bash
crontab -l                                    # current user
sudo crontab -l -u root
ls /etc/cron.d/ /etc/cron.hourly/ /etc/cron.daily/ /etc/cron.weekly/
grep -R "reasons" /etc/cron* /etc/systemd 2>/dev/null
```

**systemd timers**
```bash
systemctl list-timers --all
systemctl list-units --type=timer --all
ls ~/.config/systemd/user/*.timer /etc/systemd/system/*.timer
systemctl status <unit>.timer          # confirm Last/Next trigger
journalctl -u <unit>.service --since "7 days ago"
```

**Kubernetes CronJobs**
```bash
kubectl get cronjobs -A
kubectl get cronjob <name> -o yaml | grep -A2 schedule
kubectl get jobs -A --sort-by=.metadata.creationTimestamp | head
kubectl get pods -l job-name=<name>       # confirms it actually fires
```

**Cloud schedulers**
```bash
gcloud scheduler jobs list --location=<region>
aws events list-rules --query "Rules[?ScheduleExpression]"
az logic workflow list --query "[?definition.triggers.schedule]"
```

**CI-native schedules**
The repo has exactly one workflow, `.github/workflows/tests.yml` (see `list_github_workflows`). Its **contents were not sampled**, so whether it carries an `on: schedule: - cron:` trigger is unknown — and this is the one place inside `.github/` a cron expression could live.

**Container / orchestration sidecars**
Check `docker-compose.yml`, Helm charts, or Terraform for a `cron`/`ofelia` sidecar invoking `reasons ...`, since the package ships as a CLI with no server.

## If nothing exists

Then the tool is fully pull-based: staleness, embeddings, and propagation only advance when a human runs a command. That is a defensible design for a belief tracker (no hidden mutations), but it means `reasons check-stale` and `reasons embed` silently decay. The minimal safe cron entry would be a single serialized job per database file, e.g. `check-stale` then `embed` then `propagate`, with a lockfile — never two writers.

## What's missing from these observations

- **The body of `.github/workflows/tests.yml`.** Without it, the only plausible in-repo `on.schedule` trigger cannot be ruled out. This is the single most important gap.
- **Any deployment artifacts** (Dockerfile, compose file, Helm chart, k8s manifests, Terraform). None were sampled, so the "outside the repo" question cannot be closed from the data provided.
- **The remaining ~4,168 lines of `reasons/cli.py`.** The sample stops at line 300; a scheduler-ish subcommand (e.g. `watch`, `daemon`) could exist further down, though the term scan argues strongly against it.
- **Whether `reasons-mcp` (`pyproject.toml` entry point) is expected to be hosted long-running** — an MCP server is a daemon-ish process, and a supervising systemd unit for it would be a scheduling-adjacent config to check.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Contents unsampled; check for an `on.schedule.cron` trigger, the only in-repo cron candidate this audit could not rule out.
- [file] `pyproject.toml` — `[project.scripts]` proves only two entry points (`reasons`, `reasons-mcp`); `dependencies = []` proves no scheduler library ships with the package.
- [function] `reasons/cli.py:cmd_init` — Establishes the `reasons.db` lifecycle; any external cron job writes to that single SQLite file, so concurrency/locking constraints originate here.
- [general] `cron-command-candidates` — Decide which of `check-stale`, `hash-sources`, `embed`, `propagate` are safe to sequence in one scheduled job and which conflict.
- [file] `README.md` — The `check-stale`, `hash-sources`, and `embed` sections are the closest thing to a written spec for periodic maintenance.

## Beliefs

- `reasons-is-a-cli-not-a-daemon` — The package declares exactly two entry points (`reasons`, `reasons-mcp`) in `pyproject.toml` and contains no scheduling terms, so no long-running timer ships with it.
- `reasons-has-no-scheduler-dependency` — `pyproject.toml` sets `dependencies = []`, so APScheduler, Celery beat, croniter, and equivalents are absent by construction.
- `periodic-maintenance-is-external` — `check-stale`, `hash-sources`, `embed`, and `propagate` are documented as incremental/manual commands in `README.md`; nothing in the repo triggers them on a cadence.
- `check-stale-requires-hash-sources` — `reasons check-stale` compares stored source hashes against current text, so it only produces useful results after `hash-sources` or `pin-lines` has populated those hashes.
- `single-sqlite-writer-constraint` — Propagation and backing store are SQLite (`CLAUDE.md` "Design Decisions"), so any external cron job touching `reasons.db` must be serialized to avoid concurrent writers.
