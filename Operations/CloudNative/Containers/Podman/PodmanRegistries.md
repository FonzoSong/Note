# Podman 镜像仓库配置

Podman 使用 `registries.conf` 控制镜像短名称搜索、私有仓库和 TLS/认证策略。根用户读取 `/etc/containers/registries.conf`，rootless 用户还可读取用户级配置。

## 配置搜索仓库

```toml
unqualified-search-registries = ["docker.io", "quay.io", "registry.example.com"]

[[registry]]
location = "registry.example.com"
insecure = false
```

当执行：

```bash
podman pull alpine:3.20
```

Podman 会按 `unqualified-search-registries` 的顺序解析短名称。生产环境应明确镜像来源，避免同名镜像来自非预期仓库。

## 私有仓库 TLS

可信 CA 通常放入：

```text
/etc/containers/certs.d/<registry-host>/ca.crt
```

登录：

```bash
podman login registry.example.com
podman pull registry.example.com/team/app:1.0
```

## 验证

```bash
podman info
podman search --list-tags registry.example.com/team/app
podman pull registry.example.com/team/app:1.0
```

`insecure = true` 会跳过 TLS 验证，只适用于隔离测试环境；它会暴露凭据和镜像内容，不应作为生产默认配置。
