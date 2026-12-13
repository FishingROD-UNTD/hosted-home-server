# TrueNAS SCALE Home Server

A self-hosted storage and media server built on TrueNAS SCALE, running ZFS storage, containerised apps, a VPN-routed download client and private remote access over Tailscale. It sits behind an [OPNsense firewall](../opnsense-network/README.md) on a small home network.

> **Status: living document.** This write-up was rebuilt from working notes taken during setup and troubleshooting. Each fact carries a status marker so it is clear what is verified and what still needs checking (see the legend below).

## At a glance

| Area | What's in place |
|---|---|
| Platform | TrueNAS SCALE on a Ryzen 5 2600 / ASUS B450M-A, ~24 GB RAM |
| Storage | ZFS mirror (2 × 8 TB) for primary data, plus a separate 4 TB single-disk pool |
| Media | Jellyfin serving the media dataset |
| Downloads | qBittorrent running as a non-root user, with all traffic forced through a Gluetun (ProtonVPN) container |
| Remote access | Tailscale with Tailscale Serve for HTTPS to selected apps, no public port forwards |
| Other apps | FileBrowser, SparkyFitness, Crafty-4 (Minecraft) |
| Network | [OPNsense](../opnsense-network/README.md) on a 4-port Intel mini PC (NIC chipset ❓), PPPoE WAN, managed-lite switch, Wi-Fi 6 AP |

## Architecture

```mermaid
flowchart LR
    ISP((ISP / PPPoE)) --> OPN[OPNsense firewall<br/>Topton J6412]
    OPN -->|LAN /24| SW[TL-SG105E switch]
    SW --> INJ[PoE injector] --> AP[Omada AX1800 AP]
    SW --> NAS[TrueNAS SCALE]

    subgraph NAS_box[TrueNAS SCALE host]
        direction TB
        JF[Jellyfin :8096]
        GL[Gluetun<br/>ProtonVPN] --- QB[qBittorrent :8090<br/>shares Gluetun network]
        FB[FileBrowser]
        SF[SparkyFitness :30448]
        TS[Tailscale + Serve]
        POOL1[(Mirror pool<br/>2 x 8 TB)]
        POOL2[(Single-disk pool<br/>4 TB)]
    end

    TS -->|HTTPS :8444| JF
    TS -->|HTTPS :8443| SF
    GL -->|WireGuard tunnel| VPN((ProtonVPN))
    Remote[Remote devices on tailnet] -.->|WireGuard tunnel| TS
```

## Documentation

| Doc | Contents |
|---|---|
| [Hardware](docs/hardware.md) | Server and network hardware |
| [Storage](docs/storage.md) | ZFS pools, datasets, permissions model, backup posture |
| [Applications](docs/applications.md) | Each app, how it's deployed, and its config |
| [Networking & remote access](docs/networking.md) | OPNsense, LAN, Tailscale Serve, VPN routing |
| [Troubleshooting case studies](docs/troubleshooting.md) | Problems hit, how they were diagnosed, what fixed them |
| [Roadmap & open issues](docs/roadmap.md) | Known gaps and planned improvements |
| [qBittorrent + Gluetun VPN stack](../qbittorrent-vpn/README.md) | Separate write-up of the VPN-isolated download stack |

## Related projects

Part of the [home lab](../README.md) repository.

| Project | What it covers |
|---|---|
| [OPNsense home network](../opnsense-network/README.md) | Firewall, PPPoE WAN, DHCP/DNS, switching and Wi-Fi |
| [VPN-isolated download stack](../qbittorrent-vpn/README.md) | qBittorrent inside Gluetun's network namespace, WireGuard kill-switch |

## Skills demonstrated

- **ZFS storage design:** mirror vs. stripe vs. RAIDZ trade-offs, dataset layout, ARC behaviour
- **Linux permissions:** UID/GID mapping for containers, ACLs shared between apps and human users, avoiding root
- **Containers:** hand-built Docker deployments alongside TrueNAS Apps, shared network namespaces, persistent volumes
- **Network security:** VPN kill-switch routing with Gluetun, Tailscale zero-trust remote access instead of port forwarding
- **Firewalling:** OPNsense with PPPoE WAN on dedicated hardware
- **Troubleshooting:** methodical diagnosis of permission, routing and container issues, documented in case-study form

## Status legend

| Marker | Meaning |
|---|---|
| ✅ | Working, reported as working after the change |
| 🟡 | Partially done, or configured but not verified |
| ❌ | Unresolved |
| 💭 | Planned or considered, not implemented |
| ❓ | Detail not recorded yet; needs checking on the server |

## Security note

Secrets (VPN keys, passwords, API keys, auth secrets), the Tailscale tailnet name and public IP addresses are deliberately left out of this repository. LAN addresses and ZFS pool names are generic placeholders ([conventions](../README.md#conventions)).
