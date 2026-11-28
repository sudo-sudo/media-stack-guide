# Chapter 08: Networking, Security, Operations & Next Steps

**What you'll learn:**
- Essential security practices for a home media server
- How to access Jellyfin & Seerr **away from home** (Tailscale/WireGuard VPN vs. Reverse Proxies)
- How to back up your configs safely (**without corrupting SQLite databases!**)
- Routine updates, disk health monitoring, and a **Top 10 Beginner Troubleshooting Playbook**
- Optional upgrades once your starter stack is running smoothly

---

## 1. Security Hygiene (Even on a Home Network)

Keeping your stack **LAN-only** (no open router ports) already eliminates 95% of internet-facing attack risk. Still, practice good habits from day one:

1. **Enable built-in authentication on every single app:** Sonarr, Radarr, Prowlarr, Bazarr, SABnzbd, qBittorrent, Jellyfin, and Seerr all have login screens. Use unique, strong passwords stored in a password manager (Bitwarden, 1Password, KeePassXC).
2. **Never port-forward `*arr` apps, SABnzbd, or qBittorrent to the internet:** If you ever expose services publicly, expose *at most* Jellyfin (and optionally Seerr) over HTTPS. Admin tools belong behind a private VPN or LAN-only!
3. **Disable UPnP on your router (and in Jellyfin / qBittorrent):** Don't let software poke holes in your firewall automatically.
4. **Protect your `.env` file:** It holds your VPN private key. Set strict permissions (`chmod 600 ~/media-stack/.env`) and back it up to your password manager—never upload it to GitHub or pastebins!
5. **Keep Linux updated & consider SSH keys:**
   - Enable unattended security updates on Ubuntu: `sudo apt install unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades`.
   - Use SSH keys instead of passwords if you're comfortable setting them up.
6. **Optional Ubuntu Firewall (`ufw`) Note:** Be aware that **Docker modifies `iptables` directly** and bypasses standard `ufw` rules for published container ports (`ports:`). On a private home LAN behind a home router, your router's firewall already blocks inbound internet connections—just don't open router port forwards blindly!

---

## 2. Going Further: Remote Access & Reverse Proxies

Right now, your stack works cleanly anywhere on your home Wi-Fi via `http://<server-ip>:<port>`. When you're ready to watch Jellyfin at a hotel or request movies from your phone on cellular, you have **two main paths**:

### Path A: Private Mesh VPN — Tailscale or WireGuard *(Recommended for Most Beginners!)*

**How it works:** You install **Tailscale** (free for personal use, built on WireGuard) on your Linux server and on your phone/laptop/Apple TV. Your devices join an encrypted private network that works from anywhere—even behind hotel Wi-Fi or ISP CGNAT—with **zero router port forwards** and **no domain name to buy**.

- **Pros:** 5-minute setup, invisible to the public internet (nothing to scan or hack), works for *all* apps (Jellyfin, Seerr, Sonarr, Radarr, SSH).
- **Cons:** Every device that wants remote access needs the Tailscale app installed (great for you and tech-savvy family; less convenient for a non-technical friend's smart TV).
- **Alternatives:** **WireGuard** built into your router (UniFi Teleport, GL.iNet, OPNsense) or self-hosted **wg-easy**.

### Path B: Reverse Proxy + Domain Name + HTTPS

**How it works:** You buy a cheap domain (~\$10/year, e.g., `example.com`) and run a **reverse proxy** container that gives your apps clean HTTPS URLs like `https://jellyfin.example.com` and `https://requests.example.com` with free automatic SSL certificates from Let's Encrypt.

| Reverse Proxy | Best For | Difficulty | Highlights |
|---|---|---|---|
| **Nginx Proxy Manager (NPM)** | Beginners who prefer a graphical Web UI | **Easiest** | Point-and-click web dashboard for hosts and Let's Encrypt certs |
| **Caddy** | Beginners comfortable editing a tiny 10-line config file | **Very Easy** | Rock-solid automatic HTTPS with almost zero boilerplate |
| **Traefik** | Intermediate/advanced Docker users | Medium–High | Discovers containers automatically via Docker labels; pairs nicely with `docker-socket-proxy` and wildcard Cloudflare DNS-01 certs (even for LAN-only HTTPS!) |

#### Two Important Reverse Proxy Caveats
1. **LAN-Only HTTPS Trick (Best of Both Worlds!):** You can get real green-padlock HTTPS (`https://jellyfin.yourdomain.com`) **without opening ports 80/443 to the internet** by using **DNS-01 challenge** (e.g., via Cloudflare DNS API) + **Local DNS** (Pi-hole, AdGuard Home, or your router's local DNS records) pointing `*.yourdomain.com` to your server's LAN IP! Paired with Tailscale/WireGuard, you get clean HTTPS URLs everywhere while staying 100% private.
2. **Don't stream Jellyfin through free Cloudflare Tunnels:** While Cloudflare Tunnels are popular for lightweight web dashboards, streaming high-bitrate video through Cloudflare's free CDN/tunnel violates their non-HTML/video-streaming guidelines and can lead to throttling or account suspension. Use Tailscale/WireGuard or a direct reverse proxy for Jellyfin video!

---

## 3. Backups (SQLite-Safe!)

### What Actually Needs Backing Up?
- **YES (Critical — tiny, ~50–500 MB):**
  - `/srv/docker/config` (databases, settings, Jellyfin watch history, Sonarr/Radarr library lists)
  - `~/media-stack/docker-compose.yml` and `.env`
- **Usually NO (Optional — huge, terabytes):**
  - `/data/media` — backing up 16 TB of movies doubles your drive cost. If a media drive dies and you backed up your Sonarr/Radarr databases, you simply plug in a new drive, restore `/srv/docker/config`, and click "Search Missing" to rebuild! *(Of course, **always** back up irreplaceable personal files like family photos or home videos following the 3-2-1 rule: 3 copies, 2 media types, 1 offsite!)*

### Why You Must Be Careful Backing Up SQLite Databases
Sonarr, Radarr, Prowlarr, Bazarr, Seerr, and Jellyfin all use **SQLite databases** (`.db` files). Copying a live `.db` file with `cp` or `rsync` while an app is writing to it can create a **silently corrupted backup**!

**Two safe beginner-friendly approaches:**

1. **Use Built-In Scheduled Backups (Easiest):**
   - Sonarr, Radarr, Prowlarr, and Bazarr automatically create clean SQLite-safe `.zip` backups inside `/srv/docker/config/<app>/Backups/scheduled/` every week (configurable under **System → Backup**).
   - Syncing those `.zip` files (plus `docker-compose.yml` and `.env`) to an external drive, NAS, or encrypted cloud storage (e.g., Backblaze B2 via `rclone` or `restic`) is completely safe!
2. **Clean Stop-Copy-Start Backup Script (Covers Jellyfin & Seerr Too!):**
   - Schedule a quick nightly script (say at 4:00 AM via `cron`) that briefly pauses containers (~10 seconds), snapshots `/srv/docker/config`, and restarts them:

```bash
#!/usr/bin/env bash
set -euo pipefail

STACK_DIR="$HOME/media-stack"
CONFIG_DIR="/srv/docker/config"
BACKUP_DEST="/mnt/backup-drive/docker-config-backups"
STAMP="$(date +%Y-%m-%d)"

mkdir -p "$BACKUP_DEST"

# Stop containers cleanly so SQLite flushes all writes to disk
cd "$STACK_DIR"
docker compose stop

# Archive configs + compose file (excluding Jellyfin's huge regenerable cache folder)
tar --exclude='jellyfin/cache' -czf "$BACKUP_DEST/media-config-$STAMP.tar.gz" \
    "$CONFIG_DIR" "$STACK_DIR/docker-compose.yml" "$STACK_DIR/.env"

# Start everything back up immediately
docker compose start

# Keep only the last 14 daily backups
find "$BACKUP_DEST" -name "media-config-*.tar.gz" -mtime +14 -delete
```

*(Even better: if you want zero downtime later, you can use `sqlite3 "$db" ".backup ..."` to snapshot SQLite files live before `rsync`ing.)*

---

## 4. Routine Maintenance & Monitoring

### Updating Containers Safely (Every 2–4 Weeks)

```bash
cd ~/media-stack
docker compose pull           # Download newer images
docker compose up -d          # Recreate only containers with updates
docker compose ps             # Confirm everything came back healthy
docker image prune -f         # Remove old unused images to free SSD space
```

### Checking Disk Space & Hard Drive Health
- Check free space across all drives: `df -h`
- Check Docker's own image/cache usage: `docker system df`
- Monitor physical hard drive health (SMART stats) before a drive fails unexpectedly:
  ```bash
  sudo apt install -y smartmontools
  sudo smartctl -H /dev/sda     # Replace /dev/sda with your media drive
  ```
  *(Look for `SMART overall-health self-assessment test result: PASSED`.)*

---

## 5. Common Operational & Security Pitfalls

Before jumping to the symptom-by-symptom table below, keep these high-impact traps in mind:

- **Assuming `ufw` blocks published Docker ports:** Docker writes directly to `iptables`, bypassing standard `ufw` deny rules for anything published under `ports:`. On a home LAN behind a router this is fine, *never* port-forward admin ports on your router—or bind internal-only ports to `127.0.0.1:<port>:<port>` when using a local reverse proxy.
- **Exposing `*arr` apps, SABnzbd, or qBittorrent directly to the public internet:** If you want remote access without a VPN, expose at most **Jellyfin** (and optionally **Seerr**) over HTTPS; keep admin apps LAN-only or behind Tailscale/WireGuard.
- **Streaming Jellyfin through a free Cloudflare Tunnel:** High-bitrate video traffic violates Cloudflare's free-tier non-HTML guidelines and risks throttling or suspension. Use Tailscale/WireGuard or a direct HTTPS reverse proxy instead.
- **Copying live SQLite databases with plain `cp` or `rsync`:** Backing up `.db` files while Sonarr, Radarr, or Jellyfin are actively writing can produce a silently corrupted backup—always use built-in `.zip` backups, `sqlite3 .backup`, or briefly stop containers during archival.
- **Never testing a restore or ignoring SMART drive warnings:** A backup you've never unpacked once and a hard drive throwing SMART errors are ticking clocks; spot-check an archive once and check `smartctl -H` periodically.

---

## 6. Top 10 Beginner Troubleshooting Playbook

| # | Symptom | Likely Cause | Fix |
|---|---|---|---|
| **1** | `Permission Denied` in Sonarr, Radarr, SABnzbd, or Seerr logs | Host folder owned by `root` instead of `1000:1000` (or mismatched `PUID`/`PGID`) | Run `sudo chown -R 1000:1000 /data /srv/docker/config` and confirm `PUID`/`PGID` in `.env` match `id` |
| **2** | Torrents use **double disk space** or Usenet imports take minutes | Separate Docker volume mounts (`/downloads` and `/media`) or downloads & media on different drives/shares | Ensure every app mounts the single unified `/data:/data` on one filesystem; verify with `ls -i` (Ch. 02) |
| **3** | Sonarr/Radarr says `Unable to connect` to SABnzbd or qBittorrent | Used `localhost` or wrong hostname | Use `sabnzbd` port `8080` for SABnzbd, and **`gluetun`** port **`8081`** for qBittorrent (Ch. 06) |
| **4** | Browser can't open qBittorrent at `http://<server-ip>:8081` | Wrong `LAN_SUBNET` in `.env` or Gluetun VPN failed to connect | Check `docker compose logs --tail=50 gluetun`. Ensure `LAN_SUBNET` ends in `.0/24` (e.g., `192.168.1.0/24`) |
| **5** | Gluetun container stuck restarting | Invalid WireGuard key, missing `/dev/net/tun`, or provider needs `WIREGUARD_ADDRESSES` | Read `docker compose logs gluetun`—Gluetun prints the exact config error clearly |
| **6** | Jellyfin buffers or CPU hits 100% during playback | Playing in a web browser, burning PGS/ASS subtitles, or hardware transcoding not enabled | Test with **Jellyfin Media Player** or TV app; check Dashboard → Activity → Playback Info; enable Intel QSV (Ch. 07) |
| **7** | `Bind for 0.0.0.0:8080 failed: port is already allocated` | Two containers trying to use host port `8080` (usually SABnzbd + qBittorrent) | Keep SABnzbd on `8080:8080` and qBittorrent (`gluetun`) on `8081:8081` with `WEBUI_PORT=8081` |
| **8** | Downloads finish in SABnzbd/qBittorrent but never import into Jellyfin | Category mismatch (`movies` vs `radarr`), or missing permissions, or Jellyfin hasn't scanned | Check Sonarr/Radarr **Activity → Queue** (hover over the orange/yellow icon for the exact reason!) |
| **9** | Seerr crashes on startup with `EACCES: permission denied` on `/app/config` | `/srv/docker/config/seerr` owned by `root` (Docker auto-created it before you ran `mkdir` + `chown`) | Run `sudo chown -R 1000:1000 /srv/docker/config/seerr && docker compose restart seerr` |
| **10** | `docker compose` fails with unknown command | Old `docker-compose` (v1) or Snap Docker installed | Uninstall Snap/distro Docker and install official Docker Engine + `docker-compose-plugin` (Ch. 03) |

> **Golden debugging rule:** Almost every Docker problem tells you the exact answer in its logs! Always start by running:
> ```bash
> docker compose logs --tail=80 <service-name>
> ```

---

## 7. Next Steps & Optional Upgrades (Once You're Comfortable)

Don't install everything on Day 1! Once your core stack has run smoothly for a few weeks, here are great optional additions to explore:

- **Recyclarr:** Automatically syncs community-curated **TRaSH Guides** Custom Formats and Quality Profiles into Sonarr and Radarr—filtering out bad encodes, cam rips, unwanted Dolby Vision Profile 7, and prioritizing crisp releases automatically.
- **Cleanuparr:** Watches your download queues and automatically removes stalled, slow, or fake malware downloads, then tells Sonarr/Radarr to blocklist them and grab a clean copy.
- **Homepage** *(or **Homarr**)*: Gives you a clean start page bookmarking all your apps with live widgets (active Jellyfin streams, SABnzbd speed, upcoming Sonarr calendar).
- **Dynamic VPN Port-Forwarding Sync (`gluetun-qbittorrent-port-manager`):** If you use ProtonVPN or PIA with Gluetun port forwarding enabled, this tiny sidecar automatically updates qBittorrent's listening port whenever your VPN rotates it.
- **Tdarr** *(or **Unmanic**)*: Automated media transcoding/remuxing pipeline. *Consideration:* **Do not blindly re-encode your entire library** (it wastes electricity and degrades video quality). Tdarr shines for targeted fixes—like converting unplayable codecs or adding an EAC3 stereo/5.1 compatibility track alongside TrueHD audio!
- **Uptime Kuma + Notifications:** Monitors your containers and pings Discord, Telegram, or Pushover if a service goes down—and you can configure Sonarr, Radarr, and Seerr to send "New Movie Available!" notifications to your phone!

---

**Congratulations!** You now understand not just how to copy-paste a media server, but how Linux permissions, Docker Compose networking, hardlinks, Usenet, VPN-protected torrents, the Servarr stack, and Jellyfin hardware transcoding all fit together.

**Previous:** [Chapter 07: Jellyfin Setup, Playback & Transcoding](07-jellyfin-guide.md) | **Back to Index:** **[Guide Home](README.md)**
