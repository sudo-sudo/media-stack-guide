# Chapter 01: The Big Picture & Architecture

**What you'll learn:**
- What each application in a media stack does (and why there are so many of them)
- How a movie or TV show flows automatically from request to playback
- Hardware, power, storage, and operating system considerations before you buy or install anything

---

## Why Is It Split Into Multiple Apps?

A common first reaction from beginners is: *"Why do I need 7–9 separate programs just to watch movies?"*

Think of the stack like a well-run restaurant instead of one person trying to do everything:

- **Jellyfin** is the **dining room**: it presents your library beautifully and streams video to your TV, phone, tablet, or browser.
- **Seerr** is the **menu / request kiosk**: you (or family members) browse movies and shows and click "Request."
- **Sonarr (TV)** and **Radarr (Movies)** are the **kitchen managers**: they know what you want, what quality you prefer, what you already have, and how files should be named. They **never download files themselves**.
- **Prowlarr** is the **supplier directory**: instead of typing your Usenet indexers and torrent trackers separately into Sonarr and Radarr, you add them once in Prowlarr and it syncs them automatically.
- **SABnzbd (Usenet)** and **qBittorrent (Torrents)** are the **delivery trucks**: they do the actual downloading when told to by Sonarr or Radarr.
- **Gluetun** is an **armored tunnel (VPN)** wrapped around qBittorrent so BitTorrent traffic can never leak onto your regular home internet connection.
- **Bazarr** is the **translator**: it watches Sonarr and Radarr and downloads matching subtitles automatically.

Because each app has one focused job, you can swap pieces out easily (for example, using Usenet only, Torrents only, or both) without rebuilding everything.

---

## How Everything Connects (End-to-End Flow)

Here is what happens behind the scenes when you request a movie or TV show:

```mermaid
flowchart TD
    User["You / Family"] -->|"1. Browse & Request"| Seerr["Seerr (Requests)"]
    Seerr -->|"2. Send Movie / TV Request"| Arr["Radarr (Movies) & Sonarr (TV)"]
    Prowlarr["Prowlarr (Indexers & Trackers)"] -->|"Syncs search sources"| Arr
    Arr -->|"3. Search for best matching release"| Prowlarr
    Arr -->|"4a. Send NZB"| SAB["SABnzbd (Usenet)"]
    Arr -->|"4b. Send Torrent"| Qbit["qBittorrent (inside Gluetun VPN)"]
    SAB -->|"5. Download & unpack to /data/usenet"| Disk[("Shared /data Storage")]
    Qbit -->|"5. Download & seed in /data/torrents"| Disk
    Arr -->|"6. Import via Atomic Move / Hardlink to /data/media"| Disk
    Bazarr["Bazarr (Subtitles)"] -->|"7. Fetch subtitles into /data/media"| Disk
    Disk -->|"8. Scan & Stream"| Jellyfin["Jellyfin Media Server"]
    Jellyfin -->|"9. Watch on TV / Phone / Web"| User
```

Notice step **6**: Sonarr and Radarr monitor SABnzbd and qBittorrent. The moment a download finishes, they verify it, rename it cleanly (e.g., `Inception (2010)/Inception (2010).mkv`), place it into `/data/media/...`, and tell Jellyfin to scan it. Within seconds, it appears on your TV with posters, cast info, descriptions, and subtitles.

---

## Hardware Considerations

You do **not** need an expensive enterprise server to start. Most home media stacks idle at very low CPU usage until Jellyfin needs to **transcode** (convert) a video on the fly.

### 1. CPU & Hardware Transcoding (Most Important Hardware Choice)

If a TV or phone can't play a video's original format, Jellyfin converts it in real time (**transcoding**). Doing this on the CPU alone can peg an older processor at 100%, while an **Intel integrated GPU (Quick Sync Video / QSV)** can transcode multiple 4K streams using under 15% CPU and just a few watts of power.

| Hardware Tier | Examples | Transcoding Ability | Power Draw | Best For |
|---|---|---|---|---|
| **Budget Mini PC (Sweet Spot)** | Intel N100 / N150 / N97 mini PC (Beelink, GMKtec, Minisforum) | 2–4+ simultaneous 4K HDR→1080p streams via Intel QSV | ~6–15W idle | Most beginners; quiet, cheap (\$130–\$200), low electric bill |
| **Used Office Mini PC** | Dell OptiPlex / Lenovo ThinkCentre / HP EliteDesk (Intel 8th–12th Gen i3/i5) | Excellent Intel QSV (8th Gen+ handles 10-bit HEVC; 11th Gen+ adds AV1 decode) | ~10–25W idle | Great value (\$100–\$250 used), easy to upgrade RAM/SSD |
| **Old Desktop / Laptop** | Whatever you already own | Depends on CPU/GPU; Intel 8th Gen+ or NVIDIA GTX 1050+ works well | 15–80W+ | Free way to learn before spending money |
| **Raspberry Pi 4 / 5** | SBCs with USB drives | **Poor** for video transcoding (Direct Play only) | ~3–8W | Only if all clients Direct Play and library is small; usually **worse value than an N100 mini PC** |
| **Dedicated NAS / Custom Tower** | Synology, DIY Fractal Node / Jonsbo case with 4–8 HDD bays | Depends on CPU (note: some newer Synology models use AMD Ryzen **without** an iGPU!) | 25–80W | Large libraries (16TB–100TB+) needing internal drive bays |

> **Rule of thumb for Intel CPUs:** Look for **Intel 8th Generation (Coffee Lake) or newer**, or an **Intel N100/N150**. Avoid older 6th-gen-and-earlier Intel CPUs for 4K HEVC 10-bit transcoding, and be cautious with AMD Ryzen NAS units if you need heavy transcoding (AMD VA-API works, but Intel Quick Sync is much better supported and more reliable in Jellyfin).

### 2. RAM (Memory)

- **Minimum:** 8 GB RAM (tight once you add a large library + SABnzbd unpacking + qBittorrent).
- **Recommended:** **16 GB RAM** (comfortable headroom for everything in this guide plus room to grow).
- **Optional:** 32 GB+ if you later run ZFS (TrueNAS), VMs (Proxmox), or photo/AI services (like Immich).

### 3. Storage: Fast Local Disk + Bulk Media Storage

Separate **system/config storage** from **bulk media storage** whenever possible:

- **OS, Docker, and App Configs (SSD / NVMe):** 256 GB–1 TB SSD. Databases (SQLite in `*arr` apps and Jellyfin) and Jellyfin thumbnails/metadata are tiny random reads/writes—putting them on an SSD makes the web UIs feel snappy.
- **Media & Downloads (HDD):** Standard spinning hard drives (CMR, not SMR if buying new—e.g., WD Red Plus, Seagate IronWolf, or enterprise refurbished drives like Exos/Ultrastar) give the best cost per terabyte.
  - Rough capacity guide:
    - 1080p movie (good quality): **4–12 GB**
    - 4K movie (WEB-DL): **15–30 GB** | 4K Remux (untouched Blu-ray): **50–85 GB**
    - 1080p TV episode (1 hr): **1.5–4 GB** (a 10-episode season = ~25 GB)
  - A **4 TB drive** holds ~300–500 1080p movies or a mix of ~150 movies + 50 TV seasons. An **8–16 TB drive** is a very comfortable starting point.

> **Important storage caveat for USB drives:** A single external USB 3.0 hard drive works fine to learn on a mini PC, *provided* it has its own wall power supply and you configure a proper mount in `/etc/fstab`. However, USB multi-bay enclosures (DAS) can occasionally drop connections or obscure drive health (SMART data). If you plan to grow beyond 1–2 drives, consider a proper internal-bay PC case or a dedicated NAS.

### 4. Network

- **Use wired Ethernet**, not Wi-Fi, for the server itself. Downloading at hundreds of Mbps while streaming 4K over Wi-Fi causes buffering and dropped connections.
- Give your server a **static local IP address** (either via a DHCP reservation in your router—recommended—or statically in Linux) so `http://<server-ip>:8096` never changes after a reboot.

---

## Operating System & Platform Comparison

This guide's terminal commands target **Ubuntu Server LTS (24.04)** or **Debian (12/13)** because they are free, rock-solid, have massive community support, and teach transferable Linux skills. Here is how other popular platforms compare:

| Platform | Cost | Difficulty | Docker Support | Pros | Cons / Considerations |
|---|---|---|---|---|---|
| **Ubuntu Server / Debian** *(this guide's baseline)* | Free | Beginner–Intermediate | Native Docker Engine + Compose | Lightweight, huge community, works on any PC/mini PC/VM, full control | You manage drives and mounts via terminal (covered in Ch. 02) |
| **Proxmox VE** (Hypervisor running an Ubuntu VM) | Free | Intermediate | Run Docker inside a Linux VM | Easy snapshots/backups of the entire VM; run multiple isolated servers on one box | Extra layer to learn; passing through Intel iGPU (`/dev/dri`) to a VM takes extra setup |
| **Unraid** | Paid license | Beginner-friendly | Built-in Docker GUI + Compose plugin | Mix-and-match different drive sizes easily; great web UI & app store | Paid; boots from USB flash drive; parity writes are slower than RAID |
| **TrueNAS Scale** | Free | Intermediate | Built-in Docker (Compose supported) | Enterprise-grade ZFS filesystem (bitrot protection, snapshots) | ZFS likes more RAM and matched drives; stricter permissions model |
| **Synology DSM** | Included with NAS hardware | Beginner-friendly | Container Manager (Docker Compose) | Turnkey hardware + easy RAID (SHR) + great power efficiency | Expensive per bay; newer Plus models often lack Intel iGPU for transcoding |
| **Windows / macOS (Docker Desktop)** | Free/OS | Beginner | Runs inside a hidden Linux VM | Familiar desktop OS | **Not recommended** for 24/7 media servers: high overhead, poor file-sharing performance, awkward hardware transcoding, forced reboots |

> **Recommendation for beginners:** Install **Ubuntu Server LTS** (minimal, no desktop GUI needed—you'll manage it over SSH and web browsers) on a spare PC or Intel N100 mini PC. If you already own a Synology, Unraid, or TrueNAS box, every Docker Compose concept, folder layout, and app setting in Chapters 03–08 still applies directly!

---

## Budget Considerations (Upfront & Ongoing)

Before you start, here is a realistic breakdown of ongoing costs depending on which download method you choose:

| Component | Cost | Required? |
|---|---|---|
| **Jellyfin + Servarr (`*arr`) + Docker + Linux** | **\$0** (all open-source) | Yes |
| **Electricity** (Intel N100 mini PC + 1 HDD, ~12–20W 24/7) | ~\$1–\$4/month | Yes |
| **Usenet Provider** (unlimited plan) | ~\$3–\$8/month (often \$25–\$50/yr on sales) | Only if using Usenet |
| **Usenet Indexer(s)** (1–2 good indexers) | ~\$10–\$20/year each | Only if using Usenet |
| **VPN Provider** (with WireGuard + port forwarding) | ~\$3–\$6/month | **Strongly recommended** if using Torrents |
| **Domain name** (only if adding HTTPS/reverse proxy later) | ~\$10/year | Optional (not needed for LAN-only) |

---

## Common Pitfalls at the Planning Stage

Avoid these frequent early mistakes before spending money or installing an OS:

1. **Buying hardware that can't transcode (when you actually need it):** A Raspberry Pi or an AMD-only Synology NAS works fine if *every* client Direct Plays, but stutters badly the moment a phone or browser requests a 4K transcode. An Intel N100/N150 mini PC often costs *less* than a fully kitted-out Raspberry Pi and transcodes circles around it.
2. **Running a 24/7 media server on Windows Docker Desktop:** Docker Desktop on Windows runs inside a hidden Linux VM with high RAM overhead, quirky file permissions, awkward GPU passthrough, and surprise Windows Update reboots. A dedicated Linux install (or Linux VM/NAS) is dramatically smoother.
3. **Underestimating storage growth (especially 4K):** A single 4K Remux movie can be 60–85 GB, and a long-running 1080p TV series can exceed 300 GB. Plan for an HDD bay or upgrade path early, and default to sensible 1080p profiles until you know your actual growth rate.
4. **Buying SMR (Shingled) hard drives for bulk media/downloads:** Shingled Magnetic Recording (SMR) drives drop to painfully slow write speeds during sustained workloads like SABnzbd unpacking or torrent writes. Stick to **CMR** drives (e.g., WD Red Plus, Seagate IronWolf, or enterprise Exos/Ultrastar).
5. **Putting the server on Wi-Fi or skipping a static LAN IP:** Wi-Fi introduces packet loss and buffering during concurrent downloads + 4K streams, and a DHCP IP change breaks every saved bookmark and Jellyfin client connection. Always use wired Ethernet + a router DHCP reservation.

---

## Planning Questions to Decide Before You Start

Before building your server, decide on four basics:
- **Host OS & hardware:** Spare PC / Intel mini PC on Ubuntu Server or Debian, a Proxmox VM, or an existing NAS?
- **Storage split:** Where will fast local configs live (SSD) vs. bulk media + downloads (HDD / single NAS share)?
- **Acquisition method:** Usenet only, Torrents (+ VPN) only, or both?
- **Access model:** Start LAN-only (`http://<server-ip>:<port>`), and decide whether you'll eventually want Tailscale/WireGuard or a reverse proxy for remote viewing.

---

**Next:** **[Chapter 02: Linux & Storage Fundamentals](02-linux-and-storage-basics.md)** — core Linux concepts, permissions, and the single most important foundation in any media server: **the folder structure**.
