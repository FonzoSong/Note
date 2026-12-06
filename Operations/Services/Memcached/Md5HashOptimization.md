# Memcached 哈希算法调整

Memcached 的哈希算法影响键在哈希表中的分布，不影响缓存数据的密码学安全性。Memcached 1.5.6 的 `-o hash_algorithm` 可选值以实际 `memcached -h` 输出为准，常见为 `jenkins` 和 `murmur3`。

## 查看支持值

```bash
memcached -h | grep -A2 hash_algorithm
```

示例输出可能为：

```text
hash_algorithm: the hash table algorithm
default is murmur3 hash. options: jenkins, murmur3
```

这说明不能把该版本配置为 `md5`。如果目标是复现旧节点或特定客户端的分布，应选择系统实际支持的算法。

## 配置 Jenkins 哈希

RHEL 系常见环境文件：

```ini
# /etc/sysconfig/memcached
PORT="11211"
USER="memcached"
MAXCONN="2048"
CACHESIZE="256"
OPTIONS="-l 127.0.0.1,::1 -o hash_algorithm=jenkins"
```

systemd unit 应显式引用这些变量：

```ini
[Service]
EnvironmentFile=/etc/sysconfig/memcached
ExecStart=/usr/bin/memcached -p ${PORT} -u ${USER} -m ${CACHESIZE} -c ${MAXCONN} $OPTIONS
```

应用：

```bash
sudo systemctl daemon-reload
sudo systemctl restart memcached
sudo systemctl status memcached --no-pager
ss -lntup | grep 11211
```

## 集群一致性

哈希算法改变后，键到节点或桶的映射可能变化，现有缓存可能大面积未命中。多节点或客户端分片环境应：

- 先确认各节点和客户端使用相同算法；
- 在低峰期滚动变更；
- 评估缓存击穿和回源压力；
- 必要时预热热点数据或保留旧集群并行运行。

## 算法差异

| 算法 | 特点 |
| --- | --- |
| Murmur3 | 速度快、分布均匀，较新版本常用 |
| Jenkins | 经典非加密哈希，兼容旧配置 |

两者都不是密码学哈希，不能用于密码存储或完整性证明。具体性能和碰撞分布应以实际版本、键分布和基准测试为准。
