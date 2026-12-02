# 监控体系

监控的目标是尽早发现业务退化、容量不足和故障扩散，并为定位与复盘提供证据。

## 两条观察主线

### 基础设施：USE

USE 方法从资源使用情况出发：

| 指标 | 含义 | 典型问题 |
| --- | --- | --- |
| Utilization | 资源使用率 | CPU、内存、磁盘或带宽接近上限 |
| Saturation | 饱和度 | 请求排队、连接积压、I/O wait 升高 |
| Errors | 错误 | 丢包、重传、磁盘错误、OOM、服务失败 |

| 资源 | 重点指标 |
| --- | --- |
| CPU | 使用率、load average、run queue、steal |
| Memory | 可用内存、swap、page fault、OOM |
| Disk | 容量、IOPS、吞吐、await、错误 |
| Network | 带宽、丢包、重传、连接数、错误 |

### 业务系统：Four Golden Signals

| 信号 | 含义 | 建议维度 |
| --- | --- | --- |
| Latency | 延迟 | P50/P95/P99，区分成功与失败请求 |
| Traffic | 流量 | QPS、并发连接、消息数量 |
| Errors | 错误 | 显式错误、隐式失败、业务异常 |
| Saturation | 饱和度 | 队列长度、并发上限、资源余量 |

## 指标与日志

| 类型 | 适合回答 | 注意点 |
| --- | --- | --- |
| Metrics | 趋势、容量、告警 | 控制标签基数与聚合成本 |
| Logs | 具体事件、错误上下文 | 结构化、采样并避免敏感信息 |
| Traces | 跨服务调用链与延迟归因 | 采样、上下文传播和存储成本 |
| Audit | 谁在何时做了什么 | 防篡改、保留周期与访问控制 |

## Pull 与 Push

- **Pull**：监控服务主动抓取目标，目标需可被访问；适合 Prometheus 和稳定网络环境。
- **Push**：目标主动发送数据；适合短任务、不可路由目标或跨网络区域，但需要鉴权、去重和过期策略。

## 告警原则

- 告警应绑定可执行动作和负责人，避免“只会响、没人处理”。
- 对症状告警优先于对单一原因告警，并设置合适的持续时间、分组和抑制。
- 每个 SLO 应明确 SLI、目标、错误预算和告警阈值。
- 定期演练通知链路，检查静默、恢复通知和告警风暴。

## 子目录

- [Prometheus](Prometheus/README.md)：指标采集、PromQL 与 Kubernetes 排障
- [Zabbix](Zabbix/README.md)：主机监控与集中告警
- [性能指标解释](PerformanceIndicators.md)：QPS、TPS、RT 与并发
