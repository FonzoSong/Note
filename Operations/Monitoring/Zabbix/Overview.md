# Zabbix 概览

Zabbix 是开源监控平台，可采集主机、网络设备、应用和业务指标，并基于触发器、动作和媒介发送告警。

## 架构

```mermaid
flowchart LR
    Agent[Zabbix Agent] --> Server[Zabbix Server]
    Proxy[Zabbix Proxy] --> Server
    Server --> DB[(数据库)]
    Frontend[Web Frontend] --> DB
    Server --> Action[Trigger / Action]
    Action --> Channel[邮件 / IM / 工单]
```

## 核心组件

| 组件 | 职责 |
| --- | --- |
| Zabbix Server | 接收数据、计算触发器、执行动作 |
| Database | 保存配置、历史和事件 |
| Web Frontend | 配置和可视化界面 |
| Proxy | 代表 Server 采集远程网络数据 |
| Agent / Agent2 | 在受管主机上采集指标 |

Web Frontend 通常与 Server 分离部署，但小型环境可同机部署。Server 与数据库才是数据处理核心。

## 采集方式

- 被动检查：Server/Proxy 向 Agent 请求数据；
- 主动检查：Agent 主动向 Server/Proxy 发送数据；
- SNMP、IPMI、JMX、HTTP 和脚本等外部检查。

## 基本配置流程

1. 配置主机组、模板和主机。
2. 建立 Item 采集指标。
3. 用 Trigger 表达异常条件。
4. 配置 Media、动作和告警收件人。
5. 验证最新数据、事件和恢复通知。

## 常用检查

```bash
systemctl status zabbix-server zabbix-agent --no-pager
journalctl -u zabbix-server -n 200 --no-pager
ss -lntp | grep -E '10050|10051'
```

主机不可达时，依次检查 Agent 服务、监听地址、`Server`/`ServerActive` 配置、防火墙、Proxy 和最新数据时间。

## 设计原则

- 指标应有明确单位和采集周期。
- 模板复用公共采集项，避免多套标准并存。
- 触发器应对应可操作问题，并配置严重级别。
- 使用维护窗口和抑制规则，避免计划变更产生告警风暴。
- 历史数据保留周期应结合容量、查询和合规要求。
