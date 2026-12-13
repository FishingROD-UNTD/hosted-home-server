# Troubleshooting Case Studies

Real problems from building this server, written up as **problem → diagnosis → fix → lesson**. Where the root cause wasn't proven, the write-up says so and gives the leading hypothesis.

| # | Case | Area | Outcome |
|---|---|---|---|
| 1 | [qBittorrent WebUI unreachable behind Gluetun](#1-qbittorrent-webui-unreachable-behind-gluetun) | Containers / networking | ✅ Fixed |
| 2 | [Download traffic leaking outside the VPN](#2-download-traffic-leaking-outside-the-vpn) | VPN | ✅ Fixed (re-verify) |
| 3 | [Sharing a dataset between containers and SMB users](#3-sharing-a-dataset-between-containers-and-smb-users) | Permissions | 🟡 In progress |
| 4 | [Replacing a Tailscale Serve mapping without downtime](#4-replacing-a-tailscale-serve-mapping-without-downtime) | Remote access | ✅ Fixed |
| 5 | [OPNsense PPPoE WAN not coming up](#5-opnsense-pppoe-wan-not-coming-up) | Firewall | ✅ Fixed |
| 6 | [FileBrowser locked out: CLI reset times out](#6-filebrowser-locked-out-cli-reset-times-out) | Apps | ❌ Open, cause identified |
| 7 | [ZFS checksum errors on a failing disk](#7-zfs-checksum-errors-on-a-failing-disk) | Storage | ✅ Recovered |
| 8 | [Jellyfin sees a folder but not its subfolder](#8-jellyfin-sees-a-folder-but-not-its-subfolder) | Apps / storage | ❌ Open |
| 9 | [Smaller fixes and explanations](#9-smaller-fixes-and-explanations) | Various | ✅ |
| 10 | [Still unresolved](#10-still-unresolved) | Various | ❌ |

---

## 1. qBittorrent WebUI unreachable behind Gluetun

**Problem:** After moving qBittorrent into Gluetun's network, its WebUI on `:8090` stopped being reachable even though qBittorrent was published with `-p 8090:8090`.

**Diagnosis:** With `--network container:gluetun`, qBittorrent has no network stack of its own; it shares Gluetun's. Docker ignores (or rejects) port mappings on a container in another container's namespace. The listening socket really lives in Gluetun's namespace.

**Fix:** Removed all `-p` flags from qBittorrent and published `8090/tcp` on the **Gluetun** container instead.

**Lesson:** In a shared network namespace, the container that *owns* the namespace owns the ports. Adding a new app behind the VPN means recreating Gluetun with the extra port, and then recreating the dependent container so it re-attaches to the new namespace.

## 2. Download traffic leaking outside the VPN

**Problem:** Checking the public IP from inside the qBittorrent container returned the **home** IP, not the VPN's.

**Diagnosis:** An early setup put qBittorrent on a user-defined bridge (`--network=gluetun_network`) next to Gluetun. Being on the same network as the VPN container doesn't route traffic *through* it, so qBittorrent used the default route out of the home WAN.

**Fix:** Recreated qBittorrent with `--network container:gluetun`, so its only route is Gluetun's tunnel, protected by Gluetun's firewall kill-switch.

**Verification:**
```bash
sudo docker exec gluetun     wget -qO- https://ipinfo.io/ip   # VPN IP
sudo docker exec qbittorrent curl -4 -s https://ipinfo.io/ip  # must match the line above
```

**Status:** ✅ Re-checked after the November 2026 WireGuard rebuild: qBittorrent's public IPv4 matches the VPN exit. 🟡 DNS-leak and IPv6 tests still to do. Note that `curl` isn't in the Gluetun image, so run the Gluetun-side check with `wget`. The rebuild itself is written up in the [qbittorrent-vpn case studies](../../qbittorrent-vpn/docs/troubleshooting.md).

## 3. Sharing a dataset between containers and SMB users

**Problem:** qBittorrent couldn't write into `media/movies`. Changing the dataset's owner/group to `apps` fixed qBittorrent but **broke Jellyfin's access**, and human SMB users needed access too.

**Diagnosis:** Three kinds of client need the same files: containers running as `apps` (568), Jellyfin, and humans in `media-users`. Changing ownership solves one at a time. The real fix is an ACL granting all of them access, with inheritance so new files keep working.

**What was done:**
- qBittorrent switched from `PUID/PGID=1000` to `568` (`apps`) so it runs non-root as the same identity as other apps.
- Its config directory owned by `apps:apps`.
- Downloads moved to a separate dataset (`tank-backup/downloads`), avoiding the contested folder.
- `root` was added to the `media` dataset's ACL with Full Control while troubleshooting. **Not** the intended end state.

**Intended end state (🟡 not yet verified):** NFSv4 ACL on media datasets with `apps` → Modify and `media-users` → Modify, both inherited; the temporary `root` entry removed; Jellyfin confirmed to read every library.

**Lesson:** Prefer group-based ACLs over `chown` when several services share data, and don't run containers as root to dodge permission errors.

## 4. Replacing a Tailscale Serve mapping without downtime

**Problem:** Jellyfin was served on tailnet HTTPS `:443` pointing at a stale LAN IP. It needed to move without disturbing other Serve mappings.

**Fix:**
```bash
tailscale serve --https=8444 --bg http://127.0.0.1:8096   # new mapping first
tailscale serve --https=443 off                            # then remove only the old one
```

**Why loopback:** pointing Serve at `127.0.0.1` instead of a LAN IP means the mapping survives DHCP changes (see the IP drift in section 9).

**Result:** ✅ New mapping reported working.

## 5. OPNsense PPPoE WAN not coming up

**Problem:** The ISP connection needs PPPoE, and the WAN wouldn't establish.

**Fix:** Configured PPPoE with the physical port `igc0` as its parent and assigned the logical `pppoe0` interface as WAN.

**Lesson:** With PPPoE, WAN is the logical PPP interface, not the physical NIC. Firewall rules and gateway monitoring attach to `pppoe0`.

## 6. FileBrowser locked out: CLI reset times out

**Problem:** Forgotten FileBrowser login, and no recovery option on the login page.

**Steps taken:**

| Attempt | Result |
|---|---|
| `docker exec … filebrowser users ls` without sudo | Permission denied on Docker socket |
| With sudo, container `ix-filebrowser-filebrowser` | No such container (TrueNAS appends `-1`) |
| With sudo, `ix-filebrowser-filebrowser-1` | `Error: timeout` opening `/config/filebrowser.db` |
| `ls -la /config` | DB and settings present, owned 568:568 |
| Same container later | No such container |

**Likely root cause (hypothesis, consistent with FileBrowser's design):** FileBrowser stores users in a BoltDB file, which allows **one process at a time**. The running server holds the lock, so a second `filebrowser` process inside the same container waits and then times out. The later "no such container" fits TrueNAS recreating the app's container (on stop, restart or update), which gives it a new name/ID.

**Proposed fix (untested):**
1. `sudo docker ps -a | grep -i filebrowser` to find the current container and its `/config` host path.
2. Stop the app in the TrueNAS UI so nothing holds the DB.
3. Run the CLI once against that DB, e.g. a throwaway container from the same image with the same `/config` mount, as UID 568: `filebrowser users ls`, then `filebrowser users update <user> --password '<new>'`.
4. Start the app again.

Don't delete `filebrowser.db`: that wipes all users and settings. Back it up before step 3.

## 7. ZFS checksum errors on a failing disk

**Problem:** An earlier pool reported ~10,618 checksum errors on one member disk.

**Fix:** The disk was treated as failed and the pool rebuilt onto a replacement drive.

**Gaps:** date, pool name, whether SMART confirmed the failure, and whether data loss occurred weren't recorded. Fill these in from `zpool history` and SMART logs if possible, because this is a strong portfolio story.

**Lesson:** Checksum errors are ZFS doing its job (detecting silent corruption). Scheduled scrubs and SMART tests surface this early, which is why they're on the roadmap.

## 8. Jellyfin sees a folder but not its subfolder

**Problem:** Jellyfin's library browser showed `/downloads` but not `/downloads/movies`.

**Status:** ❌ Root cause not established. Candidates to check, in order:
1. **Permissions:** `movies` created by another user with no read/execute for Jellyfin's user (`ls -ln` on the host).
2. **Child dataset:** if `movies` is its own dataset, it may not be included in the app's host-path mount.
3. Path mismatch between host path and container mount.

## 9. Smaller fixes and explanations

- **"ZFS cache is using 14 GB of RAM."** Expected ARC behaviour; memory is released under pressure. No change needed.
- **NAS IP changed.** The address was handed out by DHCP and changed after a lease/topology change. Fix: DHCP reservation in OPNsense (💭 planned, see [OPNsense LAN doc](../../opnsense-network/docs/lan-dhcp-dns.md#static-reservations-with-dnsmasq)).
- **Windows opens a browser instead of the share.** `http://` style addresses go to the browser; SMB paths use `\\<nas-ip>\<ShareName>` in File Explorer.
- **A second password on one folder in an SMB share.** SMB doesn't support that. Use a separate dataset/share with its own user and ACL.

## 10. Still unresolved

| Issue | Leading hypothesis / next step |
|---|---|
| Tailscale Serve → qBittorrent returns "unauthorized" | qBittorrent's WebUI **Host header validation / CSRF protection** rejecting the `*.ts.net` host. Add the tailnet hostname to the WebUI's allowed server domains, or test with host-header validation off to confirm. Also check the backend IP Serve is pointed at. |
| qBittorrent `WebUI\Address=*` reverts after restart | qBittorrent rewrites `qBittorrent.conf` on shutdown, so edits made while it runs are lost. Edit with the container stopped. It was already listening on `:::8090` (all interfaces), so this may not need fixing at all. |
| `docker exec` into Gluetun fails with an OCI runtime error | Usually the container is stopped or restarting. Check `docker ps -a` and `docker logs gluetun`. |
| TrueNAS NTP alert: "No Active NTP peers" | Check whether OPNsense is blocking outbound UDP 123, and try pointing TrueNAS at OPNsense or a pool like `au.pool.ntp.org`. |
