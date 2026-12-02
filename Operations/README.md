# 运维笔记

本目录记录 Linux、Shell、数据库、中间件、监控、容器和云原生平台的实践。重点保留可复现的命令、配置、排障路径与安全边界。

## 主题入口

| 主题 | 入口 | 内容 |
| --- | --- | --- |
| Linux 与 Shell | [Linux](Linux/README.md)、[Shell](Shell/README.md) | 系统管理、网络、存储与脚本 |
| 云原生 | [CloudNative](CloudNative/README.md) | 容器、Kubernetes 与零信任架构 |
| 系统架构 | [SystemArchitecture](SystemArchitecture/README.md) | 零信任、服务通信与架构设计 |
| 数据库 | [Databases](Databases/README.md) | MySQL 与 PostgreSQL |
| 数据工程 | [DataEngineering](DataEngineering/README.md) | Dataphin 与数仓分层 |
| 监控 | [Monitoring](Monitoring/README.md) | 指标、Prometheus 与 Zabbix |
| 基础服务 | [Services](Services/README.md) | Web、缓存、消息队列和存储服务 |

## 参考环境

| 项目 | 参考版本 |
| --- | --- |
| Kubernetes | v1.32.3 |
| 操作系统 | Red Hat Enterprise Linux 9.5 |
| CNI | Cilium v1.17.2 |

版本仅表示笔记验证环境。命令执行前仍需确认目标主机、发行版和版本是否一致。

## 记录边界

普通软件安装通常直接使用发行版包管理器，因此不重复抄录完整安装手册。以下内容会重点保留：

- 多组件平台的拓扑、依赖和初始化顺序；
- 安装失败、版本冲突和网络问题的排查方式；
- 升级、缩容、数据迁移等高风险操作；
- 可验证配置是否生效的命令与回滚步骤。

## 安全提醒

- 修改磁盘、分区、网络或防火墙前，先确认目标主机和回滚路径。
- 生产变更避免直接复制示例变量，尤其注意设备名、接口名、CIDR 和凭据。
- 密钥、Token 与私钥不得提交到仓库；示例统一使用占位值。
