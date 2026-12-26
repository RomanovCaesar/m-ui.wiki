[English](Common-questions-and-problems) | [简体中文](Common-questions-and-problems.zh_CN)

> [!NOTE]
> This page covers m-ui-specific checks first. For general Linux, firewall, DNS, and SSH problems, use your distribution's documentation as well.

## 1. The panel does not open after installation

Check the service and settings:

```bash
m-ui status
m-ui settings
m-ui logs
```

Confirm that the firewall allows the configured panel port and that the URL contains the generated URI path. If the panel uses HTTPS, use `https://` and verify the certificate paths.

If the panel is listening only on loopback, set **Panel Settings → General → Listen IP** to the intended interface and restart m-ui.

## 2. I lost the administrator password

On the server, run:

```bash
m-ui reset-credentials
```

Enter a new username/password or leave fields blank to generate them. Save the printed credentials.

## 3. I changed the panel path and was locked out

The old URL stops working after the path is changed. Read the current setting with `m-ui settings`. The printed path includes the leading and trailing slash.

## 4. The browser shows a certificate warning

Check that the certificate covers the hostname and that the certificate/key paths are both configured. For an ACME-managed certificate, use `m-ui ssl list`. Apply an existing pair with `m-ui ssl set`, then restart m-ui. If TLS terminates at Nginx or Caddy, configure the proxy certificate there and forward `X-Forwarded-Proto`.

## 5. My provider blocks port 80

Use Cloudflare DNS validation instead of HTTP-01:

```bash
m-ui ssl cloudflare
```

The domain must use Cloudflare DNS. Prefer a scoped API Token with `Zone:DNS:Edit` and `Zone:Zone:Read`, limited to the target zone.

## 6. Mihomo will not start

Click **Test Current Config**, inspect the raw YAML, and read `m-ui logs`. Common causes are:

* duplicate inbound names
* a port used by the panel, API, subscription service, or another inbound
* an outbound group referring to a missing proxy
* a WARP rule without a valid WARP WireGuard outbound
* invalid TLS/Reality key material
* a core path that is not executable

## 7. I changed an inbound but Mihomo still behaves as before

Since v0.4.0 a saved change is applied by itself within a second, without restarting Mihomo. If applying it would drop connections in use, m-ui asks first and shows **Changes waiting** with an **Apply now** button until you agree. When Mihomo refuses the new configuration, the old one keeps running and the panel shows the error. See [Mihomo core lifecycle](Maintenance#mihomo-core-lifecycle).

## 8. The YAML editor rejects my outbound

Ensure the YAML contains a name and valid Mihomo type. The editor accepts a single node, a sequence, or `proxies`/`proxy-groups` documents. Switching between Form and YAML does not apply incomplete drafts; validation occurs when Apply/Save is clicked.

Sharing-link conversion is local and does not fetch remote subscription URLs. Check that the link scheme is supported by the converter.

## 9. WARP registration fails

WARP registration uses Cloudflare's consumer API. Check DNS, outbound Internet access, and the panel log. If the account exists but the outbound is missing, open WARP and click **Add Outbound**, then Save.

## 10. A subscription URL returns 404

Check all of the following:

* the URL uses the current Subscription Path
* the Username token has not been regenerated
* the required client conversion is enabled
* the client still exists in at least one enabled inbound
* a dedicated subscription port is reachable

The normal browser page has no client suffix. Add `/clash` only for Mihomo/Clash YAML.

## 11. A dedicated subscription port does not work

The port must differ from the panel, API, mixed, and inbound ports. Open it in the firewall and reverse proxy. The subscription listener serves subscriptions only; panel login and Multi-control remain on the panel port.

## 12. Multi-control pairing fails

Verify:

* both panels have local node addresses configured
* the target endpoint contains only scheme, host/IP, and panel port
* the pairing token is 16–32 lowercase alphanumeric characters containing letters and digits
* cloud and host firewalls allow panel-to-panel TCP access
* HTTPS certificates match the peer hostname
* the reverse proxy forwards `/_m-ui/peer/v1`
* both server clocks are synchronized

The hidden panel URI path is not part of the peer endpoint. The dedicated subscription port cannot be used for pairing.

## 13. A peer is offline

Inspect its error and last-seen fields. Offline peers are retried automatically, but m-ui cannot bypass NAT or provider firewalls. The advertised local address must be reachable from the other server, not merely from your browser.

## 14. Sync Inbound completed but traffic is not flowing

`success` means the target saved the inbound. The target applies it by itself; if that would drop connections in use, it waits for **Apply now** in the target panel. Check target-side port conflicts, listen IPs, certificates, outbound names, and firewall rules.

## 15. Cross-panel subscriptions show stale nodes

Cross-panel data is cached by design. Run **Pull all inbound information** again. If a peer is unavailable, its last successful cache is retained. Use **Clear remote cache** only when you want to remove all non-local cached sources.

## 16. Reverse-proxy panel works but peers do not

Forward these paths to the panel listener, not the subscription listener:

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

The last two are only needed for [client devices](Multi-control#client-devices). Preserve Host and forwarded headers and do not prepend the hidden panel path.

## 17. The panel uses too much disk

Inspect data and journal usage:

```bash
du -sh /usr/local/m-ui/data
journalctl --disk-usage
```

Remove obsolete backups and use `m-ui clear-logs` for service logs. Do not delete `state.json` or `config.yaml` while the service is running.

## 18. GitHub download fails during install

The installer uses GitHub Releases and raw GitHub files. Check DNS, IPv4/IPv6 reachability, proxies, and timeouts. You can supply a local binary with `MUI_BINARY_PATH`; Mihomo still needs a compatible core unless `--skip-mihomo` is used.

## 19. The management script was updated but the binary was not

`m-ui update-menu` refreshes only the shell management script. Use `m-ui update` to download a new m-ui binary.

## 20. Mihomo Party or FlClash says "unable to verify the first certificate"

The panel's certificate file contains only the leaf certificate. Browsers download the missing intermediate on their own; Node.js and Go/Dart clients do not. Since v0.2.2 m-ui completes the chain automatically (from acme.sh's `fullchain.cer`, a `ca`/`chain` file next to the certificate, or the AIA issuer URL) and shows a warning banner when it cannot. Point the panel at a full-chain file such as `fullchain.pem`, or reissue the certificate with `m-ui ssl`, then restart the panel.

## 21. Clash Mi shows the subscription expiring on 1970-01-01

Older versions sent `expire=0` for subscriptions without an expiry, which Clash Mi reads as a Unix timestamp. Since v0.2.2 the `expire` field is omitted instead. Update m-ui and refresh the subscription.

## 22. After upgrading to v0.2.3, my Surge / Loon / Quantumult X subscription stopped working

These suffixes now return complete profiles built from the [subscription template](Subscription-Templates) instead of node lists. Import the link as a profile (for example Surge's "Install from URL"), not as a node or policy subscription inside another profile. If you prefer different groups or rules, pick another template or import your own on the Subscription Templates page.

## 23. A mieru client shows no traffic

Per-client traffic for mieru inbounds requires Mihomo 1.19.32 or newer. Older cores do not report the mieru user, so only the inbound total is counted. Update the core from the dashboard.

## 24. The Inbounds table showed ∞ although I set an inbound Total Flow

Before v0.2.3 the Traffic and Duration columns always displayed ∞; the limits were still enforced. Update m-ui to see the limit and expiry. The inbound Total Flow field is in GB.

## 25. I turned UDP off on an inbound, but UDP still worked

Before v0.2.5, turning UDP off on a Mixed, SOCKS, Shadowsocks, or Snell inbound had no effect: Mihomo enables UDP on these listeners unless the configuration says `udp: false`, and m-ui never wrote it. Update m-ui; the inbound then accepts TCP only, as configured. If your clients relied on UDP through it, turn UDP back on.

## 26. The Import to Clash Caesar button does nothing

The button opens a `clash-caesar://` link, which only works when [Clash Caesar](https://github.com/RomanovCaesar/clash-caesar) 1.0.0 or newer is installed on that computer. Some browsers ask for confirmation before opening an app. On other devices, copy the Clash subscription URL instead.

## 27. The login page says "Too many failed sign-in attempts"

Since v0.2.10, 5 failed sign-ins within 10 minutes from one IP address block further attempts from that address for the rest of the window, even with the right password. Wait 10 minutes, or reset the credentials from a terminal with `m-ui reset-credentials`. Behind a reverse proxy every visitor shares the proxy's address, so someone else's guesses can lock you out too; see [Configuration](Configuration#reverse-proxy).

## 28. After updating to v0.2.10, yacd or metacubexd no longer connects to Mihomo

The controller used to share one secret, `m-ui-local`, across every install and answered cross-origin requests from any web page, so any site you opened could control the core. v0.2.10 gives each install a random secret and no longer answers browser cross-origin requests. Browser-based dashboards therefore cannot reach the controller. m-ui's own dashboard is not affected, because it talks to the controller from the server.

## 29. Can I move my 3x-ui users to m-ui?

Yes. Click **Import** in the dashboard's **Manage** card and upload 3x-ui's `x-ui.db` (v2.9.3 to v3.10.2) or an Xray `config.json`. The database keeps each client's quota, expiry, traffic, and subscription ID. The import never removes or changes what the panel already has, and a downloadable conversion log lists everything Mihomo cannot do. See [Migrating from 3x-ui](Migrating-from-3x-ui).

## 30. Why did Mihomo restart by itself?

Since v0.4.0 this should be rare. Clients that run out, expire, are reset or are renewed are let in and kept out by routing rules, which reload without touching anybody else's connections. Mihomo is only restarted when

* it exited on its own: m-ui starts it again after 2, 5, 15 and then every 60 seconds;
* a change needs a restart, such as another controller address or core version, and you agreed to it;
* the core is older than v1.19.34, which cannot reload safely.

Before v0.4.0 m-ui restarted Mihomo for every client that ran out, expired, was reset or was renewed.

The panel log (**Dashboard → Logs**) has a line for each of these, such as "Inbound … is used up or expired; stopping its listener" or "Client … renewed until …". Panel log lines follow the panel language. Existing connections drop during the restart and clients reconnect on their own.

## 31. Can older clients connect to a multi-user Shadowsocks inbound?

Yes. Only the server needs Mihomo v1.19.34 or newer; nothing changes on the client side. This was tested with Mihomo v1.19.33 as the client against a v1.19.34 server, TCP and UDP, for `2022-blake3-aes-128-gcm`, `2022-blake3-aes-256-gcm`, `aes-256-gcm` and `chacha20-ietf-poly1305`: every enabled client connected, the server reported the right user for each connection, and disabled clients, the bare server PSK and wrong passwords were refused.

* AEAD ciphers: the client only sends its own password, so any Shadowsocks client works.
* 2022 AES ciphers: the client password is `server PSK:user PSK`. Mihomo (Clash Meta) clients support this form, as do sing-box and Xray. A client that does not understand the combined key cannot use a multi-user 2022 inbound; give it an AEAD inbound or a single-client 2022 inbound.

## 32. An inbound reports "path is not subpath of home directory or SAFE_PATHS"

By default Mihomo only reads certificate files inside its data directory. In v0.3.7 and earlier, TLS inbounds (AnyTLS, XHTTP, Trojan, Hysteria2 and others) with a path such as `/root/cert/...` therefore failed to start. Since v0.3.8, m-ui allows the certificate files named in the configuration when it starts Mihomo. Copying certificates or setting `SAFE_PATHS` is no longer needed.

If you copied a certificate into the data directory, edit the inbound after updating, click **Set Cert from Panel** (or enter the original paths) and save. Mihomo then loads renewed certificates by itself. With Docker, mount the certificate directory into the container first.

## 33. I lost my phone and cannot enter the two-factor code

Use one of the recovery codes in place of the code; each works once. Without recovery codes, run this on the server:

```bash
m-ui disable-2fa
```

If correct codes are refused, check the clocks of the phone and the server: codes are valid for about 30 seconds either way.

## 34. A client with an IP limit cannot connect from another device

The first addresses to connect keep their places until they have had no active connection for 2 minutes. A phone that moves from Wi-Fi to mobile data gets a new address, so set the limit to at least 2. Behind a CDN, reverse proxy or relay, m-ui only sees that server's address; do not limit such clients, or add the address under **Panel Settings → General → Client IP limit → Trusted addresses**.

## 35. How do I report a bug?

Include the m-ui version, Mihomo version, operating system/architecture, sanitized error, and smallest reproducible configuration. Remove passwords, UUIDs, subscription/pairing tokens, certificates, private keys, public IPs, and domains before posting.
