# 06 — Caddy + Cloudflare

Goal: Caddy on the host, Cloudflare in front. TLS terminated by Caddy with a Cloudflare *Origin Certificate* (15 years, no Let's Encrypt rate limits, no LE renewal logic to babysit). Cloudflare proxy mode = "Full (strict)".

## 1. DNS in Cloudflare

In the Cloudflare dashboard for `<DOMAIN>`:

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | @ | `<IPV4>` | proxied (orange cloud) |
| AAAA | @ | `<IPV6>` | proxied |
| CNAME | www | `<DOMAIN>` | proxied |

SSL/TLS → Overview → set to **Full (strict)**. `Always Use HTTPS` ON, `Automatic HTTPS Rewrites` ON, `Min TLS Version` 1.2.

## 2. Install Caddy

Install the package **before** placing the Origin Certificate — the `caddy` user and group that own the TLS files in §3 are created by this package.

```bash
sudo apt -y install debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | \
    sudo gpg --dearmor --yes -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | \
    sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt -y install caddy

sudo systemctl status caddy --no-pager   # active+enabled by default
caddy version
```

## 3. Cloudflare Origin Certificate (issued once, valid 15 years)

In the Cloudflare dashboard: **SSL/TLS → Origin Server → Create Certificate**.

- Hostnames: `<DOMAIN>` and `*.<DOMAIN>`
- Validity: **15 years**
- Click "Create"

Two text blobs are shown (`origin.pem` and `origin-key.pem`). Copy them now — `origin-key.pem` is shown only once.

On the server (the `caddy` user exists because of §2 — keep that order):

> **Skip this whole section when restoring from backup** (`08` §10). The two `install … /dev/null …` lines below create *empty* files — run against a restored `/etc/caddy/tls`, they truncate the cert and key, and Cloudflare shows the private key only once.

```bash
sudo install -d -m 750 -o caddy -g caddy /etc/caddy/tls
sudo install -m 600 -o caddy -g caddy /dev/null /etc/caddy/tls/origin.pem
sudo install -m 600 -o caddy -g caddy /dev/null /etc/caddy/tls/origin-key.pem
```

Paste the two blobs in. From an **interactive terminal**, use the editor — a heredoc typed interactively is saved, private key included, into `~/.bash_history`, where it outlives every rotation:

```bash
sudo vim /etc/caddy/tls/origin.pem        # paste the cert (BEGIN CERTIFICATE … END)
sudo vim /etc/caddy/tls/origin-key.pem    # paste the private key (BEGIN PRIVATE KEY …)
```

From a **non-interactive session** (automation — writes no shell history), use heredocs; `tee > /dev/null` keeps the `600` perms set above:

```bash
sudo tee /etc/caddy/tls/origin.pem > /dev/null <<'EOF'
-----BEGIN CERTIFICATE-----
…paste the certificate body here…
-----END CERTIFICATE-----
EOF

sudo tee /etc/caddy/tls/origin-key.pem > /dev/null <<'EOF'
-----BEGIN PRIVATE KEY-----
…paste the private key here…
-----END PRIVATE KEY-----
EOF
```

Verify:

```bash
# the pair matches
sudo bash -c 'diff <(openssl x509 -in /etc/caddy/tls/origin.pem -pubkey -noout) \
                   <(openssl pkey -in /etc/caddy/tls/origin-key.pem -pubout)'
# empty diff = OK

# validity
sudo openssl x509 -in /etc/caddy/tls/origin.pem -noout -dates -subject -issuer
```

## 4. Caddyfile

The cleanest layout: keep the canonical Caddyfile **inside the repo** (`/opt/<PROJECT>/Caddyfile`) so it's versioned, and symlink `/etc/caddy/Caddyfile → /opt/<PROJECT>/Caddyfile` so Caddy reads from the repo. Any `git pull` automatically updates the proxy config; one `caddy reload` applies it.

Repo file (`/opt/<PROJECT>/Caddyfile`):

```caddy
<DOMAIN> {
    reverse_proxy 127.0.0.1:3000

    tls /etc/caddy/tls/origin.pem /etc/caddy/tls/origin-key.pem

    encode zstd gzip

    header {
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
        Referrer-Policy strict-origin-when-cross-origin
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
        Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(self)"
        Cross-Origin-Opener-Policy same-origin
        -Server
    }

    log {
        output file /var/log/caddy/<PROJECT>.log {
            roll_size 10mb
            roll_keep 5
        }
    }
}

# Optional: redirect www → apex
www.<DOMAIN> {
    redir https://<DOMAIN>{uri} permanent
    tls /etc/caddy/tls/origin.pem /etc/caddy/tls/origin-key.pem
}
```

Wire up the symlink (after committing the repo file):

```bash
sudo cp -p /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak.$(date +%F)   # safety net
sudo rm /etc/caddy/Caddyfile
sudo ln -s /opt/<PROJECT>/Caddyfile /etc/caddy/Caddyfile

sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl reload caddy
systemctl is-active caddy
```

If `caddy validate` errors, do **not** reload — fix the file first. Restore from `.bak` and try again.

Make sure caddy can read the repo file (the file ships with `0664` ubuntu:ubuntu by default, which is fine; the parent `/opt/<PROJECT>/` must be at least `0755`):

```bash
ls -la /opt/<PROJECT>/Caddyfile
sudo -u caddy test -r /opt/<PROJECT>/Caddyfile && echo OK
```

### Client IPs behind Cloudflare

Every request reaches Caddy from a Cloudflare edge, so `remote_ip` in the access log is a Cloudflare address — the real client sits in the `CF-Connecting-IP` header. To make Caddy trust the edges and log a real `client_ip`, add a global options block at the very top of the Caddyfile:

```caddy
{
    servers {
        trusted_proxies static <paste the space-separated ranges here>
    }
}
```

Generate the range list. The `echo` between the two fetches is load-bearing: `ips-v4` is served **without a trailing newline**, so fetching both lists in one curl glues the last IPv4 and first IPv6 range into a single broken token:

```bash
{ curl -fsS https://www.cloudflare.com/ips-v4; echo; curl -fsS https://www.cloudflare.com/ips-v6; } | tr '\n' ' '; echo
```

Eyeball the output before pasting: it must contain both families — IPv4 ranges *and* IPv6 ones (`2400:…`, `2606:…`) at the end. A silently failed second fetch here only degrades logging, but there's no reason to paste a half-list.

This is a config change like any other in this file — validate (a malformed range fails right here instead of at the next restart) and reload:

```bash
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl reload caddy
```

Re-run the fetch and update the block if Cloudflare's published ranges change.

## 5. Why these headers

- **HSTS** — pin HTTPS for a year. Cloudflare in front does not auto-send HSTS; this is the source.
- **`X-Frame-Options: DENY`** — the legacy clickjacking protection. CSP `frame-ancestors` superseded it; ship both for old browsers.
- **`Referrer-Policy: strict-origin-when-cross-origin`** — modern default. Stops leaking full URLs to third parties.
- **`Permissions-Policy`** — disable browser APIs the app doesn't use (camera, mic, geolocation). Whitelist what you need (`payment=(self)` for Stripe.js).
- **`Cross-Origin-Opener-Policy: same-origin`** — opt into `crossOriginIsolated` posture (needed for some workers). Safe default.
- **`-Server`** — strip the server identity so the response no longer says "Server: Caddy".

`Content-Security-Policy` is intentionally absent — a real CSP needs to be coordinated with the app (Next.js inline scripts, hash/nonce strategy). Add it after measuring with `Content-Security-Policy-Report-Only` first.

## 6. Verification

```bash
curl -sS -o /dev/null -w "%{http_code} ttfb=%{time_starttransfer}s\n" -L --max-time 8 https://<DOMAIN>/
curl -sI https://<DOMAIN>/ | grep -iE 'strict-transport|x-frame|x-content|content-encoding|server'

# direct origin (bypassing Cloudflare) — 200 from ANY IP with the default UFW rules;
# only after §7 "Lock 80/443 to Cloudflare's ranges" do non-Cloudflare clients time out (000)
curl -sk --resolve "<DOMAIN>:443:<IPV4>" https://<DOMAIN>/ -o /dev/null -w "%{http_code}\n"
```

Expected:
- HTTPS via Cloudflare returns `200`.
- HSTS header present, `X-Frame-Options: DENY`, `Content-Encoding: zstd|gzip|br` (depending on client), no `Server: Caddy`.

## 7. Cloudflare WAF + locking the origin (optional but cheap)

In Cloudflare → Security → WAF:
- Enable **OWASP managed ruleset** (free plan).
- Enable **Cloudflare managed ruleset** (paid plans).
- Bot Fight Mode → ON.
- Rate limiting rule for `/api/*` (e.g. 60 req/min/IP) if your stack doesn't already throttle.

These are belt-and-suspenders to the app's own rate-limit logic.

### Lock 80/443 to Cloudflare's ranges

Full (strict) encrypts the path but does **not** hide the origin: anyone who finds `<IPV4>` (DNS history, scanners that read the cert) can hit Caddy directly and skip the WAF and rate limits above. To close that, replace the world-open 80/443 rules with per-range allows:

Same principle as the SSH-port note in `02` §3: add the replacement rules first, verify they landed, and only then remove the originals. The guards below are `if`s rather than "check this before continuing" comments on purpose — a failed `curl` followed by the two deletes takes the site off the internet for everyone, including Cloudflare, until someone SSHes in and puts the rules back.

```bash
# Fetch the two lists SEPARATELY (ips-v4 has no trailing newline — one curl over
# both URLs would glue two ranges) and validate EACH list on its own: DNS has an
# AAAA record, so Cloudflare reaches this origin over IPv6 too — "v4 fetched,
# v6 missing" would lock Cloudflare itself out, and a total-count check misses it.
CF_V4=$(curl -fsS https://www.cloudflare.com/ips-v4)
CF_V6=$(curl -fsS https://www.cloudflare.com/ips-v6)
V4_COUNT=$(echo "$CF_V4" | grep -c '/')
V6_COUNT=$(echo "$CF_V6" | grep -c '/')

if [ "$V4_COUNT" -lt 5 ] || [ "$V6_COUNT" -lt 3 ]; then
    echo "ABORT: fetched $V4_COUNT IPv4 + $V6_COUNT IPv6 ranges — firewall untouched"
else
    CF_COUNT=$((V4_COUNT + V6_COUNT))
    for ip in $CF_V4 $CF_V6; do
        sudo ufw allow proto tcp from "$ip" to any port 80,443 comment 'Cloudflare edge'
    done
    ADDED=$(sudo ufw status | grep -c 'Cloudflare edge')
    if [ "$ADDED" -lt "$CF_COUNT" ]; then
        echo "ABORT: only $ADDED of $CF_COUNT rules landed — leaving 80/443 open"
        echo "       (added Cloudflare allows are harmless; fix, re-run — ufw skips duplicates)"
    else
        sudo ufw delete allow 80/tcp
        sudo ufw delete allow 443/tcp
        echo "locked down: $ADDED Cloudflare ranges allowed, world-open rules removed"
    fi
fi
```

Then verify **behaviour**, not rule listings. From the server itself, through Cloudflare and back — the edge connects back to the origin, so this exercises the new firewall end-to-end:

```bash
curl -sS -o /dev/null -w "via Cloudflare: %{http_code}\n" --max-time 10 https://<DOMAIN>/
```

`200` — Cloudflare still reaches you. Anything else — put the world-open rules back **immediately** and investigate calmly afterwards:

```bash
sudo ufw allow 80/tcp  comment 'HTTP (Caddy)'
sudo ufw allow 443/tcp comment 'HTTPS (Caddy)'
```

Finally, from your laptop, the direct-origin probe from §6 must now print `000`.

Trade-off: Cloudflare's ranges (https://www.cloudflare.com/ips/) change rarely, but when they do you must re-run the loop or Cloudflare loses the origin. Skip this step if you can't commit to that upkeep — everything else in the playbook works either way.

Move to `07-monitoring.md`.
