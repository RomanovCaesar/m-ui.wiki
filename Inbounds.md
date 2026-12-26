[English](Inbounds) | [简体中文](Inbounds.zh_CN)

## What is an inbound?

An inbound is a Mihomo listener that accepts client connections. In **Inbounds**, each row represents a listener and can contain one or more client credentials when the underlying Mihomo protocol supports multiple users.

![Inbound list with the clients of one inbound expanded](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/inbounds.png)

## Supported listener types

The current UI includes:

* `mixed`
* `http`
* `socks`
* `shadowsocks`
* `snell`
* `vmess`
* `vless`
* `trojan`
* `hysteria2`
* `tuic`
* `anytls`
* `mieru`
* `sudoku`
* `shadowquic`
* `trusttunnel`
* `naive`
* `hysteria2-realm`

Available fields change when the protocol, network, or security mode changes. m-ui validates the values using Mihomo's actual listener model before writing `config.yaml`.

## Creating an inbound

1. Open **Inbounds**.
2. Click **Add Inbound**.
3. Choose a protocol and enter a unique Remark, Listen IP, and port.
4. Configure protocol, transport, security, and client settings.
5. Save the inbound.

The inbound works as soon as it is saved.

> [!IMPORTANT]
> Since v0.4.0 saved changes are applied to the running Mihomo without a restart, and inbounds you did not touch keep their connections. If a change would drop connections in use, m-ui asks first. This needs Mihomo v1.19.34 or newer; older cores are restarted, after asking.

## Common settings

* **Enabled** controls whether the listener is emitted to Mihomo.
* **Remark** must be unique because Mihomo listener names cannot be duplicated.
* **Listen IP** is usually `0.0.0.0`, `::`, or a specific local address.
* **Port** must not conflict with another inbound, the panel, subscription service, or controller.
* **Total Flow (GB)** and **Duration** (expiry time) set inbound-level limits. The Inbounds table shows the used traffic against the limit and the expiry date, and turns them red once the inbound is depleted or expired. A depleted or expired inbound accepts nobody and is left out of subscriptions. When it runs out or expires while Mihomo is running, it is cut off within seconds, and other inbounds are not affected.
* **UDP** (Mixed / SOCKS) and **Network** (Shadowsocks / Snell: TCP or TCP,UDP) decide whether the inbound also relays UDP. Mihomo turns UDP on for these listeners when the setting is missing, so since v0.2.5 m-ui always writes `udp: true` or `udp: false`; before that, turning UDP off had no effect. Other protocols carry UDP inside their own protocol and have no switch.
* **Traffic Reset** supports never, hourly, daily, weekly, or monthly resets. A monthly reset happens on the **Reset Day** (1–31); in a shorter month it falls on the last day. Resets follow the time zone in Panel Settings, and an inbound reset clears the traffic of the inbound and all of its clients.
* **Description** is panel metadata and can be used in generated node remarks.

## Clients

Multi-user listeners have a Clients section. A client can include a Username/Name, protocol credential, enable flag, traffic cap, expiry time, and optional expiry-after-first-use behavior.

Since v0.3.0, each client can also have its own schedules:

* **Traffic Reset** clears this client's used traffic hourly, daily, weekly (Monday 00:00), or monthly on its **Reset Day**. It works on top of the inbound's own reset: when both are set, each one runs on its own schedule. A client that ran out of traffic can connect again right after its reset. Disabled clients are not reset.
* **Auto Renew** extends a client when it expires: **every N days** adds N days to the expiry, **Monthly** moves it to the chosen day of the next month, and **Weekly** to the next chosen weekday (00:00). Each renewal clears the client's traffic for the new period; all-time traffic is kept. **Max Renewals** limits how many times this happens (empty = unlimited), and the label shows how many renewals were used. If the panel was offline, missed periods are caught up when it starts again.

A new or changed schedule starts counting from the moment it is saved, so turning on a daily reset does not clear the traffic of an old client at once. When a reset or renewal lets a client (or an inbound) back in, it can connect again within seconds, without interrupting anybody else.

### IP limit

**IP limit** on a client sets how many addresses may use it at the same time (0 = unlimited). It is counted per client: the same username on two inbounds has two separate limits.

* The first addresses to connect keep their places. An address gives its place up after 2 minutes without an active connection; connections idle for 10 minutes do not count.
* When all places are taken, connections from other addresses are closed within seconds and then refused.
* IPv6 addresses count per /64 network, because one device often uses several of them.
* The number next to **Online** shows the addresses in use; click it to see them.
* Phones change their address when they switch networks, so use at least 2. Behind a CDN, reverse proxy or relay m-ui cannot see the real address; do not limit such clients or list the address as trusted in [Panel Settings](Configuration#client-ip-limit).

The effective subscription username is the client's Username when present, otherwise its Name. Clients with the same Username across different inbounds are aggregated into one subscription.

![Editing a client: quota, expiry, traffic reset and auto-renewal](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/client-edit.png)

### Single-secret listeners

Some Mihomo listeners contain one secret rather than a list of independently authenticated users. m-ui exposes only one meaningful client cell for these inbounds during synchronization. Examples are Snell and Sudoku v1. The PSK of a Snell inbound is stored in its single client, and a client version must be stated explicitly because Mihomo's client and listener defaults differ.

### Sudoku v2

Mihomo v1.19.36 added a second version of Sudoku. Choose **Version → v2** in a Sudoku inbound to serve several clients on one port, each with its own key and its own traffic statistics.

* The server has a private key and every client has one. m-ui generates them when the fields are empty. The listener only gets a credential computed from each client's key, never the key itself.
* After the server private key changes, every client has to update its subscription before it can connect again.
* **UDP Mode**: `on` carries UDP over native UDP, `off` keeps UDP inside the TCP session, `force` carries both TCP and UDP over native UDP and does not listen on TCP.
* v2 is not compatible with v1. Server and clients both need Mihomo v1.19.36 or later. There is no share-link format; use the Mihomo subscription.
* A v2 listener imported from YAML contains only the credentials, so m-ui cannot generate nodes for those clients. Their existing configurations keep working.

### Naive

A Naive inbound (Mihomo v1.19.36 or later) carries traffic in CONNECT tunnels over HTTP/2 (`tcp`), HTTP/3 (`udp`), or both.

* Clients always verify the certificate and have no option to skip the check, so use a publicly trusted certificate whose name matches the SNI or server address.
* The certificate may be left out only when the inbound listens on `127.0.0.1` behind a reverse proxy on the same machine that provides TLS. No share link or subscription node is generated in that case.
* Share links use `naive+https://`, or `naive+quic://` when only `udp` is enabled.
* The node is part of Mihomo subscriptions. A client that reports a Mihomo core older than v1.19.36 does not get it, because such a core rejects the whole profile. Some clients do not report their core version; update their core before using Naive.

### Shadowsocks with several clients

Since Mihomo v1.19.34 a Shadowsocks listener can serve several clients on one port. Each client has its own password, can be disabled, limited and renewed on its own, and its traffic is counted separately, because the core reports which user a connection belongs to.

* **One client**: the listener is written the classic way, with the client's password. This works on every Mihomo version.
* **AEAD ciphers** (`aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`, …): with a second client the listener lists all clients under `users`. Each client keeps its own password, so existing links do not change.
* **`2022-blake3-aes-128-gcm` / `2022-blake3-aes-256-gcm`**: a multi-user inbound has a **Server PSK** (shown under Cipher; m-ui generates it when the second client is added) and every client a user PSK. A client connects with `server PSK:user PSK`; share links, QR codes and subscriptions already contain the combined value. Adding the second client therefore changes the link of the first one; subscribed clients pick it up on their next update. Once set, the server PSK stays even if you go back to one client, so the links stay the same. Changing it changes every client's link.
* **`2022-blake3-chacha20-poly1305`** cannot tell users apart and keeps one client.

A multi-user Shadowsocks inbound needs Mihomo v1.19.34 or newer on the server. m-ui refuses to save it or to start an older core with it: older cores ignore `users`, so an AEAD inbound would not start and a 2022 inbound would accept anyone who knows the server PSK, which every user's link contains. Switch the core version on the dashboard first. Clients are not affected: clients with older Mihomo versions, and any client that supports Shadowsocks 2022 multi-user keys, can connect (see [FAQ #31](Common-questions-and-problems#31-can-older-clients-connect-to-a-multi-user-shadowsocks-inbound)).

Per-user AEAD has a cost: an AEAD packet carries no user identity, so the core tries every client's password on each UDP packet. With many clients, use a 2022 cipher.

## Security and transport

Depending on the protocol, the editor can expose:

* TLS certificate and private-key paths
* Client certificate authentication
* ECH key material
* Reality destination, server names, key pair, short IDs, fingerprint, and SpiderX
* WebSocket and gRPC transport settings
* XHTTP, mKCP, and Mekya settings
* ShadowTLS, RestTLS, TLSMirror, JLS, and Trojan SS extensions
* Hysteria2 and TUIC QUIC parameters
* AnyTLS padding schemes

Only options understood by the selected Mihomo listener are emitted. Some fields, such as a client-facing SNI or `allow-insecure` marker for protocols that do not accept it on the listener, may be retained for share-link generation without being written as a server option.

## Traffic and online state

The Inbounds page shows total upload/download, usage, inbound count, client count, and online indicators. Inbound and client quota enforcement and the inbound/client counters are always active: an inbound or client that runs out of traffic or expires is cut off within a few seconds, and one that a reset or renewal brings back is let in again. Traffic changes are sampled from Mihomo, so very short connections may not appear in outbound-classified counters. Per-client traffic for **mieru** inbounds needs Mihomo 1.19.32 or newer; older cores do not report the mieru user.

## Row actions

Depending on the item, the row menu allows editing, copying/exporting links, exporting the inbound as JSON, resetting traffic, enabling/disabling, and deleting. When an inbound has no supported share-link representation, no usable link is emitted.

## General Actions

* **Import an Inbound** imports one Mihomo listener written as YAML. A single-item array or a `listeners` array is also accepted.
* **Export All URLs** exports available share links.
* **Export All Subscriptions** lists the normal browser subscription URL for every Username.
* **Export All Subscriptions (Cross Panel)** opens the cross-panel aggregation window.
* **Test Current Config** asks Mihomo to validate the generated YAML.
* **Reset All Inbounds Traffic** clears inbound counters.
* **Reset All Clients Traffic** clears client counters.
* **Sync Inbound** sends selected inbound/client combinations to trusted peer panels.
* **Delete Depleted Clients** deletes clients whose traffic or expiry limit is exhausted.

Destructive actions ask for confirmation. Create a backup before bulk deletion or major configuration changes.

## Certificate portability during synchronization

Sync Inbound reads referenced certificate, private-key, and client-CA files on the source and transports their PEM content through the encrypted peer session. It does not assume that the target server has the same path. Machine-specific values such as listen addresses, masquerade destinations, and outbound names still require a compatible target environment.
