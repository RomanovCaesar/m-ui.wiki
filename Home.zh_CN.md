[English](Home) | [简体中文](Home.zh_CN)

<p align="center">
  <img src="https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/m-ui_logo.png" alt="m-ui logo" width="420">
</p>

# m-ui

<p align="center">
  <strong>面向 Linux 代理服务器的 Mihomo 管理面板</strong>
</p>

## 这是什么？

**m-ui** 是一个用于管理 [Mihomo](https://github.com/MetaCubeX/mihomo) 的开源 Web 控制面板。它的布局和操作流程参考 3x-ui，但配置模型遵循 Mihomo 原生 YAML，而不是 Xray JSON。

你可以通过浏览器管理监听入口、客户端、Mihomo 出站、路由规则、订阅与订阅模版、WARP 和 VPNGate 出口、流量统计，以及由多个对等面板组成的联机网络。

> [!IMPORTANT]
> 请仅在你拥有或获授权管理的服务器和网络上使用 m-ui。使用代理软件时必须遵守所在地法律、上游服务商条款，以及所访问服务的使用政策。

![m-ui 仪表盘](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/dashboard.png)

## 功能

### 面板与 Mihomo 管理

* 响应式 Web 面板，提供 shadcn（默认）、Material Design 3 和 Apple 风格液态玻璃（Liquid Glass）三种主题
* 界面支持 11 种语言：简体中文、繁體中文、English、日本語、Русский、فارسی、Tiếng Việt、Español、Türkçe、Українська、Português (Brasil)
* 展示 CPU、内存、磁盘、运行时间、流量、连接和 Mihomo 状态的仪表盘
* 生成并校验 Mihomo 原生 YAML
* 面板启动时自动启动 Mihomo，可在仪表盘启动、停止、重启、测试和检查核心
* 从 MetaCubeX 官方 GitHub Releases 切换 Mihomo 版本
* 更新 GeoIP、GeoSite 和 MetaDB
* 配置预览和下载
* 完整备份与恢复：设置、Inbound、Multi-control 身份（可选恢复）、跨面板缓存、订阅模版和客户端设备
* 从 3x-ui（v2.9.3–v3.10.2）或 Xray 一键迁移：导入 `x-ui.db` 或 `config.json`，入站、带限额/到期/流量的客户端、出站、负载均衡和路由规则都会加到面板现有内容旁边；Mihomo 做不到的部分写进可下载的转换日志

### Inbounds 与 Clients

* 支持 Mixed、HTTP、SOCKS、Shadowsocks、Snell、VMess、VLESS、Trojan、Hysteria2、TUIC、AnyTLS、Mieru、Sudoku、ShadowQuic、TrustTunnel、Naive 和 Hysteria2 Realm listeners
* 每 Client 认证信息、流量配额、到期时间、流量重置周期、到期自动续期、启用状态和在线信息
* Client 分享链接、二维码和订阅 token
* 根据协议显示 TLS、Reality、ShadowTLS、RestTLS、TLSMirror、XHTTP、KCP 和混淆字段
* 通过 Mihomo listener YAML 导入 Inbound，导出单个 Inbound
* Inbound 级和 Client 级的流量上限与到期时间，并在 Inbounds 表格中显示

### Mihomo Settings

* Basics：路由模式、IP 偏好、IPv6、TCP 并发、统一延迟、流量采样和日志
* Outbounds：代理节点（包括 Snell、Naive、WireGuard、OpenVPN）和策略组
* 订阅源：服务器出站可以使用订阅链接里的节点；`select` 策略组可以在面板里切换节点
* Outbound YAML 编辑器和 Mihomo 分享链接转换
* 按顺序执行、使用 Mihomo 原生规则类型和目标的 Routing Rules，支持组合多个条件的 `AND` 规则
* Cloudflare WARP 账户注册和 WireGuard 出站生成
* 按国家和运营商选择的 VPNGate 家宽出口

### 订阅

* 使用 token 地址打开的浏览器订阅页，可一键导入 Clash Caesar
* 订阅模版：每个订阅都是完整的客户端配置，可使用内置的中国 / 俄国 / 伊朗模版，也可导入自己的 Mihomo 模版；导入的模版可以编辑，也可以从下载链接更新
* Base64 节点列表和 Mihomo/Clash YAML 订阅
* 为 Sing-box、Surge、Surfboard、Loon、Quantumult X、Stash、Egern 生成完整配置；为 V2Box、V2RayNG、Shadowrocket 等分享链接类客户端提供节点列表
* 每 Username 独立的订阅 token
* 可选的专用订阅服务端口
* 通过对等网络聚合跨面板订阅

### Multi-control

* 无主控/被控之分的 P2P 面板网络
* 16–32 位小写字母和数字混合的配对 token
* Ed25519 签名身份和成员自动发现
* 在可信面板之间加密同步 Inbound
* 带远端缓存的跨面板订阅聚合
* 客户端设备：Clash Caesar 登录一次，就能通过任何一个能连上的面板拉取任意面板的订阅或融合订阅

## 支持的操作系统

一键安装脚本面向使用 systemd 或 OpenRC 的 Linux，并支持下列发行版系列的包管理器：

| 系列 | 示例 | 服务管理器 |
| --- | --- | --- |
| Debian | Debian、Ubuntu、Linux Mint、Armbian | systemd |
| Red Hat | Fedora、RHEL、CentOS、AlmaLinux、Rocky、Oracle Linux、Amazon Linux | systemd |
| Arch | Arch Linux、Manjaro、Parch Linux | systemd |
| SUSE | openSUSE、SLES | systemd |
| Alpine | Alpine Linux | OpenRC |

每个版本还会发布 Windows amd64 版本和面向 Linux amd64 的 Docker 镜像（见[安装](Installation.zh_CN)）。一键安装脚本、`m-ui` 管理命令和 VPNGate 仅支持 Linux。

## 支持的架构

| 架构 | Release 文件 |
| --- | --- |
| Intel/AMD 32 位 | `m-ui-linux-386.tar.gz` |
| Intel/AMD 64 位 | `m-ui-linux-amd64.tar.gz` |
| ARM 64 位 | `m-ui-linux-arm64.tar.gz` |
| ARMv5 | `m-ui-linux-armv5.tar.gz` |
| ARMv6 | `m-ui-linux-armv6.tar.gz` |
| ARMv7 | `m-ui-linux-armv7.tar.gz` |
| IBM Z | `m-ui-linux-s390x.tar.gz` |
| Windows 64 位 | `m-ui-windows-amd64.zip` |
| Docker（Linux amd64） | `ghcr.io/romanovcaesar/m-ui:<tag>` |

## 文档

* [安装](Installation.zh_CN)
* [从 3x-ui 迁移](Migrating-from-3x-ui.zh_CN)
* [面板设置](Configuration.zh_CN)
* [Inbounds 与 Clients](Inbounds.zh_CN)
* [Mihomo Settings](Mihomo-Settings.zh_CN)
* [订阅](Subscriptions.zh_CN)
* [订阅模版](Subscription-Templates.zh_CN)
* [Multi-control 与跨面板功能](Multi-control.zh_CN)
* [Cloudflare WARP](Cloudflare-WARP.zh_CN)
* [VPNGate](VPNGate.zh_CN)
* [维护与管理](Maintenance.zh_CN)
* [API 概览](API.zh_CN)
* [开发与发布](Development.zh_CN)
* [常见问题与故障排查](Common-questions-and-problems.zh_CN)

## 设计说明

m-ui 遵循 Mihomo 的实际模型，而不是强行复刻 Xray 行为：

* 生成的核心配置使用 YAML。
* Mihomo 的 `proxies`、`proxy-groups` 和 `rules` 按独立概念管理。
* Mihomo 不具备 Xray 的所有路由能力。例如它没有 BitTorrent 协议匹配，因此相关 UI 开关保持禁用。
* WARP 表示为 Mihomo WireGuard 出站，不安装系统级 WARP 客户端，也不会改变服务器默认路由。
* 不包含 NordVPN 集成。

## 安全提醒

将面板暴露到公网前，请使用高强度凭据和难以猜测的面板路径，配置 HTTPS，只开放必要的面板、订阅和 Inbound 端口，并及时更新 m-ui 和 Mihomo。切勿公开 `data/state.json`、`data/multi-control.json`、面板备份、证书、私钥、订阅 token 或配对 token。
