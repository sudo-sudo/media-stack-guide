# Chapter 06: The Servarr (*arr) Stack

> **BLUF:** Wire the automation stack in strict dependency order—**Sonarr & Radarr → Prowlarr → Bazarr → Jellyfin (Ch. 07) → Seerr**—so every API key exists when the next service asks for it. Use Docker service names (`http://sabnzbd:8080`, `http://gluetun:8081`) for every internal link, enable Forms authentication on every app (API keys still work), and cap quality/size profiles at `HD-1080p` until you know your clients and storage growth.

---

## 1. Wiring Order & Internal Docker URLs

1. **Sonarr (`:8989`) & Radarr (`:7878`):** Auth, naming, hardlinks, root folders, download clients, quality profiles.
2. **Prowlarr (`:9696`):** Connect Sonarr & Radarr, add Usenet indexers / torrent trackers, sync.
3. **Bazarr (`:6767`):** Connect Sonarr & Radarr, configure subtitle providers & language profiles.
4. **Jellyfin (`:8096`, [Chapter 07](07-jellyfin-guide.md)):** Create admin user and Movies/TV libraries first.
5. **Seerr (`:5055`):** Authenticate against Jellyfin, sync libraries, connect Sonarr & Radarr.

Every app lives on `media-net`—always use internal Docker hostnames for container-to-container URLs:

| Service | Internal URL | Service | Internal URL |
|---|---|---|---|
| SABnzbd | `http://sabnzbd:8080` | Prowlarr | `http://prowlarr:9696` |
| qBittorrent *(via Gluetun)* | `http://gluetun:8081` | Bazarr | `http://bazarr:6767` |
| Sonarr | `http://sonarr:8989` | Jellyfin | `http://jellyfin:8096` |
| Radarr | `http://radarr:7878` | Seerr | `http://seerr:5055` |

---

## 2. Sonarr (TV) & Radarr (Movies)

Sonarr and Radarr share the same layout. Toggle **Show Advanced** in Settings so hardlink and naming options are visible.

| Area | Key Settings | Notes / Why |
|---|---|---|
| **Security** | Auth Method: **Forms (Login Page)**; Auth Required: **Enabled** | Protects LAN UI; app-to-app API keys keep working automatically. Copy each app's **API Key** (*Settings → General → Security*) |
| **Media Management → Renaming** | **Rename Movies / Episodes: ON**; use TRaSH/Jellyfin strings below | Embeds `[tmdb-...]` / `[tvdb-...]` IDs so Jellyfin matches metadata accurately, even for remakes |
| **Media Management → Importing** | **Use Hardlinks instead of Copy: ON** | Required for zero-extra-space torrent seeding |
| **Media Management → Root Folders** | Radarr: `/data/media/movies` \| Sonarr: `/data/media/tv` | Final destination libraries scanned by Jellyfin |
| **Download Clients → SABnzbd** | Host: `sabnzbd`, Port: `8080`, SAB API key; Category: `movies` (Radarr) / `tv` (Sonarr) | Must match SABnzbd categories exactly |
| **Download Clients → qBittorrent** | Host: `gluetun`, Port: `8081`, qBit login; Category: `movies` / `tv`; **Remove Completed: ON** *(only after setting seeding limits)* | Removes *paused* torrents once seed goals finish while leaving hardlinked media intact |
| **Profiles & Quality Sliders** | Default profile: **`HD-1080p`**; cap 1080p max size (e.g., ~15 GB for 2 hr movie) | Prevents surprise 50–85 GB 4K Remux downloads and Dolby Vision Profile 7 / TrueHD playback issues |
| **Delay Profiles *(if using Both)*** | Preferred Protocol: **Prefer Usenet**; Torrent Delay: `60` min | Waits up to 1 hr for a clean Usenet release before falling back to torrents |

### Recommended Jellyfin Naming Formats (TRaSH Standard)

**Radarr:**
- Standard Movie Format: `{Movie CleanTitle} ({Release Year}) [tmdb-{TmdbId}] - {Quality Full}`
- Movie Folder Format: `{Movie CleanTitle} ({Release Year}) [tmdb-{TmdbId}]`

**Sonarr:**
- Standard Episode Format: `{Series TitleYear} - S{season:00}E{episode:00} - {Episode CleanTitle} [{Quality Full}]`
- Series Folder Format: `{Series TitleYear} [tvdb-{TvdbId}]`
- Season Folder Format: `Season {season:00}`

---

## 3. Prowlarr (Central Indexer & Tracker Manager)

Open `http://<server-ip>:9696` and enable **Forms** authentication.

| Area | Key Settings | Notes / Why |
|---|---|---|
| **Settings → Apps** | Add **Sonarr** (`http://sonarr:8989`, `Full Sync`) and **Radarr** (`http://radarr:7878`, `Full Sync`) with Prowlarr Server `http://prowlarr:9696` and each app's API key | Adding or editing an indexer in Prowlarr propagates automatically to both apps |
| **Indexers (Usenet)** | Add paid indexers with API key + plan's daily **Query Limit** and **Grab Limit** | Prevents accidental API bans from RSS polling |
| **Indexers (Torrents)** | Enter cookie/API/passkey; set per-tracker **Seed Ratio** and **Seed Time** (minutes, e.g., `14400` = 10 days) | Enforces private-tracker H&R rules automatically |
| **Verification** | Click **Sync App Indexers**, confirm indexers appear in Sonarr/Radarr (*Settings → Indexers*) | Confirms two-way API connectivity |

> **Public tracker caveat:** Many public torrent sites sit behind Cloudflare anti-bot challenges (HTTP 403/503 in Prowlarr). Either add a proxy container like **FlareSolverr** / **Byparr** in Prowlarr or stick to Usenet and API-backed private trackers.

---

## 4. Bazarr (Automatic Subtitles)

Open `http://<server-ip>:6767`.

| Area | Key Settings | Notes / Why |
|---|---|---|
| **Settings → General → Security** | Authentication: **Form** + strong password | Secures LAN UI |
| **Settings → Sonarr / Radarr** | Enable both; Host `sonarr:8989` / `radarr:7878` + API keys | Pulls library paths and release names for accurate subtitle timing |
| **Settings → Providers** | Add 2–3 free providers (e.g., OpenSubtitles.com [free account], Subdl, Podnapisi, Supersubtitles) | Redundancy when one provider rate-limits |
| **Settings → Languages** | Create profile (e.g., `English Standard`—normal or **Forced** only for foreign dialogue; skip **HI** unless desired) and set as default for new Series & Movies | Writes `.srt` files next to videos in `/data/media`, which Jellyfin renders without transcoding |

---

## 5. Seerr (Request Portal)

Finish **Jellyfin initial setup** ([Chapter 07](07-jellyfin-guide.md) Section 2) before opening `http://<server-ip>:5055`.

| Area | Key Settings | Notes / Why |
|---|---|---|
| **Sign-in** | Jellyfin auth via `http://jellyfin:8096` using Jellyfin admin credentials | Lets household users log into Seerr with their own Jellyfin accounts |
| **Libraries** | Toggle ON **Movies** and **TV Shows** → Sync | Prevents duplicate requests for titles already in Jellyfin |
| **Services → Radarr / Sonarr** | Host `radarr:7878` (`/data/media/movies`, `HD-1080p`, Default) and `sonarr:8989` (`/data/media/tv`, `HD-1080p`, Season Folders ON, Default) | Routes approved requests straight into automation |
| **Settings → Users** | Decide **Auto-Approve** vs. **Manual Approval**; set **Request Quotas** (e.g., 5 movies + 2 TV seasons/week) | Stops family/kids from queueing terabytes overnight |

---

## 6. Pitfalls

- **Adding "Remote Path Mappings" on a single-host stack:** Only needed when a download client runs on a separate machine with different paths. Because all containers mount `/data:/data`, leave Remote Path Mappings empty—a bogus mapping breaks imports.
- **Category mismatch (`radarr` vs. `movies`):** Categories in Radarr/Sonarr must match SABnzbd and qBittorrent character-for-character, or imports stall silently.
- **Monitoring "All Episodes" on huge shows or leaving 4K Remuxes uncapped:** Adding a 20-season show with "All Episodes" monitored or wide-open quality sliders can fill a 4 TB drive overnight. Check monitoring scope before searching.
- **Grabbing Dolby Vision Profile 7 / TrueHD unintentionally:** Common in 4K Blu-ray Remuxes; DV P7 displays purple/green tint on unsupported clients and TrueHD triggers audio transcoding. Start with `HD-1080p`, and adopt TRaSH Guides custom formats (via Recyclarr, Ch. 08) before enabling 4K.
- **Ignoring `System → Status` (Health tab):** Sonarr, Radarr, and Prowlarr report broken root folders, permission errors, bad indexers, and stalled clients directly on the Health page—check it first.
- **Seerr crashing on first boot (`EACCES` on `/app/config`):** Official `ghcr.io/seerr-team/seerr` requires `init: true` and runs as non-root UID `1000`. If Docker auto-created `/srv/docker/config/seerr` as `root`, fix ownership with `sudo chown -R 1000:1000 /srv/docker/config/seerr`.

---

**Previous:** [Chapter 05: Torrents, Gluetun VPN & qBittorrent](05-torrents-vpn-and-qbittorrent.md) | **Next:** [Chapter 07: Jellyfin Playback & Transcoding](07-jellyfin-guide.md)
