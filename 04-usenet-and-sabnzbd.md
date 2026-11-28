# Chapter 04: Usenet Deep Dive & SABnzbd

**What you'll learn:**
- What Usenet is and how it differs from the web and BitTorrent
- The 3 things you need for Usenet: a **Provider**, an **Indexer**, and a **Download Client (SABnzbd)**
- Key Usenet concepts: **Backbones**, **Retention**, **DMCA vs. NTD**, **Unlimited vs. Block accounts**, and **PAR2 repair**
- Costs, privacy, and ISP considerations
- How to configure **SABnzbd** to match our `/data` folder structure for instant atomic moves

---

## 1. What Is Usenet?

Usenet is one of the oldest parts of the internet (dating back to 1980)—originally a worldwide network of text discussion forums ("newsgroups"). Over time, people began uploading binary files split into thousands of small numbered posts ("articles") along with error-correction files (**PAR2**).

Instead of downloading from other home users (like BitTorrent), **Usenet downloads directly from high-speed commercial servers**—very similar to downloading a file from a massive, encrypted cloud server:

- **Speed:** Easily saturates a Gigabit fiber connection (50–120+ MB/s) as fast as your ISP and disk can write.
- **No uploading / no seeding:** You only download; you do not share files back to strangers.
- **Encrypted by default (SSL/TLS):** Connections to Usenet servers use TLS encryption (port `563` or `443`), so your ISP can see you're talking to a Usenet server and how much data you transfer, **not** which files you're downloading.
- **Automated repair:** If a few pieces are missing or corrupted, SABnzbd uses bundled **PAR2 parity files** to mathematically reconstruct the missing data automatically.

---

## 2. The Three Pieces You Need

Beginners often get confused because Usenet requires **two separate paid services** plus one free app:

```text
  [1. Indexer]          ─── gives you an .nzb map ───▶  [3. SABnzbd]
  (Search catalog)                                      (Download client)
                                                               │
  [2. Usenet Provider]  ◀── downloads encrypted data ──────────┘
  (Storage servers)
```

| Piece | Analogy | What It Does | Typical Cost |
|---|---|---|---|
| **1. Usenet Provider** | The warehouse / library | Stores terabytes of articles on high-speed servers you download from | ~\$3–\$8/month (often cheaper on annual/holiday deals) |
| **2. Usenet Indexer** | The card catalog / Google | Searches obfuscated posts and hands Sonarr/Radarr a tiny `.nzb` file listing which articles belong to a movie or episode | ~\$10–\$20/year per indexer (some have small free tiers) |
| **3. Download Client (SABnzbd)** | The delivery driver | Reads the `.nzb` file, downloads all articles over SSL, repairs with PAR2, unpacks, and places the finished video in `/data/usenet/complete` | **Free** (included in our starter stack) |

> **Why can't I just search my Usenet Provider directly?** Modern uploads on Usenet use randomized/obfuscated filenames to survive automated takedown bots. Indexers decode and catalog those uploads so Sonarr and Radarr can search them cleanly.

---

## 3. Crucial Usenet Considerations Before Buying

### A. Backbones (Don't Accidentally Buy the Same Service Twice!)

Dozens of Usenet brands exist, but underneath they almost all rent infrastructure from a small handful of **backbones** (the actual server farms storing the data):

- **Omicron** *(largest retention, ~5,000+ days; follows US **DMCA** takedowns)* — powers brands like Newshosting, Eweka *(notably follows slower Dutch **NTD** rules!)*, NewsDemon (varies—always check current backbone maps), Frugal Usenet, Easynews, UsenetServer.
- **UsenetExpress** *(independent US backbone; hybrid retention)* — powers UsenetExpress, NewsGroupDirect, NewsDemon, etc.
- **Abavia** *(European backbone; follows **NTD**)* — powers Bulknews, XSNews, etc.
- **ViperNews / Usenet.Farm** *(independent European backbones; follow **NTD**)*.

> **Pro tip:** Before buying a second provider, always check a current **Usenet Backbone Map** (search "usenet tree / backbone map") to ensure your backup isn't just a reseller of the exact same backbone!

### B. DMCA vs. NTD & Why "Unlimited + Block" Works So Well

- **DMCA (US law):** Takedown requests are often automated and fast. Older or popular studio releases may have missing articles on US-based backbones.
- **NTD (Notice and Take Down, EU/Netherlands):** Typically slower and more manual, so releases often survive longer—or fail on different articles than DMCA backbones.
- **The sweet-spot setup for beginners:**
  1. Start with **one Unlimited Provider** (e.g., an Omicron/Eweka or UsenetExpress provider with high retention). For 90%+ of recent and mainstream content, one good unlimited provider is all you need!
  2. *(Optional later)* Add a **Block Account** on a **different backbone** (e.g., pay once for 500 GB or 1 TB that never expires, typically \$5–\$15 on sale). Set it to **Priority 1** (lower priority than your Priority 0 unlimited account) in SABnzbd. SABnzbd only touches the block account to fill in the few missing pieces your main provider couldn't find—so a 500 GB block can last years!

### C. Retention & Completion

- **Retention:** How many days back a provider keeps uploaded articles (e.g., 3,000 to 5,500+ days = 8–15+ years). Longer retention matters most for older movies and classic TV shows.
- **Completion:** How likely all pieces of a file are still intact. Good indexers + recent releases + a solid provider (and optional second-backbone block) yield near-100% completion.

### D. Indexers: Quality Beats Quantity

- Most good Usenet indexers charge ~\$10–\$20/year for API access (free tiers usually allow only 5–25 API hits/day, which Sonarr/Radarr will burn through in minutes).
- Some indexers have open registration (e.g., NZBGeek, NZBFinder, Tabula Rasa, AltHub); others open registration periodically or require invites (e.g., DrunkenSlug, NZBPlanet, NinjaCentral, etc.).
- **How many do you need?** Start with **1–2 reliable paid indexers** (like NZBGeek + one other). Adding 10 mediocre indexers slows searches down without helping much.
- **Watch API limits:** Indexers cap daily **API hits** (searches) and **grabs** (NZB downloads). Prowlarr lets you configure those limits so you don't accidentally get rate-limited.

### E. Privacy, SSL, and Do You Need a VPN for Usenet?

- **You generally do NOT need a VPN for Usenet**, as long as **SSL/TLS is enabled** in SABnzbd (port `563` or `443`).
- Why? Unlike BitTorrent, you are **not** connecting to a public swarm of peers where anyone can record your IP address. You connect directly to your provider's encrypted server.
- **Exceptions:** Consider routing SABnzbd through a VPN *only* if your ISP actively throttles/blocks Usenet ports or if you want to hide even the fact that you connect to a Usenet server from your ISP.
- **Privacy tip:** Pay providers/indexers using a privacy-friendly payment method if desired, and always check that your Usenet provider has a strict no-logging policy.

### F. Storage & Disk I/O Considerations for SABnzbd

Unpacking a 50 GB 4K movie from `.rar` archives hammers a spinning hard drive!
- **Temporary vs. Completed folder trade-off:**
  - **Best for simplicity & instant moves (recommended for beginners):** Put both `incomplete` (`/data/usenet/incomplete`) and `complete` (`/data/usenet/complete`) on `/data`. Moving from `incomplete` to `complete` and then to `/data/media` is an instant **atomic move**.
  - **Optional performance tweak (if you have a spare fast SSD):** Putting `incomplete` on a fast local SSD speeds up downloading & PAR2 repair, at the cost of a real disk copy from SSD → HDD once unpacking finishes. Stick with `/data/usenet/incomplete` first; only split it onto an SSD if you notice unpacking slowing down Jellyfin playback!
- **Direct Unpack:** Enable SABnzbd's **Direct Unpack** feature so it unpacks archives *while* downloading instead of waiting until the end—cutting total wait time dramatically.

---

## 4. Example SABnzbd Configuration (Key Settings Explained)

Below is a reference configuration matching our `/data` folder layout (accessible at `http://<server-ip>:8080` in the [example starter stack](starter-stack/README.md)):

### 1. Server Connection Example
Under **Config → Servers**:
- **Host:** e.g., `news.yourprovider.com` (pick the US or EU server closest to you)
- **Username / Password:** your Usenet credentials (sometimes different from your billing login!)
- **Port:** `563` (or `443` if `563` is blocked)
- **SSL:** **Checked (ON)** — always!
- **Connections:** Start with **10–20 connections** (do *not* max out your provider's limit—too many connections adds overhead and often lowers speed). Increase only if you aren't reaching your expected bandwidth.
- **Priority:** `0` for your main unlimited provider; `1` for any optional backup block account on a different backbone.

### 2. Folders Example (Matches TRaSH Structure)
Under **Config → Folders**:
- **Temporary Download Folder:** `/data/usenet/incomplete`
- **Completed Download Folder:** `/data/usenet/complete`
- **Permissions for completed downloads:** `775` (matches our `UMASK=002` setup so Sonarr/Radarr can always move files)

### 3. Categories Example (Crucial for Sonarr & Radarr)
Under **Config → Categories**:

| Category | Folder / Path | Resulting Path |
|---|---|---|
| `movies` | `movies` | `/data/usenet/complete/movies` |
| `tv` | `tv` | `/data/usenet/complete/tv` |

*(Radarr is pointed at category `movies` and Sonarr at category `tv` in Chapter 06.)*

### 4. Safety & Performance Switches
Under **Config → Switches** and **Config → General → Tuning**:
- **Direct Unpack:** **Enabled** (unpacks while downloading, cutting wait time dramatically).
- **Pause Downloading During Post-Processing:** Enable if unpacking saturates a spinning HDD; disable if writing to SSD/NVMe.
- **Abort jobs that cannot be completed:** **Enabled** (stops burning bandwidth on incomplete uploads so Sonarr/Radarr immediately tries another release).
- **Action when encrypted RAR is downloaded:** **Abort** (password-protected archives on Usenet are almost always spam or malware).
- **Unwanted extensions:** `exe, com, bat, cmd, scr, vbs, lnk, msi` set to **Abort** (blocks fake executable releases automatically).
- **Deobfuscate final filenames:** **Enabled**.
- **Maximum line speed:** Cap around ~80% of your ISP download speed (e.g., `80M` on a 1 Gbps line) so downloads don't choke household video calls or streaming.
- **Article Cache Limit:** `500M`–`1G` (on a 16 GB RAM server) to reduce hard drive thrashing.

### 5. Security & API Key
Under **Config → General → Security**:
- Set a **SABnzbd Username** and **Password** (even on LAN) and note your **API Key** for Sonarr/Radarr.
- *(Note on Host Whitelist: If you later put SABnzbd behind a reverse proxy with a custom domain, add your domain under **Config → Special → `host_whitelist`**.)*

---

## 5. Common Usenet & SABnzbd Pitfalls

- **Buying two providers on the same backbone:** Many Usenet brands are resellers of the same upstream server farm (especially Omicron). If your backup block account shares your main provider's backbone, you gain zero extra completion—always check a current backbone map first.
- **Trying to automate Sonarr/Radarr with free indexer tiers:** Free tiers typically allow only 5–25 API hits/day. Sonarr and Radarr poll RSS feeds frequently and will exhaust a free quota almost immediately.
- **Maxing out connection count (50–100 connections):** More TCP/TLS sockets cause CPU and disk contention and frequently yield *slower* real-world speeds than 10–20 connections.
- **Leaving SSL disabled (port 119):** Sends unencrypted traffic your ISP can inspect directly. Always use port `563` or `443` with SSL enabled.
- **Skipping spam/malware filters:** Failing to abort password-protected archives and unwanted executable extensions (`exe`, `scr`, `bat`) lets fake releases clutter your queue and trigger false alarms in Sonarr/Radarr.
- **Forgetting to set `Priority 1` on a block account:** If you leave a 500 GB block account at Priority `0` alongside your unlimited account, SABnzbd will burn through your paid block data unnecessarily instead of saving it for missing articles!
- **Splitting `incomplete` and `complete` across different volumes unintentionally:** Works if you deliberately put `incomplete` on a fast local SSD, *but* remember it turns every finished job into a multi-gigabyte SSD→HDD copy instead of an instant atomic move.

---

**Previous:** [Chapter 03: Docker & Docker Compose Basics](03-docker-and-compose-basics.md) | **Next:** **[Chapter 05: Torrents, VPNs (Gluetun), & qBittorrent](05-torrents-vpn-and-qbittorrent.md)**
