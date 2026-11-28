# Chapter 03: Docker & Docker Compose Basics

**What you'll learn:**
- What Docker and containers actually are (in plain English)
- The 5 Docker Compose building blocks: images, volumes, ports, environment variables, and networks
- How to install Docker Engine and Docker Compose v2 on Ubuntu or Debian
- How to read a `docker-compose.yml` file and use `.env` files safely
- The everyday Docker Compose commands you'll use to run, inspect, and update your stack

---

## 1. What Is Docker? (No Jargon First)

Normally, installing 8 different apps directly on Linux gets messy fast:
- App A wants Python 3.11; App B wants Python 3.13.
- App C leaves config files scattered across `/etc`, `/var`, and `/opt`.
- Upgrading one app breaks another, and migrating to a new computer means redoing everything from scratch.

**Docker** solves this by running each app inside its own **container**—like a standardized shipping container:
- Everything the app needs (libraries, runtime, binaries) is packed neatly inside the container.
- The container only sees the **specific host folders** and **specific network ports** you explicitly give it.
- Containers are **disposable**: to update an app, you download the newer blueprint (**image**), delete the old container, and start a fresh one pointing at your saved config folder. Your settings and media stay untouched!

### Containers vs. Virtual Machines (VMs)

| Feature | Virtual Machine (VM) | Docker Container |
|---|---|---|
| **How it works** | Emulates an entire computer with its own OS kernel | Shares your Linux host's kernel; isolates just the app |
| **RAM / CPU overhead** | Heavy (gigabytes per VM) | Tiny (megabytes per container) |
| **Startup time** | 30–90 seconds | 1–3 seconds |
| **Best use** | Running a different OS or strong isolation (e.g., Proxmox) | Running services cleanly on one Linux host |

---

## 2. Installing Docker Engine & Docker Compose on Ubuntu / Debian

> **Important:** Do **not** install `docker.io` from Ubuntu's default repository or use Snap (`snap install docker`)—Snap Docker causes notorious permission and path-access bugs with `/data` and `/mnt`. Always install from **Docker's official repository**.

### Step 1: Remove any old/conflicting packages

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg 2>/dev/null || true
done
```

### Step 2: Add Docker's official repository

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
```

**On Ubuntu:**
```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**On Debian** *(use this instead of the Ubuntu block above)*:
```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Step 3: Install Docker Engine + Compose Plugin

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Step 4: Allow your user to run `docker` without `sudo`

```bash
sudo usermod -aG docker $USER
```

**Log out of SSH and log back in** (or run `newgrp docker`) so the new group membership takes effect.

> **Security consideration:** Being in the `docker` group grants root-equivalent power on the host machine. That's completely normal for your single-admin home server user, just don't add untrusted users to the `docker` group.

### Step 5: Verify everything works

```bash
docker run --rm hello-world
docker compose version
```

Notice the space in **`docker compose`** (Compose v2). Older tutorials show `docker-compose` with a hyphen—that's the deprecated v1 tool. Always use `docker compose`.

---

## 3. Anatomy of a `docker-compose.yml` File

Running 9 containers manually with long `docker run ...` commands is painful and easy to forget. **Docker Compose** lets you describe your entire stack in a single readable text file called `docker-compose.yml`.

> **YAML indentation rule (super important!):** YAML uses **spaces, never tabs** (typically 2 spaces per indentation level). One misplaced space will cause a syntax error.

Let's dissect a single service—**Sonarr**—line by line:

```yaml
services:                                   # Every container lives under "services:"
  sonarr:                                   # Service name (also becomes its internal DNS hostname!)
    image: lscr.io/linuxserver/sonarr:latest # 1. IMAGE: where to download the app blueprint
    container_name: sonarr                  # Friendly name shown in `docker ps`
    restart: unless-stopped                 # Auto-start after reboot or crash, unless you manually stop it
    environment:                            # 2. ENVIRONMENT: configuration variables passed inside
      - PUID=${PUID}                        # Runs as your Linux user ID (loaded from .env)
      - PGID=${PGID}                        # Runs as your Linux group ID (loaded from .env)
      - TZ=${TZ}                            # Timezone so logs and schedules match your clock
    volumes:                                # 3. VOLUMES: "HOST_PATH:CONTAINER_PATH"
      - ${CONFIG_DIR}/sonarr:/config        # Persists Sonarr's database & settings on local SSD
      - ${DATA_DIR}:/data                   # Shares the unified /data tree for hardlinks/atomic moves
    ports:                                  # 4. PORTS: "HOST_PORT:CONTAINER_PORT"
      - "8989:8989"                         # Reachable at http://<server-ip>:8989
    networks:                               # 5. NETWORKS: private virtual LAN inside Docker
      - media-net
```

### The 5 Building Blocks Explained

1. **`image`**: Format is `[registry/]owner/app:tag`.
   - `lscr.io/linuxserver/sonarr:latest` pulls the popular LinuxServer.io build of Sonarr.
   - Official Jellyfin is `jellyfin/jellyfin:latest` (no registry prefix means Docker Hub).
2. **`volumes` (`LEFT:RIGHT`)**:
   - **Left side** = path on **your Linux server** (e.g., `/srv/docker/config/sonarr`).
   - **Right side** = path **inside the container** (e.g., `/config`). **Never change the right side** unless the app's documentation tells you to—the app is hardcoded to look there.
   - Adding `:ro` at the end (e.g., `/data/media:/data/media:ro`) makes a folder **read-only** inside the container (great for Jellyfin so it can't accidentally delete media).
3. **`ports` (`LEFT:RIGHT`)**:
   - **Left side** = port on **your server's IP** (you *can* change this if two apps collide—for example, `8081:8080` or setting `WEBUI_PORT=8081` + `8081:8081`).
   - **Right side** = port the app listens on **inside the container** (don't change this unless you also change the app's listening port).
4. **`networks`**:
   - When containers share a custom Docker bridge network (like `media-net`), Docker provides **automatic internal DNS**!
   - That means inside Sonarr, you don't type `192.168.1.50` or `localhost` to talk to SABnzbd—you simply type **`http://sabnzbd:8080`** (using the service name!).
   - **Common beginner trap:** Inside a container, `localhost` (or `127.0.0.1`) means **that container itself**, NOT your Linux server and NOT other containers! (The only exception is when two containers intentionally share a network namespace via `network_mode: service:gluetun`, which we cover in Chapter 05.)
5. **`.env` File (Keeping Secrets & Settings Out of YAML)**:
   - Anything written as `${VARIABLE}` in `docker-compose.yml` is automatically read from a hidden file named `.env` in the same folder.
   - Benefits: you change `TZ`, `PUID`, or paths in **one place**, and you never accidentally share VPN keys or passwords if you copy-paste your `docker-compose.yml` for troubleshooting!

> **Note on `version:` line:** Older guides start `docker-compose.yml` with `version: "3.8"`. In modern Docker Compose v2, `version:` is obsolete and triggers a warning—leave it out.

---

## 4. Essential Docker Compose Commands

Always run these from the folder containing your `docker-compose.yml` (e.g., `cd ~/media-stack`):

| Goal | Command |
|---|---|
| Validate your YAML syntax & variable substitution | `docker compose config` |
| Start (or recreate changed) containers in the background | `docker compose up -d` |
| See all containers and whether they are running/healthy | `docker compose ps` |
| Watch live logs for one app (`Ctrl+C` to exit) | `docker compose logs -f sonarr` |
| Show the last 100 log lines of an app | `docker compose logs --tail=100 gluetun` |
| Restart a single app | `docker compose restart jellyfin` |
| Stop and remove containers (data in volumes is safe!) | `docker compose down` |
| Download newer images and update running containers | `docker compose pull && docker compose up -d` |
| Clean up unused old images to reclaim SSD space | `docker image prune -f` |
| Open a shell inside a running container (debugging) | `docker exec -it sonarr bash` |
| Watch live CPU & RAM usage of every container | `docker stats` |

---

## 5. Docker Compose Considerations & Common Pitfalls

### Key Considerations
- **Log rotation (`logging:`):** By default, Docker logs can grow forever and silently fill your SSD until the server crashes! Our example stack uses a reusable YAML anchor (`x-common`) that caps logs at `10m` × `3` files per container automatically.
- **Security hardening (`no-new-privileges:true`):** Included in our example stack's `x-common` block so processes inside a container cannot escalate privileges.
- **Image Maintainers:**
  - **LinuxServer.io (`lscr.io/linuxserver/...`)**: Consistent `PUID`/`PGID`/`TZ` conventions, frequent security updates, huge community support. Great default for `*arr` apps, SABnzbd, and qBittorrent.
  - **Official upstream images (`jellyfin/jellyfin`, `ghcr.io/seerr-team/seerr`, `qmcgaw/gluetun`)**: Often best when upstream maintains a polished official container (e.g., Jellyfin ships with its own tuned `jellyfin-ffmpeg` for Intel Quick Sync).
- **Deliberate updates over blind auto-updaters:** Tools like Watchtower that blindly auto-update containers overnight can occasionally pull breaking changes while you're asleep. Prefer deliberate updates (`docker compose pull && docker compose up -d`) after skimming release notes—or use **Diun** / **Renovate** to *notify* you of updates.
- **Docker Compose Profiles (How our example stack handles optional VPN + Torrents):**
  - Our [example starter stack](starter-stack/docker-compose.yml) puts `gluetun` and `qbittorrent` under `profiles: ["torrents"]`.
  - If you want **Usenet-only**, `docker compose up -d` starts the 7 core services cleanly without needing VPN credentials.
  - If you want **Torrents (or Both)**, uncommenting `COMPOSE_PROFILES=torrents` in `.env` and adding your VPN details brings up Gluetun + qBittorrent alongside everything else.

### Common Docker & Compose Pitfalls
- **Installing Snap Docker on Ubuntu (`snap install docker`):** Snap's confinement prevents containers from reliably accessing `/mnt`, `/srv`, or `/data`. Always install from Docker's official `apt` repository.
- **Using `localhost` for container-to-container URLs:** Inside Sonarr, `http://localhost:8080` points to *Sonarr itself*, not SABnzbd. Always use the Compose service name (`http://sabnzbd:8080`, `http://gluetun:8081`).
- **Editing the right side of `volumes:` or `ports:`:** In `/srv/docker/config/sonarr:/config`, only customize the **left** (host) side. Changing the right side breaks the app inside the container.
- **YAML tabs or mismatched indentation:** Tabs cause immediate parse errors, and mis-indenting `ports:` or `volumes:` by two spaces silently attaches it to the wrong block. Always validate with `docker compose config > /dev/null`.
- **Port collisions on the host:** Both SABnzbd and qBittorrent default to port `8080`. If you map both to host port `8080`, the second container fails to start (`port is already allocated`). Our example stack moves qBittorrent to `8081` (`WEBUI_PORT=8081` + `8081:8081`).
- **Using `${VAR:?required}` on optional profiled services:** Compose evaluates variable interpolation across the *entire* file before filtering profiles—so a required-variable syntax on an inactive profile service will block `docker compose up -d`! Use safe defaults (`:-`) for optional profile variables.
- **Mixing `PUID`/`PGID` with images that use `user:`:** Official `jellyfin/jellyfin` and `ghcr.io/seerr-team/seerr` ignore `PUID`/`PGID` env vars and expect Docker's native `user: "1000:1000"` instead. Always check an image's docs.

---

**Previous:** [Chapter 02: Linux & Storage Fundamentals](02-linux-and-storage-basics.md) | **Next:** **[Chapter 04: Usenet Deep Dive & SABnzbd](04-usenet-and-sabnzbd.md)**
