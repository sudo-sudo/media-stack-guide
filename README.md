# The Beginner's Guide to Self-Hosted Media: Docker Compose, Usenet, Torrents, Servarr (*arr), and Jellyfin

Welcome! This repository is a **practical overview, reference guide, and annotated example setup** for building a self-hosted home media server with **Docker Compose**, the **Servarr (`*arr`) stack**, **Usenet** and/or **BitTorrent (over VPN)**, and **Jellyfin**.

Rather than acting as a brittle click-by-click install script, every chapter focuses on **how the pieces work, concrete examples, real-world considerations and trade-offs, and common pitfalls to avoid**—assuming novice Linux skills and zero prior Docker Compose experience.

---

## Who This Guide Is For (and How to Use It)

- You have basic computer skills and little-to-no Linux or Docker experience.
- You want a clear mental model of **Jellyfin**, **Sonarr**, **Radarr**, **Prowlarr**, **Bazarr**, **Seerr** (formerly Jellyseerr/Overseerr), **SABnzbd**, and **qBittorrent + Gluetun** before committing to hardware or subscriptions.
- You want to weigh **Usenet vs. Torrents**, **hardware & OS options**, **storage layouts**, and **networking/security trade-offs** with eyes wide open.
- You want a clean, validated **reference `docker-compose.yml`** ([`starter-stack/`](starter-stack/README.md)) you can study, adapt, or launch directly on a LAN-only server (`http://<server-ip>:<port>`).

> **How to read this:** Start with Chapters 01–03 to nail the core architecture, Linux permissions, hardlinks, and Docker concepts. Read Chapters 04 and/or 05 depending on whether you plan to use Usenet, Torrents, or both. Then use Chapters 06–08 and [`starter-stack/`](starter-stack/README.md) as your annotated reference when wiring and operating your own stack.
>
> **Example baseline:** Shell and Docker examples assume **Ubuntu Server** or **Debian** on a mini PC, old desktop/laptop, or VM. Dedicated NAS platforms (Synology, TrueNAS, Unraid) are compared throughout so you know what differs on those systems.

---

## Chapter Map & Recommended Reading Order

Work through the chapters in order—each builds on concepts from the one before it.

| # | Chapter | What It Covers |
|---|---|---|
| **01** | [The Big Picture & Architecture](01-big-picture-and-architecture.md) | How every app fits together, end-to-end request flow, hardware sizing, and OS/NAS choices |
| **02** | [Linux & Storage Fundamentals](02-linux-and-storage-basics.md) | Essential Linux commands, SSH, users/permissions (`PUID`/`PGID`/`UMASK`), TRaSH folder structure, hardlinks, atomic moves, and local vs. network storage |
| **03** | [Docker & Docker Compose Basics](03-docker-and-compose-basics.md) | Containers vs. VMs, images, volumes, ports, networks, installing Docker on Ubuntu/Debian, and reading/operating a `docker-compose.yml` + `.env` |
| **04** | [Usenet Deep Dive & SABnzbd](04-usenet-and-sabnzbd.md) | How Usenet works, backbones, providers, block accounts, indexers, retention, DMCA/NTD takedowns, costs, and configuring SABnzbd |
| **05** | [Torrents, VPNs (Gluetun), & qBittorrent](05-torrents-vpn-and-qbittorrent.md) | How BitTorrent works, public vs. private trackers, ratios, VPN kill-switches with Gluetun, port forwarding, qBittorrent setup, and Usenet vs. Torrents comparison |
| **06** | [The Servarr (*arr) Media Stack](06-servarr-stack.md) | Wiring Prowlarr, Sonarr, Radarr, Bazarr, and Seerr together; quality profiles, naming, categories, and avoiding duplicate copies |
| **07** | [Jellyfin Setup, Playback & Transcoding](07-jellyfin-guide.md) | Installing and configuring Jellyfin, folder naming, libraries, user accounts, clients, Direct Play vs. transcoding, and Intel Quick Sync hardware acceleration |
| **08** | [Networking, Security, Operations & Next Steps](08-networking-security-and-ops.md) | Security hygiene, remote access (Tailscale/WireGuard vs. reverse proxies), SQLite-safe backups, updates, troubleshooting, and optional upgrades (Recyclarr, Tdarr, Cleanuparr, dashboards) |
| **Stack** | [Starter Stack (`starter-stack/`)](starter-stack/README.md) | Ready-to-use, heavily commented `docker-compose.yml` and `.env.example` matching every chapter in this guide |

---

## What Is Included in the Starter Stack

| Service | Role | Default LAN URL | Notes |
|---|---|---|---|
| **Jellyfin** | Media server (streams to TVs, phones, browsers) | `http://<server-ip>:8096` | Free, open-source; supports Intel Quick Sync transcoding |
| **Seerr** | User request portal (movies & TV discovery) | `http://<server-ip>:5055` | Unified successor to Jellyseerr & Overseerr |
| **Sonarr** | TV series automation | `http://<server-ip>:8989` | Tracks episodes, grabs releases, renames & organizes |
| **Radarr** | Movie automation | `http://<server-ip>:7878` | Tracks movies, grabs releases, renames & organizes |
| **Prowlarr** | Central indexer & tracker manager | `http://<server-ip>:9696` | Syncs Usenet indexers and torrent trackers to Sonarr/Radarr |
| **Bazarr** | Automatic subtitle downloader | `http://<server-ip>:6767` | Fetches subtitles for Sonarr & Radarr libraries |
| **SABnzbd** | Usenet download client | `http://<server-ip>:8080` | Downloads, verifies, repairs, and unpacks NZB releases |
| **Gluetun** *(optional profile)* | VPN container with built-in kill-switch | *(no web UI)* | Routes qBittorrent traffic exclusively through your VPN |
| **qBittorrent** *(optional profile)* | BitTorrent download client | `http://<server-ip>:8081` | Shares Gluetun's network; stops traffic if VPN drops |

---

## Core Glossary (Quick Reference)

Don't worry if these terms feel unfamiliar now—every one is explained in context later. Bookmark this table as a cheat sheet:

- **Container**: A lightweight, isolated package containing an application and everything it needs to run.
- **Image**: The read-only blueprint used to create a container (like an installer template).
- **Volume / Bind Mount**: A folder on your Linux machine shared into a container so your settings and media survive container updates.
- **Docker Compose**: A single YAML file (`docker-compose.yml`) that defines and manages all your containers, networks, and folders together.
- **Indexer (Usenet) / Tracker (Torrents)**: A searchable catalog that tells your apps *where* to find a release (they do not host the media files themselves).
- **NZB**: A tiny XML file (like a `.torrent` file for Usenet) that lists all the pieces of a release for SABnzbd to download and reassemble.
- **Hardlink**: Two directory entries pointing to the **exact same data on disk**. Lets a torrent keep seeding while appearing neatly renamed in your Jellyfin folder—using **zero extra disk space**.
- **Atomic Move**: An instant rename/move within the same filesystem that updates only metadata instead of copying gigabytes of data.
- **Direct Play vs. Transcoding**: *Direct Play* sends the original video file straight to your TV/phone with almost zero CPU use. *Transcoding* converts the video/audio on the fly when a client device can't play the original format.
- **Reverse Proxy**: A front-door web server (like Caddy, Nginx Proxy Manager, or Traefik) that gives apps clean HTTPS names (e.g., `https://jellyfin.example.com`) instead of IP addresses and port numbers.

---

## Legal & Privacy Note

The software covered in this guide—Docker, Linux, Jellyfin, Sonarr, Radarr, Prowlarr, Bazarr, Seerr, SABnzbd, qBittorrent, and Gluetun—is open-source automation, networking, and media-management tooling. **You are solely responsible for complying with copyright laws and ISP terms of service in your country.** Use these tools lawfully, respect content creators, and understand the privacy characteristics of Usenet and BitTorrent before configuring download clients.

---

**Ready to start?** Continue to **[Chapter 01: The Big Picture & Architecture](01-big-picture-and-architecture.md)**.
