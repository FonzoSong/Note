# Nginx 安全基线

安全配置需要结合应用协议和业务接口。以下规则适合通用 HTTP 服务，禁止方法、Referer、上传大小等策略应按实际业务调整。

## 拒绝未知 Host

创建默认 server，避免通过 IP 或未配置域名直接访问站点：

```nginx
server {
    listen 80 default_server;
    listen 443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
    return 444;
}
```

`444` 是 Nginx 私有状态码，会直接关闭连接。若默认 server 需要证书，`ssl_reject_handshake` 的可用性取决于 Nginx 版本。

## 强制 HTTPS 与 HSTS

```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/privkey.pem;
    add_header Strict-Transport-Security "max-age=31536000" always;
}
```

确认所有子域都支持 HTTPS 后，再增加 `includeSubDomains` 和 `preload`。HSTS 会被浏览器长期缓存，错误配置可能造成无法回退。

## 安全响应头

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
add_header Content-Security-Policy "default-src 'self'" always;
```

`X-Frame-Options: DENY` 会阻止页面被任意站点嵌入；需要嵌入时使用 CSP `frame-ancestors` 并明确来源。如果站点依赖 CDN、内联脚本或第三方资源，CSP 必须按实际资源调整。

## 限制 HTTP 方法

```nginx
if ($request_method !~ ^(GET|POST|HEAD)$) {
    return 405;
}
```

不在全局范围盲禁方法；REST API 可能需要 `PUT`、`PATCH`、`DELETE`，WebDAV 也可能需要 `OPTIONS`。

## 限速

在 `http` 块定义共享内存：

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
```

在 `server` 或 `location` 使用：

```nginx
location /api/ {
    limit_req zone=api_limit burst=20 nodelay;
    limit_req_status 429;
}
```

限速不能替代身份认证和 WAF，并会共享 NAT 后的客户端 IP。对登录、搜索和上传接口应分别设计阈值。

## 上传大小

```nginx
client_max_body_size 10m;
```

大文件上传还应同步调整应用、网关和反向代理的上限，并考虑临时磁盘和超时。

## 敏感文件

```nginx
location ~ /\.(env|git|svn|hg|DS_Store) {
    deny all;
}

location ~* (composer\.json|composer\.lock|package\.json|yarn\.lock)$ {
    deny all;
}
```

更根本的做法是不要把敏感文件放入 Web 根目录，并配置最小文件权限。

## 隐藏版本

```nginx
server_tokens off;
```

减少公开版本信息，但不能替代升级和漏洞管理。

## 验证

```bash
sudo nginx -t
sudo nginx -T
curl -I https://example.com/
```

改完后实际访问关键接口，确认重定向、API 方法、上传和静态资源没有被安全规则误伤。
