# Harbor

Harbor 是支持项目、RBAC、镜像复制、扫描和垃圾回收的私有 OCI 镜像仓库。

## 文档

| 文档 | 内容 |
| --- | --- |
| [自签名证书](SelfSignedCertificates.md) | TLS 证书与客户端信任配置 |

## 检查清单

```bash
curl -Ik https://<harbor-host>/
docker login <harbor-host>
docker push <harbor-host>/<project>/<image>:<tag>
```

- 客户端必须信任 Harbor 的 CA；`insecure-registries` 只适合受控测试环境。
- 凭据放入 Docker/Podman 凭据存储，不写入脚本或仓库。
- 删除镜像后，实际存储空间可能仍需执行垃圾回收才能释放。
- 备份数据库、对象存储、证书和配置，并验证恢复流程。
