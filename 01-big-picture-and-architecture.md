# Chapter 01: Big Picture & Architecture

> **BLUF:** A self-hosted media stack splits work across 7–9 single-purpose containers so you can swap download methods or front ends without rebuilding the system. Before buying hardware or installing an OS, lock down four decisions: an Intel CPU with Quick Sync (if you will ever transcode), a fast local SSD for configs paired with CMR bulk storage, wired Ethernet with a static LAN IP, and whether you want Usenet, Torrents (+ VPN), or both.

---

## 1. Component Roles

Each container owns one job:

| App | Responsibility | What It Does **Not** Do |
|---|---|---|
| **Jellyfin** | Indexes `/data/media` and streams to clients | Does not download or organize raw files |
| **Seerr** | User-facing browse and request portal | Does not search indexers or touch disk media |
| **Sonarr / Radarr** | Track wanted TV / movies, enforce quality rules, rename & import | Never download files directly |
| **Prowlarr** | Central registry of Usenet indexers and torrent trackers; syncs to Sonarr/Radarr | Does not manage libraries or downloads |
| **SABnzbd** | Downloads, PAR2-repairs, and unpacks Usenet NZBs | Does not rename into library structure |
| **qBittorrent** | Downloads and seeds BitTorrent releases | Has no direct internet access—routed through Gluetun |
| **Gluetun** | Encrypted VPN tunnel with container-level firewall kill-switch | Does not download anything itself |
| **Bazarr** | Fetches matching `.srt` subtitles for Sonarr & Radarr | Does not grab video files |

### End-to-End Request Flow

```mermaid
flowchart TD
    User["You / Family"] -->|"1. Request"| Seerr["Seerr"]
    Seerr -->|"2. Queue TV / Movie"| Arr["Sonarr & Radarr"]
    Prowlarr["Prowlarr"] -->|"Syncs indexers & trackers"| Arr
    Arr -->|"3. Search releases"| Prowlarr
    Arr -->|"4a. Send NZB"| SAB["SABnzbd (Usenet)"]
    Arr -->|"4b. Send Torrent"| Qbit["qBittorrent (via Gluetun VPN)"]
    SAB -->|"5. Unpack to /data/usenet"| Disk[("Unified /data Storage")]
    Qbit -->|"5. Seed in /data/torrents"| Disk
    Arr -->|"6. Atomic move / hardlink to /data/media"| Disk
    Bazarr["Bazarr"] -->|"7. Write .srt to /data/media"| Disk
    Disk -->|"8. Scan & stream"| Jellyfin["Jellyfin"]
    Jellyfin -->|"9. Playback"| User
```

Step **6** is the critical handoff: Sonarr and Radarr watch the download clients, rename finished releases into `/data/media`, and trigger a Jellyfin library scan. Everything in Chapter 02 exists to make Step 6 instant and zero-overhead.

---

## 2. Hardware Sizing

The stack idles near 0% CPU until Jellyfin **transcodes** (re-encodes video on the fly for an incompatible client or low-bandwidth connection) or SABnzbd unpacks a large archive.

### CPU & Hardware Transcoding

Software (CPU-only) 4K transcoding saturates most consumer CPUs. An **Intel integrated GPU with Quick Sync Video (QSV)** handles multiple 4K HDR-to-1080p transcodes at under 15% CPU and single-digit watts.

| Tier | Examples | Transcoding | Idle Draw | Verdict |
|---|---|---|---|---|
| **Intel N-series Mini PC** | Intel N100 / N150 / N97 (Beelink, GMKtec, Minisforum) | 2–4+ 4K HDR→1080p via QSV (includes AV1 decode) | 6–15W | **Best starter choice** (\$130–\$200), silent, low power |
| **Used Office Mini PC** | OptiPlex / ThinkCentre / EliteDesk (Intel 8th–12th Gen i3/i5) | Strong QSV (8th Gen+ = 10-bit HEVC; 11th Gen+ = AV1) | 10–25W | Best used value (\$100–\$250), upgradeable RAM/NVMe |
| **Spare Desktop / Laptop** | Existing hardware | Good if Intel 8th Gen+ or NVIDIA GTX 1050+ | 15–80W+ | Zero-cost way to learn before buying |
| **Raspberry Pi 4 / 5** | ARM SBC + USB drive | **Poor** (Direct Play only) | 3–8W | Skip—usually costs as much as an N100 once kitted out |
| **NAS / Custom Tower** | Synology, DIY 4–8 bay chassis | Check the CPU—many newer Synology Plus units use AMD Ryzen **without an iGPU** | 25–80W | Right call once your library outgrows 1–2 drives (16–100+ TB) |

**CPU baseline:** Target **Intel 8th Gen or newer**, or **N100/N150**. Older 6th-gen-and-earlier Intel chips lack 10-bit HEVC hardware decode, and Intel QSV is far better supported in Jellyfin than AMD VA-API.

### RAM

- **8 GB:** Usable minimum; gets tight during large SABnzbd unpacks plus active seeding.
- **16 GB:** Recommended sweet spot for the full stack.
- **32 GB+:** Only needed if you add ZFS (TrueNAS), Proxmox VMs, or photo/AI workloads (e.g., Immich).

### Storage Split & Capacity Math

Keep **configs/databases** and **bulk media** on different tiers whenever possible:

- **Fast local SSD / NVMe (256 GB–1 TB):** Host OS, Docker engine, app configs/SQLite databases, and Jellyfin metadata/cache. Small random I/O keeps web UIs responsive.
- **Bulk HDDs (CMR only):** Standard 3.5" spinning drives (WD Red Plus, Seagate IronWolf, or refurbished enterprise Exos/Ultrastar).
  - **1080p movie:** 4–12 GB
  - **4K WEB-DL movie:** 15–30 GB | **4K Blu-ray Remux:** 50–85 GB
  - **1080p TV episode (1 hr):** 1.5–4 GB (~25 GB per 10-episode season)
  - A **4 TB** drive fits roughly 300–500 1080p movies; **8–16 TB** is a practical starting point.
- **External USB 3.0 caveat:** One externally powered USB drive is acceptable on a starter mini PC if mounted cleanly via `/etc/fstab`. Avoid multi-bay USB enclosures (DAS) for long-term libraries—USB bridge chips drop connections and hide SMART health data.

### Network

- **Wired Ethernet only** for the server. Concurrent 500+ Mbps downloads and 4K streams over Wi-Fi cause drops and buffering.
- **Static LAN IP** via a router DHCP reservation so client URLs (`http://<server-ip>:8096`) never drift after a reboot.

---

## 3. Operating System & Platform Trade-Offs

This guide targets **Ubuntu Server LTS (24.04)** or **Debian (12/13)**—free, minimal, and transferable. Every Docker Compose pattern in Chapters 03–08 still applies if you run another platform:

| Platform | Cost | Docker Experience | Strengths | Trade-Offs |
|---|---|---|---|---|
| **Ubuntu Server / Debian** *(baseline)* | Free | Native Engine + Compose | Lightweight, full control, minimal overhead | Terminal-managed mounts and updates |
| **Proxmox VE** *(running Ubuntu VM)* | Free | Inside Linux VM | VM snapshots, easy multi-service isolation | Extra hypervisor layer; Intel iGPU passthrough (`/dev/dri`) takes extra work |
| **Unraid** | Paid | Web UI + Compose plugin | Mix arbitrary drive sizes; approachable web UI | Paid license; boots off USB flash; slower parity writes |
| **TrueNAS Scale** | Free | Native Docker Compose | ZFS bitrot protection and snapshots | ZFS wants more RAM, matched drives, stricter ACLs |
| **Synology DSM** | With hardware | Container Manager | Turnkey hardware + SHR RAID | High cost per bay; watch for AMD models without iGPU |
| **Windows / macOS (Docker Desktop)** | OS | Hidden Linux VM | Familiar desktop | **Avoid for 24/7 servers:** high overhead, bad bind-mount performance, broken QSV passthrough, forced reboots |

---

## 4. Ongoing Costs

| Component | Typical Cost | Needed? |
|---|---|---|
| Linux, Docker, Jellyfin, Servarr (`*arr`), SABnzbd, qBittorrent | **\$0** | Core stack |
| Electricity (N100 mini PC + 1 HDD, ~15W 24/7) | ~\$1–\$4/mo | Core stack |
| Usenet unlimited provider | ~\$3–\$8/mo (\$25–\$50/yr on sales) | Usenet only |
| Usenet indexers (1–2 reliable indexers) | ~\$10–\$20/yr each | Usenet only |
| VPN with WireGuard (+ optional port forwarding) | ~\$3–\$6/mo | Torrents |
| Domain name (optional, for HTTPS later) | ~\$10/yr | Not needed for LAN-only |

---

## 5. Planning Pitfalls

- **Under-specifying transcoding hardware:** A Raspberry Pi or non-iGPU NAS works until a remote phone or browser triggers a 4K transcode, then grinds to a halt. Buy Intel QSV up front if you are buying new hardware.
- **Running 24/7 on Windows Docker Desktop:** VM overhead, slow file sharing, awkward GPU access, and unexpected reboots make it a constant headache. Use dedicated Linux (bare metal, VM, or NAS).
- **Buying SMR (Shingled) hard drives:** SMR drives crater in write speed during sustained SABnzbd unpacking and torrent seeding. Verify **CMR** before buying.
- **Defaulting to 4K Remuxes on small storage:** One 4K Remux equals 8–10 solid 1080p movies. Start at 1080p until you know your storage budget and client capabilities.
- **Putting the server on Wi-Fi or dynamic DHCP:** Causes buffering under load and breaks bookmarks whenever your router reassigns the IP.

---

**Next:** [Chapter 02: Linux Permissions & Storage Layout](02-linux-and-storage-basics.md)
