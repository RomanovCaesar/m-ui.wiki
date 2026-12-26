[English](Maintenance) | [简体中文](Maintenance.zh_CN)

## 管理命令

Linux 安装器将管理脚本放在 `/usr/local/bin/m-ui`。

```text
m-ui                     打开交互式管理菜单
m-ui start               启动服务
m-ui stop                停止服务
m-ui restart             重启服务
m-ui status              查看服务状态
m-ui logs                查看近期日志
m-ui settings            打印 CLI 设置
m-ui configure           交互修改面板端口、路径和凭据
m-ui set-port PORT       修改面板端口
m-ui update              下载并安装最新 m-ui Release
m-ui update-menu         更新管理脚本
m-ui ssl                 打开 TLS 证书管理菜单
m-ui reset-credentials   设置或生成新凭据
m-ui reset-path          生成新的面板路径
m-ui disable-2fa         关闭两步验证
m-ui clear-logs          清理 journal/OpenRC 日志
m-ui enable              启用开机自启
m-ui disable             关闭开机自启
m-ui uninstall           删除服务并选择是否删除数据
m-ui version             打印 m-ui 内嵌版本号
m-ui --lang <代码>       设置菜单语言（会记住）
```

管理菜单支持和面板相同的 11 种语言。`m-ui --lang zh-cn` 切换到简体中文并记住选择；只输入 `m-ui --lang` 会列出全部语言代码（`en`、`zh-CN`、`zh-TW`、`ja`、`ru`、`fa`、`vi`、`es`、`tr`、`uk`、`pt-BR`）。默认是英文，安装脚本本身保持英文。执行 `m-ui update-menu` 获取最新的管理脚本。

## systemd

```bash
systemctl status m-ui
journalctl -u m-ui -e --no-pager
systemctl restart m-ui
```

服务默认以 `/usr/local/m-ui` 为工作目录，启动 `/usr/local/m-ui/m-ui`，失败后自动重启，并使用严格的 umask。

## OpenRC

```bash
rc-service m-ui status
rc-service m-ui restart
tail -n 200 /var/log/m-ui.log
```

## Mihomo 核心生命周期

面板和 Mihomo 是两个独立进程。面板启动时会自动启动 Mihomo；也可以使用仪表盘或核心操作启动、停止和重启 Mihomo。重启 m-ui 会重建面板监听器。

从 v0.4.0 起：

* 保存的更改会直接应用到运行中的核心，不用重启。没有改动的 Inbound 和 Client 不会断线。
* 如果应用更改会断开正在使用的连接，m-ui 会先询问。选择**稍后**时更改仍然保存着，页面上方的**有更改尚未应用**会一直提供**立即应用**按钮。
* 新配置会先经过测试，再替换运行中的配置。Mihomo 不接受时，旧配置继续运行，面板会显示原因。
* 核心意外退出后，会在 2、5、15 秒后自动重新启动，之后每 60 秒重试。你手动停止的核心不会被拉起。
* 不重启直接应用需要 Mihomo v1.19.34 或更高版本。更旧的核心会在询问后重启。

Mihomo 启动失败时：

1. 打开面板日志。
2. 点击 **Test Current Config**。
3. 检查生成的原始 YAML。
4. 确认核心路径可执行，并且全部端口没有冲突。
5. 修正后启动 Mihomo。

## 备份

使用仪表盘的备份功能下载 ZIP，内容包括：

* 面板状态和生成的配置；
* `multi-control.json`（Peer 身份、Peer 列表和配对 token）；
* 跨面板订阅缓存；
* 订阅模版；
* Multi-control 客户端设备和吊销名单（`client-devices.json`）。

TLS 证书不在备份里，恢复到其他服务器后请用 `m-ui ssl` 重新申请。备份包含 Client 凭据、UUID、密码、WARP 账户数据和 Peer 密钥，必须作为敏感文件保存。

恢复时应选择由 m-ui 生成的 ZIP。面板会先校验 Settings、Inbounds、Outbounds、Routing Rules、WARP 数据、模版、订阅路径和端口，再替换数据。只有勾选 **同时恢复 Multi-control 身份** 时才会替换联机身份，详见 [Multi-control](Multi-control.zh_CN#备份与迁移)。恢复结果会列出需要注意的事项，例如证书缺失或 VPNGate 客户端尚未安装。恢复后的配置会像其他更改一样自动应用。

[Telegram 自动备份](Configuration.zh_CN#自动备份)产生的加密 `.muibak` 文件也在这里恢复，面板会要求输入备份密码。

除面板备份外，`m-ui update` 在更新前也会把数据目录快照到 `data/backups/`，见[安装](Installation.zh_CN#更新)。

## Geofiles

核心维护窗口会更新：

```text
GeoIP.dat
GeoSite.dat
geoip.metadb
```

m-ui 从 MetaCubeX 官方地址下载，并使用 jsDelivr 作为备用线路；每个文件都会对照旁边公布的 `.sha256sum` 校验，校验失败或拿不到校验文件的线路会被跳过。三个文件会在 Mihomo 继续运行时先全部下载好，只在整组替换时才停止 Mihomo，旧文件保留为备份，核心原本在运行就重新启动。替换失败时会换回旧文件。

## 更新 Mihomo 核心

打开核心版本窗口，选择稳定版本并确认。m-ui 会下载匹配当前架构的产物、核对 SHA-256，并在当前核心继续运行时试运行新的可执行文件。之后才停止 Mihomo、替换文件并重新启动，所以下载失败或中途取消都不会再让核心停着。被替换的文件保留为 `<核心>.backup-<时间>`，只保留最新的两个。

面板不会自动选择 prerelease。切换后应使用 **Test Current Config** 并查看日志。

## 磁盘占用和日志

面板只在内存中保留 Log Buffer Size 指定的最近日志；Mihomo stdout/stderr 由服务管理器处理。磁盘增长时检查：

```bash
du -sh /usr/local/m-ui/data
journalctl --disk-usage
```

根据服务器策略轮换或压缩 systemd journal。`m-ui clear-logs` 清理 journal 保留内容或截断 OpenRC 日志文件，不会删除状态、YAML、Geofile 或备份。

## 安全更新流程

1. 从面板下载备份；`m-ui update` 也会自动做一次快照。
2. 记录当前 m-ui 和 Mihomo 版本。
3. 运行 `m-ui update`。
4. 检查 `m-ui status` 和面板日志。
5. 运行 **Test Current Config**。
6. 验证一个普通订阅和一个 Clash 订阅。
7. P2P 网络中的所有面板都应升级后再使用新增同步功能。
