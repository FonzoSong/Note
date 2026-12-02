# systemd 服务单元

systemd 是多数现代 Linux 发行版的初始化系统和服务管理器。服务单元以 `.service` 结尾，描述启动命令、依赖、运行用户和安装位置。

## 单元文件位置

| 位置 | 用途 |
| --- | --- |
| `/usr/lib/systemd/system/` | 发行版或软件包提供的默认单元 |
| `/etc/systemd/system/` | 管理员自定义或覆盖默认单元 |
| `/run/systemd/system/` | 运行时临时单元 |
| `~/.config/systemd/user/` | 用户级服务 |

本地修改优先使用 drop-in，而不是直接编辑软件包提供的单元：

```text
/etc/systemd/system/myapp.service.d/override.conf
```

## 基本结构

```ini
[Unit]
Description=My Application
Documentation=https://example.com/docs
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=-/etc/myapp.env
ExecStart=/opt/myapp/bin/server
Restart=on-failure
RestartSec=5s
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

## Unit

| 参数 | 作用 |
| --- | --- |
| `Description` | 人类可读描述 |
| `After` / `Before` | 仅决定启动顺序 |
| `Requires` | 强依赖，依赖失败时自身受影响 |
| `Wants` | 弱依赖，依赖失败不一定阻止自身 |
| `ConditionPathExists` | 满足条件时执行 |

`After` 不表示依赖，也不保证被依赖服务一定成功；需要启动依赖时同时使用 `Wants` 或 `Requires`。

## Service

### 进程类型

| 类型 | 适用场景 |
| --- | --- |
| `simple` | `ExecStart` 启动的进程保持前台运行 |
| `exec` | 启动完成后才继续处理后续单元 |
| `forking` | 传统守护进程自行 fork 到后台 |
| `oneshot` | 一次性任务，执行完即退出 |
| `notify` | 主进程通过 `sd_notify` 报告就绪 |

不理解应用如何运行时，不要随意使用 `forking`。Type 配错会导致启动超时、服务状态误判或重启风暴。

### 关键参数

| 参数 | 作用 |
| --- | --- |
| `ExecStart` | 启动命令；可有多条，但类型和覆盖规则不同 |
| `ExecStop` | 自定义停止动作 |
| `ExecReload` | 自定义 reload 动作 |
| `Restart` | `no`、`on-failure`、`on-abnormal` 等 |
| `WorkingDirectory` | 工作目录 |
| `EnvironmentFile` | 从文件读取环境变量；前置 `-` 表示文件可缺省 |
| `User` / `Group` | 降权运行 |
| `UMask` | 设置默认文件权限位 |

命令行可按 systemd 规则拆分参数。包含空格的参数使用双引号，百分号有时间/路径等特殊含义时按文档转义。

## 安全加固

```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/myapp
RestrictSUIDSGID=true
```

这些选项会限制服务可见文件系统和权限。应用需要写入、挂载或使用特殊能力时，应逐项开放，不要为了“先跑起来”直接设置 `ProtectSystem=false` 或 `NoNewPrivileges=false`。

## 资源与日志

```ini
LimitNOFILE=65535
CPUQuota=50%
MemoryMax=1G
TasksMax=256
```

查看日志：

```bash
journalctl -u myapp.service -n 200 --no-pager
journalctl -u myapp.service -f
systemctl show myapp --property=MainPID,StatusText,ActiveState,SubState
```

## 管理流程

```bash
sudo systemctl daemon-reload
sudo systemctl start myapp
sudo systemctl status myapp --no-pager
sudo systemctl enable --now myapp
sudo systemctl disable --now myapp
```

修改单元后先运行 `systemd-analyze verify myapp.service`，再 `daemon-reload`。排障时同时检查 unit、服务日志和应用自身日志，不能只看 `active (running)`。

## Timer

一次性任务可用 timer 替代 cron：

```ini
# myjob.service
[Unit]
Description=Run backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

```ini
# myjob.timer
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myjob.timer
systemctl list-timers --all
```
