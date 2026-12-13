# OPNsense Home Network

A home network rebuilt around a dedicated OPNsense firewall: a 4-port Intel mini PC replaces the ISP router, terminates the PPPoE WAN itself, and serves DHCP/DNS to a small LAN with a managed-lite switch, a PoE-powered Wi-Fi 6 access point and a [TrueNAS SCALE server](../truenas-scale/README.md).

> **Status: living document.** Rebuilt from working notes taken during setup and troubleshooting. Each fact carries a status marker so it is clear what is verified and what still needs checking (see the legend below). Several items are recorded as *proposed* designs; they are labelled that way and not presented as running config.

## At a glance

| Area | What's in place | Status |
|---|---|---|
| Firewall / router | OPNsense on a Topton J6412 mini PC (4 × Ethernet, 8 GB RAM, 128 GB NVMe) | ✅ |
| WAN | PPPoE configured on OPNsense directly (physical `igc0`, logical `pppoe0`), IPv4 PPPoE + DHCPv6 | ✅ IPv4 / 🟡 IPv6 |
| Switching | TP-Link TL-SG105E 5-port gigabit "Easy Smart" switch, VLAN-capable | ✅ (flat LAN) |
| Wi-Fi | TP-Link Omada EAP610 (AX1800, Wi-Fi 6) ceiling AP, powered by an 802.3af PoE injector | ✅ |
| DHCP / DNS | Dnsmasq DNS & DHCP on OPNsense | ✅ DHCP / 🟡 local DNS |
| Addressing plan | Infrastructure on low static addresses, clients in a separate dynamic pool | 💭 designed |
| Segmentation | VLANs for IoT / guest / lab | 💭 planned |
| Router-level VPN | NordVPN via OpenVPN client for selected devices | 💭 planned |

## Architecture

```mermaid
flowchart TB
    ISP((ISP modem<br/>NBN)) -->|Ethernet| WAN
    subgraph OPN[OPNsense - Topton J6412]
        WAN[igc0 physical] --> PPP[pppoe0 = WAN<br/>PPPoE IPv4 + DHCPv6]
        PPP --- FW[Firewall / NAT]
        FW --- LAN[LAN port<br/>Dnsmasq DHCP + DNS]
    end
    LAN -->|Ethernet| SW[TP-Link TL-SG105E<br/>5-port, VLAN 1 only]
    SW --> PC[Desktop PC]
    SW --> NAS[TrueNAS SCALE]
    SW --> INJ[PoE injector<br/>802.3af]
    INJ -->|PoE + data| AP[Omada EAP610<br/>Wi-Fi 6 AP]
    AP -.->|Wi-Fi| WL[Wireless clients]
```

## Documentation

| Doc | Contents |
|---|---|
| [Hardware](docs/hardware.md) | Firewall, switch, AP, PoE and why each was chosen |
| [WAN & PPPoE](docs/wan.md) | ISP connection, PPPoE on OPNsense, IPv6, MTU |
| [LAN, DHCP & DNS](docs/lan-dhcp-dns.md) | Addressing plan, Dnsmasq, static reservations, local DNS |
| [Switching & Wi-Fi](docs/switching-wifi.md) | Physical layout, switch config, Omada AP |
| [Firewall, services & access](docs/firewall-services.md) | Rules, NAT, plugins, VPN plans, admin hardening |
| [Troubleshooting case studies](docs/troubleshooting.md) | Problems hit, how they were diagnosed, what fixed them |
| [Roadmap & open issues](docs/roadmap.md) | Known gaps and planned improvements |

## Related projects

Part of the [home lab](../README.md) repository.

| Project | What it covers |
|---|---|
| [TrueNAS SCALE server](../truenas-scale/README.md) | ZFS storage, apps, Tailscale remote access |
| [VPN-isolated download stack](../qbittorrent-vpn/README.md) | qBittorrent inside Gluetun's network namespace, WireGuard kill-switch |

Remote access is handled by Tailscale on the NAS, not on the firewall: see TrueNAS [networking & remote access](../truenas-scale/docs/networking.md).

## Skills demonstrated

- **Firewall deployment:** replacing a consumer ISP router with OPNsense on dedicated hardware
- **WAN protocols:** PPPoE termination on the firewall, physical vs. logical interfaces, IPv4/IPv6 WAN config
- **Network design:** separating routing, switching and wireless roles; IP addressing plan with reserved infrastructure ranges
- **DHCP & DNS:** Dnsmasq leases and static host mappings, Dnsmasq vs. Unbound trade-offs, `home.arpa` local domain
- **Hardware selection on a budget:** managed-lite switch for a VLAN upgrade path; PoE injector vs. PoE switch
- **Security hygiene:** auditing DHCP leases for unknown devices, planning segmentation and admin hardening
- **Troubleshooting:** interface-assignment recovery, management-access loss after topology changes, documented as case studies

## Status legend

| Marker | Meaning |
|---|---|
| ✅ | Working, reported as working after the change |
| 🟡 | Partially done, or configured but not verified |
| ❌ | Unresolved |
| 💭 | Planned or considered, not implemented |
| ❓ | Detail not recorded yet; needs checking on the device |

## Security note

LAN addresses are role-based placeholders (`<lan-subnet>`, `<router-ip>`, `<nas-ip>`; see [conventions](../README.md#conventions)). ISP PPPoE credentials, MAC addresses, public IP addresses, Wi-Fi SSID/password and the hostnames of personal devices are deliberately left out of this repository.
