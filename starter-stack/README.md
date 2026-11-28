# Starter Stack Reference

> **BLUF:** Validated, annotated [`docker-compose.yml`](docker-compose.yml) and [`.env.example`](.env.example) matching every convention in the [guide](../README.md). Runs 7 Usenet-ready services by default (`docker compose up -d`); uncomment `COMPOSE_PROFILES=torrents` in `.env` to add Gluetun + qBittorrent on port `8081`.

---

## Launch Workflow (Ubuntu / Debian)

### 1. Copy Files Into Place

```bash
mkdir -p ~/media-stack
cp docker-compose.yml .env.example ~/media-stack/
cd ~/media-stack
cp .env.example .env
```

### 2. Pre-Create Host Directories & Set Ownership

Confirm your UID:GID with `id` (adjust `1000:1000` if different):

```bash
sudo mkdir -p /data/{torrents/{movies,tv},usenet/{incomplete,complete/{movies,tv}},media/{movies,tv}}
sudo mkdir -p /srv/docker/config/{bazarr,gluetun,jellyfin/{config,cache},prowlarr,qbittorrent,radarr,sabnzbd,seerr,sonarr}
sudo chown -R 1000:1000 /data /srv/docker/config
sudo chmod -R a=,a+rX,u+w,g+w /data /srv/docker/config
```

### 3. Configure `.env`

Edit `~/media-stack/.env` and lock down permissions (`chmod 600 ~/media-stack/.env`):
- Match `PUID` / `PGID` to `id` and set `TZ`.
- Point `CONFIG_DIR` to local SSD and `DATA_DIR` to your unified bulk drive / single NAS share.
- *(Torrents only)* Uncomment `COMPOSE_PROFILES=torrents`, set `LAN_SUBNET` (e.g., `192.168.1.0/24`), and add VPN credentials.

### 4. Validate & Start

```bash
cd ~/media-stack
docker compose config > /dev/null && echo "Compose valid"
docker compose up -d
docker compose ps
```

Expect `Up` across all services (and `healthy` for `gluetun` when the `torrents` profile is active).

---

## URL Reference & Wiring Order

Replace `<server-ip>` with your server's static LAN IP:

| Order | Service | Browser URL | Internal Docker URL | Chapter |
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

## Mandatory VPN Check (Torrents Profile)

Run before adding any torrent; the two IPs must differ:

```bash
curl -s https://ipinfo.io/ip && echo ""
docker exec qbittorrent curl -s https://ipinfo.io/ip && echo ""
```
