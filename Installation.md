[English](Installation) | [简体中文](Installation.zh_CN)

## Install in one line (recommended)

Run the installer as `root` on a supported Linux server:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/install.sh)
```

The installer detects the CPU architecture, downloads the matching m-ui Release archive, installs a Mihomo core, creates a service, and prints the access URL and credentials.

> [!CAUTION]
> Save the generated credentials immediately. The installer prints the generated password only during installation or when you explicitly reset it.

## Generated defaults

When values are omitted, the installer generates:

* An unused five-digit panel port
* A 16-character mixed-case alphanumeric panel path
* A 14-character mixed-case alphanumeric username
* A 16-character mixed-case alphanumeric password

Every generated value contains at least one uppercase letter, one lowercase letter, and one digit.

## Explicit installation options

```bash
bash <(curl -Ls https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/install.sh) \
  --port 34567 \
  --path MyPanelA1b2C3d4 \
  --username AdminUserA1234 \
  --password 'ChangeThisA12345'
```

Useful options:

| Option | Description |
| --- | --- |
| `--port PORT` | Panel port, from 1 to 65535. Without it, a free five-digit port is selected. |
| `--path PATH` | Panel URI path. URL-safe segments are accepted; `/` serves the panel at the root. |
| `--username NAME` | Administrator username. |
| `--password PASSWORD` | Administrator password. |
| `--listen-ip IP` | Bind address; default is `0.0.0.0` for the installer. |
| `--version TAG` | Install a specific m-ui Release, such as `v0.1.0`. |
| `--update` | Upgrade m-ui while preserving data and settings. |
| `--mihomo-version TAG` | Install a specific Mihomo Release. |
| `--update-mihomo` | Replace an existing Mihomo core. |
| `--skip-mihomo` | Do not download a Mihomo core. |
| `--no-ssl` | Skip the interactive TLS prompt. |
| `--ssl-domain DOMAIN` | Issue and configure a Let's Encrypt domain certificate. |
| `--ssl-ip ADDRESS` | Issue and configure a short-lived Let's Encrypt IPv4 certificate. |
| `--cert FILE --key FILE` | Configure an existing certificate pair. |
| `--ssl-menu` | Run TLS configuration against an existing installation. |
| `--no-backup` | Do not snapshot the data directory before updating. |
| `--backup-keep N` | Number of update snapshots to keep, 1–50 (default 3). |

## Installation paths

The default installation uses:

```text
/usr/local/m-ui/m-ui       m-ui executable
/usr/local/m-ui/mihomo     Mihomo executable
/usr/local/m-ui/data       state, YAML, geofiles, and caches
/usr/local/bin/m-ui        management command
```

The installer installs `/etc/systemd/system/m-ui.service` on systemd systems or `/etc/init.d/m-ui` on OpenRC systems. Use `MUI_INSTALL_DIR` to choose another installation directory:

```bash
MUI_INSTALL_DIR=/opt/m-ui bash <(curl -Ls https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/install.sh)
```

The service and management script paths are rewritten automatically for a custom directory.

## TLS during installation

The first interactive installation offers:

1. Let's Encrypt domain certificate using HTTP-01
2. Let's Encrypt short-lived IPv4 certificate
3. An existing certificate and private key
4. Skip for now

Domain and IP certificates are managed through `/root/.acme.sh` and copied to `/root/cert/`. If the installed certificate file contains only the leaf certificate, the installer replaces it with acme.sh's `fullchain.cer`, because Mihomo Party, FlClash, and similar clients reject a chain without the intermediate. The panel is configured to use those paths and the acme.sh reload command restarts m-ui after renewal. HTTP-01 requires the challenge port to be reachable from the Internet; if the provider blocks port 80, use the Cloudflare DNS method described in [Cloudflare WARP](Cloudflare-WARP#cloudflare-dns-certificates).

## Docker

The Docker image targets Linux amd64 and contains m-ui plus a pinned, SHA-256-verified Mihomo core. The supplied Compose file uses host networking, so inbound ports added in the panel work immediately without a Docker port mapping for each one.

```bash
git clone https://github.com/RomanovCaesar/m-ui.git
cd m-ui
cp .env.example .env
docker compose up -d --build
docker compose logs m-ui
```

If `MUI_PASSWORD` and `MUI_PATH` are empty, the first start generates both and prints the URL, username, and password once in the container log. Set them in `.env` before the first start if you want explicit values. These initialization variables are ignored once `state.json` exists; change settings in the panel afterwards.

Tagged releases publish `ghcr.io/romanovcaesar/m-ui:<tag>`, and stable tags also update `latest`. To use the published image instead of building locally:

```bash
docker compose pull
docker compose up -d
```

* State and the panel-updatable Mihomo core live in the `m-ui-data` and `m-ui-core` volumes, which survive normal upgrades. Never run `docker compose down -v` unless you want to delete all panel data and the installed core.
* The default panel port is `2053`. Firewall rules still have to allow every port that should be reachable.
* TUN inbounds additionally need `/dev/net/tun` and `NET_ADMIN`; uncomment the prepared `cap_add` and `devices` sections only when you use TUN.

Useful commands:

```bash
docker compose logs -f m-ui
docker compose restart m-ui
docker compose run --rm m-ui version
docker compose run --rm m-ui settings --data-dir /opt/m-ui/data
```

## Windows

Download `m-ui-windows-amd64.zip` from the Releases page and run `m-ui.exe`. It stores its data in a `data` folder next to the executable and, on first start, listens on `127.0.0.1:2053` with the account `admin` / `admin`. Change the credentials immediately. VPNGate and the `m-ui` shell management command are not available on Windows.

## Updating

Update m-ui and keep all application data:

```bash
m-ui update
```

The installer also supports an explicit version:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/install.sh) \
  --version v0.1.0 \
  --update
```

Existing Mihomo binaries are preserved by default. Use `m-ui update --update-mihomo` when you explicitly want to replace the core.

Before updating, the installer snapshots the files the panel cannot regenerate (`state.json`, `config.yaml`, `multi-control.json`, `cross-panel-subscriptions.json`, `sub-templates.json`, and `client-devices.json`) into `data/backups/m-ui-data-<time>.tar.gz`. It keeps the newest 3 snapshots; change this with `--backup-keep N` or skip the snapshot with `--no-backup`. Geo databases and logs are not included.

## Firewall checklist

Open only the ports you need:

* SSH
* The panel port
* The dedicated subscription port, if configured
* Each Mihomo inbound port

For example, with UFW:

```bash
sudo ufw allow 22/tcp
sudo ufw allow <panel-port>/tcp
sudo ufw allow <subscription-port>/tcp
sudo ufw allow <inbound-port>/tcp
sudo ufw allow <inbound-port>/udp
sudo ufw enable
```

Do not expose the Mihomo external controller port to the public Internet.

## Uninstall

Run the management command:

```bash
m-ui uninstall
```

The script stops and disables the service, removes the service definition and management symlink, and asks whether to delete `/usr/local/m-ui` and its data. Keep the data directory if you may reinstall or need a backup.
