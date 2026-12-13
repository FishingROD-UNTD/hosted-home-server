# Roadmap & Open Issues

Prioritised by risk to data first, then reliability, then nice-to-haves.

## P1: Data protection

- [ ] Confirm scrub schedule on both pools (monthly is typical)
- [ ] Schedule SMART short (weekly) and long (monthly) tests, with email alerts
- [ ] Periodic snapshots on datasets that hold irreplaceable data and app config
- [ ] Replication task for important datasets to the 4 TB pool, plus an off-site copy (3-2-1)
- [ ] Decide what the 4 TB single-disk pool is for: backup target **or** download scratch space, not both

## P2: Reliability and security

- [ ] DHCP reservation for the NAS in OPNsense
- [ ] Final ACL on media datasets for `apps` + `media-users`; remove the temporary `root` entry
- [ ] Verify Jellyfin can read every library path (case study 8)
- [ ] qBittorrent + Gluetun: finish port forwarding, `tun0` binding, a real download and leak tests (tracked in [qbittorrent-vpn roadmap](../../qbittorrent-vpn/docs/roadmap.md))
- [x] Gluetun: DoT vs `8.8.8.8` DNS conflict gone after the WireGuard rebuild (confirm with `docker inspect`); server city pinned
- [ ] Move qBittorrent + Gluetun to `docker-compose.yml` ([draft example](../../qbittorrent-vpn/examples/docker-compose.yml), secrets in `.env`, not committed)
- [ ] Pin image versions instead of `:latest`
- [ ] Remove the stale Tailscale Serve `:443` mapping (confirm with `tailscale serve status`)
- [ ] Fix qBittorrent access via Tailscale Serve
- [ ] Recover FileBrowser admin access (case study 6)
- [ ] Resolve the NTP alert

## P3: Improvements

- [ ] SSD mirror pool for app data and personal files
- [ ] Expand media storage with a second mirror vdev
- [ ] Private SMB share (separate dataset + user)
- [ ] GPU for Jellyfin hardware transcoding
- [ ] DNS filtering on OPNsense
- [ ] VLAN segmentation
- [ ] Confirm Crafty-4 status and document it
- [ ] Evaluate Plex/Plexamp for FLAC music

## Documentation gaps to fill from the server

- [ ] TrueNAS SCALE version (`System → General` or `cat /etc/version`)
- [ ] Drive models, boot device, NIC
- [ ] SMB share name and settings
- [ ] Ports for FileBrowser and Crafty-4
- [ ] Dates for the case studies, especially the disk failure
- [ ] Screenshots: dashboard, pool status, app list, OPNsense interfaces (redact IPs/hostnames)
