# Hardware

## TrueNAS server

| Component | Detail | Status |
|---|---|---|
| CPU | AMD Ryzen 5 2600 (6C/12T, no integrated graphics) | ✅ |
| Motherboard | ASUS B450M-A | ✅ |
| RAM | ~24 GB (23.4 GB usable) | ✅ |
| GPU | None installed. An RX 570 was considered for Jellyfin transcoding | 💭 |
| Boot device | Not recorded | ❓ |
| Data drives | 2 × 8 TB (mirror), 1 × 4 TB (single disk) | ✅ (models ❓) |
| HBA / extra controllers | None known; drives assumed on onboard SATA | ❓ |
| NIC | Onboard; model/speed not recorded | ❓ |

> **Design note:** the Ryzen 2600 has no iGPU, so Jellyfin transcoding is CPU-only. That's fine for direct-play clients but is the main reason a discrete GPU was considered.

## Network hardware

| Device | Role | Detail |
|---|---|---|
| Topton J6412 mini PC | OPNsense firewall/router | 8 GB RAM, 128 GB NVMe, 4 × Intel Ethernet (`igc0`–`igc3`). Chipset ❓ unconfirmed: the `igc` driver suggests i225-V/i226-V (2.5 GbE), not checked on the device |
| TP-Link TL-SG105E | 5-port managed-lite ("Easy Smart") gigabit switch | |
| TP-Link Omada AX1800 | Wi-Fi 6 ceiling access point | ~10 m Ethernet run, powered by a PoE injector |

## To fill in

- [ ] Drive models (`lsblk -o NAME,MODEL,SIZE,SERIAL` — drop serials before publishing)
- [ ] Boot device type and size
- [ ] Onboard NIC model and link speed
- [ ] Power supply, case, approximate idle power draw (nice-to-have for a portfolio)
