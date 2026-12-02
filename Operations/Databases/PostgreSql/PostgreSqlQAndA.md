# PostgreSQL 与 AWS RDS 连接问题

## 报错：no pg_hba.conf entry for host

```text
FATAL: no pg_hba.conf entry for host "...", user "...", database "...", SSL off
```

该错误表示服务端没有接受当前主机、用户、数据库与 SSL 组合。AWS RDS 由服务端管理 `pg_hba.conf`，用户无法直接编辑该文件。

## 排查顺序

1. 确认使用的是 RDS 实例端点，而不是旧实例、读写器/读取器混淆或错误代理地址。
2. 检查 RDS Security Group 是否允许客户端 IP/CIDR 访问数据库端口。
3. 检查子网组、路由和网络 ACL，确认客户端到 RDS 的网络可达。
4. 确认应用账号、数据库名和 SSL 模式与数据库实际配置一致。
5. 查看 RDS 参数组中的 `rds.force_ssl` 与客户端 `sslmode`。
6. 在 RDS 日志中查找对应连接时间的认证失败记录。

网络与 DNS：

```bash
dig +short <rds-endpoint>
nc -vz <rds-endpoint> 5432
```

连接验证：

```bash
psql "host=<rds-endpoint> dbname=<database> user=<user> sslmode=require"
```

## 关于 SSL

不要把关闭 SSL 当作默认修复手段。AWS RDS PostgreSQL 默认可能强制 SSL；更安全的做法是下载 RDS 的 CA 包，使用 `sslmode=verify-full` 并验证主机名。

```bash
curl -O https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
psql "host=<rds-endpoint> dbname=<database> user=<user> \
  sslmode=verify-full sslrootcert=global-bundle.pem"
```

`rds.force_ssl` 应由安全要求决定，客户端应配合 TLS，而不是为了绕过连接问题关闭加密。

## 常见原因

| 现象 | 可能原因 |
| --- | --- |
| 连接超时 | Security Group、子网、路由或实例不可用 |
| 立即拒绝 | 端口错误、实例未监听或网络 ACL |
| 认证失败 | 用户、数据库、密码或 IAM 认证配置错误 |
| 仅 SSL off 失败 | 实例要求 SSL |
| 本地可用、应用不可用 | 应用所在 VPC、DNS、证书或连接池配置不同 |

如果错误持续，导出连接时间、端点、客户端 IP、`sslmode` 和 RDS 日志片段后再提交云支持，避免修改无关参数扩大影响。
