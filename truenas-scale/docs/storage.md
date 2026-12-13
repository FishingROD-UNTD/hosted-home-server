# Storage

## Pools

| Pool | Layout | Raw capacity | Redundancy | Purpose |
|---|---|---|---|---|
| `tank-mirror` | 1 × mirror vdev (2 × 8 TB) | 8 TB usable | Survives one disk failure | Primary media, app config |
| `tank-backup` | Single disk (stripe) | 4 TB | **None** | Secondary media / download target |

## Datasets and directories

| Path | Used for | Status |
|---|---|---|
| `/mnt/tank-mirror/media` | Main media library: Jellyfin library, SMB share | ✅ |
| `/mnt/tank-mirror/qbittorrent-config` | qBittorrent `/config` (persistent settings) | ✅ |
| `/mnt/tank-backup/downloads` | qBittorrent `/downloads`; extra Jellyfin library | ✅ |

## Permissions model

The goal is for **apps and people to share the same media without anything running as root**.

| Identity | Who | Access |
|---|---|---|
| `apps` (UID/GID 568) | TrueNAS's built-in app user; qBittorrent, FileBrowser and other containers run as this | Read/write on media datasets |
| `media-users` group | Human SMB users | Read/write on media datasets |

Intended ACL on media datasets: owner/group stay sensible, with ACL entries granting **both** `apps` and `media-users` modify rights, inherited to new files and folders.

Status: 🟡 The model is decided, but a final, verified ACL hasn't been recorded. Along the way, changing the dataset's owner/group to `apps` broke Jellyfin's access, and `root` was temporarily given Full Control on the ACL while troubleshooting. That entry should be reviewed and removed once the final ACL is in place. See [case study 3](troubleshooting.md#3-sharing-a-dataset-between-containers-and-smb-users).

## Shares

| Share | Protocol | Dataset | Status |
|---|---|---|---|
| Media | SMB | `/mnt/tank-mirror/media` | ✅ (share name and settings ❓) |
| Private share | SMB | Separate dataset with its own user and ACL | 💭 decided, not built |
| NFS | none | | |

**Design decision, private files:** SMB can't put a second password on one folder inside an already-authenticated share. The clean answer is a **separate dataset and share** with its own user and ACL. That design was chosen and is pending.

## Data protection

| Control | Status |
|---|---|
| Mirror redundancy on primary pool | ✅ |
| Scheduled scrubs | ❓ (TrueNAS creates a default scrub task per pool; confirm it's enabled) |
| SMART tests | ❓ |
| Periodic snapshots | ❓ not known to be configured |
| Replication primary → backup pool | ❌ none configured |
| Off-site backup | ❌ none |

> **Honest assessment:** RAID isn't a backup. Right now the 4 TB pool is a second storage location, not a backup target: it has no redundancy and nothing replicates to it. Snapshots plus a replication task for irreplaceable data (not bulk media) is the highest-value next step. See the [roadmap](roadmap.md).

## ZFS ARC memory use

The dashboard showed ~14.4 GiB of RAM used by "ZFS Cache". That's the ARC working as designed: ZFS caches reads in otherwise-idle memory and gives it back under pressure. No tuning was needed.

> ⚠️ Correction to earlier notes: `vfs.zfs.arc_max` is the **TrueNAS CORE (FreeBSD)** sysctl. On SCALE (Linux) the equivalent is the `zfs_arc_max` module parameter (`/sys/module/zfs/parameters/zfs_arc_max`). Neither was changed.

## Future layout options considered

| Option | Pros | Cons |
|---|---|---|
| Add a second mirror vdev (2 more disks) | Expands the existing pool in place, fast resilvers, easy to grow | 50% space efficiency |
| Rebuild as RAIDZ1 | Better space efficiency | **Not an in-place conversion** from a mirror; needs backup → destroy → recreate → restore. Single parity on large disks means long, risky resilvers |
| Separate 2 × SSD mirror for apps and personal files | Fast app databases, isolates small-file I/O from bulk media | Extra drives and SATA ports |

Status: 💭 None implemented yet. The SSD app pool plus adding mirror vdevs for media is the direction being leaned towards.

## Incident: checksum errors on an earlier pool

An earlier pool reported ~10,618 checksum errors on one disk (`/dev/sdc`). The disk was treated as failed and the pool was rebuilt using a replacement. The date, the pool involved and the fate of the old disk weren't recorded. See [case study 7](troubleshooting.md#7-zfs-checksum-errors-on-a-failing-disk).
