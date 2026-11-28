# Chapter 07: Jellyfin Setup, Playback & Transcoding

**What you'll learn:**
- Why **Jellyfin** is a fantastic free media server (and how it compares to Plex and Emby)
- Step-by-step Jellyfin initial setup, library configuration, and folder naming rules
- Managing users, parental controls, and picking the best client apps for your TVs & phones
- **Direct Play vs. Transcoding** (what actually causes buffering and high CPU usage)
- How to enable **Intel Quick Sync (QSV) hardware transcoding** in Docker Compose and verify it works

---

## 1. Why Jellyfin? (vs. Plex and Emby)

| Feature | **Jellyfin** | Plex | Emby |
|---|---|---|---|
| **Cost** | **100% Free & Open-Source forever** | Free tier + paid Plex Pass (for hardware transcoding, skip intro, remote streaming) | Free tier + paid Emby Premiere |
| **Hardware Transcoding** | **Free** (Intel QSV, VA-API, NVENC) | Paid (Plex Pass) | Paid (Emby Premiere) |
| **Privacy / Account** | **100% local** — no cloud account, no telemetry, works if internet is down | Requires Plex.tv cloud login; includes ad-supported streaming tabs | Optional cloud connect |
| **Mobile Apps** | **Free** | Requires unlock/Pass for full mobile playback | Paid unlock |
| **Smart TV App Polish** | Good & rapidly improving; best on Android TV / Google TV / Apple TV | Widest built-in Smart TV support (older Samsung/LG/PlayStation) | Good Smart TV support |
| **Remote Access** | You set it up (Tailscale VPN or Reverse Proxy — see Ch. 08) | Built-in relay/port-forward wizard | Manual setup |

**Bottom line:** Jellyfin gives you every premium feature—hardware transcoding, unlimited users, mobile streaming, intro skipping—for **\$0** with zero corporate lock-in. The only real trade-off is that you choose your own remote-access method (which takes 5 minutes with Tailscale in Chapter 08!) and older built-in Smart TVs may prefer a cheap streaming stick.

---

## 2. First-Time Jellyfin Setup

Open Jellyfin in your browser:

```text
http://<server-ip>:8096
```

### Step 1: Create Your Admin Account
1. Choose your display language.
2. Create an **admin** username and strong password. *(Tip: Keep this account for server administration, and optionally create a separate non-admin viewing account for daily watching on living-room TVs!)*

### Step 2: Add Media Libraries
Click **Add Media Library** twice—once for Movies, once for TV Shows:

1. **Movies Library:**
   - **Content Type:** `Movies`
   - **Display Name:** `Movies`
   - **Folders → `+`:** Select `/data/media/movies`
   - **Metadata downloaders:** Keep **TheMovieDb** checked.
   - **Trickplay images** *(hover-to-scrub preview thumbnails)*: Optional—nice UX, but uses extra CPU during initial scan and extra cache disk space. Leave off while testing; enable later if you have hardware acceleration!
2. **TV Shows Library:**
   - **Content Type:** `Shows`
   - **Display Name:** `TV Shows`
   - **Folders → `+`:** Select `/data/media/tv`
   - **Metadata downloaders:** Keep **TheMovieDb** (and optionally TheTVDB plugin).

### Step 3: Remote Access Wizard Screen
- **Uncheck** `Allow remote connections to this server` for now (or leave enabled only on LAN; we handle safe remote access cleanly in Chapter 08).
- **Uncheck** `Enable automatic port mapping` (UPnP) — **never let apps automatically open ports on your router!**
- Finish the wizard and sign in.

---

## 3. Folder & File Naming Rules (So Jellyfin Never Misidentifies Media)

If you use Sonarr and Radarr with our Chapter 06 naming settings, this is handled automatically! If you also add your own existing movies or home videos manually, follow Jellyfin's official structure:

```text
/data/media/
├── movies/
│   ├── Inception (2010) [tmdb-27205]/
│   │   ├── Inception (2010) [tmdb-27205].mkv
│   │   └── Inception (2010) [tmdb-27205].en.srt
│   └── The Matrix (1999) [tmdb-603]/
│       └── The Matrix (1999) [tmdb-603].mkv
└── tv/
    └── Breaking Bad (2008) [tvdb-81189]/
        ├── Season 01/
        │   ├── Breaking Bad (2008) - S01E01 - Pilot.mkv
        │   └── Breaking Bad (2008) - S01E02 - Cat's in the Bag.mkv
        └── Season 02/
            └── Breaking Bad (2008) - S02E01 - Seven Thirty-Seven.mkv
```

> **Notice in our starter Compose file:** Jellyfin mounts `/data/media:/data/media:ro` (**read-only**). That means Jellyfin can read and stream your library cleanly, while being **physically unable to accidentally delete your movies or TV shows**! *(Note: If you ever want Jellyfin to write `.nfo` metadata files or download subtitles directly into your media folders, remove `:ro`—though since Bazarr handles subtitles and Jellyfin stores metadata in `/config`, keeping `:ro` is cleaner and safer.)*

---

## 4. Connecting Jellyfin Back to Sonarr & Radarr (Instant Scans)

Instead of waiting for Jellyfin's scheduled library scan, have Sonarr and Radarr notify Jellyfin the instant a new file imports:

1. In Jellyfin: **Dashboard → API Keys → `+`**, create keys named `Sonarr` and `Radarr`.
2. In **Sonarr** (and repeat in **Radarr**):
   - Go to **Settings → Connect → `+` → Emby / Jellyfin**.
   - **Host:** `jellyfin` | **Port:** `8096` | **API Key:** paste the key you just created.
   - Check **On Import**, **On Upgrade**, and **On Rename**.
   - Check **Update Library** → **Test** → **Save**.

Now a newly downloaded episode appears in Jellyfin within seconds!

---

## 5. Users, Family Profiles & Parental Controls

Go to **Dashboard → Users → `+`**:
- Create an individual profile for each household member so everyone gets their own **Continue Watching**, **Watch History**, and **Seerr** login.
- **Permissions to review for non-admin users:**
  - Uncheck **Allow media deletion** (prevents accidental deletions).
  - Under **Parental Control**, you can set a **Maximum Allowed Parental Rating** (e.g., `PG` for a kids' profile) and restrict which libraries they see.
  - Under **Media Playback**, keep **Allow video playback that requires transcoding** checked unless your server lacks hardware transcoding and you want to force Direct Play.

---

## 6. Direct Play vs. Transcoding (The Most Important Playback Concept)

Understanding this saves you from 90% of "why is my movie buffering?" frustrations:

| Playback Mode | What Happens | Server CPU/GPU Load | Quality |
|---|---|---|---|
| **Direct Play** *(Best!)* | Server sends the untouched file straight to your TV/phone | Almost **0%** | Original (100%) |
| **Direct Stream (Remux)** | Video is untouched; server just swaps container (e.g., MKV → MP4) or converts audio (e.g., TrueHD → AAC) | Very low (~2–5%) | Original video |
| **Transcoding** | Server decodes and re-encodes the entire video stream in real time | **Very High on CPU** (unless using hardware GPU!) | Slightly reduced |

### What Triggers Video Transcoding?
1. **Unsupported video codec** on the client device (e.g., playing an **AV1** or **HEVC 10-bit** file in a web browser or older TV).
2. **Image-based subtitles (`PGS` / `VOBSUB`) or styled anime subtitles (`ASS`)** on clients that can't render them natively—forcing Jellyfin to "burn" subtitles into every video frame!
   - **Fix:** Use **Bazarr** to download text-based **`.srt`** subtitles, or use clients with native ASS/PGS support (Jellyfin Media Player, Android TV app, Swiftfin/Infuse).
3. **Bandwidth limit** (e.g., streaming a 40 Mbps 4K movie over slow hotel Wi-Fi).
4. **HDR video on an SDR screen** (requires **HDR-to-SDR Tone Mapping** so colors don't look washed-out and gray).

### Client App Considerations (Don't Judge Jellyfin by Chrome/Firefox!)
**Web browsers are the worst Jellyfin clients** because browsers lack native support for many audio codecs (AC3, DTS, TrueHD) and container features, forcing unnecessary transcoding. Always use a real client app:

| Device | Recommended Jellyfin Client | Direct Play Support |
|---|---|---|
| **Windows / macOS / Linux** | **Jellyfin Media Player** (free desktop app using `mpv`) | **Excellent** (plays almost anything natively!) |
| **Android TV / Google TV / Nvidia Shield / Onn 4K / Fire TV** | Official **Jellyfin for Android TV** app | **Very Good** (great value: a \$20 Onn 4K box outperforms most built-in Smart TV OSes!) |
| **Apple TV** | **Swiftfin** (free, official) or **Infuse** (paid, gold-standard Direct Play incl. Dolby Vision) | **Excellent** |
| **iOS / iPadOS** | Official **Jellyfin Mobile**, **Swiftfin**, or **Streamyfin** | Very Good |
| **Android Phone/Tablet** | Official **Jellyfin**, **Findroid**, or **Streamyfin** | Very Good |
| **LG WebOS / Samsung Tizen Smart TVs** | LG has official Jellyfin in Content Store; Samsung requires sideloading | Mixed (older TVs struggle with codecs; a dedicated streaming box is strongly recommended) |

---

## 7. Enabling Intel Quick Sync (QSV) Hardware Transcoding

If your Linux server has an **Intel CPU with an integrated GPU** (such as an Intel N100/N150 or 8th–14th Gen Core i3/i5/i7), enabling hardware transcoding takes 5 minutes and lets a tiny mini PC effortlessly transcode multiple 4K streams!

### Step 1: Verify Your Host Sees the Intel GPU
SSH into your Linux server and run:

```bash
ls -la /dev/dri
```

You should see `renderD128` (and usually `card0` or `card1`).

Next, find the numeric Group ID (`GID`) of the `render` group:

```bash
getent group render | cut -d: -f3
```

Write down that number (commonly `109`, `992`, or `993` depending on your distro). *(If `render` returns nothing on an older distro, check `getent group video | cut -d: -f3`.)*

> **Running in a Proxmox VM?** If `ls /dev/dri` is empty inside a VM, your Proxmox host hasn't passed the Intel iGPU through to the VM yet. Jellyfin will still work cleanly on CPU (especially for Direct Play and 1080p transcodes) until you enable PCIe/iGPU passthrough or switch to an LXC container.

### Step 2: Pass the GPU Into Jellyfin via Docker Compose
1. In `~/media-stack/.env`, set:
   ```env
   RENDER_GID=109   # <-- replace with the number from `getent group render`
   ```
2. In `~/media-stack/docker-compose.yml`, uncomment the `devices:` and `group_add:` lines under `jellyfin`:
   ```yaml
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "${RENDER_GID}"
   ```
3. Recreate the Jellyfin container:
   ```bash
   cd ~/media-stack
   docker compose up -d jellyfin
   ```
4. Confirm the container sees the device:
   ```bash
   docker exec jellyfin ls -la /dev/dri
   ```

### Step 3: Enable QSV Inside Jellyfin's Dashboard
Open Jellyfin → **Dashboard → Playback → Transcoding**:
1. **Hardware acceleration:** Select **Intel QuickSync (QSV)**.
2. **QSV Device:** `/dev/dri/renderD128`
3. **Enable hardware decoding for:** Check the codecs your Intel generation supports:
   - **8th–10th Gen Intel:** `H264`, `HEVC`, `MPEG2`, `VP9`, `HEVC 10bit`, `VP9 10bit`
   - **11th–14th Gen & Intel N100/N150:** All of the above **plus `AV1`**!
4. **Hardware encoding options:**
   - Check **Enable hardware encoding**.
   - Check **Allow encoding in HEVC format** *(optional, reduces bandwidth on remote streams if clients support HEVC)*.
   - **Low-Power encoding:** Leave unchecked initially until you confirm basic QSV works (on Linux with GuC/HuC firmware enabled, Intel Low-Power encoding boosts performance further—consult Jellyfin's official Intel Hardware Acceleration docs if you want to tune it later).
5. **Tone Mapping (HDR → SDR):**
   - Leave **unchecked** first so you can verify basic transcoding works cleanly.
   - Once verified, enable **Enable tone mapping** (with **VPP Tone Mapping** or **OpenCL Tone Mapping**) so 4K HDR movies look vibrant instead of washed-out on non-HDR screens!
6. Scroll to the bottom and click **Save**.

### Step 4: Verify Hardware Transcoding Actually Works
1. Open a high-bitrate 1080p or 4K video in your **web browser** (or force a lower quality like `720p - 4 Mbps` in the player's gear menu).
2. In another browser tab, open **Jellyfin Dashboard → Activity** and click the little `i` (**Playback Info**) icon on the active stream:
   - You should see **Transcoding** with a **Hardware** acceleration badge and high transcode FPS (often 60–200+ fps!).
3. Check CPU usage on your server (`htop` or `docker stats`): CPU usage should remain modest (typically **5–20%**) instead of pinning every core at 100%!
   - *(Bonus tool: install `sudo apt install intel-gpu-tools` and run `sudo intel_gpu_top` to watch your Intel GPU's Video engine light up in real time!)*

---

## 8. Common Jellyfin Pitfalls

- **Judging playback performance from Chrome or Firefox:** Web browsers lack native support for many audio codecs (AC3/DTS/TrueHD) and container features, forcing unnecessary transcoding. Always test with a real client app (**Jellyfin Media Player** on desktop, official Android TV app, or Swiftfin/Infuse on Apple TV).
- **Image-based (`PGS`/`VOBSUB`) or styled (`ASS`) subtitles forcing CPU burn-in:** Even when a TV supports the video codec natively, unsupported subtitles force Jellyfin to re-encode every frame to "burn" text into the image. Use **Bazarr** to grab clean `.srt` subtitles, or pick a client that renders PGS/ASS natively.
- **Forgetting `group_add` (`RENDER_GID`) when passing `/dev/dri`:** Mounting `/dev/dri:/dev/dri` without adding the host's numeric `render` group ID causes Intel QSV initialization to fail silently with a permission error—falling back to 100% CPU software transcoding or playback errors.
- **Enabling Tone Mapping and Low-Power encoding all at once:** Verify basic QSV hardware transcoding *first*. Turn on HDR-to-SDR Tone Mapping next, and only enable Low-Power encoding once you've confirmed your Linux kernel has Intel GuC/HuC firmware active.
- **Leaving Jellyfin's `/data/media` mount read-write or giving users delete permission:** Mounting `/data/media:/data/media:ro` (read-only) and unchecking *Allow media deletion* for non-admin users guarantees a stray remote click can never erase your library.
- **Turning on Trickplay thumbnails on a massive library with a tiny SSD:** Generating hover-preview thumbnails consumes significant CPU during initial scans and can quietly eat tens of gigabytes of cache storage on large libraries.
- **Enabling UPnP automatic port mapping in the setup wizard:** Never let Jellyfin open ports on your router automatically; set up deliberate remote access (Tailscale/WireGuard or an HTTPS reverse proxy) as covered in Chapter 08.
- **Sloppy folder naming (missing year or IDs):** Putting 200 loose `.mkv` files in one flat folder or omitting `(Year)` / `[tmdb-...]` leads to mismatched posters, wrong remakes, and broken season numbering.

---

## 9. Useful Optional Jellyfin Plugins

Once everything is humming, browse **Dashboard → Plugins → Catalog** for a few crowd favorites:
- **TMDb Box Sets:** Automatically groups movie franchises (like *Lord of the Rings* or *Star Wars*) into neat Collections.
- **Intro Skipper** *(via community plugin repo)*: Adds a Netflix-style "Skip Intro" button to TV episodes.
- **Playback Reporting:** Tracks watch history stats and graphs for your server.
- **Fanart:** Enhances movie/TV logos, banners, and backdrop artwork.

---

**Previous:** [Chapter 06: The Servarr (*arr) Media Stack](06-servarr-stack.md) | **Next:** **[Chapter 08: Networking, Security, Operations & Next Steps](08-networking-security-and-ops.md)**
