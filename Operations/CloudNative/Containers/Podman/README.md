# Podman

Podman 是无常驻守护进程的容器引擎，默认支持 rootless 容器，并提供与 Docker 接近的命令行体验。

## 文档

| 文档 | 内容 |
| --- | --- |
| [镜像仓库配置](PodmanRegistries.md) | `registries.conf` 与短名称解析 |

## 常用命令

```bash
podman info
podman pull docker.io/library/alpine:3.20
podman run --rm alpine:3.20 uname -a
podman ps -a
```

rootless 场景中，端口、卷权限和网络能力受用户命名空间限制。配置私有仓库时还要考虑 TLS 证书位置、认证文件和 registry 的短名称策略。
