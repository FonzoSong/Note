# Ceph 简介

Ceph 是开源分布式存储系统，在同一个集群中提供对象、块和文件存储。它由 Sage Weil 在博士研究期间创立，2004 年首次发布，后来成为 OpenStack、云平台和大规模数据存储的重要基础设施。

## RADOS 与 CRUSH

Ceph 的核心是 RADOS（Reliable Autonomic Distributed Object Store）。RADOS 把数据分布到多个 OSD，并通过 CRUSH（Controlled Replication Under Scalable Hashing）计算对象所在的故障域。

CRUSH 不依赖集中式对象位置表，因此客户端可以并行计算目标 OSD。数据是否均匀、副本是否落在不同故障域，取决于 CRUSH Map、设备权重、PG 数量和集群拓扑。

## 核心组件

| 组件 | 职责 |
| --- | --- |
| Monitor（MON） | 维护集群状态、成员和映射信息 |
| Manager（MGR） | 提供监控指标、Dashboard 和模块 |
| OSD | 保存对象数据并参与复制、恢复 |
| MDS | 为 CephFS 管理元数据，仅文件存储需要 |
| Librados | 应用访问 RADOS 的客户端库 |
| RGW | 提供 S3/Swift 兼容对象接口 |

## 三种存储接口

### 对象存储（RADOS Gateway）

通过 S3 或 Swift API 访问对象，适合图片、备份、数据湖等场景。

### 块存储（RBD）

提供精简配置、快照和克隆的块设备，可作为虚拟机磁盘或容器卷后端。

### 文件存储（CephFS）

提供 POSIX 语义的共享文件系统，由 MDS 管理元数据。CephFS 适合共享目录和并行文件访问，但并不能让所有应用自动获得优于本地文件系统的延迟。

## 优势与边界

优势：

- 统一对象、块和文件接口；
- 支持横向扩展和故障域感知；
- 支持副本或纠删码保护；
- 可在通用硬件上构建大规模存储。

边界：

- 集群性能受网络、OSD 磁盘、PG 分布和恢复流量影响；
- 扩容和数据恢复可能产生显著后台负载；
- 文件存储还需要额外关注 MDS、客户端缓存与元数据压力；
- 副本和纠删码不能替代备份，逻辑删除和勒索软件仍需独立保护。

## 健康检查

```bash
ceph -s
ceph health detail
ceph osd tree
ceph osd df
ceph pg stat
```

看到 `HEALTH_WARN` 不能只执行清除告警，应先确认 PG 是否降级、OSD 是否掉线、容量是否接近上限以及恢复是否仍在进行。
