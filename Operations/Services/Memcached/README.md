# Memcached

Memcached 是分布式内存键值缓存，适合短小、可重建、对持久化没有要求的缓存对象。

## 文档

| 文档 | 内容 |
| --- | --- |
| [Memcached 与 Redis](Introduction.md) | 定位、数据结构、持久化与使用场景 |
| [哈希算法调整](Md5HashOptimization.md) | `hash_algorithm`、systemd 配置与算法比较 |

## 运行检查

```bash
systemctl status memcached
ss -lntup | grep 11211
echo stats | nc 127.0.0.1 11211
printf 'set demo 0 60 5\r\nhello\r\nget demo\r\nquit\r\n' | nc 127.0.0.1 11211
```

Memcached 不提供持久化和复杂权限模型。暴露到不可信网络前，应通过防火墙、私网和认证代理限制访问；缓存缺失必须能够回源恢复。
