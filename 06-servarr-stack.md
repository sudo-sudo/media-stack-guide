# Chapter 06: The Servarr (*arr) Media Stack

**What you'll learn:**
- The exact order to configure **Sonarr**, **Radarr**, **Prowlarr**, **Bazarr**, and **Seerr** (formerly Jellyseerr/Overseerr)
- How containers talk to each other using Docker's internal service names (`http://sabnzbd:8080`, `http://gluetun:8081`)
- Essential settings: root folders, hardlinks, Jellyfin-compatible naming, categories, and quality profiles
- Considerations: preventing 80 GB surprises, prioritizing Usenet over Torrents, subtitles, and request permissions

---

## 1. Recommended Wiring Order

Follow this order so every API key is ready when the next app asks for it:

1. **Sonarr** (`:8989`) & **Radarr** (`:7878`) — set login, folders, naming, quality profiles, and connect SABnzbd / qBittorrent.
2. **Prowlarr** (`:9696`) — add your Usenet indexers and/or torrent trackers, then sync them into Sonarr & Radarr.
3. **Bazarr** (`:6767`) — connect to Sonarr & Radarr to fetch missing subtitles automatically.
4. **Jellyfin** (`:8096`, covered in [Chapter 07](07-jellyfin-guide.md)) — create your media libraries first.
5. **Seerr** (`:5055`) — sign in with Jellyfin, then connect Sonarr & Radarr so users have a friendly Netflix-like request screen.

> **Internal URL Cheat Sheet:** Because every service in our starter stack lives on the same Docker network (`media-net`), **always use the internal Docker service names** when connecting apps to each other—never `localhost` and never your LAN IP (which could change):
>
> | App | URL to enter inside other containers |
> |---|---|
> | SABnzbd | `http://sabnzbd:8080` |
> | qBittorrent (via Gluetun) | `http://gluetun:8081` |
> | Sonarr | `http://sonarr:8989` |
> | Radarr | `http://radarr:7878` |
> | Prowlarr | `http://prowlarr:9696` |
> | Bazarr | `http://bazarr:6767` |
> | Jellyfin | `http://jellyfin:8096` |
> | Seerr | `http://seerr:5055` |

---

## 2. Configuring Sonarr (TV) & Radarr (Movies)

Sonarr (`http://<server-ip>:8989`) and Radarr (`http://<server-ip>:7878`) have nearly identical interfaces. Perform the following steps in **both** apps.

### Step 1: Enable Built-In Authentication
On first visit, both apps prompt you to set up authentication:
- **Authentication Method:** `Forms (Login Page)`
- **Authentication Required:** `Enabled` *(recommended even on LAN; API keys still work automatically for Prowlarr/Bazarr/Seerr!)*
- Create a strong username and password and save them in a password manager.

### Step 2: Media Management (Hardlinks, Naming, Root Folders)
Go to **Settings → Media Management** and toggle **Show Advanced** at the top of the page:

1. **Enable Episode / Movie Renaming:** Checked (**ON**).
2. **Naming Format (Jellyfin-Friendly & TRaSH Recommended):**
   - **In Radarr:**
     - Standard Movie Format:
       `{Movie CleanTitle} ({Release Year}) [tmdb-{TmdbId}] - {Quality Full}`
     - Movie Folder Format:
       `{Movie CleanTitle} ({Release Year}) [tmdb-{TmdbId}]`
   - **In Sonarr:**
     - Standard Episode Format:
       `{Series TitleYear} - S{season:00}E{episode:00} - {Episode CleanTitle} [{Quality Full}]`
     - Series Folder Format:
       `{Series TitleYear} [tvdb-{TvdbId}]`
     - Season Folder Format:
       `Season {season:00}`
   *(Why include `[tmdb-...]` / `[tvdb-...]`? Jellyfin natively reads those bracketed IDs to guarantee 100% accurate artwork and metadata matching—even for remakes with identical names!)*
3. **Importing → Use Hardlinks instead of Copy:** **Checked (ON)** — *essential for zero-extra-space torrent seeding!*
4. **Root Folders** (scroll to the bottom → **Add Root Folder**):
   - In **Radarr:** `/data/media/movies`
   - In **Sonarr:** `/data/media/tv`
5. Click **Save Changes**.

### Step 3: Connect Download Clients
Go to **Settings → Download Clients → `+` (Add)**:

#### A. Add SABnzbd (if using Usenet)
- Choose **SABnzbd**
- **Host:** `sabnzbd`
- **Port:** `8080`
- **API Key:** Paste the API key from SABnzbd (*Config → General → Security*)
- **Category:**
  - In **Radarr:** `movies`
  - In **Sonarr:** `tv`
- Click **Test** (wait for the green checkmark) → **Save**.

#### B. Add qBittorrent (if using Torrents via Gluetun)
- Choose **qBittorrent**
- **Host:** `gluetun` *(remember: qBittorrent shares Gluetun's network!)*
- **Port:** `8081`
- **Username / Password:** The login you set in qBittorrent Web UI
- **Category:**
  - In **Radarr:** `movies`
  - In **Sonarr:** `tv`
- **Completed Download Handling → Remove Completed:**
  - **Check** this *only* after setting sensible seeding limits in qBittorrent / Prowlarr so qBittorrent pauses finished torrents once your ratio/time goal is met, and then Sonarr/Radarr safely removes the finished torrent (keeping the hardlinked movie in `/data/media`!).
- Click **Test** → **Save**.

### Step 4: Configure Quality Profiles (Avoid Disk-Space Surprises!)
Go to **Settings → Profiles** and **Settings → Quality**.

Beginner considerations for quality settings:
- **Start with `HD-1080p` as your default profile:** Good 1080p WEB-DL and Bluray encodes look sharp on almost every TV, Direct Play cleanly on nearly all devices, and cost only **4–12 GB per movie** (vs. 50–85 GB for a 4K Remux!).
- **Avoid 4K / HDR until you know your TVs & storage budget:**
  - 4K releases often contain **Dolby Vision Profile 7** (which turns purple/green on incompatible players!) or **TrueHD Atmos** audio (which forces audio transcoding on many TVs).
  - If you want 4K later, create a separate `4K` profile and limit it to favorite movies—or consult **TRaSH Guides** custom formats to prefer `WEB-DL 2160p` with HDR10 fallback.
- **Adjust Quality Size Limits (`Settings → Quality`):** Check the sliders! Default sliders allow huge files; setting a reasonable max (e.g., ~15 GB for a 2-hour 1080p movie) stops accidental 45 GB Bluray Remux downloads from filling a small drive.
- **Using Both Usenet & Torrents? Prefer Usenet First!**
  - Go to **Settings → Profiles → Delay Profiles → Edit Default**:
  - Set **Preferred Protocol** to **Prefer Usenet** and set a short **Torrent Delay** (e.g., `60` minutes). When a new episode drops, Sonarr waits up to an hour for Usenet before falling back to torrents!

### Step 5: Grab Your API Keys
In both **Sonarr** and **Radarr**, go to **Settings → General → Security** and copy each app's **API Key**—you'll need both in Prowlarr, Bazarr, and Seerr.

---

## 3. Configuring Prowlarr (Central Indexer Manager)

Open Prowlarr at `http://<server-ip>:9696` and set up **Forms** authentication just like Sonarr/Radarr.

### Step 1: Connect Sonarr & Radarr to Prowlarr
Go to **Settings → Apps → `+` (Add)**:

1. **Add Sonarr:**
   - **Sync Level:** `Full Sync`
   - **Prowlarr Server:** `http://prowlarr:9696`
   - **Sonarr Server:** `http://sonarr:8989`
   - **API Key:** Paste Sonarr's API key
   - Click **Test** → **Save**.
2. **Add Radarr:**
   - **Sync Level:** `Full Sync`
   - **Prowlarr Server:** `http://prowlarr:9696`
   - **Radarr Server:** `http://radarr:7878`
   - **API Key:** Paste Radarr's API key
   - Click **Test** → **Save**.

### Step 2: Add Your Indexers & Trackers
Go to **Indexers → `+` (Add Indexer)**:
- **Usenet Indexers:** Search by name (e.g., `NZBgeek`, `DrunkenSlug`, `NZBFinder`, etc.), paste your API key from that indexer's profile page, set your plan's daily **Query Limit** and **Grab Limit**, click **Test** → **Save**.
- **Torrent Trackers:** Search by name. For private trackers, enter your cookie/API key/passkey and **set Seed Ratio and Seed Time** (in minutes—e.g., `14400` = 10 days) right inside Prowlarr's indexer settings so Sonarr/Radarr automatically enforces that tracker's H&R rules!
- **Sync Check:** Click **Sync App Indexers** in Prowlarr, then open Sonarr and Radarr under **Settings → Indexers**—your indexers should appear automatically!

> **Consideration — Cloudflare Blocks on Public Torrent Trackers:** Many public torrent sites sit behind Cloudflare anti-bot challenges, which makes Prowlarr fail with HTTP 403/503 errors. If you rely on public trackers, you can optionally add a helper container like **FlareSolverr** (or **Byparr**) as an Indexer Proxy in Prowlarr, or focus on Usenet/private trackers that offer clean APIs.

---

## 4. Configuring Bazarr (Automatic Subtitles)

Open Bazarr at `http://<server-ip>:6767`.

### Step 1: Enable Authentication
Go to **Settings → General → Security**, set Authentication to **Form**, and create a username & password.

### Step 2: Connect Sonarr & Radarr
- Go to **Settings → Sonarr**: Enable **Use Sonarr**, enter:
  - **Address:** `sonarr` | **Port:** `8989` | **API Key:** Sonarr's API key → **Test** → **Save**.
- Go to **Settings → Radarr**: Enable **Use Radarr**, enter:
  - **Address:** `radarr` | **Port:** `7878` | **API Key:** Radarr's API key → **Test** → **Save**.

### Step 3: Add Subtitle Providers & Language Profiles
1. Go to **Settings → Providers → `+`**: Add 2–3 free providers (e.g., **OpenSubtitles.com** [free account required], **Subdl**, **Podnapisi**, **Supersubtitles**).
2. Go to **Settings → Languages**:
   - Enable your preferred language(s) (e.g., **English**).
   - Create a **Language Profile** (e.g., `English Standard`) and add:
     - English (Normal) — or **Forced** only if you only want subtitles when characters speak a foreign language!
     - *(Tip: Avoid **HI / Hearing Impaired** unless you want `[door creaks]` sound descriptions, or set a separate profile for it.)*
   - Under **Default Settings**, assign that profile to new Series and Movies.
3. Click **Save**. Bazarr will save `.srt` subtitle files right next to your video files inside `/data/media`, which Jellyfin picks up automatically without triggering video transcoding!

---

## 5. Configuring Seerr (Request Portal — Formerly Jellyseerr / Overseerr)

> **Finish [Chapter 07: Jellyfin Setup](07-jellyfin-guide.md) Step 1–2 first** (creating your Jellyfin admin user and Movies/TV libraries), then return here to finish connecting Seerr!

Open Seerr at `http://<server-ip>:5055`:

1. **Sign in with Jellyfin:**
   - Choose **Use your Jellyfin account**.
   - **Jellyfin URL:** `http://jellyfin:8096`
   - Enter your Jellyfin admin username & password → **Sign In**.
2. **Sync Libraries:** Toggle ON your **Movies** and **Shows** libraries, then click **Sync Libraries** → **Continue**.
3. **Connect Radarr & Sonarr:**
   - Click **Add Radarr Server**:
     - Check **Default Server**
     - **Hostname:** `radarr` | **Port:** `7878` | **API Key:** Radarr's API key
     - Click **Test** → choose your **Quality Profile** (e.g., `HD-1080p`) and **Root Folder** (`/data/media/movies`) → **Add Server**.
   - Click **Add Sonarr Server**:
     - Check **Default Server**
     - **Hostname:** `sonarr` | **Port:** `8989` | **API Key:** Sonarr's API key
     - Click **Test** → choose your **Quality Profile**, **Root Folder** (`/data/media/tv`), and check **Season Folders** → **Add Server**.
4. **Finish Setup!** Now anyone you invite can sign into Seerr with their **Jellyfin username/password**, search for any movie or show, and click **Request**.

### Seerr User Permission Considerations
Go to **Settings → Users**:
- Decide whether new family users get **Auto-Approve** (requests start downloading immediately) or **Manual Approval** (you review requests first—smart if you have limited hard drive space or kids who might request 200 shows at once!).
- You can also set **Request Quotas** (e.g., max 5 movies and 2 TV seasons per week per user).

---

## 6. Considerations & Common Servarr Pitfalls

### Key Considerations
- **API keys work seamlessly with Forms authentication:** Always enable built-in **Forms** login on Sonarr, Radarr, Prowlarr, and Bazarr. App-to-app integrations (Prowlarr ↔ Sonarr/Radarr ↔ Bazarr ↔ Seerr) use API keys under the hood, so turning on logins never breaks automation.
- **Seerr user quotas & manual approval:** If you share Seerr with family or kids, use Request Quotas (e.g., 5 movies/week) and manual approval for 4K or large multi-season TV shows so nobody accidentally queues 2 TB overnight.
- **Other `*arr` family members (once you're comfortable):**
  - **Lidarr** (Music)
  - **Readarr** / **LazyLibrarian** / **Kavita** (Books, Audiobooks & Comics)
  - **Recyclarr** (Automatically syncs community-curated **TRaSH Guides** quality scores into Sonarr/Radarr—see Chapter 08)

### Common Servarr Pitfalls
- **Using `localhost` or a LAN IP instead of Docker service names:** Always use `sabnzbd:8080`, `gluetun:8081`, `sonarr:8989`, `radarr:7878`, `prowlarr:9696`, and `jellyfin:8096` so connections stay internal and never break if your host IP changes.
- **Configuring "Remote Path Mappings" unnecessarily:** You only need Remote Path Mappings when a download client runs on a *different machine* with different folder paths. Because our containers all share `/data:/data`, leave Remote Path Mappings blank—adding a bad one breaks imports.
- **Category mismatches (`movies` vs. `radarr`):** If Radarr tags downloads with `radarr` while SABnzbd/qBittorrent only has a `movies` category, files land in the wrong directory or never get picked up. Keep category names identical across both sides.
- **Monitoring "All Episodes" on massive shows or uncapped 4K profiles:** Adding a 20-season show with "All Episodes" monitored—or leaving Remux/4K quality sliders wide open—can silently download hundreds of gigabytes overnight. Check monitoring scope and quality size sliders before searching.
- **Grabbing Dolby Vision Profile 7 or incompatible audio unknowingly:** Many 4K Blu-ray Remuxes use Dolby Vision Profile 7 (causing purple/green tint on clients without DV P7 support) or TrueHD audio (forcing transcoding on standard TVs). Start with `HD-1080p` and use TRaSH Guides custom formats when you step up to 4K.
- **Ignoring the built-in `System → Status` Health page:** Sonarr, Radarr, and Prowlarr flag broken root folders, permission issues, failing indexers, and misconfigured download clients right on the Health tab—always check it first when something stalls.
- **Public torrent tracker Cloudflare blocks (HTTP 403/503):** Many public trackers sit behind anti-bot challenges that block Prowlarr directly. Factor in an indexer proxy (like FlareSolverr/Byparr) if you rely heavily on public trackers, or prefer Usenet/private trackers with native APIs.
- **Seerr container permissions & `init: true`:** The official `ghcr.io/seerr-team/seerr` image requires `init: true` and runs as non-root UID `1000` (`node`). If `/srv/docker/config/seerr` is owned by `root`, Seerr crashes immediately with `EACCES`.

---

**Previous:** [Chapter 05: Torrents, VPNs (Gluetun), & qBittorrent](05-torrents-vpn-and-qbittorrent.md) | **Next:** **[Chapter 07: Jellyfin Setup, Playback & Transcoding](07-jellyfin-guide.md)**
