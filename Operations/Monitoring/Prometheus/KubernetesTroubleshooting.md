# Prometheus 访问 Kubernetes 的证书错误

## 报错

```text
tls: failed to verify certificate: x509:
cannot validate certificate for <IP> because it doesn't contain any IP SANs
```

Prometheus 通过 IP 访问 kubelet 或 API Server，但服务端证书的 Subject Alternative Name（SAN）只包含 DNS 名称，没有该 IP。

## 推荐处理：使用 DNS 名称

优先将抓取目标改为证书中包含的名称，并保证 Prometheus 所在环境能够解析：

```yaml
scrape_configs:
  - job_name: kubelet
    scheme: https
    kubernetes_sd_configs:
      - role: node
    relabel_configs:
      - source_labels: [__meta_kubernetes_node_address_Hostname]
        target_label: __address__
        replacement: "${1}:10250"
```

静态环境可以配置主机解析，但 `/etc/hosts` 不是认证或服务发现机制，不适合频繁变化的大规模集群。

## 替代处理：重新签发包含 IP SAN 的证书

如果环境只能按 IP 访问，应让证书签发流程为该地址加入 IP SAN：

```text
subjectAltName = DNS:kubelet.example.com, IP:10.0.0.10
```

签发后重启对应服务并验证：

```bash
openssl x509 -in server.crt -noout -text | \
  grep -A2 "Subject Alternative Name"
curl --cacert ca.crt https://10.0.0.10:10250/healthz
```

不要用 `insecure_skip_verify: true` 作为长期修复。它会关闭身份验证，使中间人攻击成为可能。

## 排查清单

- 抓取目标使用 IP 还是 DNS？
- 证书 SAN、信任链和过期时间是否正确？
- Prometheus 使用的是哪份 CA？
- 目标端口和角色（kubelet/API Server）是否正确？
- 节点证书轮换后是否重新加载？
