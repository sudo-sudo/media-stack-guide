# Chapter 08: Security, Remote Access & Operations

> **BLUF:** Staying LAN-only eliminates almost all internet attack surface. When you need remote access, use **Tailscale/WireGuard** first—zero open router ports, works through CGNAT, and covers every app. Back up `/srv/docker/config` and your Compose files safely (never `cp`/`rsync` live SQLite `.db` files), update containers deliberately every few weeks, and always read container logs first when troubleshooting.

---

## 1. Security Baseline

Even on a private home LAN, enforce six habits from day one:

1. **Auth on every app:** Enable built-in logins on all 8 web UIs with unique passwords in a password manager.
2. **Never port-forward admin apps:** Never expose Sonarr, Radarr, Prowlarr, Bazarr, SABnzbd, or qBittorrent directly to the internet. If you ever publish anything publicly over HTTPS, limit it to **Jellyfin** (and optionally **Seerr**).
3. **UPnP off everywhere:** Disable UPnP on your router, in Jellyfin, and in qBittorrent.
4. **Lock down `.env`:** Holds your VPN private key—run `chmod 600 ~/media-stack/.env`, back it up in your password manager, and never commit or paste it publicly.
5. **Host patching & SSH:** Enable `unattended-upgrades` on Ubuntu/Debian (`sudo apt install unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades`) and prefer SSH key auth over passwords.
6. **Know how Docker interacts with `ufw`:** Docker writes directly to `iptables` and **bypasses `ufw` deny rules** for ports declared under `ports:`. On a LAN behind a home router this is fine as long as you do not port-forward; if running a local reverse proxy on the same host, bind backend ports to `127.0.0.1:<port>:<port>`.

---

## 2. Remote Access & Reverse Proxies

### Option A: Private Mesh VPN — Tailscale or WireGuard *(Default Recommendation)*

Install **Tailscale** (free personal tier, WireGuard-based) on the server and on your phone, laptop, or Apple TV. Devices join an encrypted private network with **zero open router ports**, **no domain required**, and full CGNAT traversal.

- **Pros:** 5-minute setup, invisible to public scanners, grants access to Jellyfin, Seerr, `*arr`, and SSH.
- **Cons:** Client devices need Tailscale installed (great for you and tech-savvy family; impractical for a non-technical friend's TV).
- **Alternatives:** Router-native WireGuard (UniFi Teleport, GL.iNet, OPNsense) or self-hosted `wg-easy`.

### Option B: Reverse Proxy + Domain + HTTPS

Buy a domain (~\$10/yr) and put a reverse proxy in front of your services for clean TLS URLs (`https://jellyfin.example.com`) via Let's Encrypt:

| Proxy | Best For | Difficulty | Notes |
|---|---|---|---|
| **Nginx Proxy Manager (NPM)** | GUI preference | Easiest | Point-and-click web UI for hosts & Let's Encrypt certs |
| **Caddy** | Minimal text config | Very easy | 10-line `Caddyfile` with automatic HTTPS |
| **Traefik** | Docker-native automation | Medium–High | Label-based discovery; pairs with `docker-socket-proxy` (avoid mounting raw `/var/run/docker.sock` directly into exposed proxies) |

**Two critical rules:**
- **LAN-only HTTPS (no open ports):** Use a **DNS-01** Let's Encrypt challenge (e.g., Cloudflare DNS API) + local DNS (Pi-hole, AdGuard Home, or router DNS) pointing `*.yourdomain.com` to your server's LAN IP. Combined with Tailscale/WireGuard, you get valid HTTPS URLs everywhere while keeping zero ports exposed.
- **Do not stream Jellyfin over free Cloudflare Tunnels:** High-bitrate video violates Cloudflare's free-tier non-HTML guidelines and risks throttling or account suspension. Use Tailscale/WireGuard or a direct reverse proxy for video.

---

## 3. SQLite-Safe Backups

### What to Back Up
- **Must back up (~50–500 MB):** `/srv/docker/config`, `~/media-stack/docker-compose.yml`, and `~/media-stack/.env`.
- **Usually skip (terabytes):** `/data/media`. If a media HDD fails and you have your Sonarr/Radarr configs, swap the drive, restore `/srv/docker/config`, and re-acquire missing titles. *(Always back up irreplaceable personal files like family photos under the 3-2-1 rule.)*

### Never `cp` or `rsync` Live SQLite Databases

Sonarr, Radarr, Prowlarr, Bazarr, Seerr, and Jellyfin write continuously to SQLite `.db` files. Copying them live risks a silently corrupted backup. Use one of two safe methods:

1. **Built-in scheduled backups (easiest for `*arr`):** Sonarr, Radarr, Prowlarr, and Bazarr generate SQLite-safe `.zip` snapshots under `/srv/docker/config/<app>/Backups/scheduled/`. Sync those zips (plus `docker-compose.yml` and `.env`) offsite via `rclone` or `restic`.
2. **Nightly stop-archive-start script (covers Jellyfin & Seerr too):** ~10 seconds of downtime at 4:00 AM via `cron`:

```bash
#!/usr/bin/env bash
set -euo pipefail

STACK_DIR="$HOME/media-stack"
CONFIG_DIR="/srv/docker/config"
BACKUP_DEST="/mnt/backup-drive/docker-config-backups"
STAMP="$(date +%Y-%m-%d)"

mkdir -p "$BACKUP_DEST"
cd "$STACK_DIR"

# Flush SQLite writes cleanly before archiving
docker compose stop
tar --exclude='jellyfin/cache' -czf "$BACKUP_DEST/media-config-$STAMP.tar.gz" \
    "$CONFIG_DIR" "$STACK_DIR/docker-compose.yml" "$STACK_DIR/.env"
docker compose start

# Retain 14 daily archives
find "$BACKUP_DEST" -name "media-config-*.tar.gz" -mtime +14 -delete
```

*(For zero-downtime backups later, snapshot `.db` files with `sqlite3 "$db" ".backup ..."` before syncing. Test unpacking a backup archive at least once—an untested backup is not a backup.)*

---

## 4. Routine Maintenance

**Update containers every 2–4 weeks:**

```bash
cd ~/media-stack
docker compose pull
docker compose up -d
docker compose ps
docker image prune -f
```

**Monitor storage & disk health:**

```bash
df -h                         # Filesystem capacity
docker system df              # Docker image/layer usage
sudo apt install -y smartmontools
sudo smartctl -H /dev/sda     # Replace /dev/sda with your media drive; expect PASSED
```

---

## 5. Top 10 Troubleshooting Playbook

**First rule of Docker debugging:** Read the logs before guessing—`docker compose logs --tail=80 <service>`.

| # | Symptom | Root Cause | Fix |
|---|---|---|---|
| **1** | `Permission Denied` in `*arr`, SABnzbd, or Seerr logs | Host folder owned by `root` or `PUID`/`PGID` mismatch | `sudo chown -R 1000:1000 /data /srv/docker/config`; verify `.env` matches `id` |
| **2** | Torrents double disk usage or Usenet imports take minutes | Split mounts (`/downloads` vs `/media`) or downloads/media on separate drives/shares | Mount one unified `/data:/data` on one filesystem; confirm with `ls -i` ([Ch. 02](02-linux-and-storage-basics.md)) |
| **3** | Sonarr/Radarr `Unable to connect` to download client | Used `localhost` or wrong service hostname | Use `sabnzbd:8080` and `gluetun:8081` ([Ch. 06](06-servarr-stack.md)) |
| **4** | Browser cannot reach qBittorrent on `:8081` | Invalid `LAN_SUBNET` or Gluetun tunnel down | Check `docker compose logs --tail=50 gluetun`; ensure `LAN_SUBNET` ends in `.0/24` |
| **5** | Gluetun restart loop | Bad WireGuard key, missing `/dev/net/tun`, or provider requires `WIREGUARD_ADDRESSES` | Read `docker compose logs gluetun`—exact error is printed verbatim |
| **6** | Jellyfin buffers or pegs CPU at 100% | Browser playback, PGS/ASS subtitle burn-in, or QSV not active | Test in Jellyfin Media Player / TV app; inspect *Dashboard → Activity → Playback Info*; verify QSV ([Ch. 07](07-jellyfin-guide.md)) |
| **7** | `Bind for 0.0.0.0:8080 failed: port is already allocated` | Port `8080` collision between SABnzbd and qBittorrent | Keep SABnzbd on `8080:8080` and qBittorrent (`gluetun`) on `8081:8081` (`WEBUI_PORT=8081`) |
| **8** | Downloads complete but never import | Category mismatch (`movies` vs `radarr`) or permissions | Hover the orange/yellow icon in Sonarr/Radarr *Activity → Queue* for the exact error |
| **9** | Seerr crashes on startup (`EACCES` on `/app/config`) | Docker auto-created `/srv/docker/config/seerr` as `root` | `sudo chown -R 1000:1000 /srv/docker/config/seerr && docker compose restart seerr` |
| **10** | `docker compose` unknown command | Legacy `docker-compose` v1 or Snap Docker installed | Remove Snap/distro packages; install official Docker Engine + `docker-compose-plugin` ([Ch. 03](03-docker-and-compose-basics.md)) |

---

## 6. Next Steps (Add Only After Core Stack Is Stable)

Run the starter stack cleanly for a few weeks before expanding:

- **Recyclarr:** Syncs TRaSH Guides Custom Formats and Quality Profiles into Sonarr/Radarr automatically (blocks cam rips, bad encodes, and Dolby Vision Profile 7).
- **Cleanuparr:** Detects stalled, slow, or fake downloads in SABnzbd/qBittorrent, blocklists them, and triggers replacement searches.
- **Homepage** *(or **Homarr**)*: Unified LAN dashboard with live widgets (active streams, queue speeds, release calendar).
- **`gluetun-qbittorrent-port-manager`:** Lightweight sidecar that syncs dynamic VPN forwarded ports (ProtonVPN/PIA) into qBittorrent automatically.
- **Tdarr** *(or **Unmanic**)*: Automated transcoding/remuxing pipeline. **Rule:** Do not blindly re-encode your entire library (wastes power and degrades quality); use Tdarr only for targeted fixes like converting incompatible codecs or adding EAC3 compatibility audio tracks alongside TrueHD.
- **Uptime Kuma + Notifications:** Container downtime alerts via Discord/Telegram/Pushover, alongside native Sonarr/Radarr/Seerr release notifications.

---

**Previous:** [Chapter 07: Jellyfin Playback & Transcoding](07-jellyfin-guide.md) | **Home:** [Guide Index](README.md)
