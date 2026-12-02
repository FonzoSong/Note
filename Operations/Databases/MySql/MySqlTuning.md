# MySQL 参数调优

MySQL 调优应先定位瓶颈，再修改少量参数。没有负载数据时直接套用“万能配置”可能增加内存压力、降低写入可靠性或掩盖慢查询。

## 收集基线

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'innodb%';
SHOW VARIABLES LIKE 'lower_case%';
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW ENGINE INNODB STATUS\G
```

同时记录 CPU、内存、磁盘 IOPS、连接数、QPS/TPS、慢查询和 P95/P99 延迟。

## 常见 InnoDB 参数

| 参数 | 作用 | 调整原则 |
| --- | --- | --- |
| `innodb_buffer_pool_size` | 缓存数据页和索引页 | 专用数据库可占可用内存的较大比例，但要为 OS、连接和其他进程留余量 |
| `innodb_log_file_size` | redo 日志文件大小 | 增大可减少检查点频率，但会延长恢复时间 |
| `innodb_io_capacity` | 后台 IO 能力基线 | 根据实际存储 IOPS 设置，不能只按磁盘接口猜测 |
| `innodb_flush_log_at_trx_commit` | 事务日志刷盘策略 | `1` 更安全；降低会扩大故障时的数据丢失窗口 |
| `innodb_flush_method` | 文件与缓存 I/O 方式 | 结合文件系统、OS 和存储测试选择 |
| `innodb_thread_concurrency` | 并发线程限制 | 通常先依赖默认和实际压测，避免盲目限制 |

示例配置只表示单位写法：

```ini
[mysqld]
innodb_buffer_pool_size=4G
innodb_log_file_size=1G
innodb_io_capacity=2000
```

修改前先确认实例可用内存、实例规格和现有值。部分参数需要重启，不能在线热改；redo 日志调整方式也随 MySQL 版本变化。

## 最大连接数

```sql
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Max_used_connections';
SHOW STATUS LIKE 'Aborted_connects';
```

持续增加 `max_connections` 不是扩容方案。每个连接都有内存成本，连接池配置不当还可能放大数据库压力。应同时检查连接泄漏、慢查询、锁等待和线程池行为。

## 表名大小写

```sql
SHOW VARIABLES WHERE Variable_name LIKE 'lower_case_%';
```

| 参数 | 说明 |
| --- | --- |
| `lower_case_file_system` | 文件系统是否大小写不敏感 |
| `lower_case_table_names` | 表名比较和存储规则 |

Linux 上常见默认值为 `0`，表名区分大小写；Windows/macOS 的默认值可能不同。`lower_case_table_names` 在 MySQL 8.0 初始化后通常不能安全修改，跨平台迁移前后必须提前统一命名，不能只在运行中修改参数。

## 调优方法

1. 用慢查询日志和 `performance_schema` 找出高频或高延迟 SQL。
2. 检查执行计划和索引，而不是先改全局参数。
3. 一次只改一组参数，记录变更前后指标。
4. 在接近生产的数据量和并发下验证。
5. 准备重启、回滚和数据保护方案。

## 常见误区

- `buffer_pool` 越大越好：可能触发 swap 或挤占 OS 缓存。
- `max_connections` 越高越好：可能耗尽内存并让故障扩散。
- 关闭 `doublewrite` 一定更快：会降低异常断电时的一致性保障。
- `innodb_flush_log_at_trx_commit=0` 适合生产：会扩大已提交事务的丢失窗口。

生产参数的价值在于与工作负载匹配，而不是增加参数条目数量。
