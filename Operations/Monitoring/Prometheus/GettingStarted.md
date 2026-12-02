# Prometheus 快速入门

Prometheus 是开源的指标采集、时序存储和告警工具包。它默认通过 Pull 模式抓取目标暴露的指标，并使用 PromQL 查询时间序列。

## 数据流

```mermaid
flowchart LR
    Targets[应用 / Exporter] --> Prometheus[Prometheus Server]
    Prometheus --> Query[PromQL / API]
    Query --> Grafana[Grafana]
    Prometheus --> Alertmanager[Alertmanager]
    Alertmanager --> Notify[邮件 / IM / 工单]
```

Prometheus 本身不负责完整展示和通知路由，通常还需配合 Grafana、Alertmanager 和 Exporter。

## 最小配置

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["10.0.0.10:9100"]
```

启动：

```bash
prometheus \
  --config.file=prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus
```

## 验证

打开 `http://<prometheus>:9090`：

1. 在 **Status → Targets** 确认目标为 `UP`。
2. 查询 `up{job="node"}`。
3. 查询一个指标并用 `rate()` 观察变化。

```promql
up
node_cpu_seconds_total
rate(node_cpu_seconds_total[5m])
```

## 组件

| 组件 | 作用 |
| --- | --- |
| Prometheus Server | 抓取、存储和查询指标 |
| Exporter | 将目标指标转换为 Prometheus 格式 |
| Alertmanager | 告警分组、抑制、静默和通知 |
| Grafana | 查询与可视化 |
| Pushgateway | 接收短任务或批处理推送 |

## 注意

- 指标标签不应包含高基数用户 ID、Trace ID 或完整 URL。
- 新目标先确认网络可达、路径、协议和证书，再调整抓取间隔。
- 长期存储、跨集群查询和高可用需要额外架构，不应把所有问题都归因于 Prometheus 本身。

![Prometheus 架构示意](https://raw.githubusercontent.com/FonzoSong/NoteImages/master/img/promtheus.png)
