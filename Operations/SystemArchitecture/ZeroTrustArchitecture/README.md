# 零信任架构

这组笔记以“为什么需要零信任、如何实现零信任、如何验证效果”为主线，说明零信任从信任模型、身份与策略，到服务通信、Kubernetes 落地和性能治理的完整设计。

## 阅读路径

建议按下面三个部分顺序阅读。

### 第一部分：建立概念

| 章节 | 文档 | 核心问题 |
| --- | --- | --- |
| 1 | [为什么需要零信任架构](WhyZeroTrustArchitecture.md) | 传统边界安全为什么失效？ |
| 2 | [什么是零信任](WhatIsZeroTrust.md) | 身份为何取代网络成为边界？ |
| 3 | [核心组件](CoreComponents.md) | 一套零信任体系由哪些组件组成？ |

### 第二部分：理解一次访问

| 章节 | 文档 | 核心问题 |
| --- | --- | --- |
| 4 | [请求生命周期](RequestLifecycle.md) | 一个请求如何完成认证、授权、加密和审计？ |
| 5 | [Kubernetes 中的零信任](ZeroTrustInKubernetes.md) | 云原生平台如何落地零信任？ |
| 6 | [Service Mesh 深入解析](ServiceMeshDeepDive.md) | 服务网格如何接管服务间通信？ |
| 7 | [mTLS 深入解析](MutualTlsDeepDive.md) | TLS 握手如何证明双方身份？ |

### 第三部分：建设生产体系

| 章节 | 文档 | 核心问题 |
| --- | --- | --- |
| 8 | [身份认证体系](AuthenticationSystem.md) | 如何统一管理用户、服务和机器身份？ |
| 9 | [策略引擎](PolicyEngine.md) | 如何集中决策、分布式执行授权策略？ |
| 10 | [性能分析](PerformanceAnalysis.md) | 零信任开销在哪里，如何建立性能预算？ |
| 11 | [高性能调优](HighPerformanceTuning.md) | 如何降低代理、缓存、序列化和可观测性成本？ |

## 核心模型

```mermaid
flowchart LR
    Identity[确认身份] --> Policy[评估策略]
    Policy --> Enforce[执行决策]
    Enforce --> Encrypt[建立可信通道]
    Encrypt --> Observe[审计与观测]
    Observe -. 持续评估 .-> Identity
```

零信任不依赖“内网可信”的假设。每次访问都要重新确认主体、资源、动作、设备状态和风险上下文，并尽可能以最小权限完成操作。

## 使用约定

- **Authentication（认证）**回答“你是谁”，**Authorization（授权）**回答“你可以做什么”。
- **PEP** 负责执行决策，**PDP** 负责计算决策；策略与业务逻辑应尽量解耦。
- 章节中的延迟和资源数据是架构评估参考值，生产决策应以同硬件、同流量模型下的基准测试为准。
- 流程图用于说明组件关系，时序图用于说明跨组件交互；读图后再阅读对应正文。
