# Redis 主从复制与 Sentinel

Redis 复制把一个主节点的数据同步到一个或多个副本。Sentinel 负责监控主从节点、判断故障并执行主节点切换。

## 基础拓扑

```mermaid
flowchart TD
    App[应用 / Sentinel] --> Master[(Redis Master)]
    Master --> Replica1[(Replica 1)]
    Master --> Replica2[(Replica 2)]
    S1[Sentinel 1] --> Master
    S1 --> Replica1
    S1 --> Replica2
```

生产环境通常至少部署三个 Sentinel，并放在不同故障域。副本数量与仲裁阈值应避免脑裂。

## 主节点配置

```conf
bind 10.0.0.11
protected-mode yes
port 6379
daemonize yes
appendonly yes

requirepass "replace-with-strong-password"
masterauth "replace-with-strong-password"
```

不要用 `bind 0.0.0.0` 加 `protected-mode no` 直接暴露到公网。防火墙只允许副本、Sentinel 和应用网段访问。

## 副本配置

```conf
replicaof 10.0.0.11 6379
masterauth "replace-with-strong-password"
requirepass "replace-with-strong-password"
replica-read-only yes
```

Redis 5 及更早版本可能使用 `slaveof`，Redis 6 起推荐 `replicaof`。旧版本升级应同时更新 Sentinel 与应用客户端。

复制验证：

```bash
redis-cli -h 10.0.0.11 INFO replication
redis-cli -h 10.0.0.12 INFO replication
redis-cli -h 10.0.0.11 SET demo ok
redis-cli -h 10.0.0.12 GET demo
```

关注 `role`、`master_link_status`、`master_last_io_seconds_ago`、`slave_repl_offset` 和复制积压缓冲区。

## Sentinel 配置

```conf
bind 10.0.0.11
port 26379
daemonize yes
protected-mode yes
sentinel monitor mymaster 10.0.0.11 6379 2
sentinel auth-pass mymaster replace-with-strong-password
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

三个 Sentinel 都需要能访问主从节点，并使用相同监控配置。Sentinel 本身应使用密码或受控网络保护；实际参数以 Redis 版本支持为准。

## 故障转移

```bash
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
redis-cli -p 26379 SENTINEL failover mymaster
redis-cli -p 26379 SENTINEL replicas mymaster
```

手动 failover 会影响客户端写入，应只在演练或故障处置时执行。

## 客户端要求

- 使用支持 Sentinel 的客户端，服务发现与重连逻辑完整。
- 设置连接、读写和命令超时。
- 明确写请求必须发送到当前主节点。
- 处理故障转移期间的短暂写入失败。
- 监控复制延迟、Sentinel 仲裁和事件日志。

Redis 复制是异步的，故障切换可能丢失尚未传播的写入。对强一致要求高的数据应评估 WAIT、持久化、业务补偿或改用更适合事务的存储。
