# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A documentation-only playbook (Markdown only — no code, no build, no tests) for bringing up a production single-VPS stack on Ubuntu 24.04: Docker Compose app behind Caddy with a Cloudflare Origin Cert, UFW + fail2ban, swap + sysctl tuning, restic→R2 backups, unattended-upgrades. Modeled on the live `cyanship.com` server. Every command is real — taken from or directly derived from a working production box.

There is no toolchain. Edits are reviewed by reading; "verification" means running the embedded shell commands on a real VPS, not in CI.

## File ordering is the contract

Files are numbered and meant to be read/applied in order:

```
README.md                  index, target stack, placeholders, preflight
01-server-bootstrap.md     provision, hostname, NTP, base packages, unattended-upgrades
02-security-hardening.md   non-root sudo, sshd drop-in, UFW, fail2ban, secret perms
03-swap-and-tuning.md      swapfile, sysctl (swappiness, inotify, somaxconn), journald caps
04-docker.md               docker-ce from upstream apt, daemon.json, prune crons
05-app-deploy.md           clone to /opt/<PROJECT>, .env, compose healthchecks, bring up
06-caddy-cloudflare.md     Cloudflare DNS, Caddy install, Origin Cert, Caddyfile, headers
07-monitoring.md           outside-in uptime, journalctl/docker commands, optional Netdata/ctop
08-backups.md              restic → Cloudflare R2, nightly cron, retention 7d/4w/6m, restore drill
99-runbook.md              incident playbooks (5xx, OOM, disk full, locked-out SSH, key compromise, …)
```

When editing one file, check the ones it references — `99-runbook.md` cross-references almost every earlier file, and `08-backups.md` assumes the paths created in `05`/`06`. Cross-file consistency matters more than per-file polish.

## Per-file shape (keep this when editing)

Every numbered guide follows the same structure. Preserve it:

1. **Goal** — one-paragraph purpose.
2. Numbered steps. Each step: short prose explaining *why*, then exact commands inside fenced bash blocks, then a verification command with expected output.
3. **Notes / Why these headers / What is NOT in this backup** — caveats and "things that bit us" callouts at the end.
4. A trailing "Move to `0X-…md`" pointer.

Commands assume you are SSH'd into the VPS as `<USER>` (sudo capable). Heredocs use `sudo tee` for root-owned files. Never invent commands — if a command is added, it must be one that has actually been run on a real box.

## Placeholders are load-bearing

The README defines a fixed set of `<UPPERCASE>` placeholders that are referenced verbatim across every file:

- `<DOMAIN>`, `<EMAIL>`, `<USER>`, `<PROJECT>`
- `<R2_ACCOUNT_ID>`, `<R2_ACCESS_KEY_ID>`, `<R2_SECRET_ACCESS_KEY>`
- `<GITHUB_REPO>`, `<IPV4>`, `<IPV6>`

Rules when editing:

- Never replace a placeholder with a concrete value (e.g. don't write `cyanship` for `<PROJECT>`). The whole repo must remain reusable on any project.
- If a new placeholder is needed, add it to the README table first, then use it consistently everywhere.
- Paths embed `<PROJECT>` (`/opt/<PROJECT>`, `/etc/restic/<PROJECT>.env`, `/usr/local/sbin/<PROJECT>-backup.sh`, `/var/log/<PROJECT>-backup.log`, container names like `<PROJECT>-redis-1`). Keep this naming consistent — the runbook and backup script depend on it.

## Recurring patterns to keep stable

- **Liveness check** (in README, top of `99-runbook.md`, end of `07`): a three-line `curl` + `docker ps` + `systemctl is-active caddy docker fail2ban ufw`. If you change one copy, update the others.
- **Caddyfile lives in the repo, symlinked to `/etc/caddy/Caddyfile`** so `git pull` updates the proxy config. Don't propose `/etc/caddy/Caddyfile` as the canonical home.
- **Caddy uses a Cloudflare Origin Cert (15 yr), not Let's Encrypt.** Cloudflare runs in **Full (strict)** mode. Don't add ACME / LE renewal logic. `06` §3 seeds the cert/key files with `install … /dev/null …`, i.e. it *truncates* — disaster recovery (`08` §10) installs Caddy from `06` §2 and then skips §3 entirely. Keep those two cross-references in sync.
- **Web container publishes on `127.0.0.1:3000` only**, never `0.0.0.0`. Caddy proxies to it. Comments throughout the playbook explain that Docker bypasses UFW for `0.0.0.0` published ports — preserve that warning if you touch `04` or `05`.
- **Backup target paths** in `08` (`/opt/<PROJECT>/.env`, `/opt/<PROJECT>/compose.yaml`, `/opt/<PROJECT>/Caddyfile`, `/etc/caddy`, `/etc/ssh/sshd_config*`, `/etc/ufw`, `/etc/fail2ban/jail.local`, `/etc/fail2ban/jail.d`, `/etc/docker/daemon.json`, `/etc/apt/apt.conf.d/5{2,3}unattended-upgrades-*`, `/usr/local/sbin/<PROJECT>-backup.sh`, `/etc/cron.d/<PROJECT>-backup`) are the contract that disaster recovery (`08 §10`) depends on — the last two make the backup pipeline itself part of what a recovered box gets back. Adding a config file elsewhere on the system means adding it here too.
- **Compose v2 file is `compose.yaml`** (not `docker-compose.yml`). `05` documents the resolution order — keep it.
- **Only Caddy auto-upgrades.** `01` §6 adds `site=dl.cloudsmith.io` to unattended-upgrades; `download.docker.com` is deliberately excluded because live restore only spans patch releases. Docker upgrades are a manual step (`04` §4). Don't "simplify" by adding docker-ce back.
- **Guards are `if` blocks, not comments.** Any step whose next command is destructive if a precondition failed (firewall deletes, `mkswap`, restoring over a volume) must enforce the check in shell, and its failure branch must print something. A check that prints nothing on failure reads as success at 3am.
- **`ufw status` renders the rule files, not the live kernel state.** After anything that rewrites `/etc/ufw` (notably a restic restore), `sudo ufw reload` is required, and the honest verification is an external `curl --resolve` against the origin.
- **Time/cron windows are deliberate**: backup 03:15 UTC daily (`forget --prune` runs *every* night; Sunday only adds `restic check`), unattended-upgrade reboot at 04:00 **on any night a reboot is pending** — `Automatic-Reboot-Time` takes no day-of-week, so never describe it as a Sunday-only window — image prune 05:00 Sun, buildx prune 05:30 Sun. Don't introduce conflicts: nothing may overlap 04:00 on *any* night. The backup script's unconditional `restic unlock` covers the residual overrun risk.

## When adding a new step

- Add it as a new numbered section inside the relevant file, not a new top-level file (numbering is stable).
- Include the *why* (one or two sentences), the exact command, and a verification command.
- If the new step changes paths or service names referenced elsewhere, update `99-runbook.md` and `08-backups.md` too.
- Don't introduce dependencies on tools not already installed in `01` step 4 (`curl wget git ca-certificates gnupg lsb-release htop ncdu jq unzip vim less bash-completion ufw fail2ban`) without adding the install line.
