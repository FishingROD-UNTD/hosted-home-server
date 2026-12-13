# Switching & Wi-Fi

## Physical layout ✅

```mermaid
flowchart LR
    M[ISP modem] --> W[igc0 WAN]
    subgraph OPN[OPNsense]
      W
      L[LAN port ❓igcX]
    end
    L --> SW[TL-SG105E]
    SW -->|port ❓| PC[Desktop PC]
    SW -->|port ❓| NAS[TrueNAS]
    SW -->|port ❓| INJ[PoE injector<br/>LAN / Data In]
    INJ -->|PoE / Data Out| AP[EAP610]
```

One router port feeds one switch, rather than using the spare router ports as extra LAN ports. That keeps a single broadcast domain, leaves routing to OPNsense and switching to the switch, and keeps the spare `igc` ports free for future VLAN trunks or a DMZ.

## TL-SG105E switch

| Setting | Value | Status |
|---|---|---|
| VLAN mode | Default VLAN 1 on all ports, untagged | 🟡 assumed factory default |
| Port assignments | Not recorded | ❓ |
| Management IP | Gets a DHCP lease (`TL-SG105E`); reservation planned at `<switch-ip>` | 🟡 |
| Admin password changed | Not recorded | ❓ |

**PoE vs. managed, the distinction behind the purchase:** *PoE* is about delivering power over the cable; *managed* is about configuring the network (VLANs, QoS, port mirroring). They're independent. This build needs management (for later VLANs) but only one PoE port, so a managed-lite switch plus an injector was the cheapest fit.

## Omada EAP610 access point

| Setting | Value | Status |
|---|---|---|
| Uplink | Switch → injector → AP | ✅ |
| Wireless clients | Phone tested with working internet | ✅ |
| Management | Standalone web UI vs. Omada Controller | ❓ |
| SSID / security | Changing name and password discussed | ❓ not confirmed |
| Guest / IoT SSIDs | Would map to VLANs | 💭 |

To change Wi-Fi settings in standalone mode: find the AP's address in `Services → Dnsmasq DNS & DHCP → Leases`, open its web UI, then `Wireless → WLAN`. If an Omada Controller is ever adopted, settings move to the controller and the AP's local UI is locked.

## Future VLAN design 💭

Not designed in detail; outline only:

| VLAN | Purpose | Isolation idea |
|---|---|---|
| 1 / LAN | Trusted PCs, NAS | Full access |
| IoT | Smart devices | Internet only, no access to LAN |
| Guest | Visitors' Wi-Fi | Internet only |
| Lab | Test VMs / services | Selected access |

Needs: VLAN interfaces on OPNsense (on the LAN parent or a spare `igc` port), 802.1Q tagging on the switch uplink and AP port, matching SSIDs on the EAP610, and firewall rules per interface.
