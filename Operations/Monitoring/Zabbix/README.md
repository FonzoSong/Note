# Zabbix

记录 Zabbix 的监控架构、主机管理、触发器与告警实践。

## 文档

| 文档 | 内容 |
| --- | --- |
| [Zabbix 介绍](Overview.md) | Zabbix 的组件、数据采集方式和适用场景 |

## 检查思路

```bash
systemctl status zabbix-server zabbix-agent
journalctl -u zabbix-server -n 200
```

当主机显示不可达时，依次检查 Agent 服务、监听端口、Server/Agent 的 `Server` 配置、防火墙与最新数据时间。不要只清除告警，应确认采集链路已经恢复。
