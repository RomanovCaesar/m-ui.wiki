[English](Configuration) | [简体中文](Configuration.zh_CN)

## Panel Settings 概览

从左侧菜单进入 **Panel Settings（面板设置）**。页面分为 General、Authentication、Subscription、Multi-control 和 Telegram 五个标签。

顶部操作栏包含两个独立操作：

* **Save（保存）**：把设置写入磁盘。
* **Restart Panel（重启面板）**：重建面板监听器，使监听地址、端口、URI 路径和 TLS 证书等设置生效。

> [!IMPORTANT]
> **重启面板**只影响 m-ui 自己。Inbound、Client 和 Mihomo Settings 的修改在保存时就会应用到运行中的 Mihomo；如果会断开正在使用的连接，m-ui 会先询问。

## General

### Remark Model

Remark Model 决定自动生成的节点名称。选择 Inbound、Email/Username 等组成部分和分隔符，预览会在保存前显示最终效果。

### 面板监听地址

* **Listen IP** 是 m-ui 绑定的本地地址。`0.0.0.0` 监听全部 IPv4 网卡；填写具体地址可限制监听范围。
* **Listen Domain** 是生成订阅地址时使用的公网主机名，不是绑定地址。不要包含 `http://`、`https://`、端口或路径。
* **Listen Port** 必须是 1–65535 范围内未被占用的 TCP 端口。
* **URI Path** 将面板放在类似 `/a-long-random-value/` 的 URL 前缀下，必须以 `/` 开头并以 `/` 结尾。

修改面板端口或 URI 路径前，请先保存新的完整地址。重启后，旧浏览器地址将无法继续使用。

### 会话、分页和语言

* **Session Duration** 以分钟为单位，不能少于 60 分钟。每次登录都有独立的会话：退出登录会在服务端作废这个会话，修改用户名或密码会让所有浏览器退出登录。通过 HTTPS 访问时，会话 cookie 带 `Secure` 标记。
* **登录失败**按 IP 地址限制：10 分钟内失败 5 次后，登录页会提示"登录失败次数过多，请稍后再试"，直到时间窗口过去。客户端设备授权页共用同一个限制。放在反向代理后面时，所有访问者共用代理的地址，见[反向代理](#反向代理)。
* **Pagination Size** 控制 Inbounds 表格分页；`0` 表示关闭分页。
* **Language** 支持 11 种语言：简体中文、繁體中文、English、日本語、Русский、فارسی、Tiếng Việt、Español、Türkçe、Українська、Português (Brasil)。切换后立即生效，保存设置时写回服务器。在登录页选的语言，会在登录后成为面板语言。订阅页上选的语言只对该访问者的浏览器生效，不会改变面板语言。波斯语会把面板切换为从右到左排版。
* **面板外观** 决定面板、登录页和订阅页的风格：**shadcn**（默认，从旧版本升级的安装也会用它）、**Material Design 3** 或 **Liquid Glass（液态玻璃）**。它保存在面板设置里，所以所有浏览器和订阅页访客看到的都是同一个主题；保存新主题后页面会重新载入。shadcn 和 Material Design 3 自带字体（Geist、Roboto）和图标（Lucide、Material Symbols），都打包在二进制里，不会从外网加载。三个主题都支持亮色、暗色和超暗色。
* **IPinfo Token** 只用于 VPNGate 的 ASN 查询，留空使用免费接口，详见 [VPNGate](VPNGate.zh_CN#asn-查询与-ipinfo-token)。

**shadcn（暗色）**

![shadcn（暗色）](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/theme-shadcn-dark.png)

**Material Design 3**

![Material Design 3](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/theme-md3.png)

**液态玻璃**

![液态玻璃](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/theme-liquid.png)

### Notifications

到期日期和流量上限阈值控制面板中的预警状态，设为 `0` 可关闭对应预警。[Telegram 通知](#telegram-通知)也使用这两个值，设为 `0` 时按 3 天和总量的 10% 提醒。

### 客户端 IP 数限制

**信任地址**不计入 Client 的 IP 数限制，可以填单个 IP 或 CIDR 网段，用逗号或换行分隔。限制本身在每个 Client 上设置，见[入站](Inbounds.zh_CN#ip-数限制)。

### Certificates

必须同时设置证书链和私钥路径。两个文件需要对 m-ui 服务可读，并且必须组成有效的 TLS 密钥对。保存后重启面板以启用 HTTPS。

安装脚本管理的证书推荐路径是：

```text
/root/cert/<domain>/fullchain.pem
/root/cert/<domain>/privkey.pem
```

如果证书文件只有叶子证书，m-ui 会自动补全证书链：依次从对应的 acme.sh `fullchain.cer`、证书同目录的 `ca`/`chain` 文件、证书里 AIA 字段指向的签发者地址查找中间证书。仍然补不全时，面板会显示警告提示。只有叶子证书时浏览器照样能访问，但 Mihomo Party、FlClash 等 Node.js/Go 客户端拉取订阅会报 `unable to verify the first certificate`。

运行 `m-ui ssl` 可以申请、续期、吊销、查看证书和设置证书路径。如果 80 端口不可用，请参考 [Cloudflare WARP](Cloudflare-WARP.zh_CN#cloudflare-dns-证书) 中的 DNS 验证。

### External Traffic 回调

**External Traffic Inform** 会在流量更新时向指定 URI 发送 HTTP 通知。只应填写你自己控制的接收端，URI 必须是完整的 `http://` 或 `https://` 地址。

### 日期和时间

选择 IANA 时区名称或 `Local`。Client 到期时间显示、计划流量重置（包括每月重置日）和 Client 到期自动续期都使用这个设置。启用 Multi-control 时尤其要通过 NTP 同步服务器时间，因为对等消息只有有限的有效时间窗口。

### Mihomo Core

| 设置 | 用途 |
| --- | --- |
| Core Path | Mihomo 可执行文件的绝对路径；安装器使用 `/usr/local/m-ui/mihomo`。 |
| API Address | Mihomo `external-controller` 本地地址；除非明确了解风险，否则应保持在 loopback。 |
| API Secret | m-ui 访问 controller 时使用的 Bearer 密钥。每个安装都会生成随机密钥；v0.2.10 之前的安装会自动把旧的公共默认值 `m-ui-local` 换掉。留空表示不校验，不建议这样做。 |
| Mode | `rule`、`global` 或 `direct`。 |
| Log Level | Mihomo 日志级别。 |
| Allow LAN | 允许局域网访问 Mihomo 的默认代理监听器。 |

安装器的默认核心路径和 controller 地址是：

```text
/usr/local/m-ui/mihomo
127.0.0.1:9093
```

m-ui 在服务端访问 controller。从 v0.2.10 起，controller 不再响应浏览器的跨域请求，网页无法访问它；yacd、metacubexd 这类浏览器网页版面板也连不上。Mixed Port 设置已在 v0.2.10 删除，它从未写入 Mihomo 配置。

## Authentication

进入 **Panel Settings → Authentication**，依次填写当前用户名/密码和新凭据。更改认证信息前必须验证旧凭据，因此仅拥有现有浏览器 session 不能静默替换管理员账户。

如果无法登录，可以从服务器终端恢复凭据：

```bash
m-ui reset-credentials
```

在终端流程中留空新用户名或密码时，会自动生成随机值。

### 两步验证

点击**开启两步验证**，输入当前密码后会显示二维码。用 Google Authenticator、Microsoft Authenticator、1Password 等支持 TOTP 的 App 扫描，再输入 6 位验证码即可开启。随后会显示 10 个恢复码，只显示这一次，每个可以代替验证码使用一次。开启后，其他已登录的浏览器都会退出。

之后登录页和设备授权页（Clash Caesar 等客户端使用）在密码之外还要输入验证码，修改账号密码和关闭两步验证也需要。已经授权的设备不受影响。输错验证码会计入登录失败次数；所有地址加起来 10 分钟内输错 20 次后，会暂时停止接受验证。

手机和恢复码都丢失时，在服务器上执行 `m-ui disable-2fa`。两步验证的密钥包含在面板备份里。

## Subscription 设置

Subscription 标签用于管理服务端口、普通路径、跨面板路径、客户端后缀以及每个 Username 的 token。详见[订阅](Subscriptions.zh_CN)。订阅的具体内容在单独的[订阅模版](Subscription-Templates.zh_CN)页面选择。

## Multi-control 设置

Multi-control 的节点身份和配对数据独立于普通面板设置保存。详见 [Multi-control 与跨面板功能](Multi-control.zh_CN)。

## Telegram 通知

m-ui 可以通过你自己的 Telegram 机器人发送消息。它只发送、不接收命令，所以没有人能通过机器人控制面板。服务器需要能访问 `api.telegram.org`。

1. 在 **@BotFather** 创建机器人，复制 Token。
2. 先给机器人随便发一条消息，再向 **@userinfobot** 查询自己的 ID。要发到群组或频道时，把机器人加进去，填它的 ID（`-100…`）；公开频道也可以填 `@频道名`。
3. 在 **面板设置 → Telegram** 填好这两项，点**发送测试消息**，打开**开启通知**并保存。

| 通知 | 什么时候发 |
| --- | --- |
| 即将到期 | Client 或 Inbound 的剩余时间少于面板设置里的提醒值（未设置时为 3 天）；会自动续期的 Client 不提醒 |
| 流量即将用完 | Client 或 Inbound 的剩余流量少于提醒值（未设置时为总量的 10%） |
| 到期或用完被停用 | Client 或 Inbound 到期或流量用完 |
| 自动续期 | Client 的到期时间被延长 |
| 短时间流量异常或 IP 超限 | Client 一小时内的用量超过设定值（默认 50 GB），或在线 IP 超过限制 |
| Mihomo 退出与恢复 | 内核意外退出、恢复运行或启动失败 |
| 登录成功与失败 | 附带来源 IP；登录失败最多每 10 分钟通知一次 |
| 证书即将到期 | 提前 14 天，短期证书会更晚一些 |
| 对等面板离线与恢复 | Multi-control 的对等面板离线满 3 分钟，或恢复在线 |
| 每日汇总 | 每天在设定的整点发送，按面板时区计算 |

短时间内的多个事件会合并成一条消息，同一件事只通知一次；连不上 Telegram 时消息会留着稍后再发（最多 300 条）。消息使用面板的语言。Token 和备份密码保存后不再显示。

### 自动备份

默认关闭。开启后每隔 1–30 天把完整备份以 `.muibak` 文件发送到同一个聊天，使用 AES-256-GCM 加密，密钥由你设置的备份密码（至少 8 个字符）生成。备份包含全部 Client 的密钥，并且会留在 Telegram 的服务器上，只有这个密码能保护它，所以请用足够长的密码，并且只发到别人看不到的聊天。恢复时在仪表盘的**恢复**里选择这个文件并输入密码。忘记密码后文件无法打开。

## 反向代理

登录限制按 TCP 连接的来源地址计数。m-ui 不信任 `X-Forwarded-For`，因为客户端可以随意设置它。所以放在反向代理后面时，所有访问者共用一个地址，有人恶意试密码时，你自己也可能被挡在外面 10 分钟。能限制谁可以访问反向代理的话，尽量限制。

### Nginx 示例

一种更安全的方式是让 m-ui 只监听 loopback，并由 Nginx 终止 TLS。以下示例假设 m-ui 监听 `127.0.0.1:2053`：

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

应转发整个面板监听器，而不是只转发可见的 URI 路径。Multi-control 使用 `/_m-ui/peer/` 下的固定根路径，不经过隐藏的面板路径。

如果启用了专用订阅端口，可以直接暴露该端口，也可以为它添加另一个反向代理 server/location。专用订阅监听器不提供面板 API 或对等端点。

### Caddy 示例

```caddyfile
panel.example.com {
    reverse_proxy 127.0.0.1:2053
}
```

将 **Listen Domain** 设置为 `panel.example.com`。当 TLS 在代理处终止时，m-ui 会结合 `X-Forwarded-Proto` 和 `Host` 生成公开订阅地址。

## 安全检查清单

* 面板暴露到公网前必须使用 HTTPS。
* 开启两步验证。
* 使用足够长且难以猜测的面板 URI 路径。
* 将 controller 地址保留在 loopback，并保持 API Secret 不为空。
* 不要复用面板密码作为 Client、API 或配对密钥。
* 尽可能通过防火墙或反向代理限制面板端口。
* 不要公开 `data/state.json` 或 `data/multi-control.json`。
* 变更面板地址后，先在另一个终端或浏览器中测试新地址，再关闭当前管理会话。
