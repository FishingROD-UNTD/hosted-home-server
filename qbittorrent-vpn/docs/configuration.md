# Configuration

Both containers are created with `docker run` from the TrueNAS SCALE shell. There is no compose file on the server yet; a sanitized [compose translation](../examples/docker-compose.yml) is in this repo. Values below are from the 2026-11-18 rebuild.

## Gluetun (VPN gateway)

| Setting | Value | Status |
|---|---|---|
| Image | `qmcgaw/gluetun:latest` (exact digest not recorded; logs said it was 3 commits behind `latest`) | ✅ / ❓ |
| Capabilities / devices | `NET_ADMIN`, `/dev/net/tun` | ✅ |
| Restart policy | `unless-stopped` | ✅ |
| Provider / protocol | ProtonVPN, **WireGuard** (OpenVPN from some point before Nov 2026 until the Nov 2026 rebuild; WireGuard before that. [History](../README.md#protocol-history)) | ✅ |
| Server filter | `SERVER_COUNTRIES=Australia`, `SERVER_CITIES=<city>`, `PORT_FORWARD_ONLY=on` | ✅ |
| Port forwarding | `VPN_PORT_FORWARDING=on` (NAT-PMP enabled in Proton's WireGuard config generator) | ✅ |
| DNS | `DOT=on`, `DOT_PROVIDERS=cloudflare` | ✅ |
| Tunnel interface / MTU | `tun0`, MTU 1427 (discovered by Gluetun) | ✅ |
| Healthcheck | Built-in, on `127.0.0.1:9999`, probes `cloudflare.com:443` and `github.com:443`, restarts the VPN on failure | ✅ healthy |
| Persistent data | `/mnt/tank-mirror/gluetun-config` → `/gluetun` (directory mode `700`) | ✅ |
| Secrets | WireGuard private key in a root-only env file (`chmod 600`) | ✅ |

### Published ports

Because qBittorrent lives in Gluetun's network namespace, **Gluetun publishes qBittorrent's ports** ([why](../../truenas-scale/docs/troubleshooting.md#1-qbittorrent-webui-unreachable-behind-gluetun)).

| Port | Purpose | Status |
|---|---|---|
| `8090/tcp` | qBittorrent WebUI | ✅ |
| `8388/tcp+udp` | Gluetun Shadowsocks proxy | ❓ likely unused |
| `8888/tcp` | Gluetun HTTP proxy | ❓ likely unused |

> ❓ **Guess to check:** the env file doesn't set `SHADOWSOCKS=on` or `HTTPPROXY=on`, and both default to off in Gluetun, so nothing is probably listening on 8388/8888. If so, stop publishing them on the next rebuild. The forwarded torrent port is **not** published on the host; it arrives through the tunnel and Gluetun opens it on `tun0`.

### Environment file (sanitized)

See [`gluetun.env.example`](../examples/gluetun.env.example). On the server it lives in a root-only backup directory, not in this repo.

### Run command (sanitized)

```bash
sudo docker run -d \
  --name=gluetun \
  --cap-add=NET_ADMIN \
  --device=/dev/net/tun:/dev/net/tun \
  --restart=unless-stopped \
  --env-file=/root/<backup-dir>/gluetun-wireguard.env \
  -p 8090:8090/tcp \
  -p 8388:8388/tcp \
  -p 8388:8388/udp \
  -p 8888:8888/tcp \
  -v /mnt/tank-mirror/gluetun-config:/gluetun \
  qmcgaw/gluetun:latest
```

## qBittorrent (download client)

| Setting | Value | Status |
|---|---|---|
| Image | `lscr.io/linuxserver/qbittorrent:latest` (reported `5.0.4-r0-ls382`, built 2025-02-23) | ✅ |
| Network | `--network container:gluetun` (no ports of its own) | ✅ |
| User | `PUID=568`, `PGID=568` (TrueNAS `apps` user, confirmed in startup log) | ✅ |
| WebUI | `WEBUI_PORT=8090`; existing credentials reused from a backed-up env file | ✅ works, search works |
| Config | `/mnt/tank-mirror/qbittorrent-config` → `/config` (existing config reused) | ✅ |
| Downloads | `/mnt/tank-backup/downloads` → `/downloads` (also a Jellyfin library) | ✅ |
| Incomplete-downloads path | Not separately configured or verified | ❓ |
| Listening port | Should equal the forwarded port; not yet set | 🟡 |
| UPnP/NAT-PMP and random port | Should be off; not yet confirmed | 🟡 |
| Network interface binding | Should be `tun0`; not yet confirmed | 🟡 |
| Healthcheck | None of its own; relies on Gluetun's | 💭 |
| Limits, categories, queueing, encryption, DHT/PeX/LSD | Not documented | ❓ |

### Run command (sanitized)

```bash
sudo docker run -d \
  --name=qbittorrent \
  --network container:gluetun \
  --restart unless-stopped \
  -e PUID=568 \
  -e PGID=568 \
  -e TZ=<your/timezone> \
  -e WEBUI_PORT=8090 \
  -e WEBUI_USERNAME="<username>" \
  -e WEBUI_PASSWORD="<password>" \
  -v /mnt/tank-mirror/qbittorrent-config:/config \
  -v /mnt/tank-backup/downloads:/downloads \
  lscr.io/linuxserver/qbittorrent:latest
```

On the server, the credentials are read from the backup env file with shell substitution, so they never appear in shell history.

## Storage & permissions

| Path | Purpose | Status |
|---|---|---|
| `/mnt/tank-mirror/qbittorrent-config` | qBittorrent settings and torrent state | ✅ reused across rebuild |
| `/mnt/tank-backup/downloads` | Downloads; Jellyfin reads from here | ✅ mounted, 🟡 Jellyfin not retested |
| `/mnt/tank-mirror/gluetun-config` | Gluetun state (server list cache etc.) | ✅ |

No permission changes were made in the rebuild and no permission errors appeared. Ownership and ACLs were not re-checked ❓. The shared-dataset permission model is in [TrueNAS storage](../../truenas-scale/docs/storage.md) and [case study 3 there](../../truenas-scale/docs/troubleshooting.md#3-sharing-a-dataset-between-containers-and-smb-users).

## Day-to-day commands

```bash
# Status
sudo docker ps --filter name=gluetun
sudo docker ps --filter name=qbittorrent

# Logs
sudo docker logs --tail 100 gluetun
sudo docker logs --tail 60 qbittorrent

# Egress IP as seen by qBittorrent: must be the VPN exit, not the home IP
sudo docker exec qbittorrent curl -4 -s https://ipinfo.io/ip

# Current forwarded port
sudo docker exec gluetun cat /tmp/gluetun/forwarded_port

# Print an env file with secrets masked
sudo awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=/ {
  if ($1 ~ /(PASS|USER|TOKEN|KEY|SECRET)/) print $1 "=<redacted>"; else print
}' /root/<backup-dir>/qbittorrent.env
```
