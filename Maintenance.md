[English](Maintenance) | [简体中文](Maintenance.zh_CN)

## Management commands

The Linux installer places the management script at `/usr/local/bin/m-ui`.

```text
m-ui                     Interactive menu
m-ui start               Start the service
m-ui stop                Stop the service
m-ui restart             Restart the service
m-ui status              Show service status
m-ui logs                Show recent logs
m-ui settings            Print CLI settings
m-ui configure           Interactively change panel port/path/credentials
m-ui set-port PORT       Change the panel port
m-ui update              Download and install the latest m-ui release
m-ui update-menu         Refresh the management script
m-ui ssl                 TLS certificate management menu
m-ui reset-credentials   Generate or set credentials
m-ui reset-path          Generate a new panel path
m-ui disable-2fa         Turn two-factor sign-in off
m-ui clear-logs          Clear journal/OpenRC log output
m-ui enable              Enable boot autostart
m-ui disable             Disable boot autostart
m-ui uninstall           Remove the service and optionally data
m-ui version             Print the embedded m-ui version
m-ui --lang <code>       Set the menu language (persisted)
```

The menu speaks the same 11 languages as the panel. `m-ui --lang zh-cn` switches to Simplified Chinese and remembers the choice; `m-ui --lang` alone lists the codes (`en`, `zh-CN`, `zh-TW`, `ja`, `ru`, `fa`, `vi`, `es`, `tr`, `uk`, `pt-BR`). The default is English, and the installer itself stays in English. Run `m-ui update-menu` to get the latest menu script.

## systemd

```bash
systemctl status m-ui
journalctl -u m-ui -e --no-pager
systemctl restart m-ui
```

The service uses `/usr/local/m-ui` as its working directory, starts `/usr/local/m-ui/m-ui`, restarts on failure, and runs with a restrictive umask.

## OpenRC

```bash
rc-service m-ui status
rc-service m-ui restart
tail -n 200 /var/log/m-ui.log
```

## Mihomo core lifecycle

The panel and Mihomo are separate processes. m-ui starts Mihomo automatically when the panel starts. Use the dashboard or core actions to start, stop, or restart Mihomo. Restarting m-ui rebuilds the panel listeners.

Since v0.4.0:

* Saved changes are applied to the running core without a restart. Inbounds and clients you did not change keep their connections.
* If applying a change would drop connections in use, m-ui asks first. Choose **Later** and the change stays saved; the banner **Changes waiting** keeps the **Apply now** button.
* Every configuration is tested before it replaces a running one. If Mihomo refuses it, the old one keeps running and the panel shows the reason.
* A core that exits on its own is started again after 2, 5, 15 and then every 60 seconds. A core you stopped stays stopped.
* Applying without a restart needs Mihomo v1.19.34 or newer. Older cores are restarted, after asking.

When Mihomo fails to start:

1. Open the panel logs.
2. Click **Test Current Config**.
3. Inspect the generated raw YAML.
4. Check that the core path is executable and all ports are free.
5. Correct the error and start Mihomo.

## Backups

Use the dashboard backup action to download a ZIP containing:

* panel state and the generated configuration;
* `multi-control.json` (the peer identity, peers, and pairing token);
* the cross-panel subscription cache;
* the subscription templates;
* the Multi-control client devices and revocations (`client-devices.json`).

TLS certificates are not included; reissue them with `m-ui ssl` after restoring on another server. The backup contains client credentials, UUIDs, passwords, WARP account data, and peer keys. Store it as a secret.

To restore, choose a ZIP created by m-ui. The panel validates settings, inbounds, outbounds, routing rules, WARP data, templates, subscription paths, and ports before replacing anything. The Multi-control identity is only replaced when you check **Also restore the multi-control identity**; see [Multi-control](Multi-control#backup-and-migration). The result lists any warnings, such as a missing certificate or a VPNGate client that still needs installing. The restored configuration is applied like any other change.

Encrypted `.muibak` files from the [automatic Telegram backup](Configuration#automatic-backup) are restored the same way; the panel asks for the backup password.

Independently of panel backups, `m-ui update` snapshots the data directory into `data/backups/` before updating; see [Installation](Installation#updating).

## Geofiles

The core maintenance dialog updates:

```text
GeoIP.dat
GeoSite.dat
geoip.metadb
```

m-ui downloads official MetaCubeX sources with a jsDelivr fallback and checks each file against the `.sha256sum` published next to it; a source with a bad or missing checksum is skipped. All three files are downloaded first while Mihomo keeps running. Mihomo is stopped only to swap them as one set, the previous files are kept as backups, and the core is started again when it was running. If the swap fails, the previous files are put back.

## Updating the Mihomo core

Open the core version dialog, choose a stable release, and confirm. m-ui downloads the matching architecture asset, checks its SHA-256, and test-runs the new executable while the current core keeps running. Only then does it stop Mihomo, swap the binary and start it again, so a failed or cancelled download no longer leaves the core stopped. The replaced binary is kept as `<core>.backup-<time>`; only the two newest backups are kept.

The panel does not silently update to prerelease versions. Test a new core with **Test Current Config** and inspect logs after switching.

## Disk usage and logs

Panel logs are held in memory up to the configured Log Buffer Size. Mihomo stdout/stderr is handled by the service manager. If disk usage grows:

```bash
du -sh /usr/local/m-ui/data
journalctl --disk-usage
```

Rotate or vacuum systemd journals according to your host policy. `m-ui clear-logs` clears journal retention or truncates the OpenRC log file; it does not delete state, YAML, geofiles, or backups.

## Safe update procedure

1. Download a backup from the panel. `m-ui update` also takes an automatic snapshot.
2. Record the current m-ui and Mihomo versions.
3. Run `m-ui update`.
4. Check `m-ui status` and the panel logs.
5. Run **Test Current Config**.
6. Verify one normal subscription and one Clash subscription.
7. For a peer network, repeat on all panels before using new sync features.
