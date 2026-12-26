[English](Configuration) | [简体中文](Configuration.zh_CN)

## Panel Settings overview

Open **Panel Settings** from the left sidebar. The page is divided into General, Authentication, Subscription, Multi-control, and Telegram tabs.

The action bar has two separate operations:

* **Save** writes the settings.
* **Restart Panel** rebuilds the panel listeners and applies changes such as panel address, port, URI path, and TLS certificate.

> [!IMPORTANT]
> **Restart Panel** only concerns m-ui itself. Inbound, client and Mihomo Settings changes are applied to the running Mihomo when you save them; m-ui asks first if that would drop connections in use.

## General

### Remark model

The remark model determines generated node names. Select Inbound and Email/Username tokens and a separator. The preview shows the result before saving.

### Panel listen address

* **Listen IP** is the local address on which m-ui binds. `0.0.0.0` listens on all IPv4 interfaces; a specific address restricts the listener.
* **Listen Domain** is a public hostname used when m-ui composes subscription URLs. It is not a bind address and must not include `http://`, `https://`, a port, or a path.
* **Listen Port** must be an unused TCP port from 1 to 65535.
* **URI Path** hides the panel below a URL prefix such as `/a-long-random-value/`. The path must begin and end with `/`.

After changing the panel port or URI path, save the new URL before restarting. The current browser address stops working after the restart.

### Sessions, pagination, and language

* **Session Duration** is measured in minutes and must be at least 60. Each sign-in gets its own session: logging out ends that session on the server, and changing the username or password signs every browser out. Over HTTPS the session cookie is marked `Secure`.
* **Failed sign-ins** are limited per IP address: after 5 failures within 10 minutes, the login page answers "Too many failed sign-in attempts" until the window passes. The same limit covers the client-device authorization page. Behind a reverse proxy every visitor shares the proxy's address; see [Reverse proxy](#reverse-proxy).
* **Pagination Size** controls the Inbounds table; `0` disables pagination.
* **Language** offers 11 languages: English, Simplified Chinese, Traditional Chinese, Japanese, Russian, Persian, Vietnamese, Spanish, Turkish, Ukrainian and Brazilian Portuguese. A change applies immediately and is written back to the server when you save. A language picked on the login page becomes the panel language after you sign in. The language chosen on a subscription page only applies to that visitor's browser and never changes the panel. Persian switches the panel to right-to-left.
* **Panel Theme** sets the look of the panel, the login page and the subscription pages: **shadcn** (the default, also for installs upgraded from older versions), **Material Design 3** or **Liquid Glass**. It is saved with the panel settings, so every browser and every subscription visitor sees the same theme; the page reloads after you save a new one. shadcn and Material Design 3 bring their own fonts (Geist, Roboto) and icons (Lucide, Material Symbols) inside the binary, so they load nothing from the internet. Light, dark and ultra-dark modes work in every theme.
* **IPinfo Token** is used only for VPNGate ASN lookups. Leave it blank to use the free endpoints; see [VPNGate](VPNGate#asn-lookups-and-the-ipinfo-token).

**shadcn, dark**

![shadcn, dark](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/theme-shadcn-dark.png)

**Material Design 3**

![Material Design 3](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/theme-md3.png)

**Liquid Glass**

![Liquid Glass](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/theme-liquid.png)

### Notifications

Expiration and traffic-cap thresholds control the warning state shown by the panel. Set a threshold to `0` to disable that warning. [Telegram notifications](#telegram-notifications) use the same thresholds, and 3 days or 10% of the quota when they are `0`.

### Client IP limit

**Trusted addresses** never count toward a client's IP limit: single addresses or CIDR ranges, separated by commas or lines. The limit itself is set on each client, see [Inbounds](Inbounds#ip-limit).

### Certificates

Set both the certificate chain and private-key paths. They must be readable by the m-ui service and must form a valid TLS key pair. Save and restart the panel to enable HTTPS.

Recommended paths for certificates managed by the installer are:

```text
/root/cert/<domain>/fullchain.pem
/root/cert/<domain>/privkey.pem
```

m-ui completes a certificate file that contains only the leaf. It looks for the intermediate in the matching acme.sh `fullchain.cer`, a `ca`/`chain` file next to the certificate, or the certificate's AIA issuer URL. If the chain still cannot be completed, the panel shows a warning banner. A leaf-only chain still works in browsers, but Mihomo Party, FlClash, and other Node.js/Go clients fail to fetch subscriptions with `unable to verify the first certificate`.

Use `m-ui ssl` for issuance, renewal, revocation, listing, and path configuration. See [Cloudflare WARP](Cloudflare-WARP#cloudflare-dns-certificates) for DNS validation when port 80 is unavailable.

### External traffic callback

**External Traffic Inform** enables HTTP notifications to the configured URI when traffic is updated. Only enable it for an endpoint you control. The URI must be a complete `http://` or `https://` URL.

### Date and time

Choose an IANA time-zone name or `Local`. Client expiry displays, scheduled traffic resets (including the monthly reset day), and automatic client renewal use this setting. Synchronize the server clock with NTP, especially when Multi-control is enabled, because peer messages have a limited validity window.

### Mihomo core

| Setting | Purpose |
| --- | --- |
| Core Path | Absolute path to the Mihomo executable. The installer uses `/usr/local/m-ui/mihomo`. |
| API Address | Local Mihomo `external-controller` address. Keep it on loopback unless you understand the exposure. |
| API Secret | Bearer secret used by m-ui to access the controller. Each install generates a random one; installs older than v0.2.10 replace the old shared default `m-ui-local` automatically. Leaving it empty disables the check, which is not recommended. |
| Mode | `rule`, `global`, or `direct`. |
| Log Level | Mihomo logging level. |
| Allow LAN | Allows LAN access to Mihomo's default proxy listener. |

The default installer core path and controller address are:

```text
/usr/local/m-ui/mihomo
127.0.0.1:9093
```

m-ui talks to the controller from the server. Since v0.2.10 the controller does not answer cross-origin browser requests, so a web page cannot reach it; browser-based dashboards such as yacd or metacubexd cannot connect to it either. The Mixed Port setting was removed in v0.2.10: it was never written to the Mihomo configuration.

## Authentication

Open **Panel Settings → Authentication**. Enter the current username and password, then the new credentials. Authentication changes require the current credentials so an existing browser session cannot silently replace the administrator account.

The Linux management script can recover credentials from a terminal:

```bash
m-ui reset-credentials
```

Leaving the new username or password blank in that terminal flow generates a random value.

### Two-factor sign-in

**Turn on** asks for the current password and shows a QR code. Scan it with Google Authenticator, Microsoft Authenticator, 1Password or another TOTP app, and enter the 6-digit code. You then get 10 recovery codes, shown only once; each replaces the app a single time. Turning it on signs every other browser out.

From then on the login page and the device authorization page (for clients such as Clash Caesar) ask for a code after the password, and so does changing the credentials or turning two-factor sign-in off. Devices that were already authorized stay connected. Wrong codes count toward the sign-in limit, and 20 wrong codes from all addresses together within 10 minutes block further attempts.

If the phone and the recovery codes are lost, run `m-ui disable-2fa` on the server. The secret is part of a panel backup.

## Subscription settings

The Subscription tab manages the service port, normal path, cross-panel path, client suffixes, and per-Username tokens. It is documented separately in [Subscriptions](Subscriptions). The content of each subscription is chosen on the separate [Subscription Templates](Subscription-Templates) page.

## Multi-control settings

The Multi-control tab stores a peer identity and pairing information separately from normal panel settings. See [Multi-control and Cross-panel Features](Multi-control).

## Telegram notifications

m-ui can send messages through your own Telegram bot. It only sends: the bot takes no commands, so nobody can control the panel through it. The server must be able to reach `api.telegram.org`.

1. Create a bot with **@BotFather** and copy its token.
2. Write any message to the bot, then ask **@userinfobot** for your ID. For a group or channel, add the bot to it and use its ID (`-100…`) or, for a public channel, `@name`.
3. Enter both in **Panel Settings → Telegram**, click **Send a test message**, switch **Send notifications** on and save.

| Notification | Sent when |
| --- | --- |
| About to expire | the expiry of a client or inbound is within the reminder of the panel settings (3 days without one); not for clients that renew themselves |
| Traffic running low | a client or inbound has less than the reminder left (10% of the quota without one) |
| Cut off | a client or inbound expired or used up its traffic |
| Renewed automatically | a client was extended |
| Unusual traffic or too many IPs | a client used more than the set amount within an hour (50 GB by default), or more addresses than its IP limit |
| Mihomo exits and recoveries | the core exited on its own, came back, or failed to start |
| Sign-ins and failed attempts | with the address; failed ones at most every 10 minutes |
| Certificates about to expire | 14 days ahead, or less for short-lived certificates |
| Peer panels | a Multi-control peer is offline for 3 minutes, or back |
| Daily summary | once a day at the chosen hour of the panel time zone |

Events that happen close together arrive as one message, each is reported once, and nothing is lost while Telegram is unreachable (up to 300 waiting messages). Messages use the panel language. The token and the backup password are never shown again after saving.

### Automatic backup

Off by default. Every 1–30 days m-ui sends a complete backup to the same chat as a `.muibak` file, encrypted with AES-256-GCM and a key derived from the backup password (at least 8 characters). The backup contains the keys of every client and stays on Telegram's servers, so the password is all that protects it: use a long one, and only send it to a chat nobody else can read. To restore, choose the file in the dashboard's **Restore** and enter the password. Without the password it cannot be opened.

## Reverse proxy

The sign-in limit counts failures by the address of the TCP connection. m-ui does not trust `X-Forwarded-For`, because a client can set it. Behind a reverse proxy all visitors therefore share one address, and someone guessing passwords can lock you out for 10 minutes as well. Restrict who can reach the proxy where you can.

### Nginx example

The safest arrangement is to bind m-ui to loopback and terminate TLS at Nginx. This example assumes m-ui listens on `127.0.0.1:2053`:

```nginx
server {
    listen 443 ssl http2;
    server_name panel.example.com;

    ssl_certificate     /etc/letsencrypt/live/panel.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.example.com/privkey.pem;

    location / {
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_pass http://127.0.0.1:2053;
    }
}
```

Forward the entire panel listener rather than only the visible URI path. Multi-control uses fixed root-level paths under `/_m-ui/peer/` and does not pass through the hidden panel prefix.

If a dedicated subscription port is enabled, either expose that port directly or create another reverse-proxy location/server for it. The dedicated subscription listener does not serve panel APIs or peer endpoints.

### Caddy example

```caddyfile
panel.example.com {
    reverse_proxy 127.0.0.1:2053
}
```

Set **Listen Domain** to `panel.example.com`. When TLS terminates at the proxy, the `X-Forwarded-Proto` and `Host` values determine the public subscription URL.

## Security checklist

* Use HTTPS before exposing the login page publicly.
* Turn two-factor sign-in on.
* Use a long, non-obvious panel URI path.
* Keep the controller address on loopback and keep a non-empty API Secret.
* Do not reuse the panel password as a client, API, or pairing secret.
* Restrict the panel port by firewall or reverse proxy where possible.
* Do not expose `data/state.json` or `data/multi-control.json`.
* Test a new panel URL in a second terminal/browser before closing the current administrative session.
