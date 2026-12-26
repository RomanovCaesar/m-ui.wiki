[English](Home) | [简体中文](Home.zh_CN)

<p align="center">
  <img src="https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/m-ui_logo.png" alt="m-ui logo" width="420">
</p>

# m-ui

<p align="center">
  <strong>A Mihomo management panel for Linux proxy servers</strong>
</p>

## What's that?

**m-ui** is an open-source web control panel for [Mihomo](https://github.com/MetaCubeX/mihomo). Its layout and workflow are inspired by 3x-ui, but its configuration model follows Mihomo's native YAML format rather than Xray JSON.

The panel lets you manage listeners, clients, Mihomo outbounds, routing rules, subscriptions and subscription templates, WARP and VPNGate egress, traffic statistics, and multiple peer panels from one browser interface.

> [!IMPORTANT]
> Use m-ui only on servers and networks that you own or are authorized to administer. Proxy software must be used in accordance with local law, provider terms, and the policies of the services you access.

![m-ui overview](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/en/dashboard.png)

## Features

### Panel and Mihomo management

* Responsive web panel with three themes: shadcn (default), Material Design 3 and Apple-style Liquid Glass
* Interface in 11 languages: English, Simplified Chinese, Traditional Chinese, Japanese, Russian, Persian, Vietnamese, Spanish, Turkish, Ukrainian and Brazilian Portuguese
* Dashboard with CPU, memory, disk, uptime, traffic, connection, and Mihomo status information
* Native Mihomo YAML generation and validation
* Mihomo starts automatically with the panel; start, stop, restart, test, and inspect it from the dashboard
* Mihomo release switching from the official MetaCubeX GitHub releases
* GeoIP, GeoSite, and MetaDB updates
* Configuration preview and download
* Full backup and restore: settings, inbounds, Multi-control identity (opt-in), cross-panel cache, subscription templates, and client devices
* One-click migration from 3x-ui (v2.9.3–v3.10.2) or Xray: import `x-ui.db` or `config.json`; inbounds, clients with their quotas, expiry and traffic, outbounds, balancers, and routing rules are added next to what the panel already has, and a downloadable conversion log lists anything Mihomo cannot do

### Inbounds and clients

* Mixed, HTTP, SOCKS, Shadowsocks, Snell, VMess, VLESS, Trojan, Hysteria2, TUIC, AnyTLS, Mieru, Sudoku, ShadowQuic, TrustTunnel, Naive, and Hysteria2 Realm listeners
* Per-client credentials, traffic quotas, expiry dates, traffic reset schedules, auto-renewal on expiry, enable/disable state, and online information
* Client share links, QR codes, and subscription tokens
* Protocol-aware TLS, Reality, ShadowTLS, RestTLS, TLSMirror, XHTTP, KCP, and obfuscation fields
* Import inbounds from Mihomo listener YAML, and export individual inbounds
* Inbound-level and client-level traffic limits and expiry, shown in the Inbounds table

### Mihomo Settings

* Basics page for routing mode, IP preference, IPv6, concurrent TCP dialing, unified delay, traffic sampling, and logs
* Outbound proxy nodes (including Snell, Naive, WireGuard, and OpenVPN) and policy groups
* Subscription sources: the server's outbounds can use the nodes of a subscription link; `select` groups switch nodes from the panel
* YAML editor and Mihomo sharing-link conversion for outbound import
* Ordered Routing Rules with Mihomo rule types and targets, including `AND` rules that combine several conditions
* Cloudflare WARP account registration and WireGuard outbound generation
* VPNGate residential egress by country and ISP

### Subscriptions

* Browser subscription page at a tokenized URL, with one-click import into Clash Caesar
* Subscription templates: every subscription is a complete client profile built from the built-in China / Russia / Iran template or your own imported Mihomo template, which can be edited and updated from a download link
* Base64 node lists and Mihomo / Clash YAML subscriptions
* Full profiles for Sing-box, Surge, Surfboard, Loon, Quantumult X, Stash, and Egern; node lists for V2Box, V2RayNG, Shadowrocket, and other share-link clients
* Per-Username subscription tokens
* Optional dedicated subscription service port
* Cross-panel subscription aggregation through the peer network

### Multi-control

* Peer-to-peer panel network with no master panel
* 16–32 character lowercase alphanumeric pairing tokens
* Signed Ed25519 node identities and automatic member discovery
* Encrypted inbound synchronization between trusted panels
* Cached cross-panel subscription aggregation
* Client devices: Clash Caesar signs in once and can pull any panel's or the merged subscription through whichever panel it reaches

## Supported operating systems

The one-line installer targets Linux systems using systemd or OpenRC. It has package-manager support for the following families:

| Family | Examples | Service manager |
| --- | --- | --- |
| Debian | Debian, Ubuntu, Linux Mint, Armbian | systemd |
| Red Hat | Fedora, RHEL, CentOS, AlmaLinux, Rocky, Oracle Linux, Amazon Linux | systemd |
| Arch | Arch Linux, Manjaro, Parch Linux | systemd |
| SUSE | openSUSE, SLES | systemd |
| Alpine | Alpine Linux | OpenRC |

Each release also publishes a Windows amd64 build and a Docker image for Linux amd64 (see [Installation](Installation)). The one-line installer, the `m-ui` management command, and VPNGate are Linux-only.

## Supported architectures

| Architecture | Release asset |
| --- | --- |
| Intel/AMD 32-bit | `m-ui-linux-386.tar.gz` |
| Intel/AMD 64-bit | `m-ui-linux-amd64.tar.gz` |
| ARM 64-bit | `m-ui-linux-arm64.tar.gz` |
| ARMv5 | `m-ui-linux-armv5.tar.gz` |
| ARMv6 | `m-ui-linux-armv6.tar.gz` |
| ARMv7 | `m-ui-linux-armv7.tar.gz` |
| IBM Z | `m-ui-linux-s390x.tar.gz` |
| Windows 64-bit | `m-ui-windows-amd64.zip` |
| Docker (Linux amd64) | `ghcr.io/romanovcaesar/m-ui:<tag>` |

## Documentation

* [Installation](Installation)
* [Migrating from 3x-ui](Migrating-from-3x-ui)
* [Panel Configuration](Configuration)
* [Inbounds and Clients](Inbounds)
* [Mihomo Settings](Mihomo-Settings)
* [Subscriptions](Subscriptions)
* [Subscription Templates](Subscription-Templates)
* [Multi-control and Cross-panel Features](Multi-control)
* [Cloudflare WARP](Cloudflare-WARP)
* [VPNGate](VPNGate)
* [Maintenance and Management](Maintenance)
* [API Overview](API)
* [Development and Releases](Development)
* [Common Questions and Problems](Common-questions-and-problems)

## Design notes

m-ui intentionally follows Mihomo instead of attempting to reproduce Xray behavior:

* The generated core configuration is YAML.
* Mihomo's `proxies`, `proxy-groups`, and `rules` are managed as separate concepts.
* Mihomo does not expose every Xray routing primitive; for example, BitTorrent protocol matching is not available and its UI control is disabled.
* WARP is represented as a Mihomo WireGuard outbound. It does not install a system-wide WARP client or change the server's default route.
* NordVPN integration is not included.

## Security reminder

Before exposing a panel publicly, change generated credentials if necessary, use a non-obvious panel path, configure HTTPS, restrict firewall access to the required panel/subscription/inbound ports, and keep m-ui and Mihomo updated. Never publish `data/state.json`, `data/multi-control.json`, panel backups, certificates, private keys, subscription tokens, or pairing tokens.
