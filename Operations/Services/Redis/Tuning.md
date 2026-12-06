# Redis AOF 调优

AOF 通过记录写命令提升持久化能力。AOF 重写会生成新的文件快照，期间同时发生文件写入和 fsync，可能引发磁盘压力与延迟抖动。

## 关键参数

```conf
appendonly yes
appendfsync everysec
no-appendfsync-on-rewrite no
aof-rewrite-incremental-fsync yes
```

| 参数 | 作用 | 风险 |
| --- | --- | --- |
| `appendfsync everysec` | 每秒 fsync，兼顾性能与持久性 | 故障时可能丢失约 1 秒数据 |
| `appendfsync always` | 每批写入后 fsync | 延迟最高，但持久性更强 |
| `appendfsync no` | 交给操作系统刷新 | 故障时丢失窗口不可控 |
| `no-appendfsync-on-rewrite` | 重写期间是否暂停 fsync | 设为 `yes` 可减轻 IO 竞争，但扩大数据丢失窗口 |
| `aof-rewrite-incremental-fsync` | 分批执行重写文件 fsync | 降低单次阻塞，不等同于取消持久化 |

## 高负载时的配置

如果 AOF 重写与正常写入争抢磁盘，可临时采用：

```conf
no-appendfsync-on-rewrite yes
aof-rewrite-incremental-fsync yes
```

`appendfsync no` 不建议作为默认生产方案。它不能直接解决重写问题，还会显著降低持久性保证。

## 查看状态

```bash
redis-cli INFO persistence
redis-cli CONFIG GET appendfsync
redis-cli CONFIG GET no-appendfsync-on-rewrite
iostat -x 1
```

重点观察：

- `aof_rewrite_in_progress`
- `aof_last_bgrewrite_status`
- `aof_last_write_status`
- `latest_fork_usec`
- `rdb_last_bgsave_status`

## 应用与验证

```bash
redis-cli CONFIG REWRITE
redis-cli CONFIG GET appendfsync
```

修改前备份配置，评估可接受的数据丢失窗口，并在测试环境模拟重写负载。持久化优化不能以静默丢失关键数据为代价。
