# Starter Stack Reference Example

This folder provides an **annotated, validated reference example** ([`docker-compose.yml`](docker-compose.yml) and [`.env.example`](.env.example)) illustrating every concept covered in the [Beginner's Guide](../README.md). Study it to see how the pieces fit together, adapt the paths/services to your own hardware, or launch it directly on a LAN-only Linux server.

## What Runs Out of the Box

- **Default (`docker compose up -d`)**: Starts **Jellyfin**, **Seerr**, **Prowlarr**, **Sonarr**, **Radarr**, **Bazarr**, and **SABnzbd** (Usenet-ready, zero VPN credentials required).
- **With Torrents (`COMPOSE_PROFILES=torrents` in `.env`)**: Also starts **Gluetun** (VPN kill-switch) and **qBittorrent** (routed exclusively through Gluetun on port `8081`).

---

## Example Launch Workflow (Ubuntu / Debian)

### 1. Copy the Starter Files to Your Server

```bash
mkdir -p ~/media-stack
cp docker-compose.yml .env.example ~/media-stack/
cd ~/media-stack
cp .env.example .env
```

### 2. Create the Required Host Folders & Permissions

Verify your user/group IDs first with `id` (usually `1000:1000`):

```bash
sudo mkdir -p /data/{torrents/{movies,tv},usenet/{incomplete,complete/{movies,tv}},media/{movies,tv}}
sudo mkdir -p /srv/docker/config/{bazarr,gluetun,jellyfin/{config,cache},prowlarr,qbittorrent,radarr,sabnzbd,seerr,sonarr}
sudo chown -R 1000:1000 /data /srv/docker/config
sudo chmod -R a=,a+rX,u+w,g+w /data /srv/docker/config
```

### 3. Edit `.env`

```bash
nano ~/media-stack/.env
```

At minimum, confirm:
- `PUID` and `PGID` match your `id` output.
- `TZ` matches your timezone.
- `CONFIG_DIR` (local SSD) and `DATA_DIR` (bulk media drive) match your host folders.
- *(Optional, for Torrents)* Uncomment `COMPOSE_PROFILES=torrents`, confirm `LAN_SUBNET` (e.g., `192.168.1.0/24`), and fill in your VPN credentials.

### 4. Validate & Start the Stack

```bash
cd ~/media-stack
docker compose config > /dev/null && echo "Compose file is valid!"
docker compose up -d
docker compose ps
```

All services should show `Up` (and `healthy` for `gluetun` if the `torrents` profile is enabled).

---

## Web UI URLs & Setup Order

Replace `<server-ip>` with your Linux server's LAN IP (e.g., `192.168.1.50`):

| Order | Service | Browser URL | Internal Docker URL (for app-to-app wiring) | Guide Chapter |
|---|---|---|---|---|
| 1 | **SABnzbd** *(Usenet)* | `http://<server-ip>:8080` | `http://sabnzbd:8080` | [Ch. 04](../04-usenet-and-sabnzbd.md) |
| 2 | **qBittorrent** *(Torrents)* | `http://<server-ip>:8081` | `http://gluetun:8081` | [Ch. 05](../05-torrents-vpn-and-qbittorrent.md) |
| 3 | **Sonarr** (TV) | `http://<server-ip>:8989` | `http://sonarr:8989` | [Ch. 06](../06-servarr-stack.md) |
| 4 | **Radarr** (Movies) | `http://<server-ip>:7878` | `http://radarr:7878` | [Ch. 06](../06-servarr-stack.md) |
| 5 | **Prowlarr** (Indexers) | `http://<server-ip>:9696` | `http://prowlarr:9696` | [Ch. 06](../06-servarr-stack.md) |
| 6 | **Bazarr** (Subtitles) | `http://<server-ip>:6767` | `http://bazarr:6767` | [Ch. 06](../06-servarr-stack.md) |
| 7 | **Jellyfin** (Streaming) | `http://<server-ip>:8096` | `http://jellyfin:8096` | [Ch. 07](../07-jellyfin-guide.md) |
| 8 | **Seerr** (Requests) | `http://<server-ip>:5055` | `http://seerr:5055` | [Ch. 06](../06-servarr-stack.md) |

---

## Mandatory VPN Verification (If Using Torrents)

Before adding any torrents, verify qBittorrent's public IP is your VPN's IP—not your home IP:

```bash
curl -s https://ipinfo.io/ip && echo ""
docker exec qbittorrent curl -s https://ipinfo.io/ip && echo ""
```

The two IP addresses **must be different**.
