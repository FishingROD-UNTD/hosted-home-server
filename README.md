# Home Lab

A self-built home network and server, documented as three linked projects: an OPNsense firewall that replaces the ISP router, a TrueNAS SCALE server for storage and self-hosted apps, and a VPN-isolated download stack running on that server.

Each project is written from real working notes, including what broke and how it was fixed. Every fact carries a status marker so it is clear what is verified and what is still planned.

## Projects

| Project | What it is | Highlights |
|---|---|---|
| [OPNsense home network](opnsense-network/README.md) | Dedicated firewall/router, switching and Wi-Fi | PPPoE WAN on the firewall, Dnsmasq DHCP/DNS, addressing plan, VLAN-ready switch, PoE AP |
| [TrueNAS SCALE server](truenas-scale/README.md) | Storage and app server | ZFS mirror, Jellyfin and other apps, shared-ACL permissions, Tailscale remote access with no open ports |
| [VPN-isolated download stack](qbittorrent-vpn/README.md) | qBittorrent behind Gluetun on the NAS | Shared network namespace, WireGuard kill-switch, DNS-over-TLS, provider port forwarding |

## Architecture

```mermaid
flowchart TB
    ISP((ISP<br/>NBN, PPPoE)) --> OPN

    subgraph NET[OPNsense home network]
        OPN[OPNsense firewall<br/>Topton J6412<br/>DHCP + DNS]
        SW[TL-SG105E<br/>managed-lite switch]
        INJ[PoE injector]
        AP[Omada EAP610<br/>Wi-Fi 6 AP]
        PC[Desktop PC]
        WL[Wireless clients]
        OPN --> SW
        SW --> PC
        SW --> INJ --> AP
        AP -.-> WL
    end

    subgraph NAS[TrueNAS SCALE server]
        ZFS[(ZFS pools<br/>tank-mirror, tank-backup)]
        JF[Jellyfin and other apps]
        TS[Tailscale + Serve]
        subgraph DL[VPN-isolated download stack]
            GL[Gluetun<br/>WireGuard + kill-switch]
            QB[qBittorrent]
        end
        JF --- ZFS
        QB --- ZFS
        GL --- QB
    end

    SW --> NAS
    GL ==>|WireGuard tunnel| VPN((ProtonVPN))
    REM[Remote devices] -.->|Tailscale tunnel| TS
    TS --> JF
```

There are no inbound port forwards. Remote access goes through Tailscale on the NAS, and download traffic can only leave through the VPN tunnel.

## Skills demonstrated

- **Networking:** replacing a consumer router with OPNsense, PPPoE WAN, DHCP/DNS design, planning for VLAN segmentation
- **Storage:** ZFS pool layout and trade-offs, failed-disk recovery, honest backup assessment
- **Containers:** TrueNAS Apps alongside hand-run Docker, shared network namespaces, non-root UID/GID
- **Security:** zero-trust remote access, VPN kill-switch, encrypted DNS, lease auditing, keeping secrets out of logs
- **Troubleshooting:** each project has case studies written as problem, diagnosis, fix and lesson

## Conventions

**Status markers**, used in every project:

| Marker | Meaning |
|---|---|
| ✅ | Working, reported as working after the change |
| 🟡 | Partially done, or configured but not verified |
| ❌ | Unresolved |
| 💭 | Planned or considered, not implemented |
| ❓ | Detail not recorded yet; needs checking on the device |

**Placeholders.** Real LAN addresses and ZFS names are replaced with the same generic names everywhere:

| Placeholder | Stands for |
|---|---|
| `<lan-subnet>` | The private /24 LAN |
| `<router-ip>` | OPNsense LAN address (the gateway) |
| `<switch-ip>`, `<ap-ip>`, `<nas-ip>` | Infrastructure hosts, kept in a low static block |
| `<dhcp-pool>` | Client DHCP range, clear of the static block |
| `tank-mirror` | ZFS mirror pool (2 × 8 TB): media and app config |
| `tank-backup` | Single-disk pool (4 TB): downloads and a second media library |
| `media-users` | Group for human SMB users |
| `<tailnet>`, `<forwarded-port>`, `<city>`, `<private-key>` | Tailnet name, VPN port, VPN server city, keys |

Also left out on purpose: public IP addresses, credentials and keys, MAC addresses, Wi-Fi details and personal device names.
