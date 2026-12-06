# RabbitMQ 连接数与文件描述符

RabbitMQ 的可用连接数受进程文件描述符、系统上限、内存、网络端口、客户端行为和 RabbitMQ 配置共同限制。只修改 `limits.conf` 往往不足。

## 查看现状

```bash
rabbitmqctl status
systemctl show rabbitmq-server --property=LimitNOFILE
cat /proc/$(pgrep -o beam.smp)/limits
sysctl fs.file-max
```

## systemd 限制

不要直接编辑发行版提供的 unit。创建 drop-in：

```bash
sudo mkdir -p /etc/systemd/system/rabbitmq-server.service.d
sudo tee /etc/systemd/system/rabbitmq-server.service.d/limits.conf >/dev/null <<'EOF'
[Service]
LimitNOFILE=65535
EOF

sudo systemctl daemon-reload
sudo systemctl restart rabbitmq-server
```

重启会短暂中断服务，应安排维护窗口。

## 系统文件上限

```bash
sysctl fs.file-max
```

`fs.file-max` 是系统级总上限，通常远高于单进程需求。如果确需持久修改：

```ini
# /etc/sysctl.d/99-rabbitmq.conf
fs.file-max = 1048576
```

```bash
sudo sysctl --system
```

该值是全局上限，不应与 `LimitNOFILE` 混为一谈。

## 安全限制

用户级限制可通过 `/etc/security/limits.d/rabbitmq.conf` 配置，但 systemd 服务主要由 unit 的 `LimitNOFILE` 决定：

```ini
rabbitmq soft nofile 65535
rabbitmq hard nofile 65535
```

## 连接数不是唯一指标

同时检查：

```bash
rabbitmqctl list_connections name peer_host state
rabbitmqctl list_queues name messages consumers
rabbitmq-diagnostics check_port_connectivity
```

连接快速增长可能来自客户端重连风暴、心跳配置不当、网络抖动或连接泄漏。盲目提升上限只会推迟故障；应先修复连接使用方式，并保留足够的 CPU、内存和文件描述符余量。
