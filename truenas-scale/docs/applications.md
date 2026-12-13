# Applications

Two deployment methods are in use, on purpose:

- **TrueNAS Apps** (catalog apps managed in the UI) for straightforward services: Jellyfin, FileBrowser, SparkyFitness, Crafty-4.
- **Hand-run Docker** from the TrueNAS shell for the qBittorrent + Gluetun pair, which needs a shared network namespace and finer control than the app catalog gave.

| App | Purpose | Deployed via | Port | Status |
|---|---|---|---|---|
| Jellyfin 10.10.6 | Media streaming | TrueNAS Apps ❓ | 8096 | ✅ |
| Gluetun | VPN gateway container (ProtonVPN, WireGuard) | Docker | publishes 8090, 8388, 8888 | ✅ |
| qBittorrent | Download client, routed through Gluetun | Docker | 8090 (via Gluetun) | 🟡 |
| FileBrowser v2.32.0 | Web file manager | TrueNAS Apps | ❓ | ❌ locked out |
| SparkyFitness | Self-hosted fitness tracker | TrueNAS Apps | 30448 | ✅ |
| Tailscale | Remote access | ❓ | n/a | ✅ |
| Crafty-4 | Minecraft server manager | TrueNAS Apps | ❓ | ❓ |
| Plex / Plexamp | Music streaming (FLAC) | none | n/a | 💭 |

---

## Jellyfin

- Library on `/mnt/tank-mirror/media`, plus `/mnt/tank-backup/downloads` as a second library.
- Remote access over Tailscale Serve on HTTPS `:8444` → `http://127.0.0.1:8096` ✅
- No hardware transcoding (no GPU). 💭 RX 570 considered.
- 🟡 Past permission and path problems (see case studies [3](troubleshooting.md#3-sharing-a-dataset-between-containers-and-smb-users) and [8](troubleshooting.md#8-jellyfin-sees-a-folder-but-not-its-subfolder)). Current library health not re-verified.

## Gluetun + qBittorrent (VPN-routed downloads)

> **Full write-up:** [qbittorrent-vpn/](../../qbittorrent-vpn/README.md). This section is a summary; the details, run commands and case studies live there.

**Design:** qBittorrent has *no network of its own*. It joins Gluetun's network namespace (`--network container:gluetun`), so it can only reach the internet through the VPN tunnel, and Gluetun's firewall acts as a kill-switch if the tunnel drops. Because the two containers share one network stack, **Gluetun publishes qBittorrent's ports**.

```mermaid
flowchart LR
    LAN[LAN / Tailscale] -->|:8090| GL
    subgraph GL[Gluetun network namespace]
        G[Gluetun<br/>VPN client + firewall]
        Q[qBittorrent<br/>WebUI :8090]
    end
    G -->|WireGuard tunnel| P((ProtonVPN AU))
```

| Item | Current state (rebuilt 2026-11-18) | Status |
|---|---|---|
| VPN | ProtonVPN over **WireGuard** (back from OpenVPN, which kept resetting), P2P servers only | ✅ |
| DNS | DNS-over-TLS via Cloudflare; the earlier `8.8.8.8` conflict is no longer in the env file | ✅ (❓ confirm with `docker inspect`) |
| Port forwarding | On (NAT-PMP); port allocated, not yet set in qBittorrent | 🟡 |
| qBittorrent | UID/GID 568, `/config` on the mirror pool, `/downloads` on `tank-backup/downloads` | ✅ |
| Egress check | qBittorrent's public IPv4 = VPN exit | ✅ |
| Leak tests | DNS, IPv6, torrent IP not yet done | ❌ |
| Ports 8388/8888 | Still published; proxies probably off | ❓ |

Status: 🟡 WebUI and search work. Listening port, `tun0` binding and a real download are the remaining steps ([roadmap](../../qbittorrent-vpn/docs/roadmap.md)).

## FileBrowser

- TrueNAS app, image `filebrowser/filebrowser:v2.32.0`, runs as UID/GID 568.
- State lives in `/config/filebrowser.db` (users and settings, a BoltDB file) and `/config/settings.json`.
- ❌ Locked out (forgotten admin credentials). See [case study 6](troubleshooting.md#6-filebrowser-locked-out-cli-reset-times-out) for the diagnosis and the likely fix.

## SparkyFitness

- TrueNAS app on host port 30448, with app data on a host path rather than an ixVolume so it survives app reinstalls and is visible to snapshots.
- Secrets (DB password, API encryption key, auth secret) set at install. ✅ Reported working.
- Earlier reached over Tailscale Serve HTTPS `:8443`.

## Crafty-4

- Installed to host a Minecraft server; an existing world was to be migrated in through the TrueNAS shell. ❓ Final status not recorded.

## Considered, not deployed

- **Plex + Plexamp** for a FLAC music library (app data on SSD, music on HDD).
- **Odysseus**: install guide requested, not deployed.
