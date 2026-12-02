# MySQL

记录 MySQL 的二进制部署、参数调优和常见运维判断。

## 文档

| 文档 | 内容 |
| --- | --- |
| [二进制安装](MySqlBinaryInstallation.md) | 初始化、配置、启动、改密与验证 |
| [参数调优](MySqlTuning.md) | InnoDB 参数与大小写规则 |

## 查看版本与运行状态

```bash
mysql --version
mysqladmin -uroot -p ping
mysql -uroot -p -e "SELECT VERSION(), @@datadir, @@socket;"
```

调优前应记录版本、硬件、数据规模、读写比例、P95/P99 延迟和当前等待事件。参数修改后必须验证错误日志、连接状态与业务查询，不要只观察单一缓存命中率。
