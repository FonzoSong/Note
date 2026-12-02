# Nginx 常见错误

Nginx 错误日志中的 upstream、connection 和 body 关键词分别指向不同问题。先确认错误发生在连接、发送请求、读取响应头还是读取响应体阶段。

## upstream 相关

| 错误 | 常见原因 | 排查方向 |
| --- | --- | --- |
| `upstream prematurely closed connection` | 上游提前关闭连接，客户端也可能已断开 | 检查上游日志、超时和请求取消 |
| `Connection refused while connecting to upstream` | 上游端口未监听或服务未启动 | `ss -lntp`、进程状态、目标地址 |
| `Connection timed out while connecting to upstream` | 网络、防火墙或 upstream 不可达 | 路由、ACL、防火墙、DNS |
| `Connection reset by peer` | 上游发送 RST 或连接被中断 | 上游并发、崩溃、超时和内核参数 |
| `upstream sent invalid header` | 上游返回非 HTTP 或畸形响应头 | 上游协议、TLS、代理链路 |

## upstream prematurely closed connection

该消息可能出现在客户端提前断开、代理超时或上游主动关闭时。不能一概视为“没有影响”，应观察请求状态、超时和错误率：

```bash
tail -f /var/log/nginx/error.log
awk '$9 >= 500 {print}' /var/log/nginx/access.log | tail
```

## Connection reset by peer

可能原因：

- 客户端关闭浏览器或取消请求；
- 上游并发耗尽或主动断开；
- Nginx 与上游之间触发超时；
- 负载均衡器、防火墙或容器网络重置连接。

## Connection refused

优先在上游主机验证：

```bash
ss -lntp | grep <port>
systemctl status <service>
curl -v http://127.0.0.1:<port>/
```

如果监听地址是 `127.0.0.1`，其他主机无法连接；如果使用容器，还需检查容器端口映射和网络。

## Connection timed out

检查：

```bash
getent hosts <upstream>
ip route
nc -vz <upstream> <port>
```

以及 `proxy_connect_timeout`、安全组、防火墙和目标服务负载。

## client intended to send too large body

客户端请求体超过 `client_max_body_size`。默认值通常为 1 MB，可在正确的 `server` 或 `location` 块调整：

```nginx
client_max_body_size 20m;
```

同时确认应用框架、Ingress、API Gateway 和存储空间的上限，避免只改一层。

## 排查顺序

1. 保留完整错误与访问日志。
2. 确认请求路径、上游地址、协议和端口。
3. 在 Nginx 所在主机直接访问上游。
4. 检查上游、网络、超时和客户端取消。
5. 修改后执行 `nginx -t`，低峰 reload 并观察错误率。
