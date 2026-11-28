# Self-Hosted Media Stack Guide: Docker Compose, Usenet, Torrents, Servarr (*arr), and Jellyfin

> **BLUF:** This is a field reference for building a self-hosted home media server on Linux with **Docker Compose**, the **Servarr (`*arr`) stack**, **Usenet** and/or **BitTorrent (over VPN)**, and **Jellyfin**. It teaches the architecture, key settings, trade-offs, and failure modes—not brittle click-by-click UI scripts.

---

## Target Audience & Scope

- **Assumed baseline:** Novice+ Linux skills (you know SSH, `cd`/`ls`, `nano`, `sudo`, and `apt`) and minimal Docker experience.
- **Host baseline:** Ubuntu Server LTS or Debian on a mini PC, spare desktop, or VM. Synology, TrueNAS, Unraid, and Proxmox differences are called out where they matter.
- **Networking baseline:** LAN-only (`http://<server-ip>:<port>`) first; remote access (Tailscale/WireGuard vs. reverse proxies) is covered in [Chapter 08](08-networking-security-and-ops.md).
- **Reference implementation:** [`starter-stack/`](starter-stack/README.md) contains a validated, annotated `docker-compose.yml` and `.env.example` aligned with every chapter.

**How to use this guide:** Read Chapters 01–03 in order—they cover architecture, storage layout, and Docker Compose fundamentals that everything else depends on. Read Chapter 04 (Usenet), Chapter 05 (Torrents + VPN), or both depending on how you plan to acquire media. Use Chapters 06–08 and [`starter-stack/`](starter-stack/README.md) to wire, tune, and run the stack.

---

## Chapter Map

| # | Chapter | Focus |
|---|---|---|
| **01** | [Big Picture & Architecture](01-big-picture-and-architecture.md) | App responsibilities, end-to-end flow, hardware/QSV sizing, OS/NAS trade-offs, realistic costs |
| **02** | [Linux Permissions & Storage Layout](02-linux-and-storage-basics.md) | `PUID`/`PGID`/`UMASK`, unified `/data` tree, hardlinks & atomic moves, `/etc/fstab`, local SSD vs. NFS/SMB |
| **03** | [Docker & Docker Compose](03-docker-and-compose-basics.md) | Container mental model, official Docker install, Compose anatomy, `.env`, internal DNS, daily commands |
| **04** | [Usenet & SABnzbd](04-usenet-and-sabnzbd.md) | Providers, backbones, DMCA vs. NTD, unlimited + block accounts, indexers, SSL, SABnzbd settings |
| **05** | [Torrents, Gluetun VPN & qBittorrent](05-torrents-vpn-and-qbittorrent.md) | Swarms, public vs. private trackers, VPN port forwarding, Gluetun kill-switch, leak verification, Usenet vs. Torrents |
| **06** | [The Servarr (*arr) Stack](06-servarr-stack.md) | Wiring order, internal Docker URLs, Sonarr/Radarr/Prowlarr/Bazarr/Seerr settings, quality & naming rules |
| **07** | [Jellyfin Playback & Transcoding](07-jellyfin-guide.md) | Jellyfin vs. Plex/Emby, libraries, clients, Direct Play vs. transcoding, Intel Quick Sync (QSV) setup |
| **08** | [Security, Remote Access & Operations](08-networking-security-and-ops.md) | Hardening, Tailscale/WireGuard vs. reverse proxies, SQLite-safe backups, updates, troubleshooting, upgrades |
| **Stack** | [Starter Stack](starter-stack/README.md) | Validated `docker-compose.yml` and `.env.example` matching this guide |

---

## Starter Stack Services

| Service | Role | Default LAN URL | Notes |
|---|---|---|---|
| **Jellyfin** | Media server & streaming | `http://<server-ip>:8096` | Open-source; free Intel QSV hardware transcoding |
| **Seerr** | Request portal (movies & TV) | `http://<server-ip>:5055` | Official successor to Jellyseerr & Overseerr |
| **Sonarr** | TV series automation | `http://<server-ip>:8989` | Tracks episodes, grabs releases, renames & imports |
| **Radarr** | Movie automation | `http://<server-ip>:7878` | Tracks movies, grabs releases, renames & imports |
| **Prowlarr** | Central indexer/tracker manager | `http://<server-ip>:9696` | Syncs indexers and trackers to Sonarr & Radarr |
| **Bazarr** | Subtitle automation | `http://<server-ip>:6767` | Pulls `.srt` subtitles for Sonarr & Radarr libraries |
| **SABnzbd** | Usenet download client | `http://<server-ip>:8080` | Downloads, PAR2-repairs, and unpacks NZBs |
| **Gluetun** *(optional profile)* | VPN network sidecar | *(no web UI)* | Firewall kill-switch wrapping qBittorrent |
| **qBittorrent** *(optional profile)* | BitTorrent client | `http://<server-ip>:8081` | Shares Gluetun's network; zero non-VPN egress |

---

## Glossary

- **Container / Image:** An *image* is a read-only app blueprint; a *container* is a disposable running instance of that blueprint.
- **Bind Mount:** A host directory mapped into a container so configs and media survive container replacement.
- **Indexer / Tracker:** Search catalogs for Usenet (indexers) and BitTorrent (trackers). They return metadata (`.nzb` / `.torrent`), not the video files themselves.
- **Hardlink:** Two directory entries pointing to the same data blocks on disk. Lets qBittorrent keep seeding while Jellyfin reads a clean renamed copy—using zero extra space.
- **Atomic Move:** An instant metadata-only rename/move within one filesystem—zero byte copying.
- **Direct Play vs. Transcoding:** *Direct Play* streams the original file untouched (~0% CPU). *Transcoding* re-encodes video/audio on the fly when the client cannot decode the source format.
- **Reverse Proxy:** A web front end (Caddy, Nginx Proxy Manager, Traefik) terminating HTTPS and routing hostnames (`https://jellyfin.example.com`) to backend container ports.

---

## Legal & Privacy Note

Every tool in this guide is open-source networking, automation, and media-management software. **You are solely responsible for complying with local copyright laws and your ISP's terms of service.** Understand how Usenet and BitTorrent expose network metadata before enabling download clients.

---

**Next:** [Chapter 01: Big Picture & Architecture](01-big-picture-and-architecture.md)
