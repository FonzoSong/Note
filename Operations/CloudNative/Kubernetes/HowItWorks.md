# Kubernetes 工作原理

Kubernetes 通过声明式 API 和控制循环协调期望状态。用户把对象写入 API Server，控制器持续比较“期望状态”和“实际状态”，直到二者收敛。

## 核心组件

| 组件 | 职责 |
| --- | --- |
| API Server | 接收请求、认证授权、校验并持久化对象 |
| etcd | 保存集群状态 |
| Scheduler | 为未绑定 Pod 选择节点 |
| Controller Manager | 运行 Deployment、Node 等控制器 |
| kubelet | 管理节点上的 Pod 生命周期 |
| kube-proxy 或 CNI 数据面 | 实现 Service 转发与网络 |

## 创建资源的流程

```mermaid
graph TD
    A[kubectl create -f service.yaml] -->|REST 请求| B(API Server)
    B -->|存储对象| C(etcd)
    B -->|Watch 变更| D(Controller Manager)
    B -->|调度未绑定 Pod| E(Scheduler)
    D -->|更新对象状态| B
    E -->|绑定Pod到Node| B
    B -->|Watch 分配给本节点的 Pod| F(Kubelet)
    F -->|调用运行时与 CNI| G(容器网络与工作负载)
```

## 控制循环

```text
观察实际状态 → 与期望状态比较 → 执行一个动作 → 再次观察
```

例如 Deployment 控制器发现期望 3 个副本、实际只有 2 个，就会创建新的 ReplicaSet 或 Pod；Scheduler 再为 Pod 选节点，kubelet 在节点上创建容器。

## 排查方法

```bash
kubectl get deploy,pod -o wide
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl get events --sort-by=.lastTimestamp
```

不要只看 Pod 是否 `Running`，还要检查 Ready 状态、重启次数、事件、Service Endpoints 和探针结果。
