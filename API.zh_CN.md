[English](API) | [简体中文](API.zh_CN)

## API 模型

m-ui 提供供自身 Web UI 使用的 JSON API。API 由登录后创建的面板 session cookie 保护，当前版本没有通用 API token 或 Swagger 页面。不要把 API 暴露给不可信网络。

下面的路径都是相对于面板基础 URL 的。例如面板路径是 `/secret/` 时，公开请求 `/api/state` 的完整地址是 `/secret/api/state`。浏览器使用相对 URL，因此非根路径面板也能正常工作。

## 认证

登录请求：

```http
POST /api/auth/login
Content-Type: application/json

{"username":"admin","password":"your-password"}
```

响应会设置 HttpOnly 的 `mui_session` cookie（通过 HTTPS 访问时还带 `Secure`）。之后的受保护请求必须携带该 cookie。每次登录都会得到独立的会话令牌。退出登录：

```http
POST /api/auth/logout
```

退出登录会在服务端作废这个会话。同一个 IP 在 10 分钟内登录失败 5 次后，`/api/auth/login` 会返回 `429 Too Many Requests`，直到时间窗口过去。`POST /api/language`（`{"language":"en"}`）用来保存面板语言，同样需要登录。

## 常用端点

| 方法 | 端点 | 用途 |
| --- | --- | --- |
| `GET` | `/api/state` | 认证后的仪表盘和面板状态快照。 |
| `GET` / `PUT` | `/api/config` | 读取或保存 Panel Settings。 |
| `POST` | `/api/panel/restart` | 请求重建面板监听器。 |
| `GET` / `POST` / `DELETE` | `/api/inbounds` | 列出、创建/更新或删除 Inbound。 |
| `GET` / `PUT` | `/api/mihomo/settings` | 读取或保存 Basics、Outbounds 和 Routing Rules。 |
| `POST` | `/api/mihomo/outbound/delay` | 测试已加载出站的延迟。 |
| `GET` / `POST` | `/api/mihomo/providers` | 查看订阅源状态；更新或测试某个订阅源（`{"name","action":"update"\|"test"}`）。 |
| `GET` / `POST` | `/api/mihomo/groups` | 查看各策略组当前使用的节点，加 `?name=` 查看某个组的全部节点；测速或切换节点（`{"name","action":"test"\|"select","node","closeConnections"}`）。 |
| `GET` | `/api/raw-config` | 读取生成的 YAML。 |
| `POST` | `/api/raw-config` | 重新生成 YAML。 |
| `POST` | `/api/core/start` | 启动 Mihomo。 |
| `POST` | `/api/core/stop` | 停止 Mihomo。 |
| `POST` | `/api/core/restart` | 重启 Mihomo。 |
| `GET` / `POST` | `/api/core/apply` | 查看是否有更改等待应用（`{"busy","pending","error"}`）；`POST` 立即应用，必要时会断开连接。 |
| `GET` / `POST` | `/api/auth/two-factor` | 两步验证：查看状态；`{"action":"setup"\|"enable"\|"recovery"\|"disable","password","code"}`。 |
| `GET` / `PUT` / `POST` | `/api/telegram` | 读取或保存通知设置（不返回密钥）；`POST` 发送测试消息。 |
| `POST` | `/api/core/test` | 校验生成的 Mihomo 配置。 |
| `GET` | `/api/core/logs` | 读取面板保留的 Mihomo 日志。 |
| `DELETE` | `/api/core/connections` | 关闭全部或某一个 Mihomo 连接。 |
| `GET` | `/api/core/releases` | 列出稳定 Mihomo Release。 |
| `POST` | `/api/core/install` | 安装选定 Mihomo Release。 |
| `POST` | `/api/geofiles/update` | 更新官方 Geofiles。 |
| `GET` | `/api/backup` | 下载 ZIP 备份。 |
| `POST` | `/api/backup` | 上传并恢复 multipart 字段 `backup` 中的备份；加密的备份要加上 `password` 字段。 |
| `POST` | `/api/traffic/reset` | 重置 Inbound 或 Client 流量计数。 |
| `POST` | `/api/inbounds/import` | 从 YAML 导入一个 Mihomo listener（`{"yaml": "..."}`）。 |
| `POST` | `/api/import/xray` | 导入 3x-ui 的 `x-ui.db` 或 Xray 配置：multipart 字段 `file`，或用 `content` 放粘贴的 JSON（最大 64 MB）。返回各项数量和转换日志 `log`。见[从 3x-ui 迁移](Migrating-from-3x-ui.zh_CN)。 |
| `GET` / `POST` / `DELETE` | `/api/mihomo/warp` | 管理 Cloudflare WARP 账户。 |
| `GET` / `POST` | `/api/mihomo/vpngate` | VPNGate 客户端安装与状态。 |
| `GET` | `/api/sub-templates` | 列出订阅模版和当前选择。 |
| `GET` | `/api/sub-templates/content?id=&variant=` | 读取某个模版的 YAML。 |
| `POST` | `/api/sub-templates/import` | 清理并导入模版（`{"name","content","preview","url","autoUpdate"}`）。 |
| `POST` | `/api/sub-templates/fetch` | 从链接下载模版，不保存（`{"url"}`）。 |
| `POST` | `/api/sub-templates/active` | 选择当前模版和内置版本（`{"id","variant"}`）。 |
| `PUT` / `DELETE` | `/api/sub-templates/{id}` | 编辑导入的模版（名称、内容、链接、自动更新）或删除它。 |
| `POST` | `/api/sub-templates/{id}/update` | 从下载链接更新模版。 |

JSON 形状对应源码中的 `State`、`Settings`、`Inbound`、`MihomoOutbound` 和 `MihomoRoutingRule` 结构。无效或未知字段会被拒绝，不会静默传给 Mihomo。

## Mihomo Settings 示例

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

## Multi-control 端点

受保护的 UI API 是：

```text
GET  /api/multi-control
PUT  /api/multi-control/settings
POST /api/multi-control/token
POST /api/multi-control/connect
POST /api/multi-control/disconnect
```

配对 token 只能通过 HTTPS 或可信的私有网络传输。Peer wire protocol 不是公开 REST API。

```text
GET  /api/client-mesh/devices
POST /api/client-mesh/devices/revoke
GET  /api/client-mesh/file
```

这三个用于管理[客户端设备](Multi-control.zh_CN#客户端设备)：列出设备、按 `{"id": "<设备 ID>"}` 吊销设备、下载 `.muinet` 插件文件。设备本身使用 `/_m-ui/client/v1/` 并对请求签名，它同样不是公开 REST API。

## Sync 与跨面板端点

```text
GET  /api/inbound-sync
POST /api/inbound-sync
GET  /api/inbound-sync?job=<id>
GET  /api/cross-subscriptions
POST /api/cross-subscriptions
DELETE /api/cross-subscriptions
GET  /api/cross-subscriptions?job=<id>
```

这些端点会启动异步任务并返回进度记录。固定 Peer wire paths 独立于这些 UI API：

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

它们使用签名 Peer 消息、重放保护和加密 payload。不要把它们代理到公开订阅监听器。

## 错误响应

错误通常使用：

```json
{
  "ok": false,
  "message": "human-readable error"
}
```

成功响应通常使用：

```json
{
  "ok": true,
  "data": {},
  "message": "optional message"
}
```

不要依赖翻译后的 message 文本编写自动化；尽量使用 HTTP 状态码和稳定的 data 字段。
