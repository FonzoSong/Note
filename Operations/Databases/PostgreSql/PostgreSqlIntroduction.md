# PostgreSQL 简介

PostgreSQL 是开源对象关系数据库，强调 SQL 标准兼容、扩展性、事务一致性和丰富的数据类型。

## 基本概念

| 概念 | 说明 |
| --- | --- |
| Database | 独立数据库，包含 schema、表、索引和扩展 |
| Schema | 数据库内的命名空间与对象容器 |
| Table | 行与列组成的结构，可继承并通过访问方法存储 |
| Transaction | 具备 ACID 属性的操作单元 |
| MVCC | 多版本并发控制，使读写能够并发进行 |
| WAL | 预写日志，用于恢复与复制 |

PostgreSQL 的默认表访问方法为 heap，表中行版本由 MVCC 管理。B-tree、Hash、GIN、GiST、BRIN 等是索引访问方法，不应与“可切换的数据库存储引擎”概念混为一谈。

## 进程模型

```text
Client
  → postmaster 接受连接
  → 为连接分配后端进程
  → 后端进程读取缓冲区 / WAL
  → 后台进程执行检查点、清理、复制与恢复
```

常见后台进程包括 checkpointer、background writer、WAL writer、autovacuum launcher 与 replication launcher。

## 核心能力

- ACID 事务与多版本并发控制；
- 复杂查询、CTE、窗口函数与并行查询；
- JSONB、数组、范围、网络和地理空间等扩展类型；
- 外键、唯一、检查、排除等约束；
- 存储过程、函数、触发器和自定义扩展；
- 逻辑复制、流复制与时间点恢复；
- 丰富的索引类型和查询计划工具。

## 常用检查

```bash
psql --version
psql -h <host> -U <user> -d <database> -c "SELECT version();"
```

```sql
SELECT current_database(), current_user, inet_server_addr();
SELECT datname, numbackends FROM pg_stat_database;
SELECT pid, state, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE state <> 'idle';
```

## 运维重点

- 监控连接数、长事务、锁等待、复制延迟和磁盘空间；
- 为关键查询使用 `EXPLAIN (ANALYZE, BUFFERS)`；
- 保持 autovacuum 有效，避免膨胀和事务 ID 回卷风险；
- 备份必须包含基础备份、WAL 归档并定期做恢复演练；
- 连接池应限制后端连接数，避免数据库被过多会话压垮。
