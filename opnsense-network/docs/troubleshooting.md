# Troubleshooting Case Studies

Real problems from building the network, written up as **problem → diagnosis → fix → lesson**. Where the root cause wasn't proven, the write-up says so.

| # | Case | Area | Outcome |
|---|---|---|---|
| 1 | [WAN gets no IPv4 address (PPPoE)](#1-wan-gets-no-ipv4-address-pppoe) | WAN | ✅ Fixed |
| 2 | [WAN interface deleted, comes back as OPT1](#2-wan-interface-deleted-comes-back-as-opt1) | Interfaces | ✅ Fixed |
| 3 | [Lost access to OPNsense / NAS after adding the switch](#3-lost-access-to-opnsense--nas-after-adding-the-switch) | LAN | ✅ Fixed |
| 4 | [Making DHCP reservations in Dnsmasq](#4-making-dhcp-reservations-in-dnsmasq) | DHCP | 🟡 Partly done |
| 5 | [Unrecognised device in DHCP leases](#5-unrecognised-device-in-dhcp-leases) | Security | ❌ Open |
| 6 | [Identifying infrastructure devices in the lease list](#6-identifying-infrastructure-devices-in-the-lease-list) | DHCP | ✅ |

---

## 1. WAN gets no IPv4 address (PPPoE)

**Problem:** After install, with the ISP router switched off and the modem cabled to the Topton, WAN had no IPv4 address. The WAN IPv4 type dropdown didn't seem to offer what was needed for the ISP's PPPoE login.

**Diagnosis:** The physical NIC (`igc0`) was being treated as the whole WAN. PPPoE is a *session* that runs over that NIC and produces its own logical interface; in current OPNsense this is created as a Point-to-Point device.

**Fix:**
1. `Interfaces → Point-to-Point → Devices → +`: type **PPPoE**, link interface **`igc0`**, ISP username/password.
2. `Interfaces → Assignments`: set WAN to the new **`pppoe0`** device.
3. `Interfaces → WAN`: IPv4 **PPPoE**, IPv6 **DHCPv6**. Apply.

**Result:** ✅ PPPoE authenticated; wired and wireless clients reached the internet.

**Lesson:** Distinguish the physical link from the logical WAN. Rules, gateway monitoring and NAT bind to `pppoe0`. (Also summarised in [TrueNAS case study 5](../../truenas-scale/docs/troubleshooting.md#5-opnsense-pppoe-wan-not-coming-up).) ❓ A MAC-address override was tried along the way; confirm it was removed.

## 2. WAN interface deleted, comes back as OPT1

**Problem:** While fixing case 1, the WAN assignment was deleted. Re-adding `igc0` in `Interfaces → Assignments` created **OPT1**, not WAN.

**Diagnosis:** OPNsense names newly added interfaces OPTn; WAN is a specific slot. Re-adding the physical NIC also wasn't the goal, since WAN should be `pppoe0`.

**Fix:** Created the PPPoE device on `igc0` (case 1) and chose `pppoe0` in the **WAN** row's dropdown, rather than adding a new interface. The stray OPT1 can be deleted.

**Lesson:** Edit the existing WAN row instead of adding interfaces. If the GUI becomes unreachable, the local console (monitor + keyboard, or the serial COM port) has *Assign interfaces* and *Set interface IP address* options to recover. Take a config backup before interface changes.

## 3. Lost access to OPNsense / NAS after adding the switch

**Problem:** After inserting the TL-SG105E between OPNsense and the LAN devices, the PC couldn't open the OPNsense GUI. Separately, a device's web UI (most likely the NAS) stopped answering at its old address.

**Checked:** correct LAN vs. WAN port on the Topton, switch uplink and cabling, whether clients got DHCP, whether switch VLANs needed changing, whether LAN needed reconfiguring.

**Root cause:** stale addresses. The addresses being typed in were from before the changes; the devices were reachable at their new addresses.

**Fix:** Used the current addresses. ✅ No switch or VLAN changes needed.

**Lesson:** When something "disappears" after a topology change, check its current address first (`Leases`, `ipconfig`, ARP table) before touching config. Stable infrastructure addresses (case 4) prevent this. The NAS has drifted before too ([TrueNAS §9](../../truenas-scale/docs/troubleshooting.md#9-smaller-fixes-and-explanations)). ❓ Which device was involved in the second incident wasn't noted.

## 4. Making DHCP reservations in Dnsmasq

**Problem:** Leases were visible, but there was no obvious "make static" button.

**Diagnosis:** In OPNsense's Dnsmasq, reservations are **Hosts** entries (name + IP + MAC), not a property of a lease.

**Fix:** `Services → Dnsmasq DNS & DHCP → Hosts`, add Host, IP addresses and Hardware addresses; leave other fields default. See [LAN, DHCP & DNS](lan-dhcp-dns.md#static-reservations-with-dnsmasq).

**Status:** 🟡 The NAS shows as a static lease. The AP and switch are still dynamic. ⚠️ The notes also say leases were "all dynamic", which contradicts the screenshot; confirm in the Hosts tab.

## 5. Unrecognised device in DHCP leases

**Problem:** The lease list included an Android phone (manufacturer model name as hostname) that nobody in the house recognised.

**Possible explanations:** a stale lease from an old device, a visitor, a device someone forgot about, or something actually connected now.

**Next steps (not done):**
1. `Diagnostics → ARP Table`: is the MAC currently present?
2. Compare against the EAP610's connected-client list.
3. If unknown and active: change the Wi-Fi password (WPA2/WPA3), then watch whether it returns.
4. Longer term: guest/IoT VLANs and a static-only or known-clients DHCP policy for the trusted LAN.

**Status:** ❌ Not identified. No evidence of unauthorised access either way.

**Lesson / why it's here:** routinely auditing leases is cheap and catches exactly this. Worth showing in a portfolio as security awareness, with the follow-up result once known.

## 6. Identifying infrastructure devices in the lease list

**Problem:** Needed to know which leases were the AP and the switch, to reserve them.

**Fix:** Both report recognisable DHCP hostnames (`EAP610-…` and `TL-SG105E`). Confirm MACs against the label on each device before creating host entries.

**Result:** ✅ Identified; MACs not recorded here by design.
