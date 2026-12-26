[English](API) | [简体中文](API.zh_CN)

## API model

m-ui exposes a small JSON API for its own web UI. The API is protected by the panel session cookie created at login. There is no general-purpose API token or Swagger page in the current release. Do not expose the API to untrusted networks.

The panel API is relative to the panel listener and hidden panel path behavior. Every path below is relative to the panel base URL. For example, if the panel path is `/secret/`, `/api/state` is requested publicly as `/secret/api/state`. Browser code uses relative URLs so a non-root panel path continues to work.

## Authentication

Log in with:

```http
POST /api/auth/login
Content-Type: application/json

{"username":"admin","password":"your-password"}
```

The response sets an `mui_session` HttpOnly cookie (also `Secure` over HTTPS). Send that cookie with subsequent protected requests. Every sign-in gets its own session token. Log out with:

```http
POST /api/auth/logout
```

Logging out ends that session on the server. After 5 failed sign-ins within 10 minutes from one IP address, `/api/auth/login` answers `429 Too Many Requests` until the window passes. `POST /api/language` (`{"language":"en"}`) saves the panel language and needs a session as well.

## Common endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/state` | Authenticated dashboard and panel state snapshot. |
| `GET` / `PUT` | `/api/config` | Read or save Panel Settings. |
| `POST` | `/api/panel/restart` | Request a panel listener restart. |
| `GET` / `POST` / `DELETE` | `/api/inbounds` | List, create/update, or delete inbounds. |
| `GET` / `PUT` | `/api/mihomo/settings` | Read or save Basics, Outbounds, and Routing Rules. |
| `POST` | `/api/mihomo/outbound/delay` | Test the delay of a loaded outbound. |
| `GET` / `POST` | `/api/mihomo/providers` | State of the subscription sources; update or test one (`{"name","action":"update"\|"test"}`). |
| `GET` / `POST` | `/api/mihomo/groups` | Node in use per group, or one group's nodes with `?name=`; test a group or switch its node (`{"name","action":"test"\|"select","node","closeConnections"}`). |
| `GET` | `/api/raw-config` | Read generated YAML. |
| `POST` | `/api/raw-config` | Regenerate generated YAML. |
| `POST` | `/api/core/start` | Start Mihomo. |
| `POST` | `/api/core/stop` | Stop Mihomo. |
| `POST` | `/api/core/restart` | Restart Mihomo. |
| `GET` / `POST` | `/api/core/apply` | Whether a saved change waits to be applied (`{"busy","pending","error"}`); `POST` applies it now, dropping connections if needed. |
| `GET` / `POST` | `/api/auth/two-factor` | Two-factor sign-in: status; `{"action":"setup"\|"enable"\|"recovery"\|"disable","password","code"}`. |
| `GET` / `PUT` / `POST` | `/api/telegram` | Read or save the notification settings (secrets are never returned); `POST` sends a test message. |
| `POST` | `/api/core/test` | Validate the generated Mihomo configuration. |
| `GET` | `/api/core/logs` | Read retained Mihomo logs. |
| `DELETE` | `/api/core/connections` | Close all or one Mihomo connection. |
| `GET` | `/api/core/releases` | List stable Mihomo releases. |
| `POST` | `/api/core/install` | Install a selected Mihomo release. |
| `POST` | `/api/geofiles/update` | Update official geofiles. |
| `GET` | `/api/backup` | Download a ZIP backup. |
| `POST` | `/api/backup` | Restore an uploaded backup multipart field named `backup`; add `password` for an encrypted one. |
| `POST` | `/api/traffic/reset` | Reset inbound or client traffic counters. |
| `POST` | `/api/inbounds/import` | Import one Mihomo listener from YAML (`{"yaml": "..."}`). |
| `POST` | `/api/import/xray` | Import a 3x-ui `x-ui.db` or an Xray configuration: multipart field `file`, or `content` with pasted JSON (64 MB max). Returns counts and the conversion `log`. See [Migrating from 3x-ui](Migrating-from-3x-ui). |
| `GET` / `POST` / `DELETE` | `/api/mihomo/warp` | Manage the Cloudflare WARP account. |
| `GET` / `POST` | `/api/mihomo/vpngate` | VPNGate client installation and status. |
| `GET` | `/api/sub-templates` | List subscription templates and the active selection. |
| `GET` | `/api/sub-templates/content?id=&variant=` | Read one template's YAML. |
| `POST` | `/api/sub-templates/import` | Clean and import a template (`{"name","content","preview","url","autoUpdate"}`). |
| `POST` | `/api/sub-templates/fetch` | Download a template from a link without saving it (`{"url"}`). |
| `POST` | `/api/sub-templates/active` | Select the active template and built-in variant (`{"id","variant"}`). |
| `PUT` / `DELETE` | `/api/sub-templates/{id}` | Edit an imported template (name, content, link, automatic update) or delete it. |
| `POST` | `/api/sub-templates/{id}/update` | Update a template from its download link. |

The exact JSON shape follows the `State`, `Settings`, `Inbound`, `MihomoOutbound`, and `MihomoRoutingRule` structures in the source. Unknown or invalid fields are rejected rather than silently passed to Mihomo.

## Mihomo Settings example

```http
PUT /api/mihomo/settings
Content-Type: application/json
Cookie: mui_session=...

{
  "basics": {
    "mode": "rule",
    "directIpVersion": "dual",
    "ipv6": true,
    "outboundTestUrl": "https://www.gstatic.com/generate_204"
  },
  "outbounds": [],
  "routingRules": [
    {"id":"default-match","type":"MATCH","target":"DIRECT"}
  ]
}
```

## Multi-control endpoints

The authenticated UI endpoint is:

```text
GET  /api/multi-control
PUT  /api/multi-control/settings
POST /api/multi-control/token
POST /api/multi-control/connect
POST /api/multi-control/disconnect
```

Pairing tokens should only be sent over HTTPS or a trusted private network. The peer wire protocol is not a public REST API.

```text
GET  /api/client-mesh/devices
POST /api/client-mesh/devices/revoke
GET  /api/client-mesh/file
```

These manage [client devices](Multi-control#client-devices): list devices, revoke one by `{"id": "<device id>"}`, and download the `.muinet` plugin file. Devices themselves use `/_m-ui/client/v1/` with signed requests; it is not a public REST API either.

## Sync and cross-panel endpoints

```text
GET  /api/inbound-sync
POST /api/inbound-sync
GET  /api/inbound-sync?job=<id>
GET  /api/cross-subscriptions
POST /api/cross-subscriptions
DELETE /api/cross-subscriptions
GET  /api/cross-subscriptions?job=<id>
```

These endpoints start asynchronous jobs and return progress records. The fixed peer wire paths are separate:

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

They use signed peer messages, replay protection, and encrypted payloads. Do not proxy them to a public subscription listener.

## Error responses

Errors use the common response shape:

```json
{
  "ok": false,
  "message": "human-readable error"
}
```

Successful responses generally use:

```json
{
  "ok": true,
  "data": {},
  "message": "optional message"
}
```

Do not build automation around translated message text. Use HTTP status and stable data fields when possible.
