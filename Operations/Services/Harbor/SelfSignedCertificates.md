# Harbor 自签名证书

Harbor 默认通过 HTTPS 提供镜像仓库服务。测试环境可以使用自签名证书，但客户端必须信任对应 CA；把仓库标记为 insecure 只适合受控环境。

## 生成 CA 与服务器证书

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes \
  -keyout harbor-ca.key -out harbor-ca.crt \
  -subj "/CN=Harbor Local CA"

openssl req -newkey rsa:4096 -nodes \
  -keyout harbor.key -out harbor.csr \
  -subj "/CN=registry.example.com"

cat > harbor.ext <<'EOF'
subjectAltName = DNS:registry.example.com
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
EOF

openssl x509 -req -in harbor.csr -CA harbor-ca.crt \
  -CAkey harbor-ca.key -CAcreateserial -days 825 -sha256 \
  -extfile harbor.ext -out harbor.crt
```

私钥应限制为 Harbor 运行用户可读，并放入 Harbor 配置的证书目录。

## 客户端信任 CA

RHEL 系：

```bash
sudo cp harbor-ca.crt /etc/pki/ca-trust/source/anchors/harbor-ca.crt
sudo update-ca-trust
```

Debian/Ubuntu：

```bash
sudo cp harbor-ca.crt /usr/local/share/ca-certificates/harbor-ca.crt
sudo update-ca-certificates
```

Docker 也可以使用 `/etc/docker/certs.d/<registry-host>/ca.crt` 放置 CA。

## 验证

```bash
curl --cacert harbor-ca.crt https://registry.example.com/v2/
docker login registry.example.com
docker push registry.example.com/project/image:tag
```

## insecure 仓库

如果只是隔离测试环境且无法完成 TLS 信任，可将仓库加入 Docker 的 `insecure-registries`：

```json
{
  "insecure-registries": ["registry.example.com:4433"]
}
```

修改后重启 Docker。该方式会取消 TLS 验证，不应用于生产网络，也不应通过它传输凭据和生产镜像。
