# Chapter 05: Torrents, VPNs (Gluetun), & qBittorrent

**What you'll learn:**
- How BitTorrent works (swarms, seeders, trackers, ratios)
- Public vs. Private trackers—and the rules beginners must know to avoid getting banned
- Why a **VPN with a kill-switch** is essential for torrenting—and how **Gluetun** enforces it automatically
- Why **VPN Port Forwarding** matters for torrent speeds and seeding
- How to enable and configure **Gluetun + qBittorrent** in our starter stack and verify zero IP leaks
- **Usenet vs. Torrents vs. Both:** a complete side-by-side decision guide

---

## 1. How BitTorrent Works (In Plain English)

Unlike Usenet (where you download from commercial servers), **BitTorrent is peer-to-peer (P2P)**:

- A file is split into small pieces and shared among a group of users called a **swarm**.
- **Seeders** have 100% of the file and upload pieces to others.
- **Leechers (Peers)** are still downloading (while simultaneously uploading pieces they already have).
- A **Tracker** (or decentralized **DHT / PEX**) acts like a matchmaker that introduces peers in the swarm to each other's IP addresses.

Because every member of the swarm sees every other member's **IP address**, anyone monitoring a public torrent—including copyright enforcement agencies—can instantly log your home IP address and send a notice to your ISP unless your traffic is routed through a **VPN**.

---

## 2. Public vs. Private Trackers

Understanding the difference between public and private trackers is essential before configuring qBittorrent and Prowlarr.

| Aspect | Public Trackers | Private Trackers |
|---|---|---|
| **Access** | Open to anyone (e.g., 1337x, TorrentGalaxy, Nyaa for anime) | Invite-only or open-signup events (e.g., TorrentLeech, IPTorrents, MAM, etc.) |
| **Content & Quality** | Great for mainstream/recent releases; older/obscure stuff often has 0 seeders | Much better retention, curated quality, obscure films, full season packs, high speeds |
| **Seeding Rules** | Voluntary (good etiquette: seed to 1.0–2.0 ratio) | **Strict!** Must maintain minimum **ratio** (uploaded ÷ downloaded) and/or minimum **seed time** (often 7–14 days) to avoid **Hit-and-Run (H&R)** warnings or bans |
| **DHT / PEX / LSD** | Enable (helps find peers) | **Must be disabled** (or honored via the `.torrent`'s `private` flag—qBittorrent handles this automatically per-torrent, though many private-only users turn DHT/PEX off globally) |
| **Privacy Risk** | **High** (heavily monitored by anti-piracy firms — **VPN mandatory**) | Lower monitoring, but VPN is still strongly recommended (note: check each private tracker's rules on VPN IP changes!) |

### Key Torrent Considerations for Beginners
- **Hardlinks are non-negotiable for torrents:** Because you must keep seeding files after downloading, proper `/data` hardlinks (Chapter 02) ensure you **don't use double disk space** while seeding.
- **Don't ignore Hit-and-Run (H&R) rules on private trackers:** Never set qBittorrent to immediately delete torrents on completion if you use private trackers! Instead, configure seeding limits inside Sonarr/Radarr (per-indexer) or qBittorrent so torrents seed for the required time/ratio before stopping.
- **Upload bandwidth:** BitTorrent uploads constantly while seeding. Cap qBittorrent's global upload rate to ~60–75% of your home internet's upload speed so seeding doesn't choke your Wi-Fi or video calls.

---

## 3. VPN Essentials: Choosing a Provider & Why Gluetun Rocks

### What to Look For in a Torrenting VPN
Not every big-name VPN is good for self-hosted torrenting. Look for these **4 features**:

1. **No-logs policy** (independently audited).
2. **WireGuard support:** Much faster and lighter on CPU than older OpenVPN.
3. **Gluetun compatibility:** Supported natively by `qmcgaw/gluetun` (ProtonVPN, AirVPN, Mullvad, PIA, IVPN, Surfshark, NordVPN, Windscribe, and dozens more).
4. **Port Forwarding (Huge bonus!):**
   - *Why does port forwarding matter?* In BitTorrent, two users who are *both* behind closed NAT firewalls cannot connect to each other! If you have an open forwarded port from your VPN, **every** peer in the swarm can connect to you—giving you faster downloads on rare torrents and **dramatically higher upload ratios** on private trackers.
   - **Providers that support VPN Port Forwarding:** **ProtonVPN** (paid Plus plan), **AirVPN** (static forwarded ports—super easy with Gluetun!), and **Private Internet Access (PIA)**. *(Note: Mullvad removed port forwarding in 2023—still great for privacy/downloading mainstream swarms, just slower for seeding.)*

### How Gluetun's Container Kill-Switch Works

Never rely on a desktop VPN app's "soft kill-switch" on a server. With Docker Compose, we use **Gluetun** (`qmcgaw/gluetun:v3`) as a network sidecar:

```text
  [qBittorrent Container]
     network_mode: "service:gluetun"
           │
           ▼  (shares Gluetun's network stack — has NO internet of its own!)
  [Gluetun Container]
     ├── Built-in firewall blocks ALL non-VPN traffic
     ├── WireGuard / OpenVPN encrypted tunnel ──▶ VPN Server ──▶ Internet
     └── Exposes ONLY port 8081 (Web UI) to your LAN & media-net
```

Because qBittorrent uses `network_mode: "service:gluetun"`:
- qBittorrent **literally cannot access the internet** except through Gluetun's encrypted VPN tunnel.
- If the VPN tunnel drops, Gluetun's firewall blocks all traffic instantly—**zero IP leaks, ever**.
- **Important Docker rule:** Because qBittorrent shares Gluetun's network, **qBittorrent's port (`8081:8081`) is declared on `gluetun`, NOT on `qbittorrent`**. And Sonarr/Radarr/Prowlarr reach qBittorrent at **`http://gluetun:8081`**!

---

## 4. Example Setup: Gluetun + qBittorrent (Annotated)

In our [example starter stack](starter-stack/docker-compose.yml), `gluetun` and `qbittorrent` live inside the `torrents` Docker Compose profile so Usenet-only setups aren't blocked by missing VPN credentials.

### Step 1: Gather Your VPN Credentials
For example, with **ProtonVPN (WireGuard)**:
1. Log into your ProtonVPN web account → **Downloads → WireGuard configuration**.
2. Choose **GNU/Linux**, pick a P2P-enabled server/country, enable **NAT-PMP (Port Forwarding)** if desired, and click **Create**.
3. Copy the `PrivateKey` from the generated `.conf` file. *(With Gluetun's built-in `protonvpn` provider, Gluetun assigns the internal WireGuard IP automatically—no `WIREGUARD_ADDRESSES` line needed!)*

*(Using another provider like AirVPN, Mullvad, PIA, or NordVPN? Check the official [Gluetun Wiki](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers) for your exact provider variables—providers that require a static WireGuard IP simply uncomment `WIREGUARD_ADDRESSES` in both `.env` and `docker-compose.yml`.)*

### Step 2: Configure `.env` and Start the Stack
Edit `~/media-stack/.env` (`nano ~/media-stack/.env`):

```env
# Uncomment to enable Gluetun + qBittorrent:
COMPOSE_PROFILES=torrents

# Your home LAN subnet in CIDR format (so your browser can reach qBittorrent's Web UI!)
# Common home networks: 192.168.1.0/24, 192.168.0.0/24, or 10.0.0.0/24
LAN_SUBNET=192.168.1.0/24

VPN_SERVICE_PROVIDER=protonvpn
VPN_TYPE=wireguard
VPN_SERVER_COUNTRIES=Netherlands
WIREGUARD_PRIVATE_KEY=paste_your_private_key_here
# Only uncomment (here and in docker-compose.yml) if your provider requires a static IP (e.g., Mullvad, AirVPN):
# WIREGUARD_ADDRESSES=10.2.0.2/32
```

> **Watch out for `LAN_SUBNET`:** Make sure it ends in `.0/24` (the network address), **not** your server's host IP like `192.168.1.50/24`—otherwise Gluetun will fail to start with a routing error!

Start/update your stack:

```bash
cd ~/media-stack
docker compose up -d
```

### Step 3: Verify Zero IP Leaks (MANDATORY CHECK!)

Before downloading a single torrent, prove that qBittorrent is using your VPN's IP and NOT your home IP:

```bash
# 1. Check your real home public IP (from the Linux host)
curl -s https://ipinfo.io/ip && echo ""

# 2. Check the public IP seen INSIDE the qBittorrent container
docker exec qbittorrent curl -s https://ipinfo.io/ip && echo ""
```

**The two IP addresses MUST be different!** You can also inspect Gluetun's startup log:

```bash
docker compose logs --tail=50 gluetun
```

Look for `Public IP address is ...` matching your VPN country. If the two IPs ever match, **stop immediately** and check your `docker-compose.yml` (`network_mode: "service:gluetun"`).

---

## 5. Configuring qBittorrent (Step-by-Step)

### Step 1: Get the Temporary Admin Password
Modern qBittorrent generates a random temporary password on first launch. View it in the logs:

```bash
docker compose logs qbittorrent | grep -i password
```

Open qBittorrent in your browser at:

```text
http://<server-ip>:8081
```

Log in with username `admin` and the temporary password from the log.

### Step 2: Change Password & Web UI Settings
Go to **Tools → Options (gear icon) → Web UI**:
- Change the username/password immediately to something strong (save it in a password manager!).
- **Leave** `Bypass authentication for clients on localhost` **unchecked** (otherwise anyone reaching the container port bypasses login).
- Click **Save** at the bottom!

### Step 3: Set Save Paths & Categories (Matches TRaSH Structure)
Go to **Options → Downloads**:
- **Default Torrent Management Mode:** **Automatic** *(crucial so categories control where files land!)*
- **Default Save Path:** `/data/torrents`
- **Keep incomplete torrents in:** *(optional—leave unchecked, or use `/data/torrents/incomplete` on the same `/data` filesystem so moves remain atomic)*.
- **Create subfolder for torrents with multiple files:** Checked (default).

Click **Save**, then in the main qBittorrent left sidebar under **Categories**, right-click → **Add category**:
- Name: `movies` | Save path: `/data/torrents/movies`
- Name: `tv` | Save path: `/data/torrents/tv`

### Step 4: Defense-in-Depth Network Interface Binding & Connection Tuning
Even though Gluetun already enforces a firewall kill-switch, binding qBittorrent to the VPN interface adds a **second layer of protection**:

Go to **Options → Advanced**:
- **Network interface:** Select **`tun0`** (the WireGuard/OpenVPN tunnel interface inside Gluetun).

Go to **Options → Connection**:
- **Use UPnP / NAT-PMP port forwarding from my router:** **Unchecked** (your router must not touch VPN traffic).
- **Port used for incoming connections:**
  - If using **static VPN port forwarding** (like AirVPN), enter your assigned port number here.
  - If using **dynamic VPN port forwarding** (like ProtonVPN / PIA), Gluetun writes the active port to `/tmp/gluetun/forwarded_port`; you can either check it manually or add a tiny helper container like `snoringdragon/gluetun-qbittorrent-port-manager` later (mentioned in Chapter 08).
  - If your VPN does not offer port forwarding, leave the default random port—downloads still work fine on well-seeded torrents.

Go to **Options → Speed**:
- Set **Global Rate Limits → Upload** to ~60–75% of your internet upload speed (e.g., if you have 50 Mbps upload ≈ 6,250 KiB/s, cap around `4000 KiB/s`).

Go to **Options → BitTorrent**:
- **Seeding Limits:** Set a sensible default fallback (e.g., stop seeding at ratio `2.0` or after `20160` minutes = 14 days, then **Pause torrent**—not delete, let Sonarr/Radarr handle removal once imported!).
- **Private tracker note:** Individual Sonarr/Radarr indexers can override seeding goals per tracker so private trackers always meet their H&R requirements!

---

## 6. Common Torrent, VPN & qBittorrent Pitfalls

- **Relying on a desktop VPN app's "soft kill-switch":** Desktop kill-switches can fail during reconnects or container restarts. Routing qBittorrent through `network_mode: "service:gluetun"` enforces an OS-level network namespace firewall—and binding `tun0` inside qBittorrent adds a second layer of safety.
- **Skipping the IP leak verification test:** Always compare `curl -s https://ipinfo.io/ip` on your host vs. `docker exec qbittorrent curl -s https://ipinfo.io/ip` before adding a single torrent.
- **Putting a host IP in `LAN_SUBNET` (e.g., `192.168.1.50/24` instead of `192.168.1.0/24`):** Gluetun requires a valid CIDR network address ending in `.0/24` (for a `/24` LAN); passing a host IP causes Gluetun to fail startup with an invalid route error.
- **Declaring `ports:` on `qbittorrent` instead of `gluetun`:** Docker Compose rejects `ports:` when `network_mode: "service:gluetun"` is set. Publish `8081:8081` on `gluetun` and point Sonarr/Radarr to `http://gluetun:8081`.
- **Leaving `Default Torrent Management Mode` on Manual:** If qBittorrent is left in Manual mode, assigning the `movies` or `tv` category won't move downloads into `/data/torrents/movies` or `/data/torrents/tv`. Set it to **Automatic**.
- **Forgetting hardlinks while seeding:** Without the unified `/data:/data` mount, seeding torrents stay copied twice—rapidly eating twice your hard drive capacity.
- **Triggering Hit-and-Run (H&R) warnings on private trackers:** Never set qBittorrent to delete torrents immediately after download if you use private trackers. Configure per-tracker seed time/ratio limits in Prowlarr/Sonarr/Radarr, and only let `*arr` remove *paused/completed* torrents once those goals are met.
- **Leaving UPnP enabled or uncapping upload speed:** Disable UPnP/NAT-PMP inside qBittorrent (your router shouldn't touch VPN traffic), and cap global upload to ~60–75% of your home upload bandwidth so seeding doesn't lag everyone's Wi-Fi.

---

## 7. Usenet vs. Torrents vs. Both: Which Should You Choose?

| Factor | Usenet | Torrents (Public) | Torrents (Private) | **Both Together** |
|---|---|---|---|---|
| **Monthly Cost** | \$4–\$10/mo (provider + indexers) | \$3–\$6/mo (VPN only) | \$3–\$6/mo (VPN only) | \$7–\$15/mo |
| **Download Speed** | Consistently maxes out Gigabit lines | Depends on seeders (fast for new, slow/dead for old) | Very fast (lots of seedboxes) | Best of both worlds |
| **Ease for Beginners** | **Easiest** (no ratios, no seeding, no VPN required) | Easy once Gluetun VPN is set up | Harder (invites, ratio & H&R rules) | Medium (slightly more setup) |
| **Privacy / ISP Safety** | High (SSL direct to provider; no swarm IP exposure) | Must use VPN kill-switch | Must use VPN kill-switch | High (with Gluetun for torrents) |
| **Older / Niche / Anime Content** | Good for mainstream; spotty for very obscure/niche or DMCA'd titles | Great for anime (Nyaa) & recent TV; dead for obscure older stuff | **Best** overall retention & niche curation | **Unbeatable** |
| **Disk Space Impact** | Temporary unpack space only; atomic move deletes source | Must keep seeding (0 extra space *only* with hardlinks!) | Must seed for days/weeks (hardlinks essential!) | Seamless with `/data` hardlinks |

### Our Recommendation for Beginners
- **Want the smoothest, lowest-friction experience?** Start with **Usenet only** (1 unlimited provider + 1–2 indexers). Zero ratio anxiety, blazing speeds, no VPN configuration.
- **Want lowest possible cost or watch lots of anime/niche content?** Start with **Torrents + Gluetun VPN** (make sure `/data` hardlinks work!).
- **Want maximum reliability long-term?** Run **both** and set **Usenet as higher priority** in Sonarr/Radarr (using Delay Profiles / Indexer Priorities), letting Torrents automatically catch anything Usenet misses!

---

**Previous:** [Chapter 04: Usenet Deep Dive & SABnzbd](04-usenet-and-sabnzbd.md) | **Next:** **[Chapter 06: The Servarr (*arr) Media Stack](06-servarr-stack.md)**
