# Chapter 07: Jellyfin Playback & Transcoding

> **BLUF:** Jellyfin gives you hardware transcoding, unlimited users, and mobile streaming for \$0 with zero cloud lock-in. Mount your media read-only (`:ro`), never judge playback quality from Chrome or Firefox, use text `.srt` subtitles via Bazarr to avoid CPU burn-in, and enable Intel Quick Sync (QSV) in stages—verify basic hardware transcoding before turning on HDR tone mapping or Low-Power encoding.

---

## 1. Jellyfin vs. Plex vs. Emby

| Dimension | Jellyfin | Plex | Emby |
|---|---|---|---|
| **Cost** | **\$0, open-source** | Free tier + paid Plex Pass | Free tier + paid Emby Premiere |
| **Hardware Transcoding** | **Free** (QSV, VA-API, NVENC) | Paid (Plex Pass) | Paid (Premiere) |
| **Account / Privacy** | **100% local**, works offline | Requires Plex.tv cloud login + ad-supported tabs | Optional cloud connect |
| **Mobile Apps** | Free | Paid unlock / Pass | Paid unlock |
| **TV Client Coverage** | Strong on Android/Google TV & Apple TV; weaker on old Smart TVs | Broadest built-in Smart TV support | Good Smart TV support |
| **Remote Access** | Self-managed (Tailscale or reverse proxy, Ch. 08) | Built-in relay/wizard | Manual |

**Trade-off:** Jellyfin avoids subscriptions and cloud dependencies; the cost is configuring your own remote access (5 minutes with Tailscale) and using a cheap streaming stick (e.g., \$20 Onn 4K / Apple TV) instead of aging built-in Smart TV apps.

---

## 2. Initial Setup & Library Structure

Open `http://<server-ip>:8096` (internal URL: `http://jellyfin:8096`):

| Setting | Recommended Value | Why |
|---|---|---|
| **Admin Account** | Strong admin login; create a separate non-admin profile for daily TV watching | Limits accidental setting changes on shared living-room screens |
| **Movies Library** | Type `Movies`, folder `/data/media/movies`, metadata: TheMovieDb | Matches Radarr root folder |
| **TV Shows Library** | Type `Shows`, folder `/data/media/tv`, metadata: TheMovieDb (optional TVDB plugin) | Matches Sonarr root folder |
| **Trickplay Thumbnails** | **OFF** initially | Hover-preview generation burns CPU on initial scan and consumes gigabytes of SSD cache; enable later after QSV works |
| **Remote Access Wizard** | **Allow remote connections: OFF** (for LAN start); **Automatic port mapping (UPnP): OFF** | Never let apps punch router holes automatically; handle remote access cleanly in Ch. 08 |
| **User Permissions** | Non-admins: **Allow media deletion: OFF**; configure Parental Ratings & library access as needed | Combined with `:ro` volume mount, prevents accidental library deletion |

**Expected folder layout** (automated by Ch. 06 Sonarr/Radarr naming):

```text
/data/media/
├── movies/Inception (2010) [tmdb-27205]/
│   ├── Inception (2010) [tmdb-27205].mkv
│   └── Inception (2010) [tmdb-27205].en.srt
└── tv/Breaking Bad (2008) [tvdb-81189]/
    └── Season 01/Breaking Bad (2008) - S01E01 - Pilot.mkv
```

> **Why `/data/media:/data/media:ro`:** Mounting media read-only lets Jellyfin stream everything while making it impossible for Jellyfin (or a misconfigured user) to delete media files. Metadata lives in `/config`, and Bazarr writes `.srt` files directly.

### Instant Library Scans From Sonarr & Radarr

In Jellyfin (*Dashboard → API Keys*), create keys for `Sonarr` and `Radarr`. In each app (*Settings → Connect → Emby / Jellyfin*), enter Host `jellyfin`, Port `8096`, API key, and check **On Import / On Upgrade / On Rename** + **Update Library**. New downloads appear in Jellyfin within seconds instead of waiting for scheduled scans.

---

## 3. Direct Play vs. Transcoding & Client Choice

| Mode | What Happens | Server Load | Quality |
|---|---|---|---|
| **Direct Play** *(goal)* | Original file streamed untouched | ~0% | 100% original |
| **Direct Stream (Remux)** | Video untouched; container or audio track repackaged (e.g., TrueHD → AAC) | ~2–5% CPU | Original video |
| **Transcoding** | Real-time video decode + re-encode | High on CPU; low on Intel QSV GPU | Slightly reduced |

**Four common transcode triggers:**
1. **Unsupported codec** on the client (e.g., HEVC 10-bit or AV1 in a browser).
2. **Image/styled subtitles (`PGS`, `VOBSUB`, `ASS`)** on clients that cannot render them natively—forces CPU frame burn-in. Fix: let Bazarr pull `.srt` files or use a capable client.
3. **Bandwidth cap** (e.g., 40 Mbps 4K file over slow hotel Wi-Fi).
4. **HDR on an SDR screen** (requires HDR-to-SDR tone mapping so colors do not look washed out).

### Use Real Clients (Not Chrome/Firefox)

Web browsers lack native support for AC3/DTS/TrueHD and several video profiles, forcing unnecessary transcodes. Use dedicated apps:

| Platform | Recommended Client | Direct Play |
|---|---|---|
| **Windows / macOS / Linux** | **Jellyfin Media Player** (free, `mpv`-backed) | Excellent |
| **Android TV / Google TV / Fire TV / Onn 4K** | Official **Jellyfin for Android TV** | Very good |
| **Apple TV** | **Swiftfin** (free) or **Infuse** (paid, gold standard incl. DV) | Excellent |
| **iOS / iPadOS** | Official **Jellyfin Mobile**, **Swiftfin**, or **Streamyfin** | Very good |
| **Android Mobile** | Official **Jellyfin**, **Findroid**, or **Streamyfin** | Very good |
| **Samsung / LG Built-in TV OS** | LG store app / Samsung sideload | Mixed—prefer a dedicated streaming box |

---

## 4. Enabling Intel Quick Sync (QSV) Hardware Transcoding

Applies to bare-metal Linux hosts (or VMs with Intel iGPU passthrough) running Intel 8th–14th Gen or N100/N150 CPUs.

### 1. Check Host Device & `render` Group ID

```bash
ls -la /dev/dri                          # Expect renderD128
getent group render | cut -d: -f3        # Note numeric GID (commonly 109, 992, or 993)
```

*(If `ls /dev/dri` is empty inside a Proxmox VM, the Intel iGPU is not passed through yet—Jellyfin still runs cleanly on CPU for Direct Play and 1080p until you configure passthrough or an LXC.)*

### 2. Pass the Device Into Compose

Set `RENDER_GID=<number>` in `~/media-stack/.env`, uncomment `devices:` and `group_add:` under `jellyfin` in `docker-compose.yml`, and recreate:

```yaml
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "${RENDER_GID}"
```

```bash
cd ~/media-stack && docker compose up -d jellyfin
docker exec jellyfin ls -la /dev/dri     # Confirm renderD128 is visible inside container
```

### 3. Configure Jellyfin in Stages (*Dashboard → Playback → Transcoding*)

1. **Stage 1 — Verify basic QSV first:**
   - Hardware acceleration: **Intel QuickSync (QSV)** | QSV Device: `/dev/dri/renderD128`.
   - Hardware decoding: `H264`, `HEVC`, `MPEG2`, `VP9`, `HEVC 10bit`, `VP9 10bit` (+ **`AV1`** on Intel 11th Gen+ / N100 / N150).
   - Enable hardware encoding: **ON** (optional: HEVC encoding for remote streams).
   - Leave **Low-Power encoding** and **Tone Mapping** OFF until Stage 1 passes.
2. **Verify Stage 1:** Play a 1080p/4K video in a browser forced down to `720p - 4 Mbps`. Open *Dashboard → Activity → Playback Info (`i`)*: confirm **Transcoding (Hardware)** at high FPS (60–200+ fps) and modest host CPU (~5–20% in `docker stats`). Optionally install `intel-gpu-tools` and run `sudo intel_gpu_top` to confirm GPU Video engine load.
3. **Stage 2 — Enable HDR Tone Mapping:** Turn on **Enable tone mapping** (VPP or OpenCL) and re-test an HDR file on an SDR screen.
4. **Stage 3 — Optional Low-Power Encoding:** Enable only after confirming Linux GuC/HuC firmware is loaded per Jellyfin's Intel QSV docs.

---

## 5. Pitfalls

- **Mounting `/dev/dri` without `group_add` (`RENDER_GID`):** QSV fails silently with a permission error and drops back to 100% CPU software transcoding (or playback failure).
- **Enabling QSV, Tone Mapping, and Low-Power encoding all at once:** When playback errors out, you will not know which feature broke. Stage and test them in order.
- **Blaming the server when testing in a web browser:** Always confirm playback behavior in Jellyfin Media Player or a real TV app before tuning transcoding.
- **Ignoring image subtitles (`PGS`/`VOBSUB`) or styled `ASS`:** Subtitle burn-in forces full video transcoding even when the client natively supports the video codec.
- **Flat/unstructured media folders:** Dumping loose `.mkv` files into one folder without `(Year)` and `[tmdb-...]` / `[tvdb-...]` causes mismatched posters and broken episode order.

---

## 6. Worthwhile Optional Plugins

Browse *Dashboard → Plugins → Catalog* once core playback is solid:
- **TMDb Box Sets:** Auto-groups movie franchises into Collections.
- **Intro Skipper** *(community repo)*: Adds Netflix-style "Skip Intro" buttons.
- **Playback Reporting:** Watch history and usage metrics.
- **Fanart:** Extra logos, banners, and backdrop art.

---

**Previous:** [Chapter 06: The Servarr (*arr) Stack](06-servarr-stack.md) | **Next:** [Chapter 08: Security, Remote Access & Operations](08-networking-security-and-ops.md)
