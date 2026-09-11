[English](Cloudflare-WARP) | [简体中文](Cloudflare-WARP.zh_CN)

## 什么是 WARP？

Cloudflare WARP 提供通过 Cloudflare 网络的 WireGuard 出站。在 m-ui 中，它是 Mihomo `wireguard` Outbound，而不是系统级 VPN 客户端。只有选定的代理流量会使用该出口，不会替换服务器默认路由。

当目标服务拒绝服务器 IP，或需要一个独立的 Cloudflare 出口时，WARP 可能有帮助。但它不保证固定 IP、固定地区或一定能访问所有服务。

## 创建 WARP 账户

1. 进入 **Mihomo Settings → Outbounds**。
2. 点击 **WARP**；**Basics → WARP Routing** 中的按钮也会打开同一个窗口。
3. 点击 **Create** 并接受 Cloudflare 条款。
4. m-ui 在本机生成 WireGuard 私钥，只把公钥发送给 Cloudflare。

账户记录保存在 `data/state.json`，并包含在普通 m-ui 备份中，因此必须保护好备份。

## 添加 WARP Outbound

账户创建后，在 WARP 窗口中点击 **Add Outbound**。m-ui 会根据账户 endpoint、隧道地址、Peer 公钥和 Client ID 创建 Mihomo WireGuard Outbound。

保存 Mihomo Settings 草稿并重启 Mihomo，随后就能把该 Outbound 作为 Routing Rule 目标。

Basics 中的 WARP 按钮会根据状态变化：没有 WARP Outbound 时打开账户窗口；创建后，WARP Routing 会变成可编辑的域名匹配列表。

## 将指定域名路由到 WARP

在 **Mihomo Settings → Basics → Basic Routing → WARP Routing** 中添加：

```text
example.com
full:api.example.com
keyword:stream
geosite:google
```

m-ui 会生成指向 WARP Outbound 的规则，其优先级低于 Block IPs、Block Domains 和 IPv4 Routing。

需要更精细控制时，可以在 **Routing Rules** 中新增规则并选择 WARP Outbound 为 Target。

## WARP+ License Key

通过 **More Information** 或账户的 License Key 操作可以更新 WARP+ License。该功能使用 Cloudflare consumer API，依赖服务器能够访问 Cloudflare。

## 刷新、重置和删除

* **More Information**：从 Cloudflare 刷新设备资料。
* **Reset Outbound**：根据最新账户数据重建 Mihomo WireGuard 节点，同时保留名称和引用。
* **Delete**：删除本地账户记录，并从草稿中移除 WARP Outbound 和 WARP Basic Routing；不会向 Cloudflare 注销设备。

如果策略组或规则仍引用 WARP Outbound，请先移除引用再删除。

## WARP 故障排查

* 注册超时时，检查服务器的公网访问和 DNS。
* UI 报告缺失 WireGuard 配置时，刷新账户并检查 Cloudflare 返回。
* WARP 规则校验失败时，先添加有效 WARP Outbound，或者清空 WARP 域名列表。
* WARP 改动需要执行 **Save** 和 **Restart Mihomo**。
* WARP 不会改变系统路由、防火墙或面板自身连接。

## Cloudflare DNS 证书

Linux 管理脚本还可以通过 acme.sh 使用 Cloudflare DNS 验证申请证书。这与 WARP 账户完全独立，适合上游封锁 80 端口或需要通配符证书的服务器。

运行：

```bash
m-ui ssl cloudflare
```

选择 **Cloudflare API Token（推荐）**，或 **Global API Key + 账户邮箱**。API Token 应限定到目标 Zone，并拥有 `Zone:DNS:Edit` 和 `Zone:Zone:Read`。脚本会申请根域名与通配符证书，将其安装到 `/root/cert/<domain>/`，配置 m-ui 并启用自动续期。
