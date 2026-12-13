# VPN, Kill-Switch & Leak Protection

## How isolation works

1. qBittorrent is started with `--network container:gluetun`. It has **no network interface of its own**; it sees Gluetun's interfaces, routes and firewall.
2. Gluetun brings up WireGuard on `tun0` with allowed IPs `0.0.0.0/0` and `::/0`, so all IPv4 and IPv6 destinations route into the tunnel.
3. Gluetun's firewall (`Enabled: yes` in logs) only lets traffic leave through the tunnel, plus the VPN handshake itself. If the tunnel drops, traffic is blocked rather than falling back to the home WAN. ✅ by design
4. The healthcheck probes `cloudflare.com:443` and `github.com:443` through the tunnel and restarts the VPN if they fail. ✅
5. Inbound: the WebUI port is published on the host by Gluetun; the forwarded torrent port is allowed only on `tun0` (`setting allowed input port <forwarded-port> through interface tun0`). ✅

`FIREWALL_OUTBOUND_SUBNETS` is not set, so qBittorrent can't initiate connections to the LAN. LAN clients can still reach the WebUI through the published port. ✅ (intended)

## DNS

| Item | Value | Status |
|---|---|---|
| Resolver | Gluetun's built-in resolver on `:53` inside the namespace | ✅ |
| Upstream | DNS-over-TLS to Cloudflare, through the tunnel | ✅ (`ready and using DNS server with dot upstream resolvers`) |
| Filtering | Malicious domains blocked; ads not blocked | ✅ |
| IPv6 in DNS settings | No | ✅ noted |

The earlier draft flagged a conflict between DoT and plain `8.8.8.8` / `8.8.4.4` servers. The new WireGuard env file contains only the DoT settings, so that conflict appears gone. ❓ Confirm with `docker inspect gluetun` that no `DNS_ADDRESS`-style override is left over.

## Port forwarding

ProtonVPN gives a P2P server a public port via NAT-PMP. Gluetun requests it, opens it on `tun0`, and writes it to `/tmp/gluetun/forwarded_port`. ✅

The port **can change** when the tunnel reconnects. qBittorrent has to listen on exactly that port, and nothing currently keeps the two in sync. 🟡

💭 **Planned fix:** Gluetun can run a command whenever a port is forwarded (`VPN_PORT_FORWARDING_UP_COMMAND`). The [Gluetun wiki](https://github.com/qdm12/gluetun-wiki/blob/main/setup/advanced/vpn-port-forwarding.md) gives a qBittorrent example that calls the WebUI API to set the listening port, bind to the VPN interface, and turn off UPnP and random ports. It's included, commented out, in the [compose example](../examples/docker-compose.yml) with the port changed to 8090. It needs qBittorrent's "Bypass authentication for clients on localhost" on, which should be checked against the Tailscale/WebUI access design before enabling.

## Verification done

| Test | Command | Result |
|---|---|---|
| Tunnel up | `docker logs gluetun` | ✅ `WireGuard setup is complete`, exit in Australia |
| Client egress IPv4 | `docker exec qbittorrent curl -4 -s https://ipinfo.io/ip` | ✅ Same VPN exit IP as Gluetun's log, different from home IP |
| Gluetun egress | `docker exec gluetun curl …` | n/a: `curl` isn't in the Gluetun image (not a VPN fault) |
| Forwarded port | `docker exec gluetun cat /tmp/gluetun/forwarded_port` | ✅ Port allocated |

## Not yet tested

| Test | Why it matters | Status |
|---|---|---|
| DNS leak test from qBittorrent | Confirms lookups don't go to the ISP resolver | ❌ |
| IPv6 egress / leak | IPv6 was selected in Proton's generator, but actual IPv6 exit isn't verified | ❌ |
| Torrent IP leak (e.g. an IP-check magnet) | Confirms the IP peers see, not just HTTP egress | ❌ |
| Kill-switch drill (stop the tunnel, confirm no egress) | Proves the fail-closed behaviour rather than assuming it | 💭 |
| Incoming connectivity / not "firewalled" | Proves port forwarding works end to end | ❌ |

WebRTC leak tests apply to browsers, not to a headless torrent client, so they are out of scope here.

Suggested checks (from the TrueNAS shell):

```bash
# IPv6: should print a VPN IPv6 address or fail; must never print the home IPv6
sudo docker exec qbittorrent curl -6 -s --max-time 10 https://ipinfo.io/ip

# Gluetun has busybox wget even though it lacks curl  (❓ assumed, untested here)
sudo docker exec gluetun wget -qO- https://ipinfo.io/ip
```
