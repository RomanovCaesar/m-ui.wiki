[English](Multi-control) | [简体中文](Multi-control.zh_CN)

## 概览

Multi-control 将多个 m-ui 面板连接为地位相等的对等节点，不存在主控、被控或中央协调器。每个面板保存自己的身份和 Peer 列表，交换带签名的节点描述，并尝试直接连接已知成员。

这个网络用于：

* **Sync Inbound**：主动向可信 Peer 复制选定的 Inbound 和 Client。
* **跨面板订阅**：拉取并缓存远端 Inbound，输出聚合订阅地址。
* **客户端设备**：让你自己的 Clash Caesar 设备查看网络，并从任意面板拉取订阅。

> [!IMPORTANT]
> P2P 成员网络不等于 NAT 穿透。每个 Peer 都必须能通过它公布的面板地址和端口被其他服务器直接访问，或者由反向代理转发固定 Peer 路径。

## 配置本机节点

进入 **Panel Settings → Multi-control**，设置：

* **Node Name**：便于辨识的名称，最多 128 字符。
* **Local Node Address**：其他服务器实际能访问的地址，例如 `https://panel-a.example.com:2053`。只能包含协议、主机和面板端口，不要加入隐藏的面板 URI 路径。

使用 HTTPS 时，地址中的主机名必须被证书覆盖。m-ui 不会跳过 Peer 的证书校验。

每个安装实例会在 `data/multi-control.json` 创建 Ed25519 私有身份。不要在复制面板到另一台服务器时一并复制该文件，否则会产生重复身份。

## 创建配对 token

在本机 Multi-control 区域启用或生成配对 token。程序默认生成 16 位；手动输入可使用 16–32 位小写字母和数字，并且必须同时包含字母和数字。

Token 只用于首次配对握手。配对完成后，面板使用带签名的节点身份维持信任关系和执行同步。

请把配对 token 当作启动密钥保护。加入所需 Peer 后可以轮换 token，切勿在截图或 Issue 中公开。

## 添加 Peer

在另一个 m-ui 面板中：

1. 打开 **Panel Settings → Multi-control**。
2. 点击 **Add Connection**。
3. 输入目标面板主机/IP、面板端口、协议（`auto`、`https` 或 `http`）和配对 token。
4. 确认连接。

`auto` 会先尝试 HTTPS，再尝试 HTTP。目标面板必须已经启用配对 token，并配置 Local Node Address。连接第一个 Peer 后，节点会通过已签名的描述自动发现其他成员。

## Peer 状态

Peer 列表显示 endpoint、节点名、在线状态、最后在线时间和最近一次连接错误。离线成员会保留，并通过退避机制重试。节点公布地址发生变化时，应在该节点自己的设置中更新。

**Disconnect** 是本地操作：从当前面板删除成员并阻止自动重新发现，不会从其他面板全局删除它。需要恢复时使用 **Allow rediscovery**，在线的共同成员可以再次介绍该 Peer。

每个面板最多保存 128 个成员。心跳通常每 15 秒进行一次，直接同步最多并发处理 4 个 Peer。

## Peer 路径与反向代理

Peer 协议不位于隐藏的面板 URI 路径下。反向代理必须将下列固定路径转发到面板监听器：

```text
/_m-ui/peer/v1
/_m-ui/peer/inbound/v1
/_m-ui/peer/device/v1
/_m-ui/client/v1/
```

后两个用于[客户端设备](#客户端设备)。专用订阅端口不提供这些端点。转发到面板端口时应保留 Host，并使用 Peer 信任的 TLS 证书。

## Sync Inbound

进入 **Inbounds → General Actions → Sync Inbound**。

1. 左侧列出除本机外的在线 Peer，默认全选。
2. 右侧矩阵表示本机 `Username × Inbound` 关系。
3. 绿色表示已选，白色表示未选，灰色表示没有实际 Client、不可选择。
4. 可以选择整个 Peer、Username 行、Inbound 列或单个格子。
5. 点击 **Sync**，检查确认窗口并确认。
6. 在进度窗口查看每台面板和每个 Inbound 的结果。

传输内容包括选中的 Inbound 配置和 Client。来自相同来源身份的已有副本会更新；目标上的无关 Client、流量统计和在线状态会保留。同名或端口冲突会报告错误，不会覆盖本地 Inbound。

同步使用临时 X25519 会话和 AES-GCM 加密，并通过可信 Ed25519 Peer 身份认证。证书/私钥路径会在传输前转换为 PEM 内容。

同步成功后，需要在目标面板重启 Mihomo。`success` 表示目标已经保存 Inbound 并生成 YAML，不表示目标核心已经加载新配置。

## 跨面板订阅

先设置 **Panel Settings → Subscription → Cross Panel Subscription Path**，格式必须是 `/isub` 加 16 位小写字母/数字。

然后进入 **Inbounds → General Actions → Export All Subscriptions (Cross Panel)**。

1. 点击 **Pull all inbound information**。
2. m-ui 联系全部已连接 Peer 并显示进度。
3. 远端 Inbound 和 Username token 缓存在 `data/cross-panel-subscriptions.json`。
4. 本机 Inbound 始终实时读取；远端临时拉取失败时保留上一次成功缓存。
5. 复制或下载生成的裸地址；追加 `/clash` 获取 Mihomo YAML。

远端节点按 Inbound Name 排序。缓存按来源身份保存，所以 Peer 离线不会立即删除上次成功的数据。只有点击 **Clear remote cache** 才会清空全部非本机缓存。

聚合地址格式：

```text
https://panel.example.com:port/<cross-panel-path>/<username-token>
https://panel.example.com:port/<cross-panel-path>/<username-token>/clash
```

跨面板页面只包含该 Username 对应的节点。远端节点分享链接使用远端 Peer 的主机和端口；聚合页面本身由执行聚合的面板提供。

## 客户端设备

从 v0.2.4 起，运行 [Clash Caesar](https://github.com/RomanovCaesar/clash-caesar) 1.0.0 或更新版本的自用设备可以接入联机网络。设备只有只读权限：可以查看网络里的面板及其在线状态，拉取任意 Username 在某一个面板的 Clash 订阅，或所有面板的融合订阅。任何管理操作都不对设备开放。

1. 先设置 **Local Node Address**（本机联机地址），否则面板不会生成插件文件。
2. 在 **Panel Settings → Multi-control → 客户端设备** 点击 **下载插件文件**，得到 `m-ui-network.muinet`。文件由本面板签名，不含任何密钥，可以复制到你所有的设备上。
3. 在 Clash Caesar 里导入这个文件，并在浏览器里用面板管理员账号登录一次。授权页面位于隐藏的面板路径下。

之后面板会用自己的身份给设备签发一张证书。网络里每个受信任的 Peer 都认这张证书，所以即使签发它的面板下线，设备也能通过任何一个能连上的面板继续使用。

* 每个请求都用设备自己的 Ed25519 私钥签名，并带随机数和时间戳，无法重放；带配置的响应由面板签名。请保持服务器时间同步，允许的时钟误差是 5 分钟。
* 证书有效期 30 天，由设备自动续签。
* 10 分钟内登录失败 5 次，该 IP 会被暂时拒绝。
* **管理设备** 列出在本面板登录过或访问过本面板的设备。**吊销** 后设备无法再访问，需要重新登录。吊销会推送给所有 Peer，并每 10 分钟重发一次。漏收吊销的面板会继续接受该设备，最长到它的证书过期，也就是 30 天。
* 设备要用到的每个面板都必须是 v0.2.4 或更新版本。

设备列表和吊销名单保存在 `data/client-devices.json`，会随面板备份一起备份。恢复备份不会撤销任何吊销。

## 信任模型

联机网络里的信任是可以传递的。和你配对的 Peer 可以把其他成员引入网络，而本面板知道的每个成员都受到同样的信任，不管是你自己配对的还是被别人引入的。任何受信任的成员都能通过 **Sync Inbound** 向本面板推送入站，这些入站会在本机开放端口、接受客户端。

也就是说，整个网络的安全程度取决于最薄弱的那台面板。只要有一台面板被攻破，它的身份就能向其他所有面板推送入站。

* 只配对你自己掌控的面板，并保持每台都及时更新、使用强密码。
* 需要的面板都连上之后，关闭或更换配对 token。
* 如果某台面板丢失或被攻破，在其他每台面板上对它执行 **Disconnect**。断开的成员会被屏蔽，其他成员再提到它也不会被重新加入。
* 使用来自其他面板同步的入站之前，先检查一遍。

## 网络要求

* 在云安全组和主机防火墙中允许面板之间访问。
* 地址可能变化时使用稳定 DNS 名称。
* 保持所有服务器时间同步。
* 使用覆盖 Peer 主机名的 TLS 证书。
* 反向代理必须转发上述 Peer 路径，且不能附加隐藏面板路径。
* 使用新同步功能前，应升级所有参与面板。

## 备份与迁移

面板备份包含 `multi-control.json`，但是否恢复身份由你选择：

* 默认（不勾选 **同时恢复 Multi-control 身份**）时，恢复会保留本面板自己的 Peer ID 和私钥，只合并 Peer 列表、屏蔽列表和配对 token。
* 只有整机迁移时才勾选。两台面板如果都从同一份备份恢复并替换了身份，会声明同一个 Peer ID，在联机网络中互相冲突。

创建新节点时，应让 m-ui 生成新身份，不要手动复制 `multi-control.json`。
