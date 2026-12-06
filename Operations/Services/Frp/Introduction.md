# frp 工作原理

项目地址：[fatedier/frp](https://github.com/fatedier/frp/)

frp（Fast Reverse Proxy）由公网服务端 `frps` 和内网客户端 `frpc` 组成，通过预先建立的反向连接把外部访问转发到内网服务。

## 连接链路

```text
外部用户 → frps:remote_port → 控制连接/工作连接 → frpc → 内网服务:local_port
```

## 启动流程

1. `frps` 启动并监听 `bindPort`，等待客户端连接。
2. `frpc` 与服务端建立控制连接，并按配置注册代理。
3. 外部用户连接服务端暴露的端口。
4. 服务端通过已有连接把流量交给客户端。
5. `frpc` 再连接本地服务并双向转发。

服务端不会为每个代理无条件启动独立系统进程；具体连接与代理行为由 frp 进程管理。

## 最小配置示意

服务端：

```toml
bindAddr = "0.0.0.0"
bindPort = 7000
auth.method = "token"
auth.token = "replace-with-random-token"
```

客户端：

```toml
serverAddr = "frps.example.com"
serverPort = 7000
auth.method = "token"
auth.token = "replace-with-random-token"

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000
```

## 安全建议

- 使用 TLS、强 Token 和严格的服务端端口限制。
- 只暴露必要服务和来源 IP，不要在公网开放数据库、管理面板或整段内网。
- 记录连接和访问日志，及时升级服务端与客户端。
- 使用独立低权限账户运行，并为远程端口冲突和进程崩溃设计监控。
