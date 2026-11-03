[English](Inbounds) | [简体中文](Inbounds.zh_CN)

## 什么是 Inbound？

Inbound 是 Mihomo 接受 Client 连接的监听器。在 **Inbounds** 页面中，每一行代表一个监听器；当底层 Mihomo 协议支持多用户时，一个监听器可以包含多个 Client 凭据。

![入站列表，展开了其中一个入站的客户端](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/inbounds.png)

## 支持的监听类型

当前 UI 包含：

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
* `hysteria2-realm`

协议、网络或安全模式变化时，表单字段会自动变化。保存前，m-ui 会根据 Mihomo 实际的 listener 模型校验值，再写入 `config.yaml`。

## 创建 Inbound

1. 打开 **Inbounds**。
2. 点击 **Add Inbound（添加 Inbound）**。
3. 选择协议并填写唯一的 Remark、Listen IP 和端口。
4. 配置协议、传输、安全和 Client。
5. 保存 Inbound。
6. 使用 **General Actions → Test Current Config** 测试配置。
7. 重启 Mihomo 使保存的 YAML 生效。

> [!IMPORTANT]
> 保存 Inbound 会更新面板状态并重新生成 YAML，但运行中的 Mihomo 不会自动加载新配置；必须执行 **Restart Mihomo**。

## 常用设置

* **Enabled** 控制是否向 Mihomo 输出该监听器。
* **Remark** 必须唯一，因为 Mihomo 不允许重复的 listener 名称。
* **Listen IP** 通常填写 `0.0.0.0`、`::` 或指定的本地地址。
* **Port** 不能与其他 Inbound、面板、订阅服务或 controller 冲突。
* **Total Flow (GB)** 和 **Duration**（到期时间）设置 Inbound 级别的限制。Inbounds 表格会显示已用流量与上限、到期日期，Inbound 流量用完或已到期时标签变红。用完或到期的 Inbound 不会写入 Mihomo 配置，也不会出现在订阅里。从 v0.3.0 起，如果它在 Mihomo 运行期间用完或到期，m-ui 会立即重启 Mihomo 把它去掉，和停用 Client 的方式一样；之前要等到下次重启才会停掉。
* **UDP**（Mixed / SOCKS）和 **Network**（Shadowsocks / Snell：TCP 或 TCP,UDP）决定 Inbound 是否同时转发 UDP。配置里没写这一项时，Mihomo 会默认给这几种监听器开启 UDP，所以从 v0.2.5 起 m-ui 总是写出 `udp: true` 或 `udp: false`；之前关掉 UDP 实际不生效。其他协议在协议内部承载 UDP，没有这个开关。
* **Traffic Reset** 支持 never、hourly、daily、weekly 和 monthly。每月重置在 **每月重置日**（1–31）执行，遇到天数不够的月份就在当月最后一天执行。重置按面板设置里的时区计算；Inbound 重置会清零这个 Inbound 和它所有 Client 的流量。
* **Description** 是面板元数据，也可能用于生成节点备注。

## Clients

支持多用户的监听器包含 Clients 区域。Client 可以设置 Username/Name、协议凭据、启用状态、流量上限、到期时间，以及首次使用后开始计时等选项。

从 v0.3.0 起，每个 Client 还可以有自己的周期：

* **流量重置**：按每小时、每天、每周（周一 00:00）或每月的 **每月重置日** 清零这个 Client 的已用流量。它和 Inbound 自己的重置互不影响：两者都设置时各按各的周期执行。流量用完的 Client 重置后立刻可以重新连接。已禁用的 Client 不会被重置。
* **到期自动续期**：Client 到期时自动延长。**按天数** 在到期时间上加 N 天，**每月** 顺延到下个月的指定日期，**每周** 顺延到下一个指定的星期几（00:00）。每次续期都会清零本期流量，累计流量保留。**最多续期次数** 限制续期的次数（留空表示不限），标签上会显示已经续期了几次。面板停机期间错过的周期，会在重新启动后补上。

新设置或修改过的周期从保存那一刻开始计算，所以给老 Client 打开每日重置不会马上清零它的流量。重置或续期让某个 Client（或 Inbound）恢复可用时，m-ui 会重启 Mihomo，让监听器重新接受它。

有效的订阅 Username 优先使用 Client 的 Username，没有时使用 Name。不同 Inbound 中相同 Username 的 Client 会被聚合到同一个订阅中。

![编辑客户端：配额、到期、流量重置与自动续期](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/client-edit.png)

### 单密钥监听器

有些 Mihomo listener 只有一个密钥，而不是独立认证的用户列表。同步时 m-ui 只为这些 Inbound 显示一个有效的 Client 单元格。典型例子包括 Shadowsocks、Snell 和 Sudoku。

对于 Shadowsocks，核心校验的是监听器唯一密码；同一个 listener 的多个面板 Client 元数据不能让 Mihomo 强制执行多组密码。对于 Snell，PSK 保存在唯一 Client 中，并且必须显式填写 Client 版本，因为 Mihomo 的 Client 和 listener 默认版本不同。

## 安全和传输

根据协议，编辑器可能提供：

* TLS 证书和私钥路径
* Client 证书认证
* ECH key
* Reality 目标、Server Names、密钥对、Short IDs、指纹和 SpiderX
* WebSocket 和 gRPC 传输
* XHTTP、mKCP 和 Mekya 设置
* ShadowTLS、RestTLS、TLSMirror、JLS 和 Trojan SS 扩展
* Hysteria2 和 TUIC QUIC 参数
* AnyTLS padding scheme

只有当前 Mihomo listener 支持的选项才会输出到核心。有些字段（例如用于分享链接的 SNI，或协议 Client 侧的 `allow-insecure`）可能保留在面板元数据中，但不会作为不支持的 server 选项写入核心。

## 流量和在线状态

Inbounds 页面显示总上传/下载、使用量、Inbound 数、Client 数和在线指示。Inbound 和 Client 的配额限制以及流量统计始终开启：流量用完或到期的 Inbound / Client 会在几秒内被停用，重置或续期后恢复可用的会被重新放行。流量按 Mihomo 采样，因此很短的连接可能不会出现在按出站分类的统计中。**mieru** Inbound 的每 Client 流量统计需要 Mihomo 1.19.32 或更新版本，旧内核不会上报 mieru 的用户名。

## 行操作

根据项目类型，行菜单可以编辑、复制/导出链接、导出 JSON、重置流量、启用/禁用和删除。某些协议没有可用的分享链接表示时，不会生成无效链接。

## General Actions

* **Import an Inbound**：粘贴一个用 YAML 写的 Mihomo listener 导入，也接受单元素数组或 `listeners` 数组。
* **Export All URLs**：导出可用的分享链接。
* **Export All Subscriptions**：列出每个 Username 的普通订阅地址。
* **Export All Subscriptions (Cross Panel)**：打开跨面板聚合窗口。
* **Test Current Config**：请求 Mihomo 校验生成的 YAML。
* **Reset All Inbounds Traffic**：清空 Inbound 计数。
* **Reset All Clients Traffic**：清空 Client 计数。
* **Sync Inbound**：将选定的 Inbound/Client 组合发送到可信的对等面板。
* **Delete Depleted Clients**：删除流量或到期限制已耗尽的 Client。

破坏性操作会要求确认。批量删除或重大修改前请先下载备份。

## 同步时的证书迁移

Sync Inbound 会读取来源面板引用的证书、私钥和 Client CA 文件，通过加密的对等会话传输 PEM 内容。它不会假设目标服务器存在相同路径。监听地址、伪装目标和出站名称等机器相关值仍要求目标环境兼容。
