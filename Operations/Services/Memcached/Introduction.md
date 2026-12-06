# Memcached 简介

Memcached 是分布式内存键值缓存，通常用于缓存数据库查询、API 响应和页面片段。数据保存在内存中，进程重启后不保证恢复。

## 与 Redis 的区别

| 对比项 | Memcached | Redis |
| --- | --- | --- |
| 数据模型 | 简单的键值缓存 | 字符串、列表、集合、哈希、有序集合等 |
| 持久化 | 不提供内建持久化 | 支持 RDB/AOF |
| 复制与高可用 | 依赖客户端或多层方案 | 支持复制、Sentinel、Cluster |
| 过期与淘汰 | LRU 类缓存模型 | 多种 maxmemory 策略 |
| 典型用途 | 简单缓存、短生命周期对象 | 缓存、计数、排序、队列、会话等 |

两者性能取决于网络、对象大小、并发和具体操作，不能说 Redis 在所有场景都比 Memcached 快。Memcached 的简单模型在多线程、纯键值缓存场景仍然具有优势。

## 基本操作

```bash
printf 'set demo 0 60 5\r\nhello\r\nget demo\r\nquit\r\n' | nc 127.0.0.1 11211
```

```text
STORED
VALUE demo 0 5
hello
END
```

参数含义：

```text
set <key> <flags> <exptime-seconds> <bytes>
```

## 部署检查

```bash
systemctl status memcached
ss -lntup | grep 11211
echo stats | nc 127.0.0.1 11211
```

生产环境默认只监听私网或 localhost，并通过防火墙限制访问。Memcached 不应直接暴露到互联网。

## 缓存设计

- Key 应包含业务命名空间和版本，例如 `catalog:v2:item:42`。
- Value 保持小而可重建，避免缓存超大数据对象。
- 为热点数据设置抖动 TTL，防止集中失效。
- 监控命中率、淘汰数、连接数和对象大小。
- 缓存缺失必须能够安全回源，不能把缓存当作唯一数据源。

官方网站：<https://memcached.org/>
