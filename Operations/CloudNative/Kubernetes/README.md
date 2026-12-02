# Kubernetes

Kubernetes 通过声明式 API 管理容器化工作负载，核心价值是调度、服务发现、自愈和可扩展的控制循环。

## 文档

| 文档 | 内容 |
| --- | --- |
| [工作原理](HowItWorks.md) | API Server、etcd、Controller、Scheduler 与 kubelet 协作 |
| [安装与 Cilium](Installation.md) | kubeadm、containerd、节点配置与网络插件 |
| [多集群 kubeconfig](MultipleClusters.md) | 合并配置与上下文切换 |

## 日常检查

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
```

排查顺序通常是：集群与节点状态 → 工作负载事件 → Pod 日志 → Service/Endpoint → DNS 与网络策略 → CNI 与 kubelet。

## 安全提醒

- 不要在未确认上下文时执行删除或集群级变更。
- `kubectl apply` 之前先通过 `--dry-run=server` 或 `kubectl diff` 检查差异。
- kubeconfig 可能包含集群地址和凭据，不应提交到仓库。
