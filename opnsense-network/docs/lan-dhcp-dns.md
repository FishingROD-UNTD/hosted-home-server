# LAN, DHCP & DNS

## Current state

| Item | Value | Status |
|---|---|---|
| LAN subnet / gateway | `<lan-subnet>` (a private /24), OPNsense at `<router-ip>` | ✅ |
| DHCP server | Dnsmasq DNS & DHCP (`Services → Dnsmasq DNS & DHCP`) | ✅ |
| DHCP pool | Covers most of the subnet today; exact range not verified | 🟡 |
| Static reservations | `truenas` shows as a static lease; AP and switch dynamic | 🟡 |
| Local DNS (`http://truenas`) | Discussed | ❓ not tested |
| Upstream DNS / DoT | Not configured beyond defaults | ❓ |
| NTP | Not looked at | ❓ |

> **About addresses in this repo:** real LAN addresses are replaced with role-based placeholders (`<lan-subnet>`, `<router-ip>`, `<switch-ip>`, `<ap-ip>`, `<nas-ip>`, `<dhcp-pool>`), used the same way in every project. See the [repo README](../../README.md#conventions).

## Proposed addressing plan 💭

Infrastructure gets fixed low addresses; clients get a pool in the middle, leaving room above for future static use. This keeps infrastructure out of the dynamic pool so addresses never collide or drift.

| Host | Address | Range | How |
|---|---|---|---|
| OPNsense | `<router-ip>` | Infrastructure (low static block) | Interface static |
| TL-SG105E switch | `<switch-ip>` | Infrastructure | Dnsmasq host entry |
| Omada EAP610 | `<ap-ip>` | Infrastructure | Dnsmasq host entry |
| TrueNAS | `<nas-ip>` | Infrastructure | Dnsmasq host entry |
| Clients | `<dhcp-pool>` | Middle of the subnet, clear of the static block | Dnsmasq DHCP range |

The NAS's address has changed via DHCP before ([TrueNAS troubleshooting §9](../../truenas-scale/docs/troubleshooting.md#9-smaller-fixes-and-explanations)); a reservation is planned so that stops happening.

## Static reservations with Dnsmasq

OPNsense's Dnsmasq doesn't turn an existing lease into a reservation from the lease list. Reservations are **host entries**: `Services → Dnsmasq DNS & DHCP → Hosts → +`.

| Field | Value |
|---|---|
| Host | short name, e.g. `truenas` |
| IP addresses | reserved address (outside the dynamic pool) |
| Hardware addresses | the device's MAC (from `Leases` or `Diagnostics → ARP Table`) |
| Everything else | blank/default |

The same entry also gives the device a DNS name, which is the main reason to prefer Dnsmasq here.

| Planned entry | Address | Status |
|---|---|---|
| `truenas` | `<nas-ip>` | 🟡 a static lease may exist; confirm in the Hosts tab |
| `switch` | `<switch-ip>` | 💭 |
| `omada-ap` | `<ap-ip>` | 💭 |

## Local DNS: two designs considered 💭

| Option | How | Trade-off |
|---|---|---|
| A. Dnsmasq only | Dnsmasq answers DHCP *and* DNS; hosts register automatically | Simplest; fewer features (no DoT, fewer blocklist options) |
| B. Unbound + Dnsmasq | Unbound is the resolver on :53; queries for the local domain are forwarded to Dnsmasq (on another port) | More moving parts, but Unbound gives DNS-over-TLS upstream and blocklists |

Local domain suggested: **`home.arpa`** (RFC 8375, reserved for home networks), giving names like `truenas.home.arpa`. No option chosen yet. Option B fits the DNS filtering idea on the roadmap.

## Lease audit

The lease list showed: the NAS (static), the AP, the switch, a Windows desktop, a personal device, one entry with no hostname, and **an unrecognised Android phone**. That last one is written up in [case study 5](troubleshooting.md#5-unrecognised-device-in-dhcp-leases). (Hostnames of personal devices omitted.)
