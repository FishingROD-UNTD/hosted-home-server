# Networking & Remote Access

## Topology

Full network write-up: [opnsense-network](../../opnsense-network/README.md). Addresses are role-based placeholders ([conventions](../../README.md#conventions)).

```mermaid
flowchart LR
    ISP((ISP)) -->|PPPoE over igc0| OPN[OPNsense<br/>LAN gateway]
    OPN --> SW[TL-SG105E]
    SW --> AP[Omada AX1800]
    SW --> NAS[TrueNAS SCALE<br/>DHCP address]
```

| Item | Value | Status |
|---|---|---|
| Firewall | OPNsense on Topton J6412, 4 × Intel Ethernet (chipset ❓) | ✅ |
| WAN | PPPoE: physical `igc0`, logical `pppoe0` | ✅ |
| LAN | `<lan-subnet>` (private /24), gateway `<router-ip>` | ✅ |
| ISP plan | 220/21 Mbps (measured ~250/15) | ✅ |
| TrueNAS address | `<nas-ip>`, from DHCP. It has changed via DHCP before; reservation planned | 🟡 |
| TrueNAS gateway / DNS | Not recorded | ❓ |
| VLANs | None | |
| Inbound port forwards | None. All remote access is via Tailscale | ✅ |

## Remote access: Tailscale

**Why Tailscale instead of port forwarding:** nothing on the NAS is exposed to the internet. Remote devices join a private WireGuard-based tailnet, and only those devices can reach the server. This removes the need to harden each app for public exposure.

**Tailscale Serve** adds HTTPS (with an automatically issued certificate on the `*.ts.net` name) in front of plain-HTTP apps:

| Service | Tailnet URL | Backend | Status |
|---|---|---|---|
| Jellyfin | `https://truenas-scale.<tailnet>.ts.net:8444` | `http://127.0.0.1:8096` | ✅ |
| SparkyFitness | `https://truenas-scale.<tailnet>.ts.net:8443` | `http://127.0.0.1:30448` | ✅ (earlier) |
| Old Jellyfin mapping | `:443` | `http://<old-nas-ip>:8096` (a stale LAN address) | 🟡 marked for removal |
| qBittorrent | | | ❌ returns "unauthorized" |

```bash
# Add Jellyfin on 8444
tailscale serve --https=8444 --bg http://127.0.0.1:8096
# Remove the stale 443 mapping without touching others
tailscale serve --https=443 off
# Review what's being served
tailscale serve status
```

> **Note on HTTP inside the tailnet:** traffic between tailnet devices is already end-to-end encrypted by WireGuard, so plain HTTP to `100.x.y.z:port` is acceptable for apps that don't need a browser-trusted certificate. Serve is used where HTTPS is wanted for browser features or a cleaner URL.

## VPN egress for downloads

The download client's traffic leaves via ProtonVPN through a Gluetun container, not via the home WAN. It uses WireGuard with VPN port forwarding since the November 2026 rebuild. Details in [Applications → Gluetun + qBittorrent](applications.md#gluetun--qbittorrent-vpn-routed-downloads) and the full [qbittorrent-vpn write-up](../../qbittorrent-vpn/README.md).

## Ideas explored, not implemented

- DNS filtering on OPNsense: Unbound blocklists, DNS-over-TLS upstream, or AdGuard Home 💭
- 2.5 GbE: the firewall's ports may already be 2.5 GbE (❓ chipset unconfirmed); switch and NAS NIC would need upgrading 💭
- VLANs to separate IoT/guest from servers 💭
