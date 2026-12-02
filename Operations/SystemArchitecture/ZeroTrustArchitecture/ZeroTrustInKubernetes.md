# Kubernetes 中的零信任

> 本章分析 Kubernetes 的默认网络与身份模型，并说明 SPIFFE、SPIRE、Service Mesh、Gateway API 如何共同构建云原生零信任。

## 5.1 Kubernetes 默认不是零信任平台

Kubernetes 的首要设计目标是工作负载编排，而不是默认提供端到端零信任。使用兼容 CNI 的默认安装时，同一个集群中的 Pod 通常可以相互访问：

```mermaid
flowchart LR
    PodA[Pod A] -->|直接访问| PodB[Pod B]
```

如果没有额外网络策略，Pod A 可以尝试访问 Pod B；如果没有服务身份和授权，向 Pod B 发出的请求不会自动携带“我是谁”的可验证证明。

```text
curl http://pod-b:8080
```

这条调用是否被允许，通常取决于网络插件和网络策略，而不是两个工作负载的明确身份关系。Kubernetes 的默认网络假设更接近“集群内部相对可信”，这与零信任不符。

## 5.2 默认网络的主要风险

假设集群内存在以下业务链路：

```mermaid
flowchart LR
    Gateway[Gateway] --> Order[Order]
    Order --> Payment[Payment]
    Payment --> Redis[(Redis)]
    Payment --> DB[(Database)]
```

如果缺少隔离，攻击者控制一个低权限测试 Pod 后，可能扫描整个 Pod CIDR，并尝试连接 Redis、数据库或管理接口。

```bash
nmap 10.244.0.0/16
curl http://redis.default.svc.cluster.local:6379
```

这种扁平网络（Flat Network）扩大了横向移动空间。零信任需要同时限制“能到达哪些网络”，以及“哪个可验证身份可以对哪个资源执行什么动作”。

## 5.3 Kubernetes 自带的安全能力

Kubernetes 已提供许多基础机制，但它们通常只解决局部问题。

| 能力 | 作用 | 与零信任的关系 |
| --- | --- | --- |
| RBAC | 控制对 API Server 的操作权限 | 适用于 Kubernetes API，不等于业务服务授权 |
| ServiceAccount | 为 Pod 提供 API 身份 | 主要是 API Server 身份，不是通用服务通信身份 |
| Secret | 保存配置和敏感数据 | 需要加密、访问控制和轮换配合 |
| NetworkPolicy | 基于标签和网络规则隔离流量 | 只看网络与标签，不证明进程身份 |
| Admission Controller | 在资源写入前校验或修改 | 可用于策略检查和默认安全配置 |
| Pod Security Admission | 限制 Pod 安全上下文 | 降低容器逃逸和特权风险 |
| Audit Log | 记录 API Server 调用 | 只覆盖控制面操作，不含全部业务流量 |

这些能力是必要基础，但需要与 OIDC、工作负载身份、mTLS、统一策略和审计协同，才能形成零信任闭环。

## 5.4 为什么 NetworkPolicy 不够

NetworkPolicy 可以限制哪些 Pod、命名空间或 IP 范围可以访问目标。例如：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-ingress
spec:
  podSelector:
    matchLabels:
      app: payment
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: order
      ports:
        - protocol: TCP
          port: 8443
```

该策略回答的是“哪些网络来源可以连接支付服务”，而不是“调用者是经过证明的订单服务工作负载，且有权限执行该操作”。如果订单 Pod 被攻陷，攻击者仍能从该 Pod 发起网络请求。

NetworkPolicy 属于网络层控制。零信任需要在此基础上增加服务身份、mTLS 和请求级授权。

## 5.5 ServiceAccount 的能力与边界

Pod 可绑定 ServiceAccount：

```yaml
spec:
  serviceAccountName: payment
```

Kubernetes 默认通过 Projected Volume 向 Pod 提供 Audience 通常为 API Server 的短生命周期 Token，用于访问 Kubernetes API。

```mermaid
sequenceDiagram
    participant Pod
    participant API as Kubernetes API Server
    participant AuthN as Token Review / OIDC
    participant RBAC

    Pod->>API: Bearer Token
    API->>AuthN: 验证 Token 和受众
    AuthN-->>API: 用户/组身份
    API->>RBAC: 检查 API 操作权限
    RBAC-->>API: Allow / Deny
    API-->>Pod: 响应
```

ServiceAccount Token 主要证明“Pod 调用 API Server 的身份”。它不会自动附加到服务间的普通 HTTP 请求，其签发者、受众和生命周期也可能只适合 Kubernetes API。

## 5.6 为什么 ServiceAccount 不能直接充当服务身份

当 Payment 通过 `curl` 或 HTTP 客户端调用 Order 时，ServiceAccount Token 默认不会出现在请求里。Order 服务也无法仅从 TCP 连接推断 Payment 使用了哪个 ServiceAccount。

因此，ServiceAccount 不能直接满足服务间双向认证。正确做法是由 SPIRE、Istiod 或平台身份系统提供专门的工作负载身份，并通过 mTLS 或受众受限的 Token 证明该身份。

## 5.7 Workload Identity

Workload Identity 表示运行中工作负载的稳定身份，例如：

```text
spiffe://prod.example.com/payment
spiffe://prod.example.com/order
```

身份不能依赖 Pod IP、Pod 名称或节点名。即使 Pod 被删除重建、漂移到其他节点，逻辑服务身份和相关策略都应保持一致。

工作负载身份通常包含三个要素：

1. **唯一标识**：稳定表达工作负载；
2. **证明机制**：平台通过 Attestation 验证工作负载；
3. **短期凭据**：用证书或 Token 承载身份，并自动轮换。

## 5.8 SPIFFE

SPIFFE 定义标准的 SPIFFE ID 和 SVID：

```text
spiffe://company.com/prod/payment
```

工作负载获得 SVID 后，可将身份绑定到 X.509 证书并用于 mTLS。信任双方只需验证证书链、SPIFFE ID 和信任域，不必依赖 IP。

```mermaid
sequenceDiagram
    participant Pod
    participant Agent as SPIRE Agent
    participant Server as SPIRE Server

    Pod->>Agent: 请求工作负载身份
    Agent->>Agent: 校验工作负载选择器
    Agent->>Server: 请求签发 SVID
    Server-->>Agent: X.509 SVID
    Agent-->>Pod: 证书与私钥
    Pod->>Pod: 使用 SVID 建立 mTLS
```

## 5.9 SPIRE

SPIRE 是 SPIFFE 的开源实现。Agent 部署在每个节点上，Server 维护注册条目、信任域和签发策略。

```mermaid
flowchart TD
    Pod[Pod 启动] --> Node[节点证明]
    Node --> Workload[工作负载证明]
    Workload --> Entry{注册条目匹配？}
    Entry -->|否| Deny[拒绝签发]
    Entry -->|是| SVID[签发短期 SVID]
    SVID --> mTLS[建立 mTLS]
```

SPIRE 不只看 Pod 名称。它可结合 Kubernetes ServiceAccount、命名空间、节点身份、进程属性和其他选择器进行证明。注册条目应遵循最小权限，避免过宽的选择器把不应共享身份的负载绑定在一起。

## 5.10 Ambient Mesh

Sidecar 模式为每个 Pod 注入代理，提供完整能力，但会增加 CPU、内存和运维成本。Ambient Mesh 把数据平面分层：

```mermaid
flowchart LR
    Pod[Pod] --> ZT[节点级 ztunnel]
    ZT --> WP{需要 L7？}
    WP -->|否| Service[目标服务]
    WP -->|是| Waypoint[Waypoint Proxy]
    Waypoint --> Service
```

- **ztunnel** 处理 L4 身份、mTLS 和基础授权，资源占用较低；
- **Waypoint Proxy** 按需处理 HTTP 路由、JWT、限流和细粒度授权。

| 对比项 | Sidecar | Ambient Mesh |
| --- | --- | --- |
| 代理位置 | 每个 Pod | 每节点 ztunnel，Waypoint 按需 |
| 资源开销 | 随 Pod 增长 | 更适合大规模共享 |
| L7 策略 | 每个 Sidecar 执行 | 由 Waypoint 执行 |
| 隔离边界 | 每个工作负载较独立 | 节点级代理需严格加固 |
| 升级与运维 | 需批量重建 Sidecar | ztunnel 独立演进 |

Ambient 不代表 Sidecar 被完全淘汰。需要高度定制代理或严格隔离的场景，Sidecar 仍有价值。

## 5.11 Gateway API

Ingress 主要描述 HTTP/HTTPS 路由，表达能力有限。Gateway API 把网关、路由和后端引用拆成角色化资源：

```mermaid
flowchart LR
    GatewayClass[GatewayClass] --> Gateway[Gateway]
    Gateway --> Route[HTTPRoute / GRPCRoute / TLSRoute]
    Route --> Service[后端 Service]
```

它支持多种协议、基于 Header 与权重的路由、跨命名空间授权和平台团队与业务团队分工，更适合承载统一入口安全策略。

入口网关通常负责 TLS 终止或透传、JWT/OIDC 认证、WAF、限流、可信 Header 注入和审计。具体策略应避免同时散落在网关、网格和应用中，必须明确每层的责任边界。

## 5.12 入口、出口与东西向流量

零信任必须覆盖三个方向。

| 方向 | 典型路径 | 关键控制 |
| --- | --- | --- |
| 南北向入口 | Internet → Gateway → Service | TLS、OIDC、JWT、WAF、授权、限流 |
| 南北向出口 | Pod → Internet | 域名白名单、代理、DNS 策略、数据防泄漏 |
| 东西向 | Service ↔ Service | Workload Identity、mTLS、请求级授权 |

如果只保护入口而忽略出口，被攻陷的 Pod 仍可通过 `curl evil.example.com` 外传数据或连接命令控制服务器。出口策略通常是默认拒绝，只允许经过审批的域名、CIDR 和协议，并通过代理记录目的地址与流量元数据。

## 5.13 东西向通信

东西向流量往往数量最大、链路最长，也是横向移动的主要通道。

```mermaid
flowchart LR
    Order[Order] --> Payment[Payment]
    Payment --> Inventory[Inventory]
    Inventory --> Kafka[(Kafka)]
    Kafka --> Redis[(Redis)]
    Payment --> DB[(Database)]
```

服务网格可以为这些通信统一提供：

- 基于工作负载身份的 mTLS；
- 基于 SPIFFE ID、Namespace、ServiceAccount 和 HTTP 属性的授权；
- 超时、重试、熔断和连接池；
- 可观测性与审计；
- 金丝雀发布和流量治理。

授权策略应明确“谁可以调用谁、执行什么操作”，而不是只要流量来自集群就放行。

## 5.14 云原生参考架构

```mermaid
flowchart TD
    User[用户] --> Gateway[Gateway API / Ingress]
    Gateway --> IdP[OIDC / JWT 校验]
    Gateway --> ZT1[ztunnel]
    ZT1 --> Mesh[Ambient / Sidecar Mesh]
    Mesh --> Waypoint[Waypoint（可选）]
    Waypoint --> App[业务服务]
    Mesh --> App
    App --> DB[数据库代理]
    DB --> Data[(数据存储)]

    SPIRE[SPIRE / SPIFFE] -. 工作负载身份 .-> Mesh
    Policy[OPA / AuthorizationPolicy] -. 授权决策 .-> Mesh
    OTel[OpenTelemetry] -. 遥测 .-> Mesh
```

一次请求的整体路径为：

```text
用户
  → Gateway API 入口
  → OIDC / JWT 认证
  → ztunnel 与 mTLS
  → 工作负载身份验证
  → 策略授权
  → 业务服务
  → 动态数据库凭据
```

控制平面负责证书、策略、路由和配置；数据平面负责身份认证、加密、授权和遥测。控制平面不应成为每个请求的同步依赖。

## 5.15 本章总结

Kubernetes 提供了构建零信任的基础能力，但默认安装并不是零信任集群。

| 层次 | 推荐组件 | 目标 |
| --- | --- | --- |
| 用户身份 | OIDC + Gateway API | 统一登录和入口认证 |
| 工作负载身份 | SPIFFE / SPIRE | 身份脱离 IP 和 Pod 名称 |
| 网络隔离 | CNI + NetworkPolicy | 降低可达范围 |
| 服务通信 | Sidecar / Ambient Mesh | 自动 mTLS 与请求级授权 |
| 策略 | OPA / AuthorizationPolicy | 默认拒绝与最小权限 |
| 出口 | 出口网关 / DNS 策略 | 防止外联和数据泄露 |
| 可观测性 | OpenTelemetry + Audit | 追踪、告警、取证 |

真正可用的零信任架构必须同时控制入口、出口和东西向流量，并确保身份、通信、授权和审计都能围绕同一个可验证主体闭环。

下一步请阅读[Service Mesh 深入解析](ServiceMeshDeepDive.md)，理解数据平面如何执行上述能力。
