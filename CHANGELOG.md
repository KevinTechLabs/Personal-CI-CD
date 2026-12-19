# 📝 Changelog

What changed, and why. Newest first. Deploys are `main` merges; each one
flows through staging and, after approval, production on kevin-ai.


## 🔔 2026-12-19: Security fixes, and scan failures now alert

The scheduled scan had been failing since late October and nobody saw it:
its only output was a GitHub issue. `opentelemetry-api` 1.45.0 (pulled in by
FastAPI) had CVE-2026-114603, and the deployed images, unchanged for two
months, had picked up new OS-package CVEs.

- **#46** `uv lock --upgrade`: `opentelemetry-api` 1.46.2 and ~40 other
  patch/minor updates (FastAPI 0.168, SQLAlchemy 2.1.10, uvicorn 0.58). The
  rebuild also refreshed the images' OS packages. Scan #24 green; issue closed.
- Every Dependabot PR since mid-November had failed in ~30 s, most likely on
  the same audit (their branches carried the vulnerable lockfile), so updates
  piled up unmerged. Rebased onto the fixed `main`. Postgres 19 and Python
  3.15 ignored: major upgrades that need a plan (a PG data-directory upgrade;
  the 3.14 pins in CI and `pyproject.toml`).
- **This PR**: the GitOps agent checks hourly for the scan's open issue and
  raises it in Sentinel (high, so Discord too), reminding daily until it
  closes. GitHub can't push into the home network, so kevin-ai pulls, the
  same way it pulls releases. 9 new agent checks (83 total).
- Commits now use the GitHub no-reply address (`git config user.email`); a
  repo-level setting had been overriding the global one.

## 🛡️ 2026-10-06: OpenSSF Scorecard improvements

Scorecard went from **5.7 to 6.9**/10 in two PRs:

- **#10**: MIT `LICENSE` (License 0 → 10), `SECURITY.md`, Dockerfile base
  images pinned by digest (Pinned-Dependencies 7 → 9; Dependabot keeps tag
  and digest current), and a `protect-main` ruleset: PRs and passing checks
  required, no force-push or deletion (Branch-Protection 0 → 3).
- **#11**: `SECURITY.md` links the private reporting page and states a
  90-day disclosure window (Security-Policy flagged "no linked content").
  Two scripts piped `curl` output straight into `python3`; harmless (local
  JSON) but indistinguishable from download-and-run, so they now fetch then
  parse (Pinned-Dependencies 9 → 10).

Left as is: Branch-Protection stays at 3 because every higher tier needs a
required approving review, which a solo maintainer can't give their own PR.
Code-Review, Contributors, Fuzzing and CII need other people or a lot of
extra work. Maintained fixes itself once the repo is 90 days old (January
2027), worth about another point.

## ✅ 2026-10-06: Outage alerting verified

- Tested end to end by stopping the agent's timer: healthchecks.io posted
  *kevin-ai is DOWN* to `#healthchecks-alerts` after ~11 minutes and *UP*
  on restart; Sentinel raised *GitOps agent on ai-lab didn't run* and
  `GitOpsAgentStale` resolved by itself.
- Found during the test: healthchecks.io's default check period is 1 day,
  which delays alerts by 24 h. The check now uses 1 minute; documented in
  OPERATIONS.md.
- Scheduled OpenSSF Scorecard run #8 failed at the results upload and passed
  on re-run (GitHub-side). Noted: GitHub moves `ubuntu-latest` to Ubuntu 26
  on 2026-10-19; nothing in the workflows depends on the 24.04 image, so no
  change made. If a run breaks around then, pin `runs-on: ubuntu-24.04`.

## 🚀 2026-10-05: Live on kevin-ai

**#7 Report kevin-ai outages to Sentinel** (`2fb049e`). Each agent run
records when it last ran. A gap over 5 minutes is raised in Sentinel once it
is reachable again: high *ai-lab was offline for Nm* (T1529) when the kernel
boot time shows a reboot, medium *agent didn't run* (T1489) otherwise. The
report is kept until Sentinel accepts it, since Sentinel may still be
starting after a boot. 9 new agent scenario checks (74 total).

**#6 Off-box heartbeat** (`8473759`). Sentinel and NexusLab both run on
kevin-ai, so a dead machine couldn't report itself. The agent now pings
healthchecks.io after every run (`HEARTBEAT_URL`); liveness only, so a
failed deploy still pings. A hung agent holds the lock and goes silent; an
unreachable heartbeat service never fails a run. 5 new checks.

**#5 Security scan hardening** (`e5f9e48`). The first scheduled scan had one
image scan hang for 15 minutes and get cancelled, and a cancelled job didn't
open the tracking issue. Image scans now have a 20-minute limit, pull the
Trivy DB from mirrors first, and "cancelled" counts as a failure.

**#2, #3 Dependabot** (`3128757`, `85a72b2`). Grafana 13.2.2 → 13.2.3
(observability stack, applied on kevin-ai with `docker compose up -d
grafana`); `anchore/sbom-action` 0.24.2 → 0.24.3.

**#4 install.sh executable** (`fbfe0df`). It was committed as 100644, so
`sudo deploy/agent/install.sh` failed with *Permission denied*.

**First production rollout.** Agent installed on kevin-ai, alerts connected
to Sentinel (ingest-only key), observability stack up, Grafana on :3000.
Every merge above went staging → soak → approval → backup → production
with no rollbacks; the approval gate held for each production deploy.

## 🏗️ 2026-10-04: v2 pipeline (#1)

Multi-service app (FastAPI + worker + Postgres), supply-chain-secured
pipeline (pinned actions, SBOM, cosign signatures and attestations, SLSA
provenance, Trivy gate), pull-based GitOps with staging → production
promotion, deep health checks, auto-rollback on SLO breach, pre-migration
backups, DORA metrics and alerting through Sentinel. See
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
