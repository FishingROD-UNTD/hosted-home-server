# Roadmap & Open Issues

## Finish the rebuild

- [ ] Set qBittorrent's listening port to the forwarded port; turn off UPnP/NAT-PMP and random port
- [ ] Bind qBittorrent to `tun0` (Options → Advanced → Network interface)
- [ ] Download a real torrent and check the status is not "firewalled"
- [ ] Automate port sync with `VPN_PORT_FORWARDING_UP_COMMAND` (see [compose example](../examples/docker-compose.yml))
- [ ] Recheck Jellyfin sees newly downloaded files

## Prove the security claims

- [ ] DNS-leak test from qBittorrent
- [ ] IPv6 egress test (VPN IPv6 or no IPv6, never the home address)
- [ ] Torrent IP-check (the IP that peers see)
- [ ] Kill-switch drill: stop the tunnel, confirm qBittorrent has no egress

## Access

- [ ] Fix WebUI through Tailscale Serve ([case 6](troubleshooting.md#6-webui-unauthorized-through-tailscale-serve))
- [ ] Review WebUI security settings (host-header validation, CSRF, localhost/subnet auth bypass)

## Clean-up and hardening

- [ ] Stop publishing 8388/8888 if the proxies are off
- [ ] Pin image versions instead of `:latest`
- [ ] Move to the compose file on the server, secrets in a `.env` that isn't committed
- [ ] Separate incomplete-downloads location, if wanted
- [ ] Review connection/speed limits, categories, default save path
- [ ] After all of the above: remove `gluetun-old`, `qbittorrent-old` and the backup files

## Documentation gaps

- [ ] TrueNAS SCALE version and how Docker is provided on it
- [ ] Gluetun image version/digest
- [ ] Date and details of the earlier NordVPN → ProtonVPN move
- [ ] Screenshots: Gluetun healthy log (IPs redacted), qBittorrent connection settings, non-firewalled status
