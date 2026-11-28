# Chapter 05: Torrents, Gluetun VPN & qBittorrent

> **BLUF:** BitTorrent exposes your IP address to every peer in a swarm, so never run qBittorrent directly on your home WAN. Route qBittorrent exclusively through **Gluetun** (`network_mode: "service:gluetun"`), verify the VPN IP before adding a single torrent, bind qBittorrent to `tun0` as defense-in-depth, and make sure `/data` hardlinks ([Chapter 02](02-linux-and-storage-basics.md)) are active so seeding does not double your storage usage.

---

## 1. How BitTorrent Works

BitTorrent is peer-to-peer (P2P):

- **Swarm:** All peers sharing a given release.
- **Seeders** hold 100% of the file and upload; **leechers** download while uploading pieces they already have.
- **Trackers** (and decentralized **DHT / PEX**) introduce peers to each other's IP addresses.

Because every peer sees every other peer's IP, copyright monitoring firms harvest public swarms continuously and forward notices to ISPs. A container-level VPN kill-switch is mandatory for torrenting.

---

## 2. Public vs. Private Trackers

| Dimension | Public Trackers | Private Trackers |
|---|---|---|
| **Access** | Open (e.g., 1337x, Nyaa for anime) | Invite-only or periodic open signups (e.g., TorrentLeech, IPTorrents, MAM) |
| **Retention & Speed** | Good for recent/mainstream & anime; older titles often have 0 seeders | High retention, vetted quality, season packs, fast seedboxes |
| **Seeding Rules** | Voluntary (good etiquette: 1.0–2.0 ratio) | **Enforced:** minimum **ratio** (up ÷ down) and/or **seed time** (often 7–14 days); breaking rules triggers **Hit-and-Run (H&R)** warnings or bans |
| **DHT / PEX / LSD** | Enable to find peers | Must stay off for private torrents (qBittorrent honors the `.torrent` `private` flag automatically; private-only setups often disable globally) |
| **Privacy Risk** | High (**VPN mandatory**) | Lower, but VPN still recommended (check each tracker's rules on VPN IP changes) |

**Operational rules:**
- **Never delete torrents on completion if using private trackers.** Set seeding limits (ratio/time) per tracker in Prowlarr/Sonarr/Radarr or globally in qBittorrent so qBittorrent *pauses* finished torrents and lets `*arr` clean them up only after H&R requirements clear.
- **Cap upload bandwidth** at ~60–75% of your home WAN upload so seeding does not starve household calls or remote streams.

---

## 3. Selecting a VPN & Gluetun's Kill-Switch

Look for four traits in a torrenting VPN:
1. Audited **no-logs** policy.
2. **WireGuard** support (faster and lighter than OpenVPN).
3. Native **`qmcgaw/gluetun`** provider support.
4. **VPN Port Forwarding (high value):** Two peers both behind closed NAT cannot connect to each other. An open forwarded port lets every peer initiate connections to you—faster downloads on small swarms and dramatically better upload ratios on private trackers.
   - **Supports port forwarding:** **ProtonVPN** (paid Plus), **AirVPN** (static forwarded ports—simplest with Gluetun), **PIA**.
   - **No port forwarding:** Mullvad (removed in 2023—still fine for privacy and well-seeded swarms, weaker for ratio building).

### Why Gluetun Beats Desktop "Soft Kill-Switches"

```text
  [qBittorrent]
     network_mode: "service:gluetun"
           │
           ▼  (shares Gluetun's network namespace — zero independent NIC)
  [Gluetun]
     ├── Built-in firewall blocks all non-VPN egress
     ├── WireGuard / OpenVPN tunnel ──▶ VPN Server ──▶ Internet
     └── Exposes ONLY port 8081 (Web UI) to LAN & media-net
```

If the tunnel drops, Gluetun's firewall blocks all traffic immediately—zero IP leaks. Because qBittorrent shares Gluetun's network namespace:
- Declare `ports: ["8081:8081"]` on **`gluetun`**, never on `qbittorrent`.
- Reach qBittorrent from Sonarr/Radarr at **`http://gluetun:8081`**.

---

## 4. Enabling Gluetun + qBittorrent & Verifying Zero Leaks

In the [starter stack](starter-stack/docker-compose.yml), `gluetun` and `qbittorrent` sit under `profiles: ["torrents"]`.

### 1. Configure `.env`

Example for **ProtonVPN (WireGuard)** (generate a GNU/Linux WireGuard config in your ProtonVPN account and copy `PrivateKey`; enable NAT-PMP if you want port forwarding):

```env
COMPOSE_PROFILES=torrents
LAN_SUBNET=192.168.1.0/24   # Must be network CIDR (.0/24), NOT your host IP (.50/24)

VPN_SERVICE_PROVIDER=protonvpn
VPN_TYPE=wireguard
VPN_SERVER_COUNTRIES=Netherlands
WIREGUARD_PRIVATE_KEY=paste_your_private_key_here
# Uncomment here and in docker-compose.yml ONLY if your provider requires a static IP (e.g., Mullvad, AirVPN):
# WIREGUARD_ADDRESSES=10.2.0.2/32
```

For other providers, check the [Gluetun Provider Wiki](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers). Bring the stack up:

```bash
cd ~/media-stack && docker compose up -d
```

### 2. Mandatory IP-Leak Verification

Run both commands **before adding any torrent**:

```bash
# Host WAN IP (your real home IP)
curl -s https://ipinfo.io/ip && echo ""

# Public IP seen inside qBittorrent
docker exec qbittorrent curl -s https://ipinfo.io/ip && echo ""
```

The two IPs **must differ**, and `docker compose logs --tail=40 gluetun` should report `Public IP address is ...` in your chosen VPN country. If the two IPs match, stop immediately and verify `network_mode: "service:gluetun"`.

---

## 5. Reference qBittorrent Configuration

Grab the first-run temporary password from logs, then open `http://<server-ip>:8081` (`admin` + temp password):

```bash
docker compose logs qbittorrent | grep -i password
```

| Section | Key Settings | Why |
|---|---|---|
| **Options → Web UI** | Set strong username/password; keep **Bypass auth for localhost: OFF** | Locks down Web UI so LAN/container traffic cannot skip login |
| **Options → Downloads** | **Default Torrent Management Mode: Automatic**; Default Save Path: `/data/torrents`; *(optional incomplete path: `/data/torrents/incomplete` on same filesystem)* | Automatic mode is required for categories to route files into subfolders |
| **Sidebar → Categories** | `movies` → `/data/torrents/movies`; `tv` → `/data/torrents/tv` | Matches Radarr/Sonarr categories and keeps everything under `/data` for hardlinks |
| **Options → Advanced** | **Network interface: `tun0`** | Defense-in-depth binding to the VPN tunnel interface inside Gluetun |
| **Options → Connection** | **UPnP / NAT-PMP: OFF**; Incoming port: static VPN port (AirVPN) or dynamic forwarded port from `/tmp/gluetun/forwarded_port` (ProtonVPN/PIA) | Prevents router tampering; forwarded port maximizes peer connectivity (see Ch. 08 for dynamic port-sync sidecar) |
| **Options → Speed** | Global Upload Limit: ~60–75% of home upload (e.g., `4000 KiB/s` on 50 Mbps up) | Prevents seeding from saturating home internet |
| **Options → BitTorrent** | Default seeding limit (e.g., ratio `2.0` or `20160` min = 14 days) → **Pause torrent** (not delete) | Safe fallback; per-tracker H&R rules in Prowlarr override this, and `*arr` removes paused torrents after import |

---

## 6. Pitfalls

- **Putting a host IP in `LAN_SUBNET` (e.g., `192.168.1.50/24`):** Gluetun rejects non-network CIDRs on startup. Use `.0/24` (or your actual subnet CIDR).
- **Declaring `ports:` on `qbittorrent` instead of `gluetun`:** Compose errors out when `network_mode: "service:gluetun"` is set. Publish `8081:8081` on `gluetun` and point `*arr` to `http://gluetun:8081`.
- **Leaving Torrent Management Mode on Manual:** Assigning `movies` or `tv` categories does nothing unless Management Mode is **Automatic**.
- **Forgetting `WIREGUARD_ADDRESSES` on static-IP providers (or setting it unnecessarily):** Built-in `protonvpn` auto-assigns the WireGuard address; providers like Mullvad and AirVPN require uncommenting `WIREGUARD_ADDRESSES` in both `.env` and `docker-compose.yml`.
- **Skipping the IP-leak check or leaving UPnP enabled:** Always verify host vs. container public IPs before torrenting, and keep UPnP/NAT-PMP unchecked.

---

## 7. Decision Matrix: Usenet vs. Torrents vs. Both

| Factor | Usenet | Torrents (Public) | Torrents (Private) | Both Together |
|---|---|---|---|---|
| **Cost** | \$4–\$10/mo | \$3–\$6/mo (VPN) | \$3–\$6/mo (VPN) | \$7–\$15/mo |
| **Speed** | Consistent line-rate | Variable (dead on old titles) | High (seedboxes) | Best of both |
| **Operational Friction** | Lowest (no VPN, no ratios) | Low after Gluetun setup | Higher (invites, H&R rules) | Moderate |
| **ISP Privacy** | High (SSL direct to server) | Requires VPN kill-switch | Requires VPN kill-switch | High |
| **Niche / Anime / Older Titles** | Spotty for obscure or DMCA'd items | Strong for anime (Nyaa) & recent TV | Strongest retention & curation | Best overall |
| **Disk Space Impact** | Unpack space only; atomic move frees source | Must seed (0 extra space with `/data` hardlinks) | Long seed times (hardlinks mandatory) | Seamless with `/data` |

**Recommendation:**
- **Lowest friction:** Start with **Usenet only** (1 unlimited provider + 1–2 indexers).
- **Lowest cost or heavy anime/niche viewer:** Start with **Torrents + Gluetun** (verify `/data` hardlinks).
- **Best long-term reliability:** Run **both** and prefer Usenet first via Sonarr/Radarr Delay Profiles ([Chapter 06](06-servarr-stack.md)), using Torrents as automatic fallback.

---

**Previous:** [Chapter 04: Usenet & SABnzbd](04-usenet-and-sabnzbd.md) | **Next:** [Chapter 06: The Servarr (*arr) Stack](06-servarr-stack.md)
