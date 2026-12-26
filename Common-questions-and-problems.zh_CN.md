[English](Common-questions-and-problems) | [简体中文](Common-questions-and-problems.zh_CN)

> [!NOTE]
> 本页优先处理 m-ui 特有问题。一般 Linux、网络、防火墙、DNS 和 SSH 问题还应参考你的发行版文档。

## 1. 安装后打不开面板

检查服务和设置：

```bash
m-ui status
m-ui settings
m-ui logs
```

确认防火墙允许面板端口，并且 URL 包含安装时生成的 URI 路径。启用 HTTPS 时要使用 `https://`，并检查证书路径。

如果面板只监听 loopback，在 **Panel Settings → General → Listen IP** 填写目标网卡地址，然后重启 m-ui。

## 2. 忘记管理员密码

在服务器上运行：

```bash
m-ui reset-credentials
```

设置新的用户名/密码，或留空让程序生成随机值。请保存终端输出。

## 3. 修改面板路径后被锁在外面

路径修改后旧 URL 会失效。运行 `m-ui settings` 查看当前路径；输出包含开头和结尾的 `/`。

## 4. 浏览器提示证书错误

确认使用的主机名被证书覆盖，并且证书和私钥都已配置。ACME 证书可以通过 `m-ui ssl list` 查看；使用 `m-ui ssl set` 应用已有证书后重启 m-ui。如果 TLS 在 Nginx/Caddy 终止，请在代理中配置证书并转发 `X-Forwarded-Proto`。

## 5. 上游封锁了 80 端口

不要使用 HTTP-01，改用 Cloudflare DNS 验证：

```bash
m-ui ssl cloudflare
```

域名必须由 Cloudflare DNS 托管。推荐使用限制到目标 Zone、具有 `Zone:DNS:Edit` 和 `Zone:Zone:Read` 的 API Token。

## 6. Mihomo 无法启动

先点击 **Test Current Config**，查看原始 YAML 和 `m-ui logs`。常见原因包括：

* Inbound 名称重复
* 端口已被面板、API、订阅服务或其他 Inbound 使用
* Outbound group 引用了不存在的 proxy
* WARP 规则没有有效 WARP WireGuard Outbound
* TLS/Reality 密钥材料无效
* 核心路径不可执行

## 7. 修改 Inbound 后 Mihomo 行为没变

从 v0.4.0 起，保存的更改会在一秒内自动生效，不用重启 Mihomo。如果应用更改会断开正在使用的连接，m-ui 会先询问；在你同意之前，页面上方会显示**有更改尚未应用**和**立即应用**按钮。Mihomo 不接受新配置时，旧配置继续运行，面板会显示错误原因。详见[Mihomo 核心生命周期](Maintenance.zh_CN#mihomo-核心生命周期)。

## 8. YAML 编辑器拒绝 Outbound

确认 YAML 包含名称和有效 Mihomo 类型。编辑器支持单个节点、数组以及 `proxies`/`proxy-groups` 文档。Form/YAML 之间切换不会应用未完成草稿，只有 Apply/Save 时才校验。

分享链接转换在本地完成，不会拉取远程订阅 URL；请确认链接 scheme 在转换器中受支持。

## 9. WARP 注册失败

WARP 注册使用 Cloudflare consumer API。检查 DNS、服务器公网访问和面板日志。如果账户已经存在但没有 Outbound，打开 WARP 窗口点击 **Add Outbound**，然后保存。

## 10. 订阅 URL 返回 404

检查：

* URL 使用当前 Subscription Path
* Username token 没有被重新生成
* 对应客户端转换已开启
* Client 仍存在于至少一个启用的 Inbound 中
* 专用订阅端口可以被访问

普通浏览器页面不需要客户端后缀；只有 Mihomo/Clash YAML 才追加 `/clash`。

## 11. 专用订阅端口无法使用

该端口不能与面板、API、mixed 或 Inbound 端口冲突。应在防火墙和反向代理中开放。专用订阅监听器只提供订阅；面板登录和 Multi-control 仍在面板端口。

## 12. Multi-control 配对失败

确认：

* 两个面板都配置了 Local Node Address
* 目标 endpoint 只有协议、主机/IP 和面板端口
* 配对 token 是 16–32 位小写字母和数字，并同时含字母和数字
* 云安全组和主机防火墙允许面板之间 TCP 访问
* HTTPS 证书匹配 Peer 主机名
* 反向代理转发 `/_m-ui/peer/v1`
* 所有服务器时间已同步

隐藏面板 URI 路径不属于 Peer endpoint，专用订阅端口不能用于配对。

## 13. Peer 显示离线

查看 Multi-control 中的错误和最后在线时间。离线 Peer 会自动重试，但 m-ui 无法绕过 NAT 或服务商防火墙。Local Node Address 必须能从另一台服务器访问，而不只是本地浏览器能访问。

## 14. Sync Inbound 成功但流量不通

`success` 表示目标已保存 Inbound。目标面板会自动应用；如果会断开正在使用的连接，要在目标面板点**立即应用**。仍然不通时请检查目标端口冲突、Listen IP、证书、Outbound 名称和防火墙。

## 15. 跨面板订阅显示旧节点

跨面板数据本来就有缓存。再次点击 **Pull all inbound information**。Peer 暂时不可用时会保留上一次成功缓存；只有点击 **Clear remote cache** 才会删除全部非本机缓存。

## 16. 反向代理面板正常但 Peer 不工作

将以下路径转发到面板监听器，而不是订阅监听器：

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

后两个只有[客户端设备](Multi-control.zh_CN#客户端设备)才需要。保留 Host 和 forwarded headers，不要在路径前附加隐藏面板路径。

## 17. 面板占用磁盘过多

检查数据和 journal：

```bash
du -sh /usr/local/m-ui/data
journalctl --disk-usage
```

删除过期备份并使用 `m-ui clear-logs` 清理服务日志。服务运行时不要删除 `state.json` 或 `config.yaml`。

## 18. 安装时无法下载 GitHub

安装器使用 GitHub Releases API 和 raw GitHub 文件。检查 DNS、IPv4/IPv6、代理和超时。可以使用 `MUI_BINARY_PATH` 提供本地 m-ui 二进制；除非使用 `--skip-mihomo`，否则仍需准备兼容的 Mihomo 核心。

## 19. 更新了管理脚本但程序没更新

`m-ui update-menu` 只更新 Shell 管理脚本；使用 `m-ui update` 才会下载新的 m-ui 二进制。

## 20. Mihomo Party 或 FlClash 提示 "unable to verify the first certificate"

面板的证书文件里只有叶子证书。浏览器会自己补下载中间证书，Node.js 和 Go/Dart 写的客户端不会。从 v0.2.2 起，m-ui 会自动补全证书链（依次从 acme.sh 的 `fullchain.cer`、证书同目录的 `ca`/`chain` 文件、AIA 签发者地址查找），补不全时面板会显示警告。请把面板证书指向 `fullchain.pem` 这类完整证书链文件，或用 `m-ui ssl` 重新申请，然后重启面板。

## 21. Clash Mi 显示订阅在 1970-01-01 过期

旧版本对永不过期的订阅发送 `expire=0`，Clash Mi 会把它当成时间戳解析。从 v0.2.2 起改为不发送 `expire`。升级 m-ui 后刷新订阅即可。

## 22. 升级到 v0.2.3 后，Surge / Loon / Quantumult X 订阅不能用了

这些后缀现在返回按[订阅模版](Subscription-Templates.zh_CN)生成的完整配置，不再是节点列表。请按完整配置导入（例如 Surge 的"从 URL 下载配置"），不要作为节点或策略订阅导入到另一份配置里。想要不同的分组或规则，可以在订阅模版页换一个模版或导入自己的模版。

## 23. mieru 客户端不显示流量

mieru Inbound 的每 Client 流量统计需要 Mihomo 1.19.32 或更新版本。旧内核不会上报 mieru 的用户名，所以只能统计 Inbound 总量。请在仪表盘更新核心。

## 24. 设置了 Inbound 总流量，表格里却显示 ∞

v0.2.3 之前，Inbounds 表格的流量和有效期两列一直显示 ∞，但限制本身是生效的。升级 m-ui 后即可看到上限和到期时间。Inbound 的总流量单位是 GB。

## 25. 关掉了 Inbound 的 UDP，UDP 却仍然能用

v0.2.5 之前，在 Mixed、SOCKS、Shadowsocks 或 Snell Inbound 上关闭 UDP 不会生效：除非配置里写了 `udp: false`，Mihomo 默认给这几种监听器开启 UDP，而 m-ui 从不写这一项。升级 m-ui 后，Inbound 会按配置只接受 TCP。如果客户端依赖经由它走 UDP，请重新开启 UDP。

## 26. "导入到 Clash Caesar"按钮没有反应

这个按钮打开的是 `clash-caesar://` 链接，只有那台电脑装了 [Clash Caesar](https://github.com/RomanovCaesar/clash-caesar) 1.0.0 或更新版本才有效。有些浏览器会先询问是否打开应用。在其他设备上，请直接复制 Clash 订阅地址。

## 27. 登录页提示"登录失败次数过多，请稍后再试"

从 v0.2.10 起，同一个 IP 在 10 分钟内登录失败 5 次后，该地址在这个时间窗口内的后续登录都会被拒绝，即使密码正确也一样。等 10 分钟，或者在终端里用 `m-ui reset-credentials` 重置账号密码。放在反向代理后面时，所有访问者共用代理的地址，别人试密码也会把你挡在外面，见[配置](Configuration.zh_CN#反向代理)。

## 28. 升级到 v0.2.10 后，yacd 或 metacubexd 连不上 Mihomo 了

之前所有安装的 controller 都用同一个密钥 `m-ui-local`，并且响应任何网页的跨域请求，所以你打开的任何网站都能控制内核。v0.2.10 给每个安装生成了随机密钥，并且不再响应浏览器的跨域请求，因此浏览器网页版面板无法再连接 controller。m-ui 自己的面板不受影响，因为它是在服务端访问 controller 的。

## 29. 能把 3x-ui 的用户搬到 m-ui 吗？

可以。在仪表盘的**管理**卡片点**导入**，上传 3x-ui 的 `x-ui.db`（v2.9.3 到 v3.10.2）或 Xray 的 `config.json`。用数据库导入会保留每个客户端的限额、到期时间、流量和订阅 ID。导入不会删除或修改面板里已有的内容，Mihomo 做不到的部分都写在可下载的转换日志里。详见[从 3x-ui 迁移](Migrating-from-3x-ui.zh_CN)。

## 30. Mihomo 为什么会自己重启？

从 v0.4.0 起，这种情况应该很少见。Client 用完流量、到期、重置或续期时，m-ui 用路由规则放行或拒绝它们，重新加载规则不会影响其他人的连接。只有这些情况才会重启 Mihomo：

* 内核自己退出了：m-ui 会在 2、5、15 秒后重新启动，之后每 60 秒重试；
* 更改必须重启才能生效（例如更换 controller 地址或内核版本），并且你已经同意；
* 内核低于 v1.19.34，不能安全地热加载。

v0.4.0 之前，每次有 Client 用完、到期、重置或续期，m-ui 都会重启 Mihomo。

面板日志（**仪表盘 → 日志**）里每次都会有一行记录，例如"Inbound … 已到期或耗尽，正在停止它的监听"或"客户端 … 已自动续期至 …"。面板自己的日志会跟随面板语言显示。重启时已有连接会断开，客户端会自动重连。

## 31. 旧版客户端能连接多客户端的 Shadowsocks 入站吗？

可以。只有服务端需要 Mihomo v1.19.34 或更高版本，客户端什么都不用改。实测过：用 Mihomo v1.19.33 当客户端，连接 v1.19.34 的服务端，TCP 和 UDP 都测了，加密方式包括 `2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`aes-256-gcm` 和 `chacha20-ietf-poly1305`。所有启用的客户端都能连上，服务端为每条连接识别出了正确的用户；被停用的客户端、只带服务端 PSK 的连接和错误密码都被拒绝。

* AEAD 加密：客户端只发送自己的密码，任何 Shadowsocks 客户端都能用。
* 2022 AES 加密：客户端密码是 `服务端 PSK:用户 PSK`。Mihomo（Clash Meta）客户端支持这种写法，sing-box 和 Xray 也支持。不认识这种组合密钥的客户端用不了多客户端的 2022 入站，可以给它单独开一个 AEAD 入站或单客户端的 2022 入站。

## 32. 入站提示 "path is not subpath of home directory or SAFE_PATHS"

Mihomo 默认只读取数据目录里的证书文件，所以在 v0.3.7 及更早版本里，使用 `/root/cert/...` 等路径的 TLS 入站（AnyTLS、XHTTP、Trojan、Hysteria2 等）会启动失败。升级到 v0.3.8 后，m-ui 启动 Mihomo 时会自动放行配置里引用的证书文件，不用再复制证书，也不用设置 `SAFE_PATHS`。

如果之前把证书复制到了数据目录，升级后请编辑入站，点**使用面板证书**（或填回原来的路径）并保存。这样证书续期后，Mihomo 会自动加载新证书。Docker 用户需要先把证书目录挂载进容器。

## 33. 手机丢了，输入不了两步验证码

用一个恢复码代替验证码即可，每个恢复码只能用一次。恢复码也没有时，在服务器上执行：

```bash
m-ui disable-2fa
```

如果验证码明明正确却被拒绝，请检查手机和服务器的时间：验证码前后只允许约 30 秒误差。

## 34. 设置了 IP 数限制的 Client 换个设备就连不上

先连上的 IP 会占住名额，直到它 2 分钟没有活动连接才让出。手机从 Wi-Fi 切到移动数据会换 IP，所以限制至少填 2。经过 CDN、反向代理或中转接入时，m-ui 只能看到那台服务器的 IP，请不要给这类 Client 设限制，或者把它的 IP 加到**面板设置 → 常规 → 客户端 IP 数限制 → 信任地址**。

## 35. 如何报告 Bug？

请提供 m-ui 版本、Mihomo 版本、操作系统/架构、脱敏后的错误和最小复现配置。发布前移除密码、UUID、订阅/配对 token、证书、私钥、公网 IP 和域名。
