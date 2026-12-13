# Roadmap & Open Issues

Ordered roughly as the notes suggest: get the basics stable and documented, then security, then segmentation.

## P1: Stable basics

- [ ] Confirm the actual Dnsmasq DHCP range; shrink it to a client pool clear of the infrastructure block
- [ ] Give TrueNAS a DHCP reservation and update Tailscale Serve / bookmarks (shared with the [TrueNAS roadmap](../../truenas-scale/docs/roadmap.md))
- [ ] Host entries for the EAP610 and TL-SG105E
- [ ] **Back up the OPNsense config** (and after every big change)

## P2: Security and hygiene

- [ ] Identify the unknown Android lease ([case 5](troubleshooting.md#5-unrecognised-device-in-dhcp-leases))
- [ ] Change OPNsense admin password; consider TOTP; restrict GUI to LAN/HTTPS
- [ ] Change switch and AP admin passwords from defaults
- [ ] Confirm SSID and Wi-Fi security (WPA2/WPA3)
- [ ] Check for and apply OPNsense firmware updates
- [ ] Remove any leftover WAN MAC override
- [ ] Verify IPv6 works, or disable it cleanly
- [ ] Confirm PPPoE MTU 1492 / MSS clamping

## P3: Improvements

- [ ] Pick a local DNS design (Dnsmasq-only vs. Unbound + Dnsmasq) and `home.arpa`; test `truenas.home.arpa`
- [ ] DNS filtering (Unbound blocklists or AdGuard Home)
- [ ] NordVPN OpenVPN client with policy routing and kill-switch
- [ ] VLANs: IoT, guest, lab, with matching SSIDs on the EAP610
- [ ] IDS/IPS (Suricata) or CrowdSec
- [ ] Decide standalone vs. Omada Controller for the AP

## Documentation gaps to fill from the devices

- [ ] OPNsense version, filesystem, NIC chipset (❓ i225-V unconfirmed), LAN port name
- [ ] ISP modem/NTD model, NBN type
- [ ] Switch port map
- [ ] Dates for the case studies
- [ ] Screenshots (redact MACs, public IP, hostnames): Interfaces overview, Point-to-Point device, Dnsmasq hosts, firewall rules, dashboard
