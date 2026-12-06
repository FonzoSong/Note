# VPN、SOCKS 代理与 ICMP

代理和 VPN 工作在不同层次，因此“浏览器能打开网页，但 `ping` 不通”并不矛盾。

## SOCKS 代理

SOCKS 是客户端与代理服务器之间的通用转发协议。SOCKS5 支持 TCP、UDP、认证和域名转发，但通常由应用或系统代理设置显式启用。

```text
应用 → SOCKS 代理 → 目标服务器
```

SOCKS 不负责建立虚拟网卡，也不自动接管所有 IP 流量。浏览器、Git、`curl` 等工具可能分别读取不同的代理配置。

## HTTP 代理

HTTP 代理理解 HTTP 请求语义，常用于 Web 访问。HTTPS 通常先通过 `CONNECT` 建立隧道，再由客户端完成 TLS：

```text
客户端 → CONNECT 代理 → 目标服务器的 TLS 连接
```

## VPN 与代理的区别

| 对比项 | SOCKS/HTTP 代理 | VPN |
| --- | --- | --- |
| 工作层次 | 应用或传输代理 | 虚拟网络接口和路由 |
| 流量范围 | 取决于应用配置 | 由路由表决定 |
| DNS | 取决于代理解析方式 | 取决于 VPN 配置 |
| ICMP | 通常不代理 | 若路由和策略允许，可经过隧道 |
| 安全边界 | 依赖代理认证与加密 | 依赖隧道协议和密钥 |

## 为什么 ping 不走 SOCKS

`ping` 使用 ICMP，通常不会读取浏览器或应用层代理设置。即使 Web 请求通过 SOCKS5 成功，ICMP 仍可能直接走向原始网络接口。

可以分别验证：

```bash
curl -v https://example.com/
curl --proxy socks5h://127.0.0.1:1080 https://example.com/
ping example.com
traceroute example.com
```

`socks5h` 让代理解析域名，减少本地 DNS 查询。实际 DNS 流向还取决于应用配置和代理实现。

## VPN 路由

VPN 客户端可能安装默认路由、分割路由或策略路由。检查路径：

```bash
ip route
ip rule
resolvectl status
```

只有 ICMP 被路由进 VPN 隧道，且目标网络允许时，`ping` 才可能经过 VPN。

## 排查矩阵

| HTTP | SOCKS 测试 | ping | 可能原因 |
| --- | --- | --- | --- |
| 成功 | 成功 | 失败 | ICMP 未走代理或被目标网络过滤 |
| 成功 | 失败 | 任意 | 应用读取了不同代理配置 |
| 失败 | 成功 | 任意 | 直连被阻断，代理路径可用 |
| 失败 | 失败 | 失败 | 代理、DNS、路由或目标服务异常 |

## 使用边界

代理与 VPN 可用于隐私保护、远程接入和实验环境。部署与使用时应遵守组织策略、服务条款和所在地法律法规，并为代理端点配置强认证、TLS、访问控制和审计日志，不要暴露未经保护的内网服务。
