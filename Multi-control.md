[English](Multi-control) | [简体中文](Multi-control.zh_CN)

## Overview

Multi-control connects m-ui panels as equal peers. There is no master, slave, or central coordinator. Each panel keeps its own identity and peer list, exchanges signed descriptors, and attempts direct connections to known members.

The network is useful for two features:

* **Sync Inbound:** actively copy selected inbounds and clients to trusted peers.
* **Cross-panel subscriptions:** pull and cache remote inbounds, then expose one aggregated subscription address.
* **Client devices:** let your own Clash Caesar devices see the network and pull subscriptions from any panel.

> [!IMPORTANT]
> P2P membership is not NAT traversal. Every peer must be reachable over the advertised panel address and port, or through a reverse proxy that forwards the fixed peer paths.

## Configure the local node

Open **Panel Settings → Multi-control**. Set:

* **Node Name:** a human-readable name, up to 128 characters.
* **Local Node Address:** the address other peers can reach, such as `https://panel-a.example.com:2053`. It must contain only scheme, host, and panel port; do not include the hidden panel URI path.

If TLS is enabled, use a hostname covered by the certificate. m-ui does not disable certificate verification for peers.

Each installation creates `data/multi-control.json` with an Ed25519 private identity. Do not copy that file when cloning a panel to another server; doing so creates duplicate identities.

## Create a pairing token

In the local Multi-control section, enable or generate a pairing token. m-ui generates 16 characters by default. A manually entered token may contain 16–32 lowercase letters and digits and must contain both a letter and a digit.

The token is used for the initial pairing handshake only. After pairing, the panels authenticate membership with signed node identities and use the trusted relationship for sync operations.

Treat the token like a bootstrap secret. Rotate it after onboarding the required peers, and never publish it in a screenshot or issue.

## Add a peer

On another m-ui panel:

1. Open **Panel Settings → Multi-control**.
2. Click **Add Connection**.
3. Enter the target panel host/IP, panel port, protocol (`auto`, `https`, or `http`), and pairing token.
4. Confirm the connection.

`auto` tries HTTPS first and HTTP second. The target must have its pairing token enabled and its local node address configured. Once the first peer is connected, signed peer descriptors can introduce other members.

## Peer states

The peer list shows endpoint, node name, online state, last-seen time, and the last connection error. Offline members are retained and retried with backoff. A peer's advertised endpoint can be updated from that peer's own settings.

**Disconnect** is local: it removes the member from this panel and blocks automatic rediscovery. It does not globally remove the node from other panels. Use **Allow rediscovery** when you want a still-connected common member to introduce it again.

The network is limited to 128 saved members per panel. Heartbeats normally run every 15 seconds, and direct sync uses up to four concurrent peer requests.

## Peer paths and reverse proxies

The peer protocol is not under the hidden panel URI path. A reverse proxy must forward these fixed paths to the panel listener:

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

The last two are used by [client devices](#client-devices). The dedicated subscription port does not expose any of these endpoints. Forward the paths to the panel port, preserve the `Host` header, and use a certificate trusted by the peer.

## Sync Inbound

Open **Inbounds → General Actions → Sync Inbound**.

1. The left side lists connected peers other than the current panel. They are selected by default.
2. The matrix lists local `Username × Inbound` relationships.
3. Green cells are selected; white cells are deselected; gray cells have no actual Client and cannot be selected.
4. Select whole peers, rows, columns, or individual cells.
5. Click **Sync**, review the confirmation dialog, and confirm.
6. Follow the per-peer progress and result window.

The transfer includes selected inbound configuration and clients. Existing copies created from the same source identity are updated; unrelated target clients, traffic counters, and online state are preserved. Name and port conflicts are reported rather than overwritten.

The operation is encrypted with a temporary X25519 session and AES-GCM payload, and authenticated by the trusted Ed25519 peer identities. Certificate/private-key references are converted to PEM content before transfer.

After a successful sync, restart Mihomo on the target panel. The result `success` means the target saved the inbound and regenerated YAML; it does not mean the target core has already reloaded it.

## Cross-panel subscriptions

Configure **Panel Settings → Subscription → Cross Panel Subscription Path** first. It must look like `/isub` plus 16 lowercase letters/digits.

Then open **Inbounds → General Actions → Export All Subscriptions (Cross Panel)**.

1. Click **Pull all inbound information**.
2. m-ui contacts every connected peer and reports progress.
3. Remote inbound and Username-token data is cached under `data/cross-panel-subscriptions.json`.
4. The local inbounds are always read live; remote data is retained when a temporary pull fails.
5. Copy or download the generated bare URLs. Add `/clash` to a URL for Mihomo YAML.

Remote nodes are sorted by inbound name. The cache is per source identity, so a panel going offline does not immediately erase its last successful data. Use **Clear remote cache** to remove all non-local cached sources.

The aggregated address has the form:

```text
https://panel.example.com:port/<cross-panel-path>/<username-token>
https://panel.example.com:port/<cross-panel-path>/<username-token>/clash
```

The cross-panel page exposes only the Username's matching nodes. A remote node's share links use the remote peer host/port, while the page itself is served by the panel where aggregation was requested.

## Client devices

Since v0.2.4, your own devices running [Clash Caesar](https://github.com/RomanovCaesar/clash-caesar) 1.0.0 or newer can join the network. A device only has read access: it can see the panels in the network and whether they are online, and pull any Username's Clash subscription from one panel or merged from all panels. No management action is open to devices.

1. Set the **Local Node Address** first; without it the panel refuses to create the plugin file.
2. In **Panel Settings → Multi-control → Client Devices**, click **Download Plugin File** to get `m-ui-network.muinet`. The file is signed by this panel and contains no secrets, so you can copy it to all your devices.
3. Import the file in Clash Caesar and sign in once in the browser with the panel administrator account. The authorization page is served under the hidden panel path.

The panel then issues the device a certificate signed with its own identity. Every trusted peer accepts that certificate, so the device keeps working through whichever panel it can reach, even when the panel that signed it in is down.

* Each request is signed with the device's own Ed25519 key and carries a nonce and timestamp, so it cannot be replayed. Responses with configuration are signed by the panel. Keep system clocks synchronized; the allowed clock skew is 5 minutes.
* Certificates are valid for 30 days and are renewed by the device automatically.
* Five failed sign-ins within 10 minutes block that IP for a while.
* **Manage Devices** lists the devices that signed in through, or have used, this panel. **Revoke** cuts a device off; the device has to sign in again. Revocations are pushed to every peer and re-sent every 10 minutes. A panel that misses a revocation keeps accepting the device until its certificate expires, at most 30 days later.
* Every panel the device should use must run v0.2.4 or newer.

The device list and revocations are stored in `data/client-devices.json` and included in panel backups. Restoring a backup never removes a revocation.

## Trust model

Trust in the network is transitive. A peer you paired with can introduce other members, and every member this panel knows about is trusted the same way, whether you paired with it yourself or it was introduced. Any trusted member can push inbounds to this panel with **Sync Inbound**, and those inbounds open ports and accept clients here.

This means the network is only as safe as its weakest panel. If one panel is compromised, its identity can push inbounds to every other panel.

* Only pair panels that you control yourself, and keep each of them updated and behind a strong password.
* Disable or rotate the pairing token once the panels you need are connected.
* If a panel is lost or compromised, **Disconnect** it on every other panel. A disconnected member is blocked and is not re-added when another member mentions it.
* Review inbounds marked as synced from another panel before relying on them.

## Network requirements

* Allow panel-to-panel TCP access in cloud security groups and firewalls.
* Use stable DNS names when peer addresses change.
* Keep system clocks synchronized.
* Configure TLS certificates that match the peer hostnames.
* Ensure reverse proxies pass the peer paths without adding the hidden panel path.
* Upgrade all participating panels before using new synchronization features.

## Backup and migration

Panel backups include `multi-control.json`, but restoring the identity is opt-in:

* By default (**Also restore the multi-control identity** unchecked), the restore keeps this panel's own peer ID and private key and merges only the peer list, the blocked list, and the pairing token.
* Check the option only when migrating a whole server. Two panels restored from the same backup with the identity replaced would claim the same peer ID and conflict on the network.

When creating a new node, let m-ui generate a new identity rather than copying `multi-control.json` by hand.
