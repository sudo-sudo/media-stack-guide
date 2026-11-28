# Chapter 04: Usenet & SABnzbd

> **BLUF:** Usenet is the lowest-friction download pipeline for a home media stack: encrypted direct downloads from commercial servers at full line speed, no seeding, no ratio rules, and no VPN required. Start with **one unlimited provider** plus **1–2 paid indexers**; only add a cheap **block account on a different backbone** later if you hit missing articles.

---

## 1. How Usenet Works

Usenet distributes binary releases split into thousands of numbered articles across commercial server farms, bundled with **PAR2** parity files for automatic error recovery.

- **Line-rate speed:** Easily saturates a 1 Gbps fiber link (50–120+ MB/s), bounded mainly by disk write speed.
- **Download-only:** No peer-to-peer swarm, no uploading, no seeding ratios.
- **TLS encryption by default:** Connecting over SSL (port `563` or `443`) hides filenames and payloads from your ISP; they see only traffic volume to a Usenet host.
- **Self-healing:** SABnzbd uses bundled PAR2 parity blocks to mathematically reconstruct missing or damaged articles before unpacking.

---

## 2. The Three Components

```text
  [1. Indexer]         ── returns .nzb catalog ──▶  [3. SABnzbd]
  (Paid search API)                                 (Free client)
                                                         │
  [2. Usenet Provider] ◀── encrypted SSL articles ───────┘
  (Paid storage servers)
```

| Piece | Role | Typical Cost |
|---|---|---|
| **Usenet Provider** | Stores the actual binary articles on high-speed servers | ~\$3–\$8/mo (often \$25–\$50/yr on sales) |
| **Usenet Indexer** | Decodes obfuscated uploads and serves `.nzb` maps to Sonarr/Radarr via API | ~\$10–\$20/yr per indexer |
| **SABnzbd** | Reads `.nzb`, downloads over SSL, repairs with PAR2, unpacks to `/data/usenet/complete` | Free (in starter stack) |

**Why you need an indexer:** Modern Usenet uploads use randomized filenames to evade automated takedown bots. Providers do not index them cleanly; indexers catalog them and expose search APIs for Prowlarr/Sonarr/Radarr.

---

## 3. Buying Decisions & Trade-Offs

### Backbones (Avoid Paying Twice for the Same Servers)

Most retail Usenet brands resell one of a few underlying server farms (**backbones**):

- **Omicron:** Largest retention (~5,000+ days). US brands (Newshosting, Easynews, UsenetServer, Frugal) follow US **DMCA**; **Eweka** is Omicron-owned but follows slower Dutch **NTD** rules.
- **UsenetExpress:** Independent US backbone (UsenetExpress, NewsGroupDirect, NewsDemon—check current ownership before buying).
- **Abavia / ViperNews / Usenet.Farm:** Independent European backbones following **NTD**.

Always check a current **Usenet Backbone Map** before buying a backup provider so you do not buy two resellers on the same backbone.

### DMCA vs. NTD & the "Unlimited + Block" Pattern

- **DMCA (US):** Fast, automated takedowns. Older mainstream releases occasionally miss a few articles.
- **NTD (EU/Netherlands):** Slower manual takedowns; failures rarely overlap identically with DMCA removals.
- **Recommended setup:**
  1. Start with **one unlimited provider** (high retention—e.g., Eweka or an Omicron/UsenetExpress deal). This handles 90%+ of requests on its own.
  2. Add an optional **non-expiring block account** (500 GB–1 TB for \$5–\$15 on sale) on a **different backbone** at **Priority `1`** (behind your Priority `0` unlimited account). SABnzbd only pulls missing articles from the block, so 500 GB can last years.

### Indexers

- Free indexer tiers cap you at ~5–25 API calls/day—unusable for automated Sonarr/Radarr RSS polling.
- Start with **1–2 solid paid indexers** (open signup like NZBgeek, NZBFinder, AltHub; invite/periodic-open like DrunkenSlug, NZBPlanet, NinjaCentral). Adding 10 mediocre indexers adds latency without improving completion.
- Record each indexer's daily **API query** and **grab** limits and enter them in Prowlarr ([Chapter 06](06-servarr-stack.md)).

### Do You Need a VPN for Usenet?

**No**—provided SSL/TLS is enabled (port `563` or `443`). You are not joining a public P2P swarm where third parties harvest peer IPs. Route SABnzbd through a VPN only if your ISP actively throttles Usenet ports.

### Disk I/O Trade-Off (`incomplete` Folder)

Unpacking a 50 GB archive taxes a spinning HDD:

- **Default (recommended):** Keep both `incomplete` (`/data/usenet/incomplete`) and `complete` (`/data/usenet/complete`) on `/data`. Moving finished jobs from `incomplete` → `complete` → `/data/media` stays an instant atomic move.
- **Optional SSD staging:** Putting `incomplete` on a fast local SSD speeds up download + PAR2 repair, at the cost of a real SSD-to-HDD copy on completion. Only split it if unpacking visibly stalls Jellyfin playback.

---

## 4. Reference SABnzbd Configuration

Access SABnzbd at `http://<server-ip>:8080` (internal Docker URL: `http://sabnzbd:8080`). Configure these areas to match the starter stack:

| Area | Key Settings | Why |
|---|---|---|
| **Config → Servers** | Host: nearest US/EU endpoint; Port: `563` (or `443`); **SSL: ON**; Connections: `10–20`; Priority: `0` (unlimited) / `1` (block) | SSL encrypts traffic; 10–20 connections saturates most lines without TLS/disk contention; Priority `1` protects block data |
| **Config → Folders** | Temporary: `/data/usenet/incomplete`; Completed: `/data/usenet/complete`; Completed permissions: `775` | Keeps everything inside `/data` for atomic moves; `775` aligns with `UMASK=002` |
| **Config → Categories** | `movies` → `movies`; `tv` → `tv` | Maps cleanly to `/data/usenet/complete/{movies,tv}` for Radarr and Sonarr |
| **Config → Switches** | **Direct Unpack: ON**; **Abort jobs that cannot be completed: ON**; **Encrypted RAR: Abort**; **Deobfuscate final filenames: ON**; **Unwanted extensions:** `exe, com, bat, cmd, scr, vbs, lnk, msi` → **Abort** | Cuts wait time via streaming unpack; kills dead/spam/malware jobs immediately so `*arr` grabs a clean replacement |
| **Config → General / Tuning** | Max line speed: ~80% of ISP download (e.g., `80M` on 1 Gbps); Article cache: `500M–1G` (on 16 GB RAM); Pause downloading during post-processing: ON for HDD, OFF for SSD | Keeps household internet responsive and reduces HDD thrashing |
| **Config → Security** | Set username + password; copy **API Key** for Sonarr/Radarr | Secures LAN UI; API key drives `*arr` automation *(Note: if adding a reverse proxy later, whitelist your hostname under Config → Special → `host_whitelist`)* |

---

## 5. Pitfalls

- **Buying two providers on the same backbone:** Zero completion gain; check a backbone map first.
- **Leaving a block account at Priority `0`:** SABnzbd burns through paid block gigabytes alongside your unlimited plan instead of saving it for missing articles.
- **Maxing out connections (50–100):** Creates CPU/TLS/HDD contention and often runs slower than 10–20 connections.
- **Using unencrypted port `119`:** Exposes Usenet traffic to your ISP in plaintext. Always use `563` or `443` with SSL checked.
- **Skipping encrypted-RAR and unwanted-extension filters:** Lets fake/spam uploads clog the queue and trigger false import failures in Sonarr/Radarr.
- **Running automation against free indexer API tiers:** Exhausts daily query limits within hours of normal RSS polling.

---

**Previous:** [Chapter 03: Docker & Docker Compose](03-docker-and-compose-basics.md) | **Next:** [Chapter 05: Torrents, Gluetun VPN & qBittorrent](05-torrents-vpn-and-qbittorrent.md)
