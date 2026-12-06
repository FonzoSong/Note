# Nginx

记录 Nginx 的反向代理、负载均衡、安全加固与日志排障。

## 文档

| 文档 | 内容 |
| --- | --- |
| [反向代理与负载均衡](ReverseProxyAndLoadBalancing.md) | upstream、策略、健康检查与配置示例 |
| [安全基线](Security.md) | TLS、HSTS、请求限制与敏感文件保护 |
| [常见错误](Troubleshooting.md) | upstream、连接重置与请求体限制 |

## 配置检查

```bash
nginx -t
nginx -T 2>&1 | grep -n "server_name\\|proxy_pass\\|ssl_certificate"
systemctl reload nginx
```

修改后先执行 `nginx -t`，验证通过再 reload。排障时同时查看 Nginx `error.log`、`access.log` 和上游服务日志。
