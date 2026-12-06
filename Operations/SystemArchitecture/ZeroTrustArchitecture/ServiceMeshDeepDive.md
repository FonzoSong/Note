# Service Mesh 深入解析

> 本章解释 Service Mesh 的职责、Envoy 与 xDS 的动态配置机制，以及 Sidecar 向 Ambient Mesh 演进的原因。

## 6.1 为什么需要 Service Mesh

只有两个服务时，通信代码很简单：

```mermaid
flowchart LR
    Order[Order] --> Payment[Payment]
```

但服务数量增长后，每个服务都需要处理服务发现、TLS、身份认证、重试、超时、熔断、负载均衡、指标、追踪和日志。

```mermaid
flowchart LR
    Gateway --> Order
    Order --> Payment
    Order --> Inventory
    Payment --> Kafka
    Inventory --> Redis
    Coupon --> Notification
```

这些能力与具体业务无关，却要求每个团队用不同库和不同配置重复实现。结果是升级困难、行为不一致、安全策略漂移，业务代码也会被基础设施逻辑淹没。

Service Mesh 的思路是：**把服务间通信的治理、安全和可观测性下沉到独立基础设施层**。应用继续发起普通 HTTP/gRPC 调用，认证、加密、流量控制和遥测由代理透明完成。

## 6.2 Service Mesh 的本质

Service Mesh 不是简单的一层网络设备，而是一套服务通信基础设施：

> 它接管服务间流量，并为所有工作负载统一提供服务发现、加密身份、访问控制、路由和可观测性。

开发者关注 `CreateOrder()` 这类业务调用；平台层负责连接建立、身份证明、重试预算、超时、指标和审计。

Service Mesh 属于基础设施层，而不是业务应用层。它的价值不只是“统一代理”，还在于把策略执行点与业务代码解耦，让平台团队和安全团队可以独立治理通信。

## 6.3 控制平面与数据平面

现代 Service Mesh 通常分为两层。

```mermaid
flowchart TD
    subgraph ControlPlane[控制平面]
        Discovery[服务发现]
        Certs[证书管理]
        Config[路由与策略配置]
        TelemetryCfg[遥测配置]
    end

    subgraph DataPlane[数据平面]
        ProxyA[Envoy / ztunnel]
        ProxyB[Envoy / ztunnel]
    end

    ControlPlane -->|证书、路由、策略| DataPlane
    AppA[服务 A] --> ProxyA
    ProxyA -->|mTLS| ProxyB
    ProxyB --> AppB[服务 B]
```

**控制平面**负责服务发现、证书签发、策略下发和配置管理。它不参与每个请求的同步处理，但决定数据平面应如何执行规则。

**数据平面**承载实际业务流量，完成身份证据提取、mTLS、路由、负载均衡、授权执行和遥测采集。数据平面必须支持热更新、稳定转发，并具备可预测的尾部延迟。

这种分层实现了“集中治理，分布式执行”。

## 6.4 为什么 Envoy 成为常见数据平面

Envoy 成为事实标准，主要有以下原因：

1. **协议覆盖广**：支持 TCP、HTTP/1.1、HTTP/2、gRPC 和 TLS。
2. **可靠性能力完整**：内置 mTLS、重试、熔断、超时、限流、故障注入和流量镜像。
3. **全动态配置**：通过 xDS 流式更新配置，无须修改本地文件或重启进程。
4. **可扩展过滤器链**：可在不同协议层插入认证、路由、授权和遥测逻辑。
5. **生态成熟**：Istio、Ambient Mesh 及多种商业平台都基于 Envoy 或与其兼容。

“最快”并不是唯一评价标准。Envoy 的优势在于动态、可扩展和可运维，能适应零信任环境经常变化的身份、证书和策略。

## 6.5 Envoy 为什么可以动态更新

传统代理通常读取静态配置，然后执行进程 reload。reload 会中断已有连接，并在高并发环境中造成连接风暴。

Envoy 通过 xDS 把配置作为资源流下发：

1. 控制平面监听 Kubernetes、服务发现或配置仓库的变化。
2. 控制平面生成新的 Listener、Cluster、Endpoint、Route 或 Secret 资源。
3. Envoy 通过 gRPC 流接收增量配置。
4. Envoy 在内存中构建新数据结构，并在确认可用后原子切换。
5. 旧配置只在新连接和请求完成安全迁移后清理。

因此，Pod 扩容、证书轮换和路由变更可以做到不重启数据平面。

## 6.6 xDS 是什么

xDS 不是单个协议，而是一组基于 gRPC/Protobuf 的动态发现服务协议。`x` 代表具体的资源类型。

```mermaid
flowchart LR
    Control[控制平面] -->|xDS gRPC 流| Envoy[Envoy]
    Envoy -->|ACK / NACK| Control
```

Envoy 启动时只需要少量引导信息，例如控制平面地址和节点标识。运行时所需的监听器、路由、集群、端点和证书均可通过 xDS 发现。

## 6.7 xDS 家族

| 协议 | 管理对象 | 典型作用 |
| --- | --- | --- |
| LDS | Listener | 端口、监听器和过滤器链 |
| CDS | Cluster | 上游服务及其连接策略 |
| EDS | Endpoint | 上游实例地址、健康状态 |
| RDS | Route | HTTP 路由、匹配和权重 |
| SDS | Secret | TLS 证书、私钥和信任链 |
| ADS | 聚合资源 | 在一个 gRPC 流中统一传输多类 xDS |

### LDS

Listener Discovery Service 管理监听地址和过滤器链，例如新增 `0.0.0.0:15006` 入站监听器。

### CDS

Cluster Discovery Service 管理上游服务抽象，例如 `payment.prod.svc.cluster.local` 及其负载均衡和 TLS 配置。

### EDS

Endpoint Discovery Service 管理 Cluster 对应的实例列表。Pod 扩容、缩容或故障时，端点可以增量更新。

### RDS

Route Discovery Service 管理 HTTP 路由。例如将 `/api/payment` 路由到支付服务，并根据 Header 或权重执行灰度。

### SDS

Secret Discovery Service 动态下发证书、私钥和信任链，是 mTLS 和自动证书轮换的关键。数据平面无需把长期凭据写进静态文件。

### ADS

Aggregated Discovery Service 让 Envoy 通过单条双向 gRPC 流接收多个 xDS 资源，降低连接数量、配置压力和资源版本不一致风险。

## 6.8 一次扩容配置更新

执行 `kubectl scale payment --replicas=5` 后，系统大致经历以下过程：

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant CP as 控制平面
    participant P as Envoy
    participant NewPod as 新 Pod

    K8s->>CP: Pod 新增事件
    CP->>CP: 更新服务端点和路由快照
    CP->>P: EDS 增量资源
    P->>P: 校验并热更新端点
    P-->>CP: ACK
    P->>NewPod: 按照新负载均衡规则发送流量
```

如果 Envoy 校验失败，应发送 NACK，而不是使用无效配置。控制平面应监控 NACK、推送延迟和配置版本，避免“配置已下发但数据平面未生效”。

## 6.9 Sidecar 架构

经典 Sidecar 在每个应用 Pod 中注入一个专用代理，拦截所有入站和出站流量。

```mermaid
flowchart LR
    subgraph PodA[Pod A]
        AppA[应用 A] --> EnvoyA[Envoy A]
    end
    subgraph PodB[Pod B]
        EnvoyB[Envoy B] --> AppB[应用 B]
    end
    EnvoyA -->|mTLS| EnvoyB
```

优点是隔离边界清晰：每个工作负载有独立代理、独立配置和独立资源配额，代理故障和升级的影响范围较小。缺点是代理数量随 Pod 数量线性增长。

## 6.10 Sidecar 为什么变贵

### 请求路径更长

请求需要经过应用进程、Sidecar、网络栈和对端 Sidecar，增加用户态处理、上下文切换和协议解析。

### 配置重复

大型集群的每个 Sidecar 都可能持有完整服务端点、路由、证书和指标配置。Pod 数量增大后，控制平面推送压力、内存占用和配置收敛时间都会上升。

### 资源随规模线性增长

即使工作负载空闲，每个 Sidecar 仍需保留固定内存、监听器、连接池和指标。小 Pod 的代理固定成本尤其明显。

### 升级成本高

Envoy 版本或网格配置升级往往需要滚动重建大量带 Sidecar 的 Pod，带来流量抖动和发布窗口压力。

Sidecar 本身并不“低效”。问题在于每 Pod 一份代理的固定成本和规模效应。

## 6.11 Ambient Mesh

Ambient Mesh 将数据平面拆成 L4 与 L7 两层。

```mermaid
flowchart LR
    subgraph NodeA[节点 A]
        PodA[Pod A] --> ZT1[ztunnel]
    end
    subgraph NodeB[节点 B]
        ZT2[ztunnel] --> PodB[Pod B]
    end
    ZT1 -->|mTLS| ZT2
    ZT1 -. 需要 L7 .-> WP[Waypoint Proxy]
    WP -.-> ZT2
```

### ztunnel

ztunnel 部署在每个节点，负责工作负载身份、mTLS、L4 转发和基础授权。它不解析 HTTP 业务语义，也不承担复杂路由，因此资源开销较低。

### Waypoint Proxy

Waypoint 是 Envoy 实现的 L7 代理，可按命名空间、ServiceAccount 或服务部署，负责 HTTP 路由、JWT、限流、故障注入和请求级授权。

这种设计的原则是：所有通信都支付 L4 身份与加密成本，只有需要 L7 治理的流量才支付代理解析和策略成本。

## 6.12 Sidecar 与 Ambient 对比

| 对比项 | Sidecar | Ambient Mesh |
| --- | --- | --- |
| 代理数量 | 每个 Pod 一个 | 每节点一个 ztunnel，Waypoint 按需 |
| 资源模型 | 固定成本随 Pod 数增长 | 更接近按节点分摊 |
| L7 能力 | 每个 Sidecar 都可执行 | 由 Waypoint 提供 |
| 隔离 | 每工作负载代理边界清晰 | 共享节点代理需严格加固 |
| 运维 | Sidecar 生命周期复杂 | ztunnel 独立演进，按需启用 Waypoint |
| 适用场景 | 定制化、强隔离、成熟生态 | 大规模、资源敏感、L4 为主 |

Ambient 并不完全取代 Sidecar。选型应基于隔离要求、L7 流量占比、集群规模、团队运维能力和可观测性需求。

## 6.13 Service Mesh 与零信任的关系

Service Mesh 是零信任通信层的重要组成部分，通常负责：

- 分发工作负载身份；
- 自动 mTLS；
- 提取调用方身份；
- 执行授权策略；
- 采集访问日志、指标和链路追踪。

但只部署 Service Mesh 不等于零信任。完整体系仍然需要：

- IdP 管理用户身份；
- SPIFFE/SPIRE 管理平台中立的工作负载身份；
- PKI 提供信任锚；
- OPA 或其他 PDP 提供细粒度决策；
- 审计和 SIEM 负责检测、告警和取证。

Service Mesh 是无信任通信的执行者，而不是全部安全策略的制定者。

## 6.14 本章总结

Service Mesh 把服务通信中的横切能力从业务代码中剥离，通过控制平面集中配置、数据平面分布式执行。

| 层次 | 主要组件 | 职责 |
| --- | --- | --- |
| 数据平面 | Envoy、ztunnel、Waypoint | 流量转发、mTLS、策略执行、遥测 |
| 控制平面 | Istiod 等 | 身份、证书、路由和策略分发 |
| 配置协议 | xDS / ADS | 动态、增量更新代理资源 |
| 身份体系 | SPIFFE / SPIRE | 提供与网络位置无关的工作负载身份 |
| 安全能力 | mTLS、AuthorizationPolicy | 双向认证和请求级授权 |

Service Mesh 的演进方向是从每 Pod 一个 Sidecar，转向节点级共享代理与按需 L7 代理。变化的是资源模型，不变的是“每个请求都基于身份和策略作出判断”的零信任原则。

下一步请阅读[mTLS 深入解析](MutualTlsDeepDive.md)，理解服务网格建立可信通道的底层过程。
