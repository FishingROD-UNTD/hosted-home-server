# VPN-Isolated Download Stack (qBittorrent + Gluetun)

A torrent client that physically cannot reach the internet except through a VPN. qBittorrent runs inside the network namespace of a [Gluetun](https://github.com/qdm12/gluetun) container, which holds the ProtonVPN WireGuard tunnel, the firewall kill-switch, encrypted DNS and VPN port forwarding. It runs as hand-built Docker containers on the [TrueNAS SCALE server](../truenas-scale/README.md), behind the [OPNsense firewall](../opnsense-network/README.md).

> **Status: living document.** Rebuilt from working notes after a November 2026 rebuild that moved the stack back to WireGuard and turned on port forwarding ([history](#protocol-history)). Every fact carries a status marker (legend below). Last confirmed configuration: 2026-11-18.

## At a glance

| Area | What's in place | Status |
|---|---|---|
| Host | TrueNAS SCALE, containers run from the shell with the Docker CLI | ✅ |
| VPN gateway | Gluetun, ProtonVPN over **WireGuard**, built-in healthcheck with auto-restart | ✅ |
| Download client | qBittorrent (LinuxServer image), non-root UID/GID 568, shares Gluetun's network | ✅ |
| Kill-switch | Gluetun firewall; qBittorrent has no network interface of its own | ✅ by design, 🟡 leak tests partial |
| DNS | DNS-over-TLS (Cloudflare) inside the tunnel, malicious-domain blocking on | ✅ |
| Port forwarding | ProtonVPN NAT-PMP, port allocated by Gluetun | ✅ allocated, 🟡 not yet applied in qBittorrent |
| Storage | Config on the mirror pool, downloads on the backup pool (shared with Jellyfin) | ✅ |
| Remote access | Local WebUI works; Tailscale Serve returns "Unauthorized" | ✅ / ❌ |
| Reproducibility | Docker CLI commands today; [compose example](examples/docker-compose.yml) drafted | 🟡 |

## Architecture

```mermaid
flowchart LR
    LAN[LAN browser] -->|:8090| PUB
    TS[Tailscale Serve] -.->|❌ Unauthorized| PUB

    subgraph HOST[TrueNAS SCALE host]
        PUB[Ports published<br/>by Gluetun]
        subgraph NS[Gluetun network namespace]
            G[Gluetun<br/>WireGuard client<br/>firewall + DoT DNS]
            Q[qBittorrent<br/>WebUI :8090]
        end
        CFG[(qbittorrent-config<br/>mirror pool)]
        DL[(tank-backup/downloads<br/>backup pool)]
    end

    PUB --> Q
    Q --- CFG
    Q --- DL
    G ==>|WireGuard tun0| P((ProtonVPN<br/>AU P2P server))
    P -.->|forwarded port<br/>NAT-PMP| G
    DL --> JF[Jellyfin library]
```

## Protocol history

Dates are approximate; only the most recent rebuild was dated in the notes.

| When | Protocol | Why it changed |
|---|---|---|
| Original setup | WireGuard | |
| Before November 2026 (exact date unknown) | OpenVPN | Moved away from WireGuard; reason not recorded ❓ |
| November 2026 (notes dated 2026-11-18) | **WireGuard** (current) | OpenVPN kept resetting with no clear cause ([case study 1](docs/troubleshooting.md#1-openvpn-connection-keeps-resetting)) |

## Documentation

| Doc | Contents |
|---|---|
| [Configuration](docs/configuration.md) | Both containers: images, environment, ports, volumes, run commands |
| [VPN, kill-switch & leak protection](docs/vpn-security.md) | How isolation works, DNS, port forwarding, what has and hasn't been leak-tested |
| [Troubleshooting case studies](docs/troubleshooting.md) | The move back from OpenVPN to WireGuard and other problems, as problem / diagnosis / fix / lesson |
| [Roadmap & open issues](docs/roadmap.md) | What's unfinished and what's next |
| [Compose example](examples/docker-compose.yml) + [env template](examples/gluetun.env.example) | Sanitized, reproducible version of the CLI setup |

## Design decisions

- **Shared network namespace, not a shared bridge network.** `--network container:gluetun` gives qBittorrent no route except Gluetun's tunnel. An earlier bridge-network setup leaked the home IP ([TrueNAS case study 2](../truenas-scale/docs/troubleshooting.md#2-download-traffic-leaking-outside-the-vpn)).
- **Back to WireGuard from OpenVPN.** OpenVPN kept resetting with no clear cause; WireGuard connected first time and is simpler to configure (one private key).
- **A P2P server with port forwarding.** Without an inbound port, the client can only make outbound connections, which limits peers. `PORT_FORWARD_ONLY=on` restricts server choice to ProtonVPN's P2P servers.
- **Server chosen by load.** The city was picked because ProtonVPN's generator showed it with the lowest load among the options considered.
- **Rebuild without destroying anything.** Old containers were renamed, not deleted, and config was backed up before changes ([case study 3](docs/troubleshooting.md#3-rebuilding-without-losing-data)).
- **Hand-run Docker instead of a TrueNAS catalog app**, for control over the shared namespace and published ports.

## Related projects

Part of the [home lab](../README.md) repository.

| Project | What it covers |
|---|---|
| [TrueNAS SCALE server](../truenas-scale/README.md) | ZFS storage, apps, Tailscale remote access |
| [OPNsense home network](../opnsense-network/README.md) | Firewall, PPPoE WAN, DHCP/DNS, switching and Wi-Fi |

## Skills demonstrated

- **Container networking:** network namespace sharing, published-port ownership, healthchecks
- **VPN engineering:** WireGuard, provider port forwarding (NAT-PMP), firewall kill-switch, encrypted DNS
- **Verification mindset:** proving egress IP from inside the client container, separating "tool missing" from "VPN broken"
- **Safe change management:** backups and rollback containers before a rebuild, secrets never printed to the terminal
- **Linux permissions:** non-root PUID/PGID mapped to the TrueNAS `apps` user

## Status legend

| Marker | Meaning |
|---|---|
| ✅ | Working, reported as working after the change |
| 🟡 | Partially done, or configured but not verified |
| ❌ | Unresolved |
| 💭 | Planned or considered, not implemented |
| ❓ | Detail not recorded yet; needs checking on the server |

## Security note

Left out on purpose: the WireGuard private key, WebUI credentials, public IP addresses (home and VPN exit), the VPN server city and endpoint, and the forwarded port number. Placeholders look like `<forwarded-port>`. ZFS pool names (`tank-mirror`, `tank-backup`) are generic stand-ins ([conventions](../README.md#conventions)).
