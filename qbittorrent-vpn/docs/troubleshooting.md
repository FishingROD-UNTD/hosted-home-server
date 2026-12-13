# Troubleshooting Case Studies

Each case is written as **problem → diagnosis → fix → lesson**. Earlier history of this stack (WebUI unreachable behind Gluetun, traffic leaking on a bridge network) is in the [TrueNAS case studies](../../truenas-scale/docs/troubleshooting.md) 1 and 2.

| # | Case | Date | Outcome |
|---|---|---|---|
| 1 | [OpenVPN connection keeps resetting](#1-openvpn-connection-keeps-resetting) | 2026-11-18 | ✅ Fixed by moving to WireGuard (root cause unknown) |
| 2 | [Stale secret-file references in the old container](#2-stale-secret-file-references-in-the-old-container) | 2026-11-18 | ✅ Made irrelevant |
| 3 | [Rebuilding without losing data](#3-rebuilding-without-losing-data) | 2026-11-18 | ✅ |
| 4 | [Proving the client really uses the VPN](#4-proving-the-client-really-uses-the-vpn) | 2026-11-18 | ✅ IPv4 / 🟡 IPv6, DNS |
| 5 | [Forwarded port allocated but not used by qBittorrent](#5-forwarded-port-allocated-but-not-used-by-qbittorrent) | 2026-11-18 | 🟡 In progress |
| 6 | [WebUI "Unauthorized" through Tailscale Serve](#6-webui-unauthorized-through-tailscale-serve) | ❓ | ❌ Open |
| 7 | [Smaller fixes](#7-smaller-fixes) | 2026-11-18 | ✅ |

---

## 1. OpenVPN connection keeps resetting

**Problem:** Gluetun couldn't hold a ProtonVPN OpenVPN connection. Several endpoints failed with `Host is unreachable`. One Australian endpoint resolved and completed a TCP connection on 443, then logged `Connection reset, restarting`. DNS healthcheck errors followed, because DNS goes through the tunnel and the tunnel was down.

**Diagnosis:**
- No `AUTH_FAILED` and no TLS error in the logs, so it didn't look like bad credentials or certificates.
- Compared the OpenVPN credentials between the old and new containers **by SHA-256 hash**, so the secrets were never printed. Hashes matched.
- Tried several endpoints and both UDP and TCP/443. None gave a stable connection.
- A definitive root cause was not found. ❓ Possibilities include server-side changes at the provider or the stale secret-file settings in case 2.

**Fix:** Switched back to WireGuard instead of continuing to debug OpenVPN:
1. Generated a WireGuard config in ProtonVPN's dashboard with **NAT-PMP (port forwarding)** enabled, choosing the least-loaded Australian server.
2. Wrote a new root-only env file (`chmod 600`) with only the private key and Gluetun settings.
3. Started a new Gluetun container from it. WireGuard connected first time; the container reported healthy.

**Lesson:** Time-box debugging of a flaky component when a supported, simpler alternative exists. WireGuard has fewer moving parts (one key, no username/password, no TLS negotiation) and Gluetun supports it natively for ProtonVPN. Write down that the root cause is unknown instead of inventing one.

> **Context:** the stack originally ran WireGuard and moved to OpenVPN at some point before November 2026 (exact date not recorded), so this fix was a move *back* to WireGuard. See the [protocol history](../README.md#protocol-history).

## 2. Stale secret-file references in the old container

**Problem:** `docker inspect` on the old Gluetun showed `OPENVPN_USER_SECRETFILE=/run/secrets/openvpn_user` and `OPENVPN_PASSWORD_SECRETFILE=/run/secrets/openvpn_password`, but those files didn't exist in the recreated container.

**Diagnosis:** Leftovers from an older configuration. Because the credentials were also set as plain environment variables, the missing files didn't prove the credentials were invalid, and whether they caused case 1 wasn't established.

**Fix:** The WireGuard setup uses only `WIREGUARD_PRIVATE_KEY`, so the OpenVPN settings no longer apply.

**Lesson:** When recreating a container from `docker inspect`, review every inherited env var. Old settings silently travel with "copy the config" rebuilds.

## 3. Rebuilding without losing data

**Problem:** Both containers had to be recreated (Gluetun for the new protocol, qBittorrent so it re-attaches to the new Gluetun namespace) without losing qBittorrent's settings, torrent state or downloads.

**Fix:** A rollback-first procedure:

```bash
# 1. Save everything needed to recreate or roll back
mkdir -p /root/<backup-dir> && chmod 700 /root/<backup-dir>
docker inspect gluetun     > /root/<backup-dir>/gluetun.inspect.json
docker inspect qbittorrent > /root/<backup-dir>/qbittorrent.inspect.json
# (env files exported the same way; config archived)
tar -czf /root/<backup-dir>/qbittorrent-config.tar.gz -C /mnt/tank-mirror qbittorrent-config
tar -tzf /root/<backup-dir>/qbittorrent-config.tar.gz > /dev/null && echo "archive OK"

# 2. Keep the old containers as a rollback, don't delete them
sudo docker stop qbittorrent && sudo docker stop gluetun
sudo docker rename qbittorrent qbittorrent-old
sudo docker rename gluetun gluetun-old

# 3. Create the new gluetun, then qbittorrent with --network container:gluetun
#    reusing the same /config and /downloads host paths
```

The `tar -czf` line shows the approach; the exact archive command used wasn't recorded ❓.

**Result:** qBittorrent came up with its old settings and WebUI credentials (`Connection to 0.0.0.0 8090 port [tcp/*] succeeded!`, `[ls.io-init] done.`). No data lost. `gluetun-old` and `qbittorrent-old` are still kept until the new stack is fully verified.

**Lesson:** Persistent state lives in host datasets, so containers are disposable, but only if you've confirmed which paths hold the state *before* you start. Rename instead of delete; it costs nothing and gives an instant rollback.

## 4. Proving the client really uses the VPN

**Problem:** Gluetun's log showing a VPN IP doesn't prove qBittorrent's traffic goes through it. An earlier setup leaked ([TrueNAS case 2](../../truenas-scale/docs/troubleshooting.md#2-download-traffic-leaking-outside-the-vpn)).

**Diagnosis:** The first check, `docker exec gluetun curl …`, failed with `exec: "curl": executable file not found in $PATH`. That's a missing tool in the Gluetun image, **not** a VPN failure.

**Fix:** Ran the check from the client itself, which is the container that matters:

```bash
sudo docker exec qbittorrent curl -4 -s https://ipinfo.io/ip
```

It returned the same exit IP as Gluetun's startup log, and not the home IP. ✅

**Still open:** IPv6, DNS-leak and in-torrent IP checks ([list](vpn-security.md#not-yet-tested)).

**Lesson:** Test from the workload's point of view, and read error messages literally: "executable not found" is about the container image, not the network.

## 5. Forwarded port allocated but not used by qBittorrent

**Problem:** Gluetun logged `port forwarded is <forwarded-port>` and opened it on `tun0`, but qBittorrent still listens on its old port, so peers can't connect in.

**Plan (not yet confirmed done):**
1. In qBittorrent → Options → Connection: set the listening port to the forwarded port; untick *Use UPnP / NAT-PMP port forwarding from my router* and *Use different port on each startup*.
2. In Options → Advanced: set *Network interface* to `tun0`, so qBittorrent can't use any other interface even if routing changes.
3. Add a torrent and check the status bar is not showing "firewalled".
4. Automate it, since Proton can hand out a different port after a reconnect ([vpn-security.md](vpn-security.md#port-forwarding)).

**Lesson (so far):** Provider port forwarding is two halves: the VPN side (Gluetun) and the application side (qBittorrent). A green log on one half isn't end-to-end success.

## 6. WebUI "Unauthorized" through Tailscale Serve

**Problem:** Other apps work through Tailscale Serve, but qBittorrent's WebUI returns "Unauthorized". The exact Serve command and target weren't recorded ❓.

**Likely causes (not confirmed):** qBittorrent's WebUI **Host header validation** or **CSRF protection** rejecting the `*.ts.net` hostname, or Serve pointed at the wrong backend address. See the [TrueNAS quick fixes](../../truenas-scale/docs/troubleshooting.md#9-smaller-fixes-and-explanations).

**Next step:** Point Serve at `http://127.0.0.1:8090` (the port Gluetun publishes on the host), add the tailnet hostname to the WebUI's allowed server domains, and retest. ❌ Open.

## 7. Smaller fixes

| Issue | Explanation |
|---|---|
| Should the WireGuard private key keep its trailing `=`? | Yes. It's Base64 padding and part of the key. Checked the env file held a non-empty key without printing it. |
| DNS healthcheck errors while the VPN was down | Expected: DNS is resolved through the tunnel, so it fails closed when the tunnel is down. |
| Gluetun says the image is behind `latest` | Informational. Pin a version tag later so rebuilds are repeatable ([roadmap](roadmap.md)). |
