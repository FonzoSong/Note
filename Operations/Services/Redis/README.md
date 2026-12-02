# Redis

Redis 提供多种内存数据结构，并支持持久化、复制、Sentinel 与 Cluster 等能力。

## 文档

| 文档 | 内容 |
| --- | --- |
| [主从与 Sentinel](Replication.md) | 复制关系和 Sentinel 配置 |
| [AOF 调优](Tuning.md) | 重写期间的 fsync 策略与风险 |
| [常见问题](RedisQAndA.md) | 缓存穿透、击穿与雪崩 |

## 日常检查

```bash
redis-cli INFO server
redis-cli INFO memory
redis-cli INFO persistence
redis-cli --latency
redis-cli CONFIG GET appendfsync
```

不要只根据 `used_memory` 判断内存压力，还应查看碎片率、淘汰次数、阻塞命令、持久化延迟和主从偏移量。修改持久化策略前应明确可接受的数据丢失窗口。
