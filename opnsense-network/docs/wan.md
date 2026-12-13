# WAN & PPPoE

## Final configuration ✅

| Setting | Value |
|---|---|
| Physical WAN port | `igc0` (cable straight from the ISP modem/NTD) |
| Point-to-point device | `Interfaces → Point-to-Point → Devices`: type PPPoE, link interface `igc0` |
| Assigned WAN | `pppoe0` (`Interfaces → Assignments`) |
| IPv4 | PPPoE (ISP-issued username/password; not in this repo) |
| IPv6 | DHCPv6 |

```mermaid
flowchart LR
    M[ISP modem] -->|Ethernet| I[igc0<br/>physical NIC]
    I -->|PPPoE session| P[pppoe0<br/>assigned as WAN]
    P --> R[Gateway, NAT, WAN rules]
```

**Key idea:** with PPPoE, WAN is the *logical* PPP interface, not the physical NIC. The NIC only carries the PPPoE session; the IP address, default gateway, NAT and firewall rules all attach to `pppoe0`. See [case study 1](troubleshooting.md#1-wan-gets-no-ipv4-address-pppoe).

## Verification

Working end to end: the wired desktop and a phone on Wi-Fi both reached the internet through OPNsense after the change. ✅

## Open items

| Item | Status | Note |
|---|---|---|
| IPv6 | 🟡 | DHCPv6 selected; whether the ISP actually delegates a usable address/prefix wasn't checked. Many NBN ISPs need *prefix delegation size* (often /56) and "request prefix only" set |
| MTU / MSS | ❓ | PPPoE adds 8 bytes of overhead, so MTU 1492 is the usual value. Not confirmed what is set; MSS clamping not checked |
| ISP VLAN tag | ❓ | Some NBN ISPs require VLAN 2 on the WAN; this one works untagged, so probably not needed |
| MAC address override | ❓ | Tried during troubleshooting; unknown if it was removed |
| ISP plan / speeds | ❓ | The [TrueNAS notes](../../truenas-scale/docs/networking.md) record 220/21 Mbps (measured ~250/15). Not mentioned in the OPNsense notes |

Quick checks to fill these in: `Interfaces → Overview` (pppoe0 IPv4/IPv6 and MTU), and from a LAN client `ping -f -l 1464 1.1.1.1` (Windows) to test that 1492-byte packets pass.
