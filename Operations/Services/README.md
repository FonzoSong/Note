# 基础服务

记录企业基础设施中常见服务的部署、配置和排障。每类服务先说明数据路径与故障边界，再给出具体命令。

## 服务目录

| 服务 | 职责 | 入口 |
| --- | --- | --- |
| Ansible | 配置管理与自动化 | [Ansible](Ansible/README.md) |
| Ceph | 分布式对象、块和文件存储 | [Ceph](Ceph/README.md) |
| frp | 内网穿透与反向代理 | [frp](Frp/README.md) |
| Harbor | 私有镜像仓库 | [Harbor](Harbor/README.md) |
| Memcached | 内存键值缓存 | [Memcached](Memcached/README.md) |
| Nginx | Web、反向代理与负载均衡 | [Nginx](Nginx/README.md) |
| RabbitMQ | 消息队列 | [RabbitMQ](RabbitMq/README.md) |
| Redis | 缓存与数据结构服务 | [Redis](Redis/README.md) |
| Tomcat | Java Web 应用服务器 | [Tomcat](Tomcat/README.md) |

## 通用排障顺序

1. 确认进程、端口和版本。
2. 检查配置语法和实际加载的配置。
3. 查看服务日志与系统资源。
4. 验证 DNS、网络、证书和依赖服务。
5. 记录恢复结果，并补充监控或告警。
