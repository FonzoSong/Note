# Ceph

Ceph 在统一集群中提供对象、块和文件存储，核心是 RADOS、CRUSH、OSD 与 Monitor。

## 文档

| 文档 | 内容 |
| --- | --- |
| [Ceph 简介](WhatIsCeph.md) | 架构、组件、存储接口与适用场景 |

## 健康检查

```bash
ceph -s
ceph osd tree
ceph osd df
ceph health detail
ceph df
```

排障时先查看 `HEALTH_ERR` 与 PG 状态，再核对 OSD、Monitor、网络和故障域。恢复操作可能触发大规模数据回填，应评估恢复带宽、客户端延迟和副本完整性。
