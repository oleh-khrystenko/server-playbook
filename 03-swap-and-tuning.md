# 03 — Swap and kernel tuning

Goal: prevent docker-build OOM kills on memory-tight VPSes (any web framework's production build can spike to 2–3 GB), and set sensible journald/sysctl defaults.

## 1. Add a swap file

The target is **total swap**, not "a swapfile exists": 4 GB on an 8 GB VPS, 6 GB on a 4 GB host — the block below derives it from installed RAM so the two never disagree. Plenty of provider images ship their own 256–512 MB swap; that is nowhere near enough for a production build, so it counts toward the total but doesn't satisfy it.

The guard is real code, not a "check this first" comment: `mkswap` against a swap area the kernel is currently using rewrites its header and can take the box down. The `if` makes the block safe to paste whole and safe to re-run, without an `exit` that would drop your SSH session.

```bash
RAM_MB=$(free -m | awk '/^Mem:/ {print $2}')
SWAP_MB=$(free -m | awk '/^Swap:/ {print $2}')
TARGET_MB=4096; [ "$RAM_MB" -lt 6144 ] && TARGET_MB=6144    # ≤4 GB RAM → 6 GB swap, else 4 GB

# mkswap eats one page for its header and free(1) rounds down, so an exactly-4096M
# swapfile reports 4095 — compare with slack, or a correct setup reads as broken
if [ "$SWAP_MB" -ge $((TARGET_MB - 64)) ]; then
    echo "total swap ${SWAP_MB}MB ≥ target ${TARGET_MB}MB — enough, skip to section 2"
elif [ -e /swapfile ]; then
    echo "/swapfile exists but total swap ${SWAP_MB}MB < target ${TARGET_MB}MB — resize deliberately:"
    echo "  sudo swapoff /swapfile && sudo rm /swapfile    # then re-run this block"
else
    # && chain: fstab is only touched after swapon actually succeeded — a failed
    # fallocate (disk full) must not leave fstab pointing at a swapfile that isn't one
    sudo fallocate -l ${TARGET_MB}M /swapfile \
        && sudo chmod 600 /swapfile \
        && sudo mkswap /swapfile \
        && sudo swapon /swapfile \
        && { grep -qF '/swapfile' /etc/fstab || \
             echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab; } \
        && echo "swap online and persisted" \
        || echo "SWAP SETUP INCOMPLETE — fstab untouched; check df -h / and swapon --show"
fi
```

A provider-supplied swap area (often `/swap.img`) is left alone — the new `/swapfile` adds to it, and the kernel uses both.

Verify:

```bash
swapon --show
free -h
```

`Swap` row should show at least 4 GB total (more if the image shipped its own), used 0 B at first.

## 2. sysctl tuning

```bash
sudo tee /etc/sysctl.d/99-app-tuning.conf <<'EOF'
# Prefer keeping pages in RAM; only swap under real pressure.
vm.swappiness = 10

# Higher inotify limits — Next.js / webpack / chokidar will hit the default 8192.
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 1024

# Reasonable file-handle ceiling for a busy proxy + node app.
fs.file-max = 2097152

# TCP — modest tweaks for a public-facing reverse proxy.
net.core.somaxconn = 4096
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
EOF

sudo sysctl --system
```

Verify:

```bash
sysctl vm.swappiness fs.inotify.max_user_watches net.core.somaxconn
```

## 3. Journald limits

By default systemd-journal keeps logs until disk pressure forces rotation, which on a 70 GB VPS means hundreds of MB. Cap it:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/99-size.conf <<'EOF'
[Journal]
SystemMaxUse=500M
SystemKeepFree=1G
SystemMaxFileSize=50M
EOF

sudo systemctl restart systemd-journald
journalctl --disk-usage
```

## 4. Open file limits for the deploy user

Helpful when running heavy node processes outside Docker (rare on this stack, but cheap insurance):

```bash
sudo tee /etc/security/limits.d/99-app.conf <<'EOF'
<USER>  soft  nofile  65536
<USER>  hard  nofile  65536
EOF
```

Effect requires a fresh login session.

## 5. Verification

```bash
free -h | grep -i swap        # Swap: 4.0Gi or more
sysctl vm.swappiness          # vm.swappiness = 10
sysctl fs.inotify.max_user_watches   # 524288
journalctl --disk-usage       # under 500M after a few days
```

Move to `04-docker.md`.
