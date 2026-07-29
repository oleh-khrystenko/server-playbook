# 08 — Backups

Goal: nightly off-site backup of everything you can't reconstitute from `git pull` + provider dashboards: `.env`, TLS keys, system configs, Redis state, MongoDB Atlas dump. Target RPO 24 h, RTO ~30 min on a fresh VPS.

Tool: [restic](https://restic.net/) → Cloudflare R2 (S3-compatible). Backblaze B2 or AWS S3 work identically — only the endpoint URL changes.

## 1. R2 bucket + API token

In Cloudflare dashboard:

1. **R2 → Create bucket** → `<PROJECT>-backups`. Default region is fine. Object lifecycle: optional, e.g. "Abort multipart uploads after 1 day".
2. **R2 → Manage R2 API Tokens → Create API token**:
   - Permissions: **Object Read & Write**.
   - Bucket: limit to `<PROJECT>-backups` only.
   - Save the **Access Key ID**, **Secret Access Key**, and **Account ID** (shown in the R2 sidebar).

## 2. Install restic

```bash
sudo apt -y install restic
restic version           # should be 0.16+
```

## 3. Repo password

```bash
# the guard matters: re-running this must never rotate the password of an
# already-initialised repo — that would make every existing snapshot unreadable
sudo test -s /root/.restic-password || \
    openssl rand -base64 48 | sudo tee /root/.restic-password > /dev/null
sudo chmod 600 /root/.restic-password
```

**Print this password and store it somewhere off-server (password manager, sealed envelope).** Lose it and the backup is unrecoverable, even with R2 access.

## 4. Restic config file

```bash
sudo install -d -m 700 -o root -g root /etc/restic
sudo tee /etc/restic/<PROJECT>.env <<'EOF'
RESTIC_REPOSITORY=s3:https://<R2_ACCOUNT_ID>.r2.cloudflarestorage.com/<PROJECT>-backups
RESTIC_PASSWORD_FILE=/root/.restic-password
AWS_ACCESS_KEY_ID=<R2_ACCESS_KEY_ID>
AWS_SECRET_ACCESS_KEY=<R2_SECRET_ACCESS_KEY>
EOF
sudo chmod 600 /etc/restic/<PROJECT>.env
```

## 5. Initialise the repo (one-time)

```bash
sudo bash -c 'set -a; . /etc/restic/<PROJECT>.env; set +a; restic init'
sudo bash -c 'set -a; . /etc/restic/<PROJECT>.env; set +a; restic snapshots'
```

## 6. Backup script

Save as `/usr/local/sbin/<PROJECT>-backup.sh`:

```bash
#!/usr/bin/env bash
# <PROJECT>-backup.sh — daily backup of secrets, configs, Redis state, and MongoDB Atlas
# dump to a restic repo on Cloudflare R2.
# Repo + R2 credentials live in /etc/restic/<PROJECT>.env.
#
# MongoDB Atlas free tier (M0) does not provide provider-side backups, so we self-dump
# via `mongodump` (mongo:7 image) on every run. On paid tiers, Atlas provides snapshot
# backups — you can drop the mongodump section.

set -euo pipefail

LOG=/var/log/<PROJECT>-backup.log
exec >> "$LOG" 2>&1
echo
echo "===== $(date -u +%FT%TZ) backup start ====="

ENV_FILE=/etc/restic/<PROJECT>.env
APP_ENV=/opt/<PROJECT>/.env

if [ ! -r "$ENV_FILE" ]; then
    echo "FATAL: $ENV_FILE missing or unreadable" >&2
    exit 1
fi
set -a
. "$ENV_FILE"
set +a

# Clear any stale lock left by an interrupted previous run (e.g. reboot mid-prune).
# Safe on this stack: this host is the repo's only writer.
restic unlock

REDIS_CONTAINER=<PROJECT>-redis-1
REDIS_VOL=/var/lib/docker/volumes/<PROJECT>_redis_data/_data
STAGE=$(mktemp -d -t <PROJECT>-backup-XXXXXX)
cleanup() { rm -rf "$STAGE"; }
trap cleanup EXIT

# 1. Trigger Redis BGSAVE and snapshot the dump
if docker ps --format '{{.Names}}' | grep -qx "$REDIS_CONTAINER"; then
    LAST_BEFORE=$(docker exec "$REDIS_CONTAINER" redis-cli LASTSAVE | tr -d '\r\n')
    docker exec "$REDIS_CONTAINER" redis-cli BGSAVE > /dev/null
    for i in $(seq 1 30); do
        sleep 1
        LAST_NOW=$(docker exec "$REDIS_CONTAINER" redis-cli LASTSAVE | tr -d '\r\n')
        if [ "$LAST_NOW" != "$LAST_BEFORE" ]; then
            echo "redis: BGSAVE complete after ${i}s"
            break
        fi
        [ "$i" = "30" ] && echo "redis: BGSAVE timeout after 30s — continuing" >&2
    done
    mkdir -p "$STAGE/redis"
    cp "$REDIS_VOL/dump.rdb" "$STAGE/redis/" 2>/dev/null || echo "redis: no dump.rdb yet"
    [ -d "$REDIS_VOL/appendonlydir" ] && cp -r "$REDIS_VOL/appendonlydir" "$STAGE/redis/"
fi

# 2. MongoDB Atlas dump (skip if MONGODB_URI absent)
if [ -r "$APP_ENV" ]; then
    MONGODB_URI=$(grep -E '^MONGODB_URI=' "$APP_ENV" | head -1 | cut -d= -f2-)
    MONGODB_URI=${MONGODB_URI%\"}; MONGODB_URI=${MONGODB_URI#\"}
    MONGODB_URI=${MONGODB_URI%\'}; MONGODB_URI=${MONGODB_URI#\'}
fi
if [ -n "${MONGODB_URI:-}" ]; then
    mkdir -p "$STAGE/mongo"
    if docker run --rm \
        -v "$STAGE/mongo:/dump" \
        -e "MONGODB_URI=$MONGODB_URI" \
        mongo:7 \
        sh -c 'mongodump --uri="$MONGODB_URI" --out=/dump --quiet' \
        2>&1 | sed 's/^/mongo: /'
    then
        echo "mongo: dump complete ($(du -sb "$STAGE/mongo" | cut -f1) bytes)"
    else
        echo "mongo: mongodump FAILED — continuing" >&2
        rm -rf "$STAGE/mongo"
    fi
fi

# 3. Paths to back up (skip missing ones)
PATHS=()
for p in \
    /opt/<PROJECT>/.env \
    /opt/<PROJECT>/compose.yaml \
    /opt/<PROJECT>/Caddyfile \
    /etc/caddy \
    /etc/ssh/sshd_config \
    /etc/ssh/sshd_config.d \
    /etc/ufw \
    /etc/fail2ban/jail.local \
    /etc/fail2ban/jail.d \
    /etc/docker/daemon.json \
    /etc/apt/apt.conf.d/52unattended-upgrades-local \
    /etc/apt/apt.conf.d/53unattended-upgrades-thirdparty \
    /usr/local/sbin/<PROJECT>-backup.sh \
    /etc/cron.d/<PROJECT>-backup \
    "$STAGE/redis" \
    "$STAGE/mongo"; do
    [ -e "$p" ] && PATHS+=("$p")
done

# 4. Backup
restic backup \
    --tag <PROJECT> \
    --tag scheduled \
    --host "$(hostname -s)" \
    "${PATHS[@]}"

# 5. Forget + prune
restic forget --group-by host,tags \
    --tag <PROJECT> \
    --keep-daily 7 \
    --keep-weekly 4 \
    --keep-monthly 6 \
    --prune

# 6. Weekly integrity check (Sunday UTC, 5% sampled)
DOW=$(date -u +%u)
[ "$DOW" = "7" ] && restic check --read-data-subset=5%

echo "===== $(date -u +%FT%TZ) backup ok ====="
```

Make executable and own:

```bash
sudo chown root:root /usr/local/sbin/<PROJECT>-backup.sh
sudo chmod 750 /usr/local/sbin/<PROJECT>-backup.sh
```

## 7. Cron

```bash
sudo tee /etc/cron.d/<PROJECT>-backup <<'EOF'
# <PROJECT> daily backup → R2 via restic
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""
15 3 * * * root /usr/local/sbin/<PROJECT>-backup.sh
EOF
```

03:15 UTC gives the backup ~45 min before the 04:00 unattended-upgrade reboot window; the docker prunes run after it (05:00/05:30, see `04`). That reboot window is **nightly**, not Sunday-only (`Automatic-Reboot-Time` in `01` takes no day-of-week), and so is the risky part of the backup: `forget --prune` runs **every night** (step 5 of the script) — only the `restic check` is Sunday-only, which just makes Sunday's run the longest. Any night's prune can therefore be cut short by a reboot. That is exactly why the `restic unlock` at the top of the script is unconditional: it clears the stale lock on the next run whatever night it happened.

Optional: ping a Healthchecks.io URL after the backup finishes successfully — append to the script:

```bash
curl -fsS -m 10 --retry 3 https://hc-ping.com/<UUID> > /dev/null 2>&1 || true
```

## 8. Test it now

```bash
sudo /usr/local/sbin/<PROJECT>-backup.sh
sudo bash -c 'set -a; . /etc/restic/<PROJECT>.env; set +a; restic snapshots --compact'
```

Expected: at least one snapshot listed. Inspect the log if it failed:

```bash
sudo tail -50 /var/log/<PROJECT>-backup.log
```

## 9. Restore drill (do this BEFORE you need it)

In a temp directory:

```bash
mkdir /tmp/restore && cd /tmp/restore
sudo bash -c '
set -a; . /etc/restic/<PROJECT>.env; set +a
restic restore latest --target /tmp/restore --include /opt/<PROJECT>/.env
'
ls -la /tmp/restore/opt/<PROJECT>/
diff /tmp/restore/opt/<PROJECT>/.env /opt/<PROJECT>/.env   # empty = perfect restore
sudo rm -rf /tmp/restore
```

For a Mongo restore drill spin up a throwaway Mongo container and `mongorestore --uri=...`. Don't restore over your live Atlas DB unless the building is on fire.

## 10. Disaster recovery — bring up a new VPS

If the original box is gone. Bare `restic …` commands below assume the env is loaded — wrap them like everywhere else in this file: `sudo bash -c 'set -a; . /etc/restic/<PROJECT>.env; set +a; restic …'`.

1. Stand up a new VPS (same Ubuntu 24.04). Run `01` through `04` from this playbook.
2. Clone the app repo into `/opt/<PROJECT>` exactly as in `05` §1. The backup holds only `.env`/`compose.yaml`/`Caddyfile`, **not the source code** (§11) — without the clone, step 8's `--build` has nothing to build. Clone **before** restoring: `git clone` refuses a non-empty directory. The old deploy key died with the box — generate a fresh one (`05` §1) and add it to GitHub.
3. Install Caddy — **`06` §2 only**. It comes before the restore so the package's default files land first and step 5 overlays them, and so the service exists for step 10. `06` §3 must **never** be re-run here — its `install … /dev/null …` lines create *empty* files, which would truncate the cert and key you are about to restore, and Cloudflare shows the private key exactly once.
4. Install restic, drop in `/etc/restic/<PROJECT>.env` (R2 keys + repo URL) and `/root/.restic-password`.
5. `restic restore latest --target /` (yes, root) — restores `/etc/caddy` (cert, key, the `Caddyfile` symlink), system configs, the backup script + its cron file, and the staged Redis/Mongo dumps under `/tmp/<PROJECT>-backup-*/`; it also overwrites the freshly cloned `compose.yaml`/`Caddyfile` with the known-good production copies and brings back `.env`.
6. Realign and re-apply what the restore just overwrote. Two separate problems: restic brings back the **old box's numeric UIDs** (the new box's `caddy` and even `<USER>` may have different ones, and a `600` file owned by a foreign UID is unreadable), and the running services loaded their configs *before* the restore, so files on disk and behaviour in memory now disagree — including any old-box drift like an `ignoreip` allowlist in fail2ban:

   ```bash
   # ownership
   sudo chown <USER>:<USER> /opt/<PROJECT>/.env /opt/<PROJECT>/compose.yaml /opt/<PROJECT>/Caddyfile
   sudo chown -R caddy:caddy /etc/caddy/tls

   # re-apply restored configs (docker restart is free here — no containers run yet)
   sudo systemctl reload ssh
   sudo systemctl restart fail2ban
   sudo systemctl restart docker
   ```

   ufw and caddy get the same treatment in their own steps (10 and 11) because each needs its own verification.
7. Put the Redis state back **before** the first full start. The primary artefact is **`appendonlydir`**: with `appendonly yes` (this stack's config, `05` §4) redis loads *only* the AOF at startup and **ignores `dump.rdb` completely** — verified on redis 7.0: a volume holding only `dump.rdb` comes up with `DBSIZE 0` and a fresh empty AOF then shadows the data. So the gate below requires the AOF and treats the RDB as secondary:

   ```bash
   cd /opt/<PROJECT>
   docker compose up -d redis && docker compose stop redis    # let compose create the volume
   STAGE_DIR=$(ls -dt /tmp/<PROJECT>-backup-* 2>/dev/null | head -1)
   VOL=/var/lib/docker/volumes/<PROJECT>_redis_data/_data

   # sudo on every test below: the stage dir was created by root's mktemp (mode 700),
   # so a plain [ -d ] from your user always fails and would misreport "no data"
   if [ -n "$STAGE_DIR" ] && sudo test -d "$STAGE_DIR/redis/appendonlydir"; then
       sudo rm -rf "$VOL/appendonlydir"                       # fresh empty AOF would shadow the restored one
       sudo cp -r "$STAGE_DIR/redis/appendonlydir" "$VOL/"
       sudo cp "$STAGE_DIR/redis/dump.rdb" "$VOL/" 2>/dev/null || true   # secondary; fine if absent
       echo "AOF restored from $STAGE_DIR"
   elif [ -n "$STAGE_DIR" ] && sudo test -s "$STAGE_DIR/redis/dump.rdb"; then
       sudo rm -rf "$VOL/appendonlydir"
       sudo cp "$STAGE_DIR/redis/dump.rdb" "$VOL/"
       echo "ONLY dump.rdb in the backup — redis with appendonly yes will IGNORE it."
       echo "Convert it to an AOF first (block below) before moving to step 8."
   else
       echo "NO REDIS DATA RESTORED — stop here, check: restic ls latest | grep redis"
   fi
   ```

   Ownership after these root-owned copies is deliberately **not** fixed here: the official redis image starts as root and its entrypoint chowns everything in `/data` to the `redis` user before dropping privileges (`find . \! -user redis -exec chown redis` + `gosu`). That self-heal disappears the day someone adds a `user:` directive to the redis service — then chown the volume contents yourself.

   The dump.rdb-only conversion (sequence verified end-to-end: RDB loads with AOF off, `CONFIG SET` writes the AOF from live data, the restart keeps it):

   ```bash
   cd /opt/<PROJECT>
   docker compose run --rm -d --name <PROJECT>-rdbload redis redis-server --appendonly no
   sleep 2
   LOADED=$(docker exec <PROJECT>-rdbload redis-cli dbsize)
   if [ "${LOADED:-0}" -gt 0 ]; then
       docker exec <PROJECT>-rdbload redis-cli config set appendonly yes   # writes appendonlydir
       sleep 2
       echo "converted: $LOADED keys now in the AOF"
   else
       echo "ABORT: RDB did not load (dbsize=${LOADED:-none}) — NOT enabling AOF over an empty dataset"
   fi
   docker exec <PROJECT>-rdbload redis-cli shutdown 2>/dev/null || true
   docker rm -f <PROJECT>-rdbload 2>/dev/null || true
   ```

8. `cd /opt/<PROJECT> && docker compose up -d --build`, then confirm the data actually loaded: `docker compose exec redis redis-cli DBSIZE` — a `0` here means redis started without the restored AOF: re-check step 7, in particular whether you hit the dump.rdb-only case and skipped the conversion.
9. Mongo — usually **skip this step**. Atlas is managed and survives your VPS dying; restoring an older dump over live data is exactly the mistake §9 warns about. Run it only if the Atlas data itself is lost. Self-contained on purpose: `$STAGE_DIR` from step 7 doesn't survive a new terminal, and `mongorestore` isn't installed on the host — the same `mongo:7` image the backup uses does the job:

   ```bash
   STAGE_DIR=$(ls -dt /tmp/<PROJECT>-backup-* 2>/dev/null | head -1)
   # sudo test: the stage dir is root-only, mode 700 — see step 7
   if [ -z "$STAGE_DIR" ] || ! sudo test -d "$STAGE_DIR/mongo"; then
       echo "NO MONGO DUMP IN THE RESTORE — check: restic ls latest | grep mongo"
   else
       MONGODB_URI=$(grep -E '^MONGODB_URI=' /opt/<PROJECT>/.env | head -1 | cut -d= -f2-)
       MONGODB_URI=${MONGODB_URI%\"}; MONGODB_URI=${MONGODB_URI#\"}
       MONGODB_URI=${MONGODB_URI%\'}; MONGODB_URI=${MONGODB_URI#\'}   # same both-quote handling as the backup script
       # --drop: replace collections with the dump's state
       docker run --rm -v "$STAGE_DIR/mongo:/dump" -e "MONGODB_URI=$MONGODB_URI" mongo:7 \
           sh -c 'mongorestore --uri="$MONGODB_URI" --drop /dump'
   fi
   ```
10. Point Caddy at the restored config — the cert, key and the `/etc/caddy/Caddyfile → /opt/<PROJECT>/Caddyfile` symlink all came back in step 5, so there is nothing to paste. First prove caddy can actually read its key (ownership was realigned in step 6) — the same check `06` §4 uses; skip it and this surfaces later as an unexplained TLS handshake failure:

    ```bash
    sudo -u caddy test -r /etc/caddy/tls/origin-key.pem && echo "key readable" || echo "STOP: caddy cannot read its key"

    sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
    sudo systemctl reload caddy
    ```

11. Reload the firewall — this one is quietly dangerous. restic puts `/etc/ufw/*` back, but the kernel is still enforcing what `02` §3 loaded on *this* box (80/443 open to the world). `ufw status` renders the restored **files**, so it will show your locked-down ruleset while the live firewall is still wide open:

    ```bash
    sudo ufw reload
    sudo ufw status verbose
    ```

    Then verify against real behaviour rather than config — from your laptop, not the server:

    ```bash
    curl -sk --resolve "<DOMAIN>:443:<IPV4>" https://<DOMAIN>/ -o /dev/null -w "%{http_code}\n" --max-time 8
    ```

    `000` = origin locked to Cloudflare. `200` = reachable from anywhere: correct if you never applied `06` §7, a hole if you did.

12. Update the DNS A/AAAA records in Cloudflare to the new IP.

13. Prove the new box backs **itself** up — the script and cron file came back in step 5, but "restored" is not "running", and this is the exact gap that bites hardest: a freshly recovered server that quietly makes no backups looks perfectly healthy:

    ```bash
    ls -la /usr/local/sbin/<PROJECT>-backup.sh /etc/cron.d/<PROJECT>-backup
    sudo /usr/local/sbin/<PROJECT>-backup.sh
    sudo bash -c 'set -a; . /etc/restic/<PROJECT>.env; set +a; restic snapshots --compact' | tail -3
    ```

    The newest snapshot must carry **this box's hostname** and be minutes old. The Healthchecks ping (`07` §1, `§7` above) is the standing alarm for a silent backup stop — but only if you wired it.

14. Reconcile git state. Step 5 overwrote tracked files (`compose.yaml`, `Caddyfile`) inside the clone, so if production ran anything uncommitted, the tree is now dirty — and the standard update flow (`git pull`, `05` "Updating later") will refuse to run until someone deals with it, probably in a hurry:

    ```bash
    cd /opt/<PROJECT>
    git status --short               # expect "M compose.yaml" / "M Caddyfile" at most
    git diff compose.yaml Caddyfile  # what production ran vs what the repo says
    ```

    Empty diff: nothing to do. Non-empty: the old box ran config that never got committed — decide once, now. Either commit the restored state as the truth (`git add compose.yaml Caddyfile && git commit -m "restore: production config from backup"`, push it), or discard it in favour of the repo (`git checkout -- compose.yaml Caddyfile`, then `docker compose up -d --build` and `sudo systemctl reload caddy` to actually run what you just chose). Don't leave the tree dirty.

Test this once a quarter on a throwaway VPS. RTO target: 30 min from clean image to live `200`.

## 11. What is NOT in this backup

- The git repo itself — recover with `git clone` from GitHub.
- Docker images — recover with `docker compose up -d --build`.
- MongoDB Atlas (if you're on a paid tier with provider snapshots) — verify in the Atlas dashboard, then optionally drop the mongodump section.
- Cloudflare R2 stored objects — that's product data; back it up separately or rely on R2's own durability (11 nines).

Move to `99-runbook.md`.
