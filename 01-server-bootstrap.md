# 01 — Server bootstrap

Goal: get a vanilla Ubuntu 24.04 box to a known good baseline before doing anything app-specific.

## 1. Provision

Pick a provider, region close to your users, 4–8 GB RAM minimum (web framework builds eat RAM). Tested on OVH `vps-2024-le-2` (8 GB / 2 vCPU / 80 GB SSD). Hetzner `CPX21`/`CPX31` and DigitalOcean `s-2vcpu-4gb` work too.

At provisioning time:

- Image: **Ubuntu 24.04 LTS** (server, no GUI).
- Authentication: paste your SSH public key in the provider UI. Disable password login.
- Optional: enable provider-side daily snapshots (cheap insurance; ~20 % of VPS cost).
- Note the public IPv4 + IPv6.

## 2. First SSH

From your laptop:

```bash
ssh ubuntu@<IPV4>
```

If the provider gave you `root`-only access, log in as root, create the deploy user (next step), then never use root SSH again.

## 3. Hostname, timezone, locale

```bash
sudo hostnamectl set-hostname <PROJECT>-prod-1
grep -qF '127.0.1.1 <PROJECT>-prod-1' /etc/hosts || \
    echo "127.0.1.1 <PROJECT>-prod-1" | sudo tee -a /etc/hosts

sudo timedatectl set-timezone UTC          # keep server clocks in UTC, render in app
timedatectl                                 # verify

sudo locale-gen en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8
```

`timedatectl` should show `System clock synchronized: yes` and `NTP service: active`. Ubuntu 24.04 ships `systemd-timesyncd` enabled — leave it alone.

## 4. Apt update + base tools

```bash
sudo apt update
sudo apt -y full-upgrade
sudo apt -y install \
    curl wget git ca-certificates gnupg lsb-release \
    htop ncdu jq unzip vim less bash-completion \
    ufw fail2ban
sudo apt -y autoremove --purge
```

`htop`, `ncdu`, `jq` are quality-of-life tools you will want during incidents.

## 5. Reboot if a new kernel was installed

```bash
[ -f /var/run/reboot-required ] && sudo reboot
```

Wait 60 s and reconnect. Confirm:

```bash
uname -r           # should be the latest 6.8.0-* installed by step 4
uptime             # fresh
```

## 6. Enable unattended security upgrades + auto-reboot

```bash
sudo apt -y install unattended-upgrades
# non-interactive equivalent of `dpkg-reconfigure -plow` + accepting the default "yes"
# (the -plow variant opens a debconf dialog and hangs in sessions without a terminal)
echo 'unattended-upgrades unattended-upgrades/enable_auto_updates boolean true' | \
    sudo debconf-set-selections
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
```

Add a local override so the box reboots itself when a kernel update needs it:

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local <<'EOF'
// Local overrides for unattended-upgrades.
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
EOF
```

`Automatic-Reboot-Time` is a **time of day only — there is no day-of-week option**. `apt-daily-upgrade.timer` runs every day, so if a kernel update lands on a Tuesday the box reboots at 04:00 Tuesday. Plan long-running night jobs around 04:00 *every* night, not just Sunday.

By default unattended-upgrades only applies Ubuntu's own security pocket. The Caddy and Docker apt repos added later (`06`, `04`) are **not** covered, which would leave the internet-facing proxy unpatched forever. Add Caddy — it terminates TLS for the public internet and a package upgrade restarts one service in about a second:

```bash
sudo tee /etc/apt/apt.conf.d/53unattended-upgrades-thirdparty <<'EOF'
// Auto-upgrade Caddy (dl.cloudsmith.io): internet-facing, cheap to restart.
//
// docker-ce (download.docker.com) is deliberately NOT here. Live restore keeps
// containers running only across *patch* releases (YY.MM.x); across a minor bump
// the daemon may fail to reattach to running containers, and then it cannot manage
// them until they are stopped by hand. Not a thing to discover from an unattended
// 04:00 upgrade — Docker is upgraded deliberately instead, see 04 section 4.
Unattended-Upgrade::Origins-Pattern {
    "site=dl.cloudsmith.io";
};
EOF
```

Residual risk of the Caddy line: if an upgrade ever restarts Caddy against a config it rejects, the site stays down until someone notices. That is what the outside-in uptime check in `07` §1 is for.

Verify the timer is running:

```bash
systemctl list-timers apt-daily-upgrade.timer
```

You should see a `Next` value within 24 h. Once `06` is done, confirm the extra origin is picked up:

```bash
sudo unattended-upgrade --dry-run -d 2>&1 | grep -A12 'Allowed origins'
```

## 7. Sanity checks before continuing

```bash
free -h            # confirm RAM matches plan
df -h /            # > 50 GB free expected on a fresh 80 GB image
ss -tlnp           # only sshd should be listening on 0.0.0.0
journalctl -p err -b --no-pager | tail -20   # any boot errors?
```

Move to `02-security-hardening.md`.
