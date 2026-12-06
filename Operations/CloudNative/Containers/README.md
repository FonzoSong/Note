# 容器

记录容器镜像、运行时和多容器编排。容器共享宿主机内核，它不是轻量虚拟机；隔离能力取决于 Namespace、Cgroup、Capability、Seccomp 与安全策略。

## 文档

| 主题 | 文档 | 内容 |
| --- | --- | --- |
| Docker | [Docker](Docker/README.md) | 镜像代理与 Dockerfile |
| Podman | [Podman](Podman/README.md) | 镜像仓库配置 |
| Compose | [Docker Compose](DockerCompose.md) | 多服务定义、网络与数据卷 |

## 常用命令

```bash
docker ps
docker images
docker logs --tail=200 <container>
docker inspect <container>
```

Podman 的基本操作与 Docker 接近，但默认采用 daemonless 和无根模式：

```bash
podman ps
podman images
podman inspect <container>
```

## 安全边界

- 避免使用 `--privileged`；需要额外能力时只添加必要 Capability。
- 不要把 Docker Socket 挂载到不受信任容器。
- 镜像应固定可追踪标签或 digest，避免生产依赖 `latest`。
- 敏感配置通过 Secret 或运行时环境注入，不写入镜像层。
