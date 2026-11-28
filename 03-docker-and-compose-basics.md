# Chapter 03: Docker & Docker Compose

> **BLUF:** Containers package each app with its own dependencies so updates never break neighboring services, while your configs and media stay on the host disk. Install Docker from Docker's official `apt` repository (never Snap), define the whole stack in one `docker-compose.yml` + `.env` file, and use Compose service names—never `localhost`—for container-to-container URLs.

---

## 1. Mental Model: Containers vs. VMs

Installing 8 media apps natively on Linux creates dependency conflicts and scatters configs across `/etc`, `/var`, and `/opt`. Docker isolates each app into a **container**:

| Aspect | Virtual Machine (VM) | Docker Container |
|---|---|---|
| Architecture | Virtualized hardware + full guest OS kernel | Shares host Linux kernel; isolates processes, filesystem, and network |
| Overhead | Gigabytes of RAM, 30–90s boot | Megabytes of RAM, 1–3s start |
| Updates | Patch in place | Pull new **image**, destroy old container, start fresh one against saved host folders |

**Key mindset shift:** Treat containers as **disposable**. Everything you care about lives on your host disk (`/srv/docker/config` and `/data`) via bind mounts. Deleting and recreating a container loses nothing.

---

## 2. Installing Docker Engine & Compose v2 (Ubuntu / Debian)

> **Non-negotiable:** Do **not** install Ubuntu's Snap package (`snap install docker`) or distro `docker.io`. Snap confinement breaks access to `/data` and `/mnt`. Use Docker's official repository.

```bash
# 1. Remove conflicting distro packages
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y "$pkg" 2>/dev/null || true
done

# 2. Install prerequisites and keyrings directory
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
```

Add the official repo for your distro (**pick one**):

```bash
# Ubuntu
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```bash
# Debian (use this instead of the Ubuntu block)
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker Engine + Compose v2 plugin and add your user to the `docker` group:

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"
```

Log out of SSH and back in (or run `newgrp docker`), then verify:

```bash
docker run --rm hello-world
docker compose version
```

Always use **`docker compose`** (space, Compose v2)—not legacy hyphenated `docker-compose`.

> **Security note:** Membership in the `docker` group grants root-equivalent control on the host. Normal for your single-admin home server user; do not grant it to untrusted accounts.

---

## 3. Anatomy of a `docker-compose.yml`

Docker Compose declares your entire stack in one YAML file. **YAML rule:** 2-space indentation only, never tabs; omit the obsolete top-level `version:` line.

Here is one service (`sonarr`) showing all 5 core building blocks:

```yaml
services:
  sonarr:                                    # Service name = internal DNS hostname
    image: lscr.io/linuxserver/sonarr:latest # 1. IMAGE: [registry/]owner/app:tag
    container_name: sonarr                   # Readable name in `docker ps`
    restart: unless-stopped                  # Auto-start on reboot/crash unless stopped manually
    environment:                             # 2. ENVIRONMENT: runtime config from .env
      - PUID=${PUID}
      - PGID=${PGID}
      - UMASK=${UMASK}
      - TZ=${TZ}
    volumes:                                 # 3. VOLUMES: HOST_PATH:CONTAINER_PATH[:ro]
      - ${CONFIG_DIR}/sonarr:/config         # Persistent SQLite DB & settings on local SSD
      - ${DATA_DIR}:/data                    # Unified /data tree (Ch. 02)
    ports:                                   # 4. PORTS: HOST_PORT:CONTAINER_PORT
      - "8989:8989"                          # Reachable on LAN at http://<server-ip>:8989
    networks:                                # 5. NETWORKS: shared private bridge
      - media-net
```

### The 5 Primitives You Must Understand

1. **`image`:** Format `[registry/]owner/app:tag`. No registry prefix defaults to Docker Hub (`jellyfin/jellyfin:latest`).
2. **`volumes` (`HOST:CONTAINER`):** Only customize the **left (host)** side. Leave the **right (container)** side untouched—the app expects that exact path. Append `:ro` to make a mount read-only (used on Jellyfin's `/data/media:ro`).
3. **`ports` (`HOST:CONTAINER`):** Left is the port exposed on your server's IP (changeable to resolve collisions, e.g., moving qBittorrent to `8081` so it does not collide with SABnzbd on `8080`). Right is the port the process listens on inside the container.
4. **`networks` (Internal DNS):** Containers on the same custom bridge (`media-net`) resolve each other by **service name** (`http://sabnzbd:8080`, `http://gluetun:8081`). Inside any container, `localhost` (`127.0.0.1`) refers only to **that container itself**—never the host and never neighboring containers (except containers sharing `network_mode: service:...`, covered in Chapter 05).
5. **`.env` file:** Compose automatically substitutes `${VAR}` from a `.env` file in the same directory. Keeps shared paths (`CONFIG_DIR`, `DATA_DIR`, `TZ`) in one place and keeps VPN keys out of `docker-compose.yml`.

---

## 4. Everyday Docker Compose Commands

Run these from the directory holding `docker-compose.yml` (`cd ~/media-stack`):

| Task | Command |
|---|---|
| Validate YAML & `.env` substitution | `docker compose config > /dev/null` |
| Start stack (or recreate changed services) | `docker compose up -d` |
| Check running state & health | `docker compose ps` |
| Tail live logs for one service | `docker compose logs -f sonarr` |
| Inspect last 80 log lines | `docker compose logs --tail=80 gluetun` |
| Restart one service | `docker compose restart jellyfin` |
| Stop and remove containers (volumes stay intact) | `docker compose down` |
| Pull newer images and apply updates | `docker compose pull && docker compose up -d` |
| Reclaim disk space from old images | `docker image prune -f` |
| Open a shell inside a container | `docker exec -it sonarr bash` |
| Live CPU/RAM per container | `docker stats` |

---

## 5. Production Habits & Trade-Offs

- **Cap container logs (`x-common` anchor):** Default Docker JSON logs grow unbounded until they fill your root SSD. Our [starter stack](starter-stack/docker-compose.yml) applies a shared `x-common` anchor to every service enforcing `max-size: "10m"` × `max-file: "3"`, `restart: unless-stopped`, and `no-new-privileges:true`.
- **Image selection:**
  - **LinuxServer.io (`lscr.io/linuxserver/...`):** Consistent `PUID`/`PGID`/`UMASK`/`TZ`, fast security rebuilds—strong default for `*arr`, SABnzbd, and qBittorrent.
  - **Official upstream (`jellyfin/jellyfin`, `ghcr.io/seerr-team/seerr`, `qmcgaw/gluetun`):** Better when upstream ships tuned components (e.g., official Jellyfin bundles `jellyfin-ffmpeg` for Intel QSV).
- **Skip blind auto-updaters (Watchtower):** Overnight auto-updates eventually pull a breaking release while you are asleep. Update deliberately every few weeks (`docker compose pull && docker compose up -d`), or run **Diun** for update notifications only.
- **Optional services via `profiles:`:** Our starter stack puts `gluetun` and `qbittorrent` under `profiles: ["torrents"]`. Default `docker compose up -d` launches the 7 Usenet/core services without requiring VPN keys; enabling `COMPOSE_PROFILES=torrents` in `.env` brings up all 9.

---

## 6. Pitfalls

- **Using `localhost` between containers:** `http://localhost:8080` inside Sonarr talks to Sonarr, not SABnzbd. Always use Compose service names on `media-net`.
- **Editing the right-hand side of `volumes:` or `ports:`:** Breaks the app inside the container; change host-side values only.
- **Using `${VAR:?required}` on optional profiled services:** Compose evaluates variable interpolation across the entire file *before* filtering profiles. A required-var check on an inactive profile blocks `docker compose up -d`—use safe defaults (`:-`) for optional profile variables.
- **Port collisions on `8080`:** SABnzbd and qBittorrent both default to `8080`. The starter stack moves qBittorrent to `8081` (`WEBUI_PORT=8081` + `8081:8081` on `gluetun`).
- **Ignoring YAML validation:** One bad indent silently attaches `ports:` or `volumes:` to the wrong service. Run `docker compose config > /dev/null` after every edit.

---

**Previous:** [Chapter 02: Linux Permissions & Storage Layout](02-linux-and-storage-basics.md) | **Next:** [Chapter 04: Usenet & SABnzbd](04-usenet-and-sabnzbd.md)
