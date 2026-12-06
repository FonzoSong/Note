# Linux 运维

记录 Linux 文件系统、用户权限、网络、服务管理、存储、性能和故障排查。命令默认适用于 RHEL/CentOS/Rocky Linux 一类发行版；Debian/Ubuntu 差异会单独标注。

## 文档

| 分类 | 文档 |
| --- | --- |
| 文件和权限 | [文件系统](LinuxFiles.md)、[用户与用户组](LinuxUsersAndGroups.md) |
| 网络与远程访问 | [网络配置](Networking.md)、[SSH 排障](Ssh.md) |
| 服务与启动 | [systemd](Systemd.md)、[服务器基础](LinuxServerBasics.md) |
| 存储 | [LVM](LvmConfiguration.md)、[NFS](NfsSetup.md) |
| 构建与包管理 | [源码编译](LinuxSourceBuilds.md)、[本地软件源](LocalPackageRepositories.md) |
| 性能与编辑 | [性能分析](LinuxPerformance.md)、[Vim 排障](VimTroubleshooting.md) |
| 面试复习 | [Linux 面试速记](LinuxInterviewNotes.md) |
| 外部资料 | [阿里云 Linux 故障排查手册](AlibabaCloudLinuxTroubleshootingGuide.pdf) |

## 常用基线检查

```bash
uname -a
cat /etc/os-release
systemctl --failed
free -h
df -hT
ss -lntup
```

排障时先保留现场：记录时间、主机、命令、错误原文和相关日志，再变更配置。涉及磁盘、网络、用户权限或内核参数的操作，应先确认影响范围与回滚方式。
