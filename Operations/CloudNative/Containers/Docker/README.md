# Docker

记录 Docker 守护进程的代理配置、镜像构建和常见使用边界。

## 文档

| 文档 | 内容 |
| --- | --- |
| [Docker 代理](DockerProxy.md) | Shell、系统环境与 systemd 代理配置 |
| [Dockerfile 指南](DockerfileGuide.md) | 构建原则、多阶段构建与常用指令 |

## 快速检查

```bash
docker version
docker info
docker system df
```

- `docker info` 可确认存储驱动、Cgroup、代理与运行时状态。
- `docker system df` 只统计 Docker 管理的数据；清理前确认会删除镜像、容器、卷或构建缓存。
- 守护进程配置修改后执行 `systemctl daemon-reload` 并重启 Docker，再重新验证拉取与构建。
