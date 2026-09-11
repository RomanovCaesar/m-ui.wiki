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

保存只会写入面板状态并重新生成 `config.yaml`，不会自动重载运行中的核心。保存后点击 **Restart Mihomo**。

## 8. YAML 编辑器拒绝 Outbound

确认 YAML 包含名称和有效 Mihomo 类型。编辑器支持单个节点、数组以及 `proxies`/`proxy-groups` 文档。Form/YAML 之间切换不会应用未完成草稿，只有 Apply/Save 时才校验。

分享链接转换在本地完成，不会拉取远程订阅 URL；请确认链接 scheme 在转换器中受支持。

## 9. WARP 注册失败

WARP 注册使用 Cloudflare consumer API。检查 DNS、服务器公网访问和面板日志。如果账户已经存在但没有 Outbound，打开 WARP 窗口点击 **Add Outbound**，保存并重启 Mihomo。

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

`success` 表示目标已保存 Inbound 并生成 YAML。请在目标面板重启 Mihomo，并检查目标端口冲突、Listen IP、证书、Outbound 名称和防火墙。

## 15. 跨面板订阅显示旧节点

跨面板数据本来就有缓存。再次点击 **Pull all inbound information**。Peer 暂时不可用时会保留上一次成功缓存；只有点击 **Clear remote cache** 才会删除全部非本机缓存。

## 16. 反向代理面板正常但 Peer 不工作

将以下路径转发到面板监听器，而不是订阅监听器：

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
```

保留 Host 和 forwarded headers，不要在路径前附加隐藏面板路径。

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

## 20. 如何报告 Bug？

请提供 m-ui 版本、Mihomo 版本、操作系统/架构、脱敏后的错误和最小复现配置。发布前移除密码、UUID、订阅/配对 token、证书、私钥、公网 IP 和域名。
