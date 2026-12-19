# 📘 Operations runbook

## 🖥️ Hosts

| Host | Role |
|---|---|
| **REACTOR** | development workstation; changes are pushed from here |
| **AI-LAB** (kevin-ai) | runs staging (:8081), production (:8080), the GitOps agent, and the monitoring stack: Prometheus (localhost:9090), Alertmanager (localhost:9093), blackbox + node-exporter (internal), Grafana (:3000). Also hosts Sentinel (:8088) and NexusLab. Runs 24/7. |
| **healthchecks.io** | external dead man's switch for kevin-ai itself (check `kevin-ai`, posts to Discord `#healthchecks-alerts`) |

REACTOR doesn't need to be on: GitHub builds and promotes, kevin-ai pulls.

---

## 🛠️ One-time setup

### 1. Generate the lockfile (REACTOR)

CI installs with `uv sync --locked`, so `uv.lock` must exist before the first push.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # or: pipx install uv
cd ~/projects/my-cicd-project
git checkout v2-advanced-pipeline
uv lock
git add uv.lock && git commit -m "Add uv.lock" && git push
```

Run `uv lock` again whenever you change dependencies in `pyproject.toml`.

### 2. GitHub settings

**Settings → Environments**

- `staging`: no protection rules.
- `production`: **Required reviewers** → add yourself. Under *Deployment
  branches and tags*, allow `main` only. This is the manual approval gate.

**Settings → Rules → Rulesets**

- `protect-main` (target: default branch): restrict deletions, block force
  pushes, require a pull request with **0** required approvals (GitHub won't
  let you approve your own PR, so 1+ would block every merge), and require
  the checks *Lint, SAST, dependency audit, secret scan*, *Tests (Postgres
  integration)* and *Build, scan, smoke test*. Direct pushes to `main` are
  rejected; work on a branch and merge through a PR.
- `environments`: block force pushes and deletions. This keeps the
  deployment history (your audit log) intact while still letting the
  pipeline's bot commit.

**Settings → Code security**: if CodeQL *default setup* is on, switch to
*advanced*, since this repo ships its own `codeql.yml`. Enable Dependabot
alerts and **Private vulnerability reporting** (`SECURITY.md` points to it).

**Settings → Actions → General**: workflow permissions *read-only*. Every
job declares what it needs.

### 3. GHCR package visibility

The organization's first publish creates `ghcr.io/kevintechlabs/my-cicd-project`.
New packages start **private**, and AI-LAB pulls anonymously, so after the
first green `main` run:

*Your org → Packages → my-cicd-project → Package settings → Change visibility → Public.*

(v1's package lived under the old owner `marcottejkevin-art`; it can be
deleted once v2 is running.)

### 4. AI-LAB: retire v1

The self-hosted runner is no longer used. Remove it so nothing from this
public repo can run jobs on the homelab:

```bash
cd ~/actions-runner
sudo ./svc.sh stop
sudo ./svc.sh uninstall
./config.sh remove --token <token from Settings → Actions → Runners → kevin-ai → Remove>
```

Leave the v1 container on :8080 running for now; it's removed in step 7.

### 5. AI-LAB: install cosign

The agent refuses unsigned images, so it needs cosign (same major version as CI):

```bash
curl -fsSLO https://github.com/sigstore/cosign/releases/download/v3.1.3/cosign-linux-amd64
curl -fsSLO https://github.com/sigstore/cosign/releases/download/v3.1.3/cosign_checksums.txt
grep ' cosign-linux-amd64$' cosign_checksums.txt | sha256sum -c -
sudo install -m 0755 cosign-linux-amd64 /usr/local/bin/cosign
cosign version
```

### 6. AI-LAB: install the agent and observability stack

```bash
git clone https://github.com/KevinTechLabs/Personal-CI-CD.git ~/personal-ci-cd
cd ~/personal-ci-cd
sudo deploy/agent/install.sh          # user, dirs, secrets, systemd timer

# Alerts -> Sentinel (see "Connect Sentinel" below first). Sentinel runs on
# this same machine (kevin-ai), so use localhost:
sudo deploy/observability/configure-alerts.sh --sentinel http://127.0.0.1:8088

# Monitoring stack
cp deploy/observability/grafana.env.example deploy/observability/grafana.env
$EDITOR deploy/observability/grafana.env    # real password; GRAFANA_PORT if 3000 is taken
cd deploy/observability && docker compose --env-file grafana.env up -d
```

The installer generates a Postgres password per environment in
`/etc/gitops-agent/secrets/`.

> **Port 3000:** if Open WebUI (NexusLLM) runs on AI-LAB, it already uses
> 3000. Check with `ss -ltn | grep :3000` and set e.g. `GRAFANA_PORT=3030`.

#### Connect Sentinel (your SOC dashboard)

All alerts go to [Sentinel](https://github.com/KevinTechLabs/Homelab-Soc-Dashboard)
(v1.7.0+): Prometheus alerts and deploy events land in its Alerts tab with
acknowledge / escalate / close, close themselves when resolved, and high and
critical ones reach your Discord through Sentinel's existing webhook.

1. On the Sentinel server, update it (re-run its `sudo ./install-server.sh 8088`)
   and print the **ingest key**: `sudo cat /etc/sentinel/ingest_token`.
   This key can only push alerts in; it can't block addresses or touch pfSense.
2. On AI-LAB, run `configure-alerts.sh` (above) and paste the key when asked.
   It sends a test event first, so a wrong URL or key fails right there.
3. After `docker compose up -d`, Sentinel starts receiving the Watchdog
   heartbeat from `ai-lab` within a minute (`/api/state` → `integrations`).

**Dead man's switch, layer 1 (Sentinel).** If Prometheus or Alertmanager
dies, the heartbeat stops and Sentinel raises *Monitoring on ai-lab stopped
reporting* (within ~4–5 minutes), then closes it when the heartbeat returns.

**Layer 2: the machine itself.** Sentinel and NexusLab both live on
kevin-ai, so if the whole box dies (power, kernel panic, network) they die
with it and can't be told at the time. Two things cover that:

- **In Sentinel, afterwards.** The agent runs every minute; when it finds it
  hasn't run for more than 5 minutes (`DOWNTIME_ALERT_MINUTES`), it raises
  *ai-lab was offline for 47m* (high, ATT&CK T1529) if the machine rebooted,
  or *GitOps agent didn't run* (medium) if only the agent was stopped. If
  Sentinel is still starting after a boot, the report waits and is sent on
  the next run. Nothing to set up.
- **Live, in Discord (healthchecks.io).** The agent also pings an external
  monitor after every run. If the pings stop, it posts to Discord from
  outside the house (here: its own channel, `#healthchecks-alerts`, kept
  apart from Sentinel's `#sentinel-alert`):

1. Sign up at <https://healthchecks.io> (free). Under *Integrations*, add
   **Discord** and choose the channel; press *Test!* to see a message arrive.
2. *Add Check*: name `kevin-ai`, period **1 minute**, grace **10 minutes**
   (a run that soaks both environments can take ~7). The default period is
   **1 day**: change the unit to *minutes*, or an outage only alerts after
   24 hours.
3. Copy its ping URL into the agent's config and test it:

   ```bash
   sudo nano /etc/gitops-agent/agent.env        # HEARTBEAT_URL=https://hc-ping.com/<uuid>
   sudo systemctl start gitops-agent             # one run now; the check turns green
   ```

If the pings stop for 10 minutes (machine down, offline, or the agent hung)
Discord gets a message that doesn't depend on anything at home; when
kevin-ai is back, healthchecks.io posts the recovery and Sentinel gets the
"was offline" alert with exact times. A failed *deploy* still pings: that's
Sentinel's job; this check only answers "is kevin-ai alive?". The ping URL only lets someone mark the check as up, so
it's low-risk, but it stays in `agent.env` (not committed) all the same. The
Discord webhook URL is a secret (anyone with it can post): never commit it.

**Test both layers** (verified 2026-10-06):

```bash
sudo systemctl stop gitops-agent.timer     # wait ~11 min: "kevin-ai is DOWN" in #healthchecks-alerts
sudo systemctl start gitops-agent.timer    # within a minute: "UP" in Discord, and Sentinel raises
                                           # "GitOps agent on ai-lab didn't run for 11m" (medium)
```

While the timer is stopped, Sentinel also shows `GitOpsAgentStale` (from
Prometheus) and resolves it by itself once the agent runs again. Close the
test alerts in Sentinel afterwards.

Watch it work:

```bash
journalctl -fu gitops-agent
```

### 7. First production deploy

1. Merge to `main`. Staging deploys automatically. Check http://ai-lab:8081
   and the Grafana *Platform health* dashboard.
2. Free port 8080: `docker rm -f my-cicd-project` (the v1 container).
3. Approve the *Promote to production* job in the workflow run.
4. Within a minute the agent deploys production on :8080.

---

## 📅 Day-to-day

### 🚢 Ship a change

```bash
git checkout -b my-change
# edit, then:
make lint && make test
git push -u origin my-change     # open a PR: quality + tests + build/scan/smoke run
# merge → staging deploys itself → approve production when happy
```

### 📍 Where is each environment?

```bash
cat /var/lib/gitops-agent/staging/status.json
cat /var/lib/gitops-agent/production/status.json
curl -s localhost:8081/version; curl -s localhost:8080/version
git log --oneline origin/environments      # full deployment history
```

`state` is one of `deployed`, `deploying`, `waiting` (production awaiting a
staging-verified digest), `rolled_back`, `failed`, `degraded`.

### 💚 Is everything healthy?

```bash
curl -s localhost:8081/ready | python3 -m json.tool   # per-dependency report
curl -s localhost:9093/api/v2/alerts | python3 -c 'import json,sys; [print(a["labels"]["alertname"], a["labels"].get("env","")) for a in json.load(sys.stdin)]'
```

Or open Grafana → *Personal CI/CD: Platform health*. The Watchdog alert is
always listed (that's the dead man's switch working); anything else is real.

### 🔕 Silence an alert during maintenance

```bash
docker exec observability-alertmanager-1 amtool --alertmanager.url=http://localhost:9093 \
  silence add alertname=EndpointDown env=staging --duration=1h --comment="planned work"
```

### 💾 Database backups

Production is backed up before every migration and once a day (configure in
`agent.env`: `BACKUP_ENVIRONMENTS`, `BACKUP_KEEP`, `BACKUP_EVERY_HOURS`).
Each dump is checked with `pg_restore --list` before it counts; if a
pre-migration backup fails, the deploy waits and retries instead of migrating
without one.

```bash
sudo deploy/agent/restore-db.sh production                 # list backups
sudo deploy/agent/restore-db.sh production <file.dump>     # restore one
```

The restore script takes a safety backup first, pauses the agent, stops the
api + worker, restores in a single transaction, starts them again and checks
`/ready`. A dump's file name records the release that made it; if you
restore to before a migration, also roll the release back (above).

Off-box copies: backups live on AI-LAB's disk. For protection against losing
the disk, sync `/var/lib/gitops-agent/backups` elsewhere (e.g. `rsync` over
Tailscale to another machine, or `restic` to cloud storage) from a cron job.

### 📈 Delivery metrics (DORA)

Grafana → *Platform health* → **Delivery performance** shows the four DORA
metrics per environment, colored by DORA performance tier: deployment
frequency, lead time for changes, change failure rate (rollbacks count as
failures) and time to restore. They're computed from the agent's own
counters, so they start filling in after the first deploys.

### 🔍 Scheduled security scan

Runs Monday and Thursday (and on demand: *Actions → Scheduled security scan →
Run workflow*). If it finds a problem it opens one issue labeled
`security-scan`, comments on each repeat, and closes it when a run passes.
Usual fix: merge the Dependabot PR for the flagged package (or bump it
yourself, `uv lock`, push) and let it flow through staging → production.

You don't need to watch GitHub for this: once an hour the GitOps agent
checks for the open tracking issue and raises it in Sentinel as a **high**
alert ("Security scan failing: GitHub issue #N", so it also reaches
Discord), again every 24 h while it stays open, and posts an all-clear when
the issue closes. (Added after a scan failed unnoticed for two months.)

Each image scan has a 20-minute limit and pulls Trivy's database from
mirrors first. A scan that is cancelled or times out counts as a failure and
opens the issue too ("scan did not finish"): a scan that never finished
proves nothing. One-off red runs (a stalled download, a failed SARIF upload)
are usually GitHub-side: *Re-run jobs → Re-run all jobs*. If it fails again,
read the run's **Annotations** box or the red step in the job log.

### ⏪ Roll back

Rollback is a Git operation, like every other change:

```bash
git fetch origin environments
git checkout environments
git log --oneline -5                      # find the promotion to undo
git revert <commit>
git push origin environments
```

The agent applies the previous release within a minute. (The ruleset allows
this: it blocks force pushes, not new commits.)

### 🔁 Retry a revision the agent marked as failed

If a failure was environmental (e.g. registry outage) rather than the release:

```bash
sudo rm /var/lib/gitops-agent/<env>/failed.rev
sudo systemctl start gitops-agent
```

### ⏸️ Pause deployments

```bash
sudo systemctl stop gitops-agent.timer     # running stacks are untouched
sudo systemctl start gitops-agent.timer
```

Pauses longer than 5 minutes show up in Sentinel afterwards as a medium
"agent didn't run" alert (and in Discord via healthchecks.io after 10), so
an accidental pause doesn't go unnoticed. Close it in Sentinel if it was you.

### 🎬 Demonstrate auto-rollback

Set `CHAOS_ERROR_RATE=0.5` in `deploy/compose/staging.env`, merge, and watch
the journal and Grafana: the agent detects the SLO breach during its soak
and rolls staging back. Set it back to `0` to recover. Health probes are
exempt from injected faults, so this exercises the SLO path specifically.

### 🧱 Add a database migration

```bash
uv run alembic revision -m "add priority to tasks"
```

It runs before the new code starts, while the old release is serving, so
**expand only**: add nullable columns and new tables. Remove old columns in a
later release. See ARCHITECTURE.md §4.

---

## 🔧 Troubleshooting

| Symptom | Look at |
|---|---|
| Production stuck `waiting` | Staging hasn't passed that digest on AI-LAB. Check staging's status and journal. |
| `signature verification failed` | `COSIGN_IDENTITY_REGEXP` in agent.env vs. the repo/workflow name; cosign version; AI-LAB's clock. |
| Pull fails with `unauthorized` | GHCR package still private (setup step 3). |
| `migration failed` | `docker compose -p cicd-<env> logs migrate`. The old release is still serving. |
| Soak keeps rolling back | Grafana error-ratio panel; `docker compose -p cicd-<env> logs api`. |
| Deploy rolled back: `no heartbeat from a <sha> worker` | The new worker isn't starting: `docker compose -p cicd-<env> logs worker`. |
| `pre-migration backup failed (will retry)` | `docker compose -p cicd-production ps db`; `journalctl -u gitops-agent \| grep backup`. Nothing was migrated. |
| `DatabaseBackupStale` / `DatabaseBackupFailing` | Same as above; a manual run: `sudo systemctl start gitops-agent`. |
| `low disk space (will retry)` | `docker system df`; free space and the agent retries on its own. Lower `PRUNE_AFTER` if images pile up. |
| `/ready` says `degraded` | Read which check: `worker` (worker down, see logs), `queue` (worker too slow or stuck), `database` (slow). Degraded still serves traffic. |
| Alerts not reaching Sentinel | `docker compose -f deploy/observability/compose.yaml logs alertmanager` (401 = wrong key, connection refused = URL/firewall); rerun `sudo configure-alerts.sh --sentinel …`. |
| Sentinel: "Monitoring on ai-lab stopped reporting" | Prometheus/Alertmanager down or AI-LAB unreachable: `docker compose -f deploy/observability/compose.yaml ps`; it closes itself once the heartbeat returns. |
| Sentinel shows alerts but Discord is quiet | Only high/critical go to Discord (Sentinel → Respond → Discord notifications); `warn` alerts are medium, inbox only. |
| `GitOpsAgentStale` | `systemctl status gitops-agent.timer`, `journalctl -u gitops-agent -n 50`. |
| `GitOpsAgentMetricsMissing` | Agent installed before this release: rerun `sudo deploy/agent/install.sh` (creates the metrics dir), then restart node-exporter. |
| `DeployDependencyUnreachable` | AI-LAB can't reach GHCR / GitHub / Sigstore: check DNS, internet, Tailscale exit-node settings. |
| `HostClockSkew` | `timedatectl`; enable NTP (`sudo timedatectl set-ntp true`). Signature checks fail on a wrong clock. |
| `Prometheus unavailable` warnings | `docker compose -f deploy/observability/compose.yaml ps`; soak falls back to readiness-only unless `REQUIRE_PROMETHEUS=true`. |
| Sentinel: "ai-lab was offline for Nm" (high) | kevin-ai rebooted (power loss, crash, restart). `journalctl --list-boots`; `journalctl -b -1 -e` for the previous boot's last messages. Containers restart on their own. |
| Sentinel: "GitOps agent didn't run for Nm" (medium) | The timer was stopped (paused deploys?) or the agent hung: `systemctl status gitops-agent.timer`. Close it if the pause was you. |
| `#healthchecks-alerts`: "kevin-ai is DOWN" | kevin-ai is off, offline, or the agent stopped. From your phone: Tailscale to kevin-ai; if unreachable, it's power/network. If reachable: `systemctl status gitops-agent.timer`. |
| healthchecks.io never alerts | Check period is in *minutes*, not the default 1 day; the Discord integration is enabled on the check (icon on its row). |
| `could not reach heartbeat URL` in the journal | `HEARTBEAT_URL` in `/etc/gitops-agent/agent.env` mistyped, or no internet. Deploys are unaffected. |
| `sudo deploy/agent/install.sh`: Permission denied | Old checkout from before the file was made executable: `git pull` (or `sudo bash deploy/agent/install.sh`). |
| REACTOR: `git pull` says branches "have diverged" | A local commit duplicates one already merged on GitHub. Check with `git log --oneline origin/main..main`; if it's already merged, `git reset --hard origin/main`. |
| PR shows merge conflicts after a re-made commit | The earlier version was already merged. On the branch: `git fetch origin && git reset --soft origin/main && git commit -m "…" && git push --force-with-lease`. |
| `git push` rejected: protected branch / "changes must be made through a pull request" | The `protect-main` ruleset working. `git checkout -b <name>`, push that, open a PR. |
| OpenSSF Scorecard badge dropped | Click the badge: each check lists what it found. Branch-Protection at 3 is expected (see setup step 2). |
| CI `uv lock --check` fails | Dependencies changed without re-locking: run `uv lock` and commit. |
| Stack logs | `docker compose -p cicd-staging logs -f api worker` |

---

## 🕰️ v1 history

Lessons from v1 that shaped v2:

- **GHCR auth**: a PAT was tried for pulls before confirming the package was
  public. v2 keeps anonymous pulls (set the new package public, step 3).
- **Trivy findings from tooling**: `msgpack`/`setuptools` HIGHs came from
  pip's vendored metadata, not the app. Fixed by removing pip/setuptools from
  the runtime image rather than weakening the gate. v2 keeps this.
- **Self-hosted runner on a public repo**: flagged as a risk in v1; removed
  entirely in v2 by switching to pull-based deploys.
