# Chapter 02: Linux & Storage Fundamentals

**What you'll learn:**
- The handful of Linux commands you actually need to manage a media server
- How Linux users, groups, and permissions work (`PUID`, `PGID`, `UMASK`)
- The **TRaSH Guides folder structure**—and why getting this right on Day 1 saves you hours of headaches
- What **hardlinks** and **atomic moves** are (and why wrong Docker paths break them)
- Storage considerations: local disks vs. external USB vs. NFS/SMB network shares

---

## 1. Novice Linux Crash Course

You do **not** need to be a Linux expert. About 15 commands cover 95% of day-to-day home server management.

### Connecting to Your Server (SSH)

Instead of plugging a monitor and keyboard into your server, connect remotely from your main computer (Windows Terminal/PowerShell, macOS Terminal, or Linux) using **SSH**:

```bash
ssh yourusername@192.168.1.50
```

Replace `yourusername` with your Linux username and `192.168.1.50` with your server's IP address. When typing your password in Linux, **nothing appears on screen** (no dots or asterisks)—that's normal! Just type it and press Enter.

### Essential Commands Cheat Sheet

| Command | What It Does | Example |
|---|---|---|
| `pwd` | Print working directory ("where am I?") | `pwd` |
| `ls -la` | List all files (including hidden `.env` files) with permissions & owners | `ls -la /srv/media` |
| `cd <path>` | Change directory (`cd ~` goes home, `cd ..` goes up one level) | `cd ~/media-stack` |
| `mkdir -p <path>` | Create a folder (and any missing parent folders) | `mkdir -p /data/media/movies` |
| `cp` / `mv` | Copy or move/rename files | `cp .env.example .env` |
| `rm` | Delete files (`rm -r` for folders — **no Recycle Bin, be careful!**) | `rm old-file.txt` |
| `nano <file>` | Beginner-friendly text editor (`Ctrl+O` save, `Enter` confirm, `Ctrl+X` exit) | `nano .env` |
| `cat` / `less` | View a file (`less` lets you scroll; press `q` to quit) | `less docker-compose.yml` |
| `sudo <cmd>` | Run a command with administrator (root) privileges | `sudo apt update` |
| `df -h` | Show disk space usage in human-readable GB/TB | `df -h` |
| `free -h` | Show RAM usage | `free -h` |
| `id` | Show your user ID (`uid`) and group ID (`gid`) | `id` |
| `ip -br a` | Show your server's IP address | `ip -br a` |
| `htop` | Interactive CPU/RAM monitor (install with `sudo apt install htop`) | `htop` |

### Updating Ubuntu / Debian

Keep your system patched before installing Docker:

```bash
sudo apt update && sudo apt upgrade -y
```

- `apt update` refreshes the list of available software updates.
- `apt upgrade -y` installs those updates (`-y` answers "yes" automatically).

---

## 2. Linux Permissions Made Simple (`PUID`, `PGID`, `UMASK`)

**Permission errors are the #1 frustration for Docker beginners.** Understanding three numbers prevents almost all of them.

Every user and group in Linux has a numeric ID. Run `id` on your server:

```bash
id
```

You will see something like:

```text
uid=1000(alex) gid=1000(alex) groups=1000(alex),27(sudo),...
```

- **`PUID` (User ID, usually `1000`)**: Tells a container *"act as user 1000 when reading and writing files."*
- **`PGID` (Group ID, usually `1000`)**: Tells a container *"act as group 1000 when reading and writing files."*
- **`UMASK` (usually `002`)**: Controls default permissions on newly created files/folders. `002` means the owner and group can both read and write (`775` for folders, `664` for files), so SABnzbd, qBittorrent, Sonarr, Radarr, and Jellyfin can all collaborate smoothly.

### Why This Matters

Imagine SABnzbd runs as `root` (`0`) and downloads a movie owned by `root`, while Sonarr runs as user `1000`. Sonarr tries to move or rename the file and gets **`Permission Denied`**.

**The golden rule:** Run **all** your media apps with the **same `PUID` and `PGID`** (typically your regular user, `1000:1000`), and make sure your config and media directories on the host are owned by that same `PUID:PGID`:

```bash
sudo chown -R 1000:1000 /srv/docker /data
```

- `chown` = change owner
- `-R` = recursive (apply to everything inside)
- `1000:1000` = `userID:groupID`

> **Note:** Two containers in our starter stack (`jellyfin` and `seerr`) use Docker's native `user: "1000:1000"` setting instead of `PUID`/`PGID` environment variables, while the LinuxServer.io apps (`sonarr`, `radarr`, `prowlarr`, `bazarr`, `sabnzbd`, `qbittorrent`) use `PUID`/`PGID`. Both achieve the exact same goal: every file is owned by `1000:1000`.

---

## 3. The Golden Folder Structure (TRaSH Guides Standard)

Before writing a single line of Docker Compose, you need to understand **how your folders should be laid out**. Almost every beginner tutorial on the internet gets this wrong—and pays the price later in wasted disk space and slow disk I/O.

### The Mistake Most Beginners Make

Many guides tell you to create separate Docker volume mappings like this:

```yaml
# DON'T DO THIS — breaks hardlinks and atomic moves!
volumes:
  - /mnt/disk/downloads:/downloads
  - /mnt/disk/movies:/movies
  - /mnt/disk/tv:/tv
```

**Why is this bad?** Inside a Docker container, `/downloads` and `/movies` look like **two completely different hard drives (mount points)**—even if they are on the same physical disk on your host!

Because Linux cannot create a hardlink or perform an instant move across two different mount points, Sonarr and Radarr are forced to do a **full byte-for-byte copy**:

- **For Usenet:** Moving a 40 GB 4K movie from `/downloads` to `/movies` takes minutes of heavy disk thrashing instead of **0.01 seconds**.
- **For Torrents:** Because qBittorrent needs to keep the original file in `/downloads` to seed, Radarr makes a **second full 40 GB copy** in `/movies`—**doubling your disk usage**!

### The Right Way: One Unified `/data` Tree

Put **both downloads and media under a single parent directory** on the **same filesystem** (we use `/data` throughout this guide), and pass that single parent directory into your containers:

```text
/data
├── torrents
│   ├── movies
│   └── tv
├── usenet
│   ├── incomplete
│   └── complete
│       ├── movies
│       └── tv
└── media
    ├── movies
    └── tv
```

And keep your application configs/databases in a separate **local SSD** folder (for example, `/srv/docker/config`):

```text
/srv/docker/config
├── bazarr
├── gluetun
├── jellyfin
│   ├── config
│   └── cache
├── prowlarr
├── qbittorrent
├── radarr
├── sabnzbd
├── seerr
└── sonarr
```

### What This Gives You: Hardlinks & Atomic Moves

When every app mounts `/data:/data`:

1. **Atomic Moves (Usenet):** When SABnzbd finishes unpacking a 40 GB movie in `/data/usenet/complete/movies`, Radarr moves it to `/data/media/movies/...`. Because both paths are inside the same `/data` mount on the same filesystem, Linux simply updates the directory pointer. **It finishes instantly with zero extra disk writes.**
2. **Hardlinks (Torrents):** When qBittorrent finishes downloading a 40 GB movie in `/data/torrents/movies`, Radarr creates a **hardlink** at `/data/media/movies/Movie (Year)/Movie (Year).mkv`.
   - Both paths point to the **exact same data blocks on your hard drive**.
   - **Total disk space used: 40 GB (not 80 GB!)**.
   - qBittorrent can keep seeding the original filename indefinitely while Jellyfin sees the cleanly renamed movie.
   - If you later delete the torrent from qBittorrent, the movie stays safe in `/data/media/movies`! The disk space is only freed once *both* references are deleted.

### Example: Creating the Folder Tree & Setting Ownership

Here is how that directory layout and ownership look on a typical Ubuntu/Debian host (adjust `/data` if your bulk drive is mounted elsewhere, e.g., `/mnt/storage/data`—just keep `torrents`, `usenet`, and `media` on the **same drive/filesystem**):

```bash
# 1. Create the unified media & download tree
sudo mkdir -p /data/{torrents/{movies,tv},usenet/{incomplete,complete/{movies,tv}},media/{movies,tv}}

# 2. Create the local config & cache folders (on your fast SSD)
sudo mkdir -p /srv/docker/config/{bazarr,gluetun,jellyfin/{config,cache},prowlarr,qbittorrent,radarr,sabnzbd,seerr,sonarr}

# 3. Create the folder where your docker-compose.yml will live
mkdir -p ~/media-stack

# 4. Set ownership to your user (replace 1000:1000 if `id` showed different numbers)
sudo chown -R 1000:1000 /data /srv/docker/config

# 5. Set sensible group-writable permissions (matches UMASK=002)
sudo chmod -R a=,a+rX,u+w,g+w /data /srv/docker/config
```

*(That `chmod` command sets folders to `775` and files to `664` without making regular files executable.)*

---

## 4. Storage Considerations & Common Pitfalls

### Mounting a Second Internal or USB Hard Drive

If your OS is on a small SSD and you plug in a large 8 TB HDD for `/data`, you must mount that drive permanently so it comes back automatically after every reboot:

1. Find your drive's UUID and filesystem type:
   ```bash
   lsblk -f
   ```
   *(If it's a brand-new unformatted drive, format it to `ext4` first—double-check the device name so you never format your OS drive!)*
2. Add an entry to `/etc/fstab` using the drive's **UUID** (never `/dev/sdb1`, because device letters can change between reboots):
   ```text
   UUID=your-drive-uuid-here  /data  ext4  defaults,noatime,nofail  0  2
   ```
   - `noatime` reduces unnecessary disk writes.
   - `nofail` prevents Linux from refusing to boot if an external USB drive is unplugged.
3. Test your `/etc/fstab` **before rebooting**:
   ```bash
   sudo mount -a
   findmnt /data
   ```
   If `mount -a` returns no errors and `findmnt /data` shows your drive, you're good!

### Local Disk vs. Network Storage (NFS / SMB from a NAS)

If your media lives on a separate NAS (like a Synology or TrueNAS) and your Docker server mounts it over the network via **NFS** or **SMB**:

- **Media & Downloads (`/data`) on NFS/SMB:** Works great! Prefer **NFS** over SMB on Linux—it has lower overhead, cleaner Linux permissions, and reliably supports hardlinks within a single share.
  - **CRITICAL:** Put `torrents`, `usenet`, and `media` inside **one single NAS share** (e.g., `/volume1/data` mounted at `/data`). If you create separate NAS shares for `downloads` and `media`, hardlinks and atomic moves will break!
- **Databases & Configs (`/srv/docker/config`) MUST STAY ON LOCAL DISK:**
  - **Never** put Sonarr, Radarr, Prowlarr, Bazarr, Seerr, or Jellyfin config folders on an NFS or SMB share.
  - These apps use **SQLite databases**, which rely on POSIX file locking that frequently **corrupts over network mounts** (especially after a brief network hiccup or NAS reboot).
  - Always keep `/srv/docker/config` on the server's local SSD, and **back it up** regularly to your NAS (covered in Chapter 08).
- **Jellyfin Transcode Cache:** Keep temporary transcoding scratch space on a local SSD (or RAM `/dev/shm` if you have plenty of memory)—never on a slow spinning disk or network share.

### Common Linux & Storage Pitfalls

- **Splitting `/downloads` and `/media` into separate Docker volumes (or separate NAS shares):** Silently disables hardlinks and atomic moves, causing double disk usage for torrents and slow multi-minute imports.
- **Letting Docker auto-create missing host folders:** If you start a container before creating `/srv/docker/config/seerr` (or `/data`), Docker creates the folder owned by `root:root`, immediately triggering `Permission Denied` errors inside non-root containers.
- **Putting SQLite app configs on NFS/SMB:** Everything seems fine for weeks until a brief network blip or NAS reboot corrupts Sonarr's or Jellyfin's `.db` file.
- **Using `/dev/sdb1` in `/etc/fstab` (or omitting `nofail`):** Kernel drive letters can shift after adding a disk or rebooting; omitting `nofail` on a disconnected USB drive can drop Linux into emergency boot mode.
- **Formatting or mounting drives as NTFS/exFAT on Linux:** Windows filesystems don't support native Linux ownership (`PUID`/`PGID`), permissions (`UMASK`), or reliable hardlinks. Always use a native Linux filesystem like `ext4`, `XFS`, or `ZFS` for Linux servers.

### Quick Sanity Check: How to Verify Hardlinks Later

Once your stack is running and Radarr/Sonarr imports a torrent, verify hardlinks with `ls -i` (which prints the file's unique **inode** number):

```bash
ls -i /data/torrents/movies/Some.Movie.2024/movie.mkv \
      /data/media/movies/"Some Movie (2024)"/"Some Movie (2024).mkv"
```

If the number in the first column is **identical** for both files, hardlinks are working and you're using zero extra space!

---

**Previous:** [Chapter 01: The Big Picture & Architecture](01-big-picture-and-architecture.md) | **Next:** **[Chapter 03: Docker & Docker Compose Basics](03-docker-and-compose-basics.md)**
