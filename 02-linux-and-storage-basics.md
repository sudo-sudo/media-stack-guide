# Chapter 02: Linux Permissions & Storage Layout

> **BLUF:** Two storage mistakes cause most beginner media-server failures: mismatched container file ownership and split volume paths. Fix both before starting a single container—run every app under the same `PUID:PGID` (`1000:1000`, `UMASK=002`), keep downloads and media under one unified `/data` tree on one filesystem so hardlinks and atomic moves work, and never put SQLite app configs on NFS or SMB.

---

## 1. Container Ownership (`PUID`, `PGID`, `UMASK`)

Containers share your host's Linux kernel and write files directly to your host disk. If SABnzbd writes a file owned by `root` (`0:0`) and Sonarr runs as user `1000:1000`, imports fail with `Permission Denied`.

Check your non-root user's numeric IDs:

```bash
id
# Example output: uid=1000(alex) gid=1000(alex) groups=1000(alex),27(sudo),...
```

- **`PUID` / `PGID` (typically `1000` / `1000`):** Forces every container process to read and write files as your host user and group.
- **`UMASK=002`:** Sets newly created directories to `775` and files to `664` (owner + group read/write), so downloaders, `*arr` apps, and Jellyfin never fight over permissions.

**Non-negotiable rule:** Run all media services as the **same UID:GID** and pre-create/chown their host directories before `docker compose up`.

> **Image convention note:** LinuxServer.io images (`sonarr`, `radarr`, `prowlarr`, `bazarr`, `sabnzbd`, `qbittorrent`) read `PUID`/`PGID` environment variables. Official `jellyfin/jellyfin` and `ghcr.io/seerr-team/seerr` ignore those env vars and use Docker's native `user: "1000:1000"` directive instead. Both produce identical file ownership.

---

## 2. The Unified `/data` Tree (TRaSH Guides Standard)

Almost every outdated tutorial mounts separate folders into containers:

```yaml
# WRONG — breaks hardlinks and atomic moves
volumes:
  - /mnt/disk/downloads:/downloads
  - /mnt/disk/movies:/movies
  - /mnt/disk/tv:/tv
```

Inside a Linux container, `/downloads` and `/movies` appear as **separate mount points (different filesystems)** even when they sit on the same physical disk on the host. Linux cannot hardlink or atomically rename across mount boundaries, so Sonarr and Radarr fall back to slow byte-for-byte copying:

- **Usenet impact:** Moving a 40 GB movie takes minutes of disk thrashing instead of milliseconds.
- **Torrent impact:** Because qBittorrent must keep the original file to seed, Radarr creates a **second 40 GB copy**—doubling storage consumption immediately.

### The Right Layout

Put downloads and media under **one parent directory (`/data`) on one filesystem**, and mount `/data:/data` consistently into downloaders and `*arr` apps:

```text
/data
├── torrents/
│   ├── movies/
│   └── tv/
├── usenet/
│   ├── incomplete/
│   └── complete/
│       ├── movies/
│       └── tv/
└── media/
    ├── movies/
    └── tv/
```

Keep app configs and databases on your **local SSD** (e.g., `/srv/docker/config`):

```text
/srv/docker/config
├── bazarr/
├── gluetun/
├── jellyfin/
│   ├── config/
│   └── cache/
├── prowlarr/
├── qbittorrent/
├── radarr/
├── sabnzbd/
├── seerr/
└── sonarr/
```

### What Unified `/data` Buys You

1. **Atomic moves (Usenet):** Moving `/data/usenet/complete/movies/...` to `/data/media/movies/...` updates a directory pointer only—instant, zero extra disk writes.
2. **Hardlinks (Torrents):** Importing `/data/torrents/movies/...` to `/data/media/movies/...` creates a second directory entry pointing to the **exact same data blocks**:
   - **Disk usage:** 40 GB total, not 80 GB.
   - **Seeding:** qBittorrent seeds the original release filename while Jellyfin sees the cleanly renamed movie.
   - **Deletion safety:** Removing the torrent from qBittorrent leaves the hardlinked movie intact in `/data/media`; disk space frees only when *both* links are removed.

### Host Preparation Commands

Adjust `/data` if your bulk drive is mounted elsewhere (e.g., `/mnt/storage/data`), and substitute your `id` output if not `1000:1000`:

```bash
# 1. Unified download + media tree (bulk HDD / single NAS share)
sudo mkdir -p /data/{torrents/{movies,tv},usenet/{incomplete,complete/{movies,tv}},media/{movies,tv}}

# 2. Local SSD config directories (prevents Docker auto-creating them as root)
sudo mkdir -p /srv/docker/config/{bazarr,gluetun,jellyfin/{config,cache},prowlarr,qbittorrent,radarr,sabnzbd,seerr,sonarr}

# 3. Compose project directory
mkdir -p ~/media-stack

# 4. Consistent ownership + group-writable permissions (775 dirs / 664 files)
sudo chown -R 1000:1000 /data /srv/docker/config
sudo chmod -R a=,a+rX,u+w,g+w /data /srv/docker/config
```

### Verifying Hardlinks Once Running

After Radarr or Sonarr imports a torrent, compare inode numbers (`ls -i`):

```bash
ls -i /data/torrents/movies/Some.Movie.2024/movie.mkv \
      /data/media/movies/"Some Movie (2024)"/"Some Movie (2024).mkv"
```

Identical numbers in column 1 confirm a hardlink (zero duplicated bytes). Different numbers mean you accidentally split mounts or crossed filesystems.

---

## 3. Permanent Disk Mounts (`/etc/fstab`)

If `/data` lives on a second internal or external HDD, mount it persistently by **UUID**—never by `/dev/sdb1`, which can change across reboots:

```bash
lsblk -f   # Find the partition's UUID and filesystem (use ext4 or XFS—never NTFS/exFAT)
```

Example `/etc/fstab` line:

```text
UUID=your-drive-uuid-here  /data  ext4  defaults,noatime,nofail  0  2
```

- `noatime`: Skips writing access timestamps on every read.
- `nofail`: Prevents Linux from dropping into emergency boot mode if an external USB drive is unplugged.

Always test before rebooting:

```bash
sudo mount -a && findmnt /data
```

---

## 4. Local SSD vs. Network Storage (NFS / SMB)

If bulk media lives on a separate NAS (Synology, TrueNAS, etc.):

- **Bulk media & downloads (`/data`) over NFS/SMB:** Works cleanly. Prefer **NFS** over SMB on Linux—lower overhead, cleaner POSIX permissions, reliable hardlinks.
  - **Rule:** Export **one single NAS share** (e.g., `/volume1/data` → `/data`) containing `torrents`, `usenet`, and `media`. Separate NAS shares break hardlinks and atomic moves the same way separate Docker volumes do.
- **App configs & databases (`/srv/docker/config`) — LOCAL DISK ONLY:**
  - **Never put Sonarr, Radarr, Prowlarr, Bazarr, Seerr, or Jellyfin `/config` folders on NFS or SMB.**
  - These apps use **SQLite**, whose file locking corrupts silently over network mounts during brief network blips or NAS reboots.
  - Keep `/srv/docker/config` on local ext4 SSD and back it up to your NAS on a schedule ([Chapter 08](08-networking-security-and-ops.md)).
- **Jellyfin transcode scratch space:** Keep on local SSD (or RAM `/dev/shm` if you have spare memory), never on a slow HDD or network mount.

---

## 5. Pitfalls

- **Letting Docker auto-create missing bind-mount folders:** Docker creates nonexistent host paths as `root:root`, immediately crashing non-root containers like `seerr` with `EACCES`. Always `mkdir` + `chown` first.
- **Using NTFS or exFAT for Linux server drives:** Windows filesystems lack native Linux ownership, permissions, and reliable hardlinks. Format Linux data drives as `ext4`, `XFS`, or `ZFS`.
- **Splitting downloads onto an SSD and media onto an HDD without realizing the trade-off:** Moving finished downloads across different physical disks forces a real multi-gigabyte copy instead of an atomic move/hardlink. Keep both under `/data` unless you deliberately want an SSD staging cache for Usenet unpacks (Chapter 04).
- **Omitting `nofail` on external USB drives in `/etc/fstab`:** One unplugged cable turns a reboot into an unbootable headless server.

---

**Previous:** [Chapter 01: Big Picture & Architecture](01-big-picture-and-architecture.md) | **Next:** [Chapter 03: Docker & Docker Compose](03-docker-and-compose-basics.md)
