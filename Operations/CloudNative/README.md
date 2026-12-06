# 云原生

云原生通过容器、声明式编排、自动化交付和可观测性，让分布式系统能够持续演进，而不仅是“把应用放进容器”。

## 核心组成

| 能力 | 目标 | 本仓库入口 |
| --- | --- | --- |
| 微服务 | 按业务边界独立部署和扩展 | [零信任架构](../SystemArchitecture/ZeroTrustArchitecture/README.md) |
| 容器化 | 统一交付单元与运行环境 | [Containers](Containers/README.md) |
| 编排 | 自动化调度、伸缩与自愈 | [Kubernetes](Kubernetes/README.md) |
| 持续交付 | 小批量、可回滚地发布 | Kubernetes 与容器笔记 |
| 可观测性 | 通过日志、指标和追踪定位问题 | [Monitoring](../Monitoring/README.md) |

## 本地实验环境

使用 Minikube 启动带 Cilium CNI 和 Ingress 的本地集群：

```bash
minikube start --cni=cilium
minikube addons enable ingress
kubectl get nodes -o wide
```

验证：

```bash
kubectl -n kube-system get pods
kubectl get pods -A
```

实验环境会修改本机 Docker/Podman、虚拟网络与 kubeconfig。切换集群前应通过 `kubectl config current-context` 确认当前上下文。

## 阅读路径

1. [容器基础](Containers/README.md)
2. [Kubernetes](Kubernetes/README.md)
3. [零信任架构](../SystemArchitecture/ZeroTrustArchitecture/README.md)
