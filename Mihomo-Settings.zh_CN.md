[English](Mihomo-Settings) | [简体中文](Mihomo-Settings.zh_CN)

## 概览

从侧栏进入 **Mihomo Settings**。页面包含 **Basics**、**Outbounds** 和 **Routing Rules**。

页面中的修改先作为草稿保存。点击 **Save** 写入状态并重新生成 `config.yaml`，然后点击 **Restart Mihomo** 才会应用到运行中的核心。

> [!WARNING]
> `Global` 和 `Direct` 模式不会执行普通的有序路由规则。需要 Basic Routing 和自定义 Routing Rules 时请使用 `Rule` 模式。

## Basics

### General

| 设置 | 说明 |
| --- | --- |
| Routing Mode | `Rule` 按规则匹配；`Global` 使用全局选择；`Direct` 使用直连。 |
| Direct IP Version | 为直连流量选择双栈、仅 IPv4/IPv6 或首选地址族。 |
| Outbound Test URL | 手动延迟测试和新建健康检查策略组所使用的 URL。 |
| IPv6 | 允许 Mihomo 解析和使用 IPv6 地址。 |
| TCP Concurrent | 并发连接多个解析结果，使用最先建立成功的连接。 |
| Unified Delay | 统一不同代理协议之间的延迟测量方式。 |

Direct IP Version 不是 `Dual Stack` 时，m-ui 会创建名为 `MUI-DIRECT` 的托管出站，并在需要时改写 `DIRECT` 引用。不要手动创建同名 Outbound。

### Statistics

Inbound 和 Client 的上传/下载统计始终开启。Outbound 的上传和下载统计可以分别开启。

* **Traffic Sampling Interval**：1–10 秒。间隔越长，轮询开销越小，但越容易漏掉短连接。
* **Traffic Save Interval**：1–300 秒。间隔越短，状态写入磁盘越频繁。

### Logs

* **Log Level**：silent、error、warning、info 或 debug，与 Panel Settings 同步。
* **Log Buffer Size**：面板保留 100–10,000 行日志。
* **Mask Address**：对面板保留的日志中的 IP 地址脱敏，不会重写系统外部日志。
* **DNS Log**：跟随 Debug 日志级别，当前不作为独立开关。

### Basic Routing

Basic Routing 会在自定义规则前生成高优先级规则，顺序为：

1. Block IPs
2. Block Domains
3. IPv4 Routing
4. WARP Routing
5. 自定义 Routing Rules

可填写：

```text
private
10.0.0.0/8
geoip:CN
example.com
full:api.example.com
keyword:ads
geosite:category-ads-all
```

IPv4 Routing 会创建托管的 `MUI-IPV4` 直连出站。WARP Routing 要求已经存在 WARP WireGuard Outbound。BitTorrent 开关保持禁用，因为 Mihomo 没有 Xray 风格的 BitTorrent 协议识别，使用端口或域名猜测并不等价。

## Outbounds

因为代理节点和策略组都可以作为 Routing Rule 目标，所以页面统一管理这两类 Mihomo 对象。

![出站与策略组](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/outbounds.png)

### 代理类型

结构化表单支持常用类型，包括：

* Direct（`direct`）
* Shadowsocks (`ss`)
* Snell
* SOCKS5
* HTTP
* VMess
* VLESS
* Trojan
* Hysteria2
* TUIC
* Naive（需要 Mihomo v1.19.36 或更高版本）
* WireGuard
* OpenVPN

YAML 编辑器可以保留结构化表单未覆盖的其他 Mihomo 原生字段和类型。

### 策略组

支持：

* `select`
* `url-test`
* `fallback`
* `load-balance`

`load-balance` 组支持 `consistent-hashing`、`round-robin` 和 `sticky-sessions` 三种策略。健康检查组使用配置的测试 URL 和间隔。所有被引用的 proxy/group 都必须存在，策略组之间不能形成循环引用。

### 从 YAML 添加

1. 点击 **Add Outbound**。
2. 从 **Form** 切换到 **YAML**。
3. 粘贴单个 proxy/group、YAML 数组，或包含 `proxies`/`proxy-groups` 的文档。
4. 将解析结果应用到草稿。
5. 点击 **Save** 并重启 Mihomo。

Form 和 YAML 标签之间切换不会校验草稿。只有 Apply/Save 时才执行校验，因此未完成的 YAML 不会让用户无法返回 Form。

### 从分享链接添加

将支持的节点分享链接粘贴到 Link 输入框，点击旁边的转换按钮。m-ui 会在本地把链接转换为 Mihomo YAML 并显示在编辑器中，不会访问远程订阅 URL。检查结果、应用到草稿、保存并重启 Mihomo。

### 订阅源

订阅源让服务器自己的出站使用一条订阅链接（例如机场订阅）里的节点。下载、缓存、定时更新和测速都由 Mihomo 完成，对应 Mihomo 的 `proxy-provider`。需要 Mihomo v1.19.27 或更高版本。

1. 在 Outbounds 工具栏点击 **添加订阅源**，填写名称和链接。支持 Mihomo / Clash 配置和通用节点链接订阅。
2. 保持勾选 **同时创建策略组**。类型默认是 `url-test`（自动选最快），想自己选节点可以改成 `select`。以后也能在策略组里改类型，或把订阅源加进其他策略组。
3. 保存，然后重启 Mihomo。
4. 让路由规则或 `MATCH` 指向该策略组。规则不能直接指向订阅源。

| 字段 | 说明 |
| --- | --- |
| 更新间隔 | 1 到 720 小时，默认 24 小时。 |
| 只保留节点 / 排除节点 | 按节点名匹配的正则表达式。 |
| 节点名前缀 | 有多个订阅源时，用来区分同名节点。 |
| 拉取所用的出站 | 默认 `DIRECT`。只有服务器直连不到链接时才需要更改。 |

列表显示可用节点数、上次更新时间，以及机场返回的流量和到期时间。按钮可以立即更新、测试全部节点、编辑和删除。仍被策略组使用的订阅源不能删除。

链接暂时打不开时，会继续使用已缓存的节点。策略组里一个节点都没有时会**拒绝连接**，不会改为从服务器直连出去；节点恢复后，`url-test` 策略组可能要约 10 秒才会用上。出于同样的原因，订阅里的 `direct` 节点会被忽略。

链接保存在服务器、`config.yaml` 和面板备份里。面板日志会隐藏它，用户的订阅里也不会出现。

### 切换 select 组的节点

Outbounds 列表会显示每个策略组当前使用的节点。对 `select` 组，点击旁边的切换按钮，可以查看组里所有节点、搜索、测速，点一下就切换。

- 切换立即生效，不用保存，也不用重启 Mihomo；重启后 Mihomo 仍会记住。
- 只有新连接走新节点。勾选弹窗里的选项，可以同时断开该组仍在用其他节点的连接。
- 选中的节点从订阅里消失时，Mihomo 会改用组里的第一个节点，节点回来后自动恢复。
- 策略组保存并由运行中的 Mihomo 加载后，按钮才会出现。`url-test` 和 `fallback` 组自动选节点，所以只显示当前节点。

### WARP 与 VPNGate

Outbounds 工具栏上的 **WARP** 和 **VPNGate** 按钮用于创建托管出站：Cloudflare WARP 的 WireGuard 出站，或指定国家和运营商的家宽出口。详见 [Cloudflare WARP](Cloudflare-WARP.zh_CN) 和 [VPNGate](VPNGate.zh_CN)。

### 延迟测试

延迟测试会查询运行中的 Mihomo controller。Outbound 必须已经保存、应用并由正在运行的 Mihomo 加载；未保存的新 Outbound 无法测试。

### Dialer Proxy

Outbound 可以通过 Mihomo 的 `dialer-proxy` 引用另一个 Outbound。确保目标存在并避免依赖循环。m-ui 创建托管直连策略时，可能会相应改写 `DIRECT` 引用。

## Routing Rules

规则从上到下执行。把更具体的规则放在前面，并将 `MATCH` 保持在最后。

每条规则包含：

* **Type**：`DOMAIN`、`DOMAIN-SUFFIX`、`GEOSITE`、`IP-CIDR`、`GEOIP`、`DST-PORT`、`IN-USER`、`PROCESS-NAME`、`NETWORK`、`AND` 或 `MATCH` 等 Mihomo 匹配器。
* **Payload**：匹配值；`MATCH` 不需要 payload。端口类规则可以写单个端口、范围，或用 `/` 分隔多个（`25/465/587`、`1000-2000/8443`）。`AND` 规则把条件写成 `((类型,值),(类型,值))`，条件本身也可以是 `AND`、`OR` 或 `NOT`。
* **Target**：proxy、策略组或 `DIRECT`、`REJECT`、`GLOBAL` 等 Mihomo builtin。
* **No Resolve**：适用于部分 IP 规则，避免触发 DNS 解析。

示例：

```text
DOMAIN-SUFFIX,example.com,My Proxy
GEOSITE,google,WARP
GEOIP,CN,DIRECT,no-resolve
AND,((GEOSITE,openai),(IN-NAME,hk-reality)),WARP
MATCH,DIRECT
```

保存前，编辑器会校验 Target 名称并规范化最终规则列表。

![分流规则](https://raw.githubusercontent.com/RomanovCaesar/m-ui/main/media/screenshots/routing.png)

## Reset 行为

Basics 中的 Reset 只恢复 Basics 草稿，不会删除 Outbounds、Routing Rules、WARP 账户或历史流量。重置后仍需 Save 和 Restart Mihomo。

## 原始配置

原始配置页面可以查看、复制或下载生成的 YAML。该文件由 m-ui 管理；需要长期保留的改动应通过 Inbounds、Mihomo Settings 或 Panel Settings 完成，不要直接编辑生成文件。
