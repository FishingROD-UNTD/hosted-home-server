# Hardware

## Firewall / router

| Component | Detail | Status |
|---|---|---|
| Device | Topton fanless mini PC (sold as a "pfSense firewall soft router"), run with OPNsense | ✅ |
| CPU | Intel Celeron J6412 | ✅ |
| RAM | 8 GB | ✅ |
| Storage | 128 GB NVMe | ✅ |
| Ethernet | 4 ports, appearing in OPNsense as `igc0`… | ✅ |
| NIC chipset | Likely Intel i225-V / i226-V (the `igc` driver covers those). Not confirmed from the device | ❓ guess |
| Console | Serial COM port; HDMI + keyboard also usable for the local console menu | ✅ |
| Port → interface map | WAN = `igc0`. LAN port's `igcX` not recorded | ❓ |
| OPNsense version / filesystem | Not recorded | ❓ |

## Switch

| Item | Detail |
|---|---|
| Model | TP-Link TL-SG105E, 5 × gigabit, "Easy Smart" (web-managed, VLAN-capable) |
| Cost | ~$24 on sale |
| Config | Factory default / single VLAN 1 (❓ whether anything was changed) |

**Why this switch:** it was cheaper than both alternatives considered (unmanaged TL-SG105 ~$25, Omada DS105G ~$29) while adding 802.1Q VLANs, so segmentation can be added later without buying another switch.

## Wireless

| Item | Detail |
|---|---|
| Access point | TP-Link Omada EAP610 (AX1800, Wi-Fi 6, ceiling mount) |
| Power | TP-Link Omada 802.3af PoE injector |
| Management | Standalone vs. Omada Controller ❓ |

**Why an injector, not a PoE switch:** there is one PoE device. An injector powers it for far less than a PoE switch, and the TL-SG105E handles the switching. A PoE switch becomes worth it if more APs or cameras are added.

## ISP equipment

| Item | Detail |
|---|---|
| Connection | NBN, PPPoE authentication ✅ |
| Modem / NTD model | ❓ |
| NBN technology (FTTP/HFC/FTTN…) | ❓ |
| Bridge mode | ❓ (OPNsense does the PPPoE itself, so the modem is acting as a bridge/NTD in practice) |

The previous ISP router has been retired from the path.

## Other devices on the LAN

TrueNAS SCALE server (see [its hardware doc](../../truenas-scale/docs/hardware.md)), a wired Windows desktop, and wireless phones/laptops. Personal device hostnames are omitted.

## To fill in

- [ ] OPNsense version (`System → Firmware`)
- [ ] NIC chipset (`dmesg | grep igc` or `pciconf -lv` on the console)
- [ ] Which physical port is LAN, and what the other two are reserved for
- [ ] Modem/NTD model and NBN technology type
- [ ] ZFS or UFS install
