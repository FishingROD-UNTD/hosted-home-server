# Firewall, Services & Access

## Firewall and NAT

| Item | Status | Note |
|---|---|---|
| LAN → WAN | ✅ | Default "allow LAN to any" rule; internet works |
| WAN inbound | ✅ default deny | No custom WAN rules |
| Outbound NAT | ❓ | Presumably Automatic (default) |
| Port forwards | ✅ none | Remote access to the NAS uses Tailscale on the NAS instead (see [TrueNAS networking](../../truenas-scale/docs/networking.md#remote-access-tailscale)) |
| UPnP | ❓ | Not recorded whether the plugin is installed/enabled |
| Aliases / custom rules | 💭 | None yet |

The default rule set hasn't been reviewed screen by screen. 🟡 A screenshot of `Firewall → Rules → LAN` and `WAN` (redacted) would make a good portfolio exhibit.

## Services

| Service | Role | Status |
|---|---|---|
| Dnsmasq DNS & DHCP | DHCP leases, static host entries, possibly local DNS | ✅ DHCP / 🟡 DNS |
| Unbound DNS | Possible main resolver forwarding the local domain to Dnsmasq | 💭 ([design options](lan-dhcp-dns.md#local-dns-two-designs-considered-)) |
| OpenVPN client (NordVPN) | Policy-route selected LAN devices out via VPN | 💭 |
| WireGuard / Tailscale on OPNsense | | none |
| IDS/IPS (Suricata), CrowdSec, Zenarmor | | none |
| AdGuard Home / DNS blocklists | | 💭 (also on [TrueNAS ideas list](../../truenas-scale/docs/networking.md#ideas-explored-not-implemented)) |
| Monitoring | | none |

## Planned: NordVPN on the router 💭

Goal: send *selected* devices through an existing NordVPN subscription at the router, instead of per-device apps.

Planned steps (none done yet):
1. Get NordVPN *service* credentials (separate from the account login) and an OpenVPN server config.
2. Import the CA under `System → Trust → Authorities`.
3. Create an OpenVPN client instance (`VPN → OpenVPN → Instances`).
4. Assign the tunnel interface and enable it; this creates a gateway.
5. Add Hybrid outbound NAT for the VPN interface.
6. Create an alias of devices to route, and a LAN rule with those as source and the VPN gateway set.
7. Kill-switch: block those devices from using the normal WAN gateway if the tunnel is down.

> Contrast with the NAS: the download stack there already uses ProtonVPN through a Gluetun container with its own kill-switch ([TrueNAS applications](../../truenas-scale/docs/applications.md#gluetun--qbittorrent-vpn-routed-downloads)). Router-level VPN would cover devices that can't run a VPN client. If both are used, the NAS's traffic should *not* also be policy-routed into NordVPN (double tunnelling).

## Management access

| Item | Status |
|---|---|
| Web GUI from LAN | ✅ (on the LAN IP) |
| Web GUI from WAN | ✅ not exposed |
| Remote access to OPNsense | none (no VPN into the router) |
| Admin password changed from install default | ❓ recommended, not confirmed |
| HTTPS-only GUI, restricted listen interface | ❓ |
| SSH | ❓ |
| 2FA (TOTP) for admin | 💭 |
| Config backup (`System → Configuration → Backups`) | ❌ not done |
| Firmware updates | ❓ |
