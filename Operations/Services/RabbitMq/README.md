# RabbitMQ

RabbitMQ 基于 AMQP 提供消息路由、确认、持久化与队列管理。

## 文档

| 文档 | 内容 |
| --- | --- |
| [连接数限制](ConnectionLimit.md) | 用户级、系统级和 systemd 级文件描述符配置 |

## 检查命令

```bash
rabbitmqctl status
rabbitmqctl list_connections
rabbitmqctl list_queues name messages consumers
rabbitmq-diagnostics check_port_connectivity
```

连接数问题可能来自客户端重连风暴、文件描述符限制、内存告警或节点间网络异常。扩容前应先确认连接泄漏和心跳配置。
