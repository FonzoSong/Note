# Prometheus

Prometheus 是面向时间序列的指标采集与告警系统，默认通过 Pull 模式抓取 Exporter 和目标服务暴露的 `/metrics`。

## 文档

| 文档 | 内容 |
| --- | --- |
| [快速入门](GettingStarted.md) | Prometheus 的定位、组件与数据流 |
| [Kubernetes TLS 排障](KubernetesTroubleshooting.md) | kubelet 证书缺少 IP SAN 时如何处理 |

## 核心组件

| 组件 | 职责 |
| --- | --- |
| Prometheus Server | 抓取、存储和查询时间序列 |
| Exporter | 将目标指标转换为 Prometheus 格式 |
| Alertmanager | 分组、抑制和发送告警 |
| Grafana | 可视化与仪表盘 |
| Pushgateway | 接收短任务或批处理推送 |

## PromQL 基础

```promql
up
sum by (namespace) (rate(container_cpu_usage_seconds_total[5m]))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

排查前先区分“目标未被抓取”“抓取失败”和“指标值异常”。`up`、Target 页面和近期错误日志通常比直接修改查询更有效。
