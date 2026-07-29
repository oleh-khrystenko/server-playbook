# 02 — Security hardening

Goal: shrink the attack surface to "key-only SSH on 22 + Caddy on 80/443". Default-deny everything else. Fail2ban absorbs brute force noise.

## 1. Non-root sudo user

If your provider gave you only `root`, create the deploy user:

```bash
sudo adduser --disabled-password --gecos "" <USER>
sudo usermod -aG sudo <USER>
sudo install -d -m 700 -o <USER> -g <USER> /home/<USER>/.ssh
echo "<your-ssh-pubkey>" | sudo tee /home/<USER>/.ssh/authorized_keys
sudo chmod 600 /home/<USER>/.ssh/authorized_keys
sudo chown <USER>:<USER> /home/<USER>/.ssh/authorized_keys
```

Now set the password — still from THIS (root / NOPASSWD) session: `--disabled-password` means `<USER>` has none, and sudo asks for it, so from inside `<USER>`'s own session `sudo passwd` would prompt for the very password that doesn't exist yet. **Run this line on its own**, not pasted as part of a bigger block — `passwd` stops and reads input, and anything pasted after it gets consumed as the password:

```bash
sudo passwd <USER>
```

Test from a second terminal — the login **and** the escalation, before leaving the root session:

```bash
ssh <USER>@<IP>
sudo -v        # must prompt for the password you just set, then succeed
```

Only proceed once both work.

If the provider already created `ubuntu` with NOPASSWD sudo (cloud-init default), keep that — works fine, with one addition: cloud images ship that account **passwordless** too, so run `sudo passwd ubuntu` anyway. NOPASSWD covers sudo, but the provider web console still wants a password — skip this and path 1 of the lockout recovery (`99-runbook.md` §D) silently disappears, leaving rescue mode as the only way back in.

Be precise about what this password is — it is *not* "console-only". It's the account password: `sudo` asks for exactly it on every privilege escalation (cloud-init's NOPASSWD `ubuntu` is the exception), and it doubles as the provider-web-console login — without it no account can pass the console prompt (root is locked) and rescue mode (`99-runbook.md` §D) becomes the only lockout recovery. What it is **not** usable for is SSH: §2 disables password auth over the network. One password gating every admin action on the box: password-manager grade, not a throwaway.

## 2. Lock down sshd

The drop-in mechanism is the right way to override the system default — never edit `/etc/ssh/sshd_config` directly (apt upgrades will clobber it).

`PasswordAuthentication no` is set here explicitly. Some provider images ship it enabled and only cloud-init's key setup happens to turn it off — don't rely on that; enforce it.

```bash
sudo tee /etc/ssh/sshd_config.d/01-hardening.conf <<'EOF'
# Local hardening overrides. Loaded before 50-cloud-init.conf and 60-cloudimg-settings.conf
# (sshd uses the first occurrence of each directive).
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

sudo sshd -t                       # syntax check; must be silent
sudo systemctl reload ssh
```

**Critical:** keep your existing SSH session open. Open a *second* terminal and confirm you can still log in. If you can, only then close the first.

Verify directives are active:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries|logingracetime|clientaliveinterval|clientalivecountmax)'
```

Expected:

```
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
maxauthtries 3
logingracetime 30
clientaliveinterval 300
clientalivecountmax 2
```

## 3. UFW firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp     comment 'SSH'
sudo ufw allow 80/tcp     comment 'HTTP (Caddy)'
sudo ufw allow 443/tcp    comment 'HTTPS (Caddy)'
sudo ufw --force enable
sudo ufw status verbose
```

If you ever change the SSH port, **add the new rule before** removing 22/tcp.

Note: Docker bypasses UFW by default for published ports (it inserts its own iptables/nftables rules in the `DOCKER` chain). On this stack we only publish to `127.0.0.1`, so it doesn't matter — but if you later expose container ports on `0.0.0.0`, you must lock them down inside the compose file (`ports: - "127.0.0.1:PORT:PORT"`) or use [`ufw-docker`](https://github.com/chaifeng/ufw-docker).

Note 2: these rules leave 80/443 open to the entire internet. Cloudflare in front does **not** hide the origin from someone who already knows the IP — the optional lockdown to Cloudflare's ranges is in `06-caddy-cloudflare.md` §7 (do it after Caddy works end-to-end).

## 4. fail2ban

`apt install fail2ban` from step 01 already enables the `sshd` jail with default banaction `ufw`. Verify:

```bash
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status sshd
```

Optional but recommended: add a `recidive` jail that bans repeat offenders for a week, and bump the default ban to 1h:

```bash
sudo tee /etc/fail2ban/jail.local <<'EOF'
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend  = systemd

[sshd]
enabled  = true

[recidive]
enabled  = true
bantime  = 1w
findtime = 1d
maxretry = 5
EOF

sudo systemctl restart fail2ban
sudo fail2ban-client status
```

## 5. Secrets / config file permissions

The application `.env` (created later, in `05-app-deploy.md` §2) will hold every API key the app uses (Stripe, JWT secrets, etc.). It must be `0600` and owned by the user that owns the app directory. The rule — applied in `05` when the file appears, re-checked here on any revisit:

```bash
# once /opt/<PROJECT>/.env exists (from 05 onwards):
sudo chmod 600 /opt/<PROJECT>/.env
sudo chown <USER>:<USER> /opt/<PROJECT>/.env
ls -la /opt/<PROJECT>/.env       # -rw------- 1 <USER> <USER>
```

Same rule for any `*.env`, `*.key`, TLS private keys, and restic password files. World-readable secrets are the most common mistake — `find` can audit. Not-yet-created directories are skipped by the loop (not by silencing stderr — a suppressed error would make a broken audit look like a clean one), and the trailing line separates "ran and found nothing" from "never ran":

```bash
for d in /opt /etc/caddy /etc/restic /root; do
    [ -d "$d" ] || continue
    sudo find "$d" -type f \
        \( -name '*.env' -o -name '*.key' -o -name '*-key.pem' \
           -o -name 'origin-key.pem' -o -name '.restic-password' \) \
        -not -perm 600 -not -perm 400 -ls
done
echo "audit done — any line above it is a badly-permissioned secret"
```

## 6. Sudo policy sanity

Confirm only your deploy user has sudo:

```bash
getent group sudo
```

Should list only `<USER>` (cloud-init may also list `ubuntu` — fine). Remove anything unexpected with `sudo gpasswd -d <name> sudo`.

## 7. Verification

```bash
# SSH config
sudo sshd -T | grep -E 'passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication'
# expected: passwordauthentication no, kbdinteractiveauthentication no, pubkeyauthentication yes

# Firewall
sudo ufw status

# fail2ban
sudo fail2ban-client status sshd

# Listening ports — should be only 22, 53 (systemd-resolved, localhost), nothing else yet
ss -tlnp
```

Move to `03-swap-and-tuning.md`.
