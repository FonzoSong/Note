# PostgreSQL

记录 PostgreSQL 的基础架构、连接配置和常见问题。

## 文档

| 文档 | 内容 |
| --- | --- |
| [基础介绍](PostgreSqlIntroduction.md) | 进程模型、存储、功能和生态 |
| [常见问题](PostgreSqlQAndA.md) | RDS 连接认证与参数组配置 |

## 快速检查

```bash
psql --version
psql -h <host> -U <user> -d <database> -c "SELECT version();"
```

排查本地 PostgreSQL 时重点查看 `postgresql.conf`、`pg_hba.conf` 和监听地址；云数据库通常通过参数组或控制台修改，不能直接编辑实例文件。
