# 零信任核心组件

> 本章把零信任原则映射到身份提供者、策略引擎、服务网格、PKI 与 mTLS，建立一套可实施的组件模型。

## 3.1 整体架构

零信任不依赖单一组件，而是由身份、策略、执行、通信和审计共同组成闭环。

```mermaid
flowchart LR
    User[用户与设备] --> IdP[Identity Provider]
    Workload[工作负载] --> SPIRE[SPIRE / PKI]
    IdP --> PEP[策略执行点]
    SPIRE --> Mesh[Service Mesh]
    Mesh --> PEP
    PEP --> PDP[策略引擎 / PDP]
    PDP --> Audit[审计与可观测性]
```

| 层次 | 代表组件 | 主要职责 |
| --- | --- | --- |
| 身份层 | IdP、OIDC、SPIFFE | 证明用户和工作负载身份 |
| 授权层 | OPA、PDP、PEP | 计算并执行访问决策 |
| 通信层 | PKI、服务网格、mTLS | 建立经过身份认证的加密通道 |
| 治理层 | 策略仓库、审计、遥测 | 版本化策略、追责与持续改进 |

一个典型访问链路是：用户或工作负载先证明身份，执行点收集请求上下文并请求策略引擎决策，代理建立 mTLS 通道，最后把决策结果和访问记录写入审计系统。

## 3.2 Identity Provider

### 3.2.1 为什么需要统一身份

如果 OA、Git、VPN 和数据库各自维护账号，离职人员可能遗留多个有效账号，权限也难以统一审计。这种现象称为 **Identity Fragmentation（身份碎片化）**。

统一 IdP 将用户、用户组、角色、属性和生命周期集中管理，减少密码蔓延，并成为身份与审计的唯一事实来源。

### 3.2.2 IdP 的职责

IdP 通常承担三类工作：

1. **身份管理**：维护目录、属性、角色、组关系和入离职流程。
2. **身份认证**：支持密码、TOTP、FIDO2、生物识别等方式，并根据风险提升认证强度。
3. **Token 签发**：认证成功后签发 OIDC ID Token、OAuth 2.0 Access Token 或 SAML Assertion。

业务系统不应直接保存用户密码，而应验证 IdP 签发的标准 Token。例如：

```json
{
  "sub": "alice",
  "role": "developer",
  "iss": "https://idp.example.com",
  "aud": "my-app",
  "exp": 1720000000
}
```

## 3.3 OAuth 2.0

OAuth 2.0 是授权框架，不是身份认证协议。它解决的问题是：第三方应用如何在不获取用户密码的情况下，获得访问资源所需的有限权限。

| 角色 | 含义 |
| --- | --- |
| Resource Owner | 资源拥有者，通常是用户 |
| Client | 请求访问资源的应用 |
| Authorization Server | 授权服务器 |
| Resource Server | 保存受保护资源的服务 |

授权码模式适合有后端的 Web 应用：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Client as 客户端
    participant AS as 授权服务器
    participant RS as 资源服务器

    User->>Client: 发起登录
    Client->>AS: 重定向到授权端点
    AS->>User: 认证并展示授权页
    User->>AS: 同意授权
    AS-->>Client: 授权码
    Client->>AS: 授权码 + 客户端凭据
    AS-->>Client: Access Token / Refresh Token
    Client->>RS: 携带 Access Token
    RS-->>Client: 受保护资源
```

Scope 限定权限范围，Refresh Token 用于延长会话。公共客户端还应使用 PKCE，避免授权码被截获后被替换使用。

## 3.4 OpenID Connect

OAuth 2.0 解决授权，OIDC 在其上增加身份层：

> OIDC = OAuth 2.0 + Identity Layer

OIDC 使用 JSON Web Token（JWT）格式的 ID Token 表达用户身份。客户端验证签名、签发者、受众和有效期后，即可确认登录用户。

```json
{
  "iss": "https://idp.example.com",
  "sub": "123456",
  "email": "alice@example.com",
  "name": "Alice",
  "aud": "my-app",
  "exp": 1720000000
}
```

现代应用通常用 OIDC 完成登录，用 OAuth 2.0 Access Token 访问 API。二者职责不能混用：ID Token 证明“谁登录了”，Access Token 表达“可以访问什么”。

## 3.5 SAML

SAML 使用 XML Assertion 实现跨组织的联邦身份和单点登录，广泛用于 Salesforce、Workday、Microsoft 365 等企业应用。

优点是生态成熟、商业软件支持广；缺点是 XML 较重，移动端和单页应用集成复杂。新系统通常优先选择 OIDC，但零信任平台仍需通过桥接或网关兼容现有 SAML 应用。

## 3.6 LDAP

LDAP 是企业目录服务协议，Active Directory 和 OpenLDAP 常用它保存组织架构、用户和组。

```text
Company
├── IT
│   ├── Alice
│   └── Bob
└── Finance
    └── Tom
```

现代架构通常不把 LDAP 直接暴露给应用，而是让 IdP 通过 LDAP Connector 同步用户和组，再对应用提供 OIDC、OAuth 2.0 或 SAML。这样既复用了现有目录，也收紧了协议边界。

## 3.7 多因素认证

MFA 要求同时使用至少两类独立因素：

| 因素类型 | 示例 |
| --- | --- |
| 你知道的内容 | 密码、PIN |
| 你持有的物品 | TOTP 应用、FIDO2 密钥、智能卡 |
| 你本身的特征 | 指纹、人脸、虹膜 |

高价值操作可采用“密码 + FIDO2 + 设备证书”的组合。自适应 MFA 根据设备、位置、行为和风险决定是否提升认证强度。

## 3.8 服务身份

### 3.8.1 为什么不能使用 IP

Kubernetes 中的 Pod 会重建，IP 会变化。IP 也不能表达业务语义，无法稳定说明“这是支付服务还是订单服务”。

工作负载身份必须与网络位置解耦，并在 Pod 重建、节点迁移后保持一致。该身份应由平台证明，而不是由调用方自行声明。

## 3.9 SPIFFE

SPIFFE 为工作负载定义全局唯一的 SPIFFE ID：

```text
spiffe://<trust-domain>/<workload-path>
```

例如：

```text
spiffe://prod.example.com/payment
spiffe://prod.example.com/order
```

SPIFFE 还定义了用 SVID 证明身份的方法，最常见形式是短期 X.509 证书，也可使用 JWT SVID。SPIFFE ID 不包含 IP、节点名或 Pod 名，适合作为服务间授权的主体标识。

## 3.10 SPIRE

SPIRE 是 SPIFFE 的开源实现，负责工作负载证明、注册、证书签发和轮换。

```mermaid
flowchart LR
    Workload[工作负载] --> Agent[SPIRE Agent]
    Agent --> Server[SPIRE Server]
    Server --> CA[CA / 上游 PKI]
    Server --> Agent
    Agent --> Workload
```

- **SPIRE Agent** 运行在节点上，证明本地工作负载，并通过 Unix Domain Socket 向其提供身份。
- **SPIRE Server** 维护注册条目和信任域，签发 SVID，并把信任包下发给 Agent。
- **CA** 可以是 SPIRE 内置的自签 CA，也可以接入企业 PKI。

典型流程为：工作负载启动，Agent 通过 Kubernetes、进程属性或节点信息完成证明，Server 校验注册条目并签发短期 SVID，最后 Agent 把证书和私钥安全地交给工作负载。

## 3.11 证书轮换

证书不能永久有效。SVID 应采用较短 TTL，并由 Agent 在到期前自动续签。轮换应做到业务不中断，不能让应用停机等待新证书。

短证书结合自动轮换可以显著压缩凭据泄露窗口。轮换失败、证书过期和信任包不同步应纳入监控和告警。

## 3.12 策略引擎

策略引擎回答“这个主体能否对资源执行该动作”。职责分为两部分：

- **Policy Decision Point（PDP）**：根据策略和上下文计算允许或拒绝。
- **Policy Enforcement Point（PEP）**：在请求路径上执行决策，例如网关、Envoy、Sidecar 或应用中间件。

PDP 的输入通常包括主体、资源、动作、环境和风险属性：

```json
{
  "subject": "alice",
  "resource": "payment",
  "action": "refund",
  "context": {
    "department": "finance",
    "device_managed": true
  }
}
```

决策与执行分离后，策略可以集中治理，执行点保持轻量，并能从同一策略源扩展到 API、Kubernetes 和工作负载通信。

## 3.13 Open Policy Agent

Open Policy Agent（OPA）是通用策略引擎，使用声明式语言 Rego 描述“满足什么条件时允许”。

```rego
package authz

default allow := false

allow if {
    input.source.spiffe_id == "spiffe://prod.example.com/payment"
    input.destination == "inventory"
    input.action == "POST"
}
```

OPA 可以嵌入应用，也可以部署为 Sidecar、DaemonSet 或独立服务。策略应版本化、单元测试和审计，并遵循默认拒绝原则。

## 3.14 Service Mesh

微服务需要统一处理服务发现、TLS、身份认证、重试、超时、熔断、路由和遥测。把这些能力写进每个应用会造成重复和漂移，因此 Service Mesh 将它们下沉到独立代理层。

Service Mesh 分为控制平面和数据平面。控制平面管理身份、证书、路由和策略配置；数据平面承载实际流量并执行这些规则。

## 3.15 Envoy

Envoy 是常见的服务网格数据平面。它通过 Sidecar 或节点代理拦截流量，提供 L3/L4/L7 转发、TLS、过滤器链、路由、重试、限流和遥测能力。

```text
Application → Envoy → Network → Envoy → Application
```

Envoy 通过 xDS 动态接收监听器、路由、集群、端点和证书配置，无需重启即可更新。

## 3.16 Istio

Istio 提供服务网格控制平面，负责服务发现、配置分发、证书管理和遥测策略。

```mermaid
flowchart LR
    Control[Istiod] --> ProxyA[Envoy A]
    Control --> ProxyB[Envoy B]
    AppA[Service A] --> ProxyA
    ProxyA -->|mTLS| ProxyB
    ProxyB --> AppB[Service B]
```

它可实现自动 mTLS、基于身份的授权、流量切分、故障注入和可观测性。部署 Istio 只代表具备数据平面能力，并不自动等于完成零信任；策略、身份和审计体系仍须正确配置。

## 3.17 Ambient Mesh

传统 Sidecar 为每个 Pod 注入代理，资源开销随 Pod 数量增长。Ambient Mesh 把数据平面拆为：

- **ztunnel**：节点级 L4 代理，负责 mTLS、身份识别和基础授权；
- **Waypoint Proxy**：按需部署的 L7 代理，负责 HTTP 路由、JWT、细粒度授权等能力。

```text
Pod → 本节点 ztunnel → 对端 ztunnel → Waypoint（可选）→ 目标服务
```

这种方式减少代理实例和资源消耗，特别适合大规模 Kubernetes 集群。需要 L7 治理时再为工作负载或命名空间启用 Waypoint。

## 3.18 Linkerd

Linkerd 是注重轻量和简洁的服务网格，数据平面使用 Rust 编写的 `linkerd2-proxy`，控制平面组件较少。它可自动提供服务间 mTLS、流量拆分和请求级指标，适合希望降低运维复杂度的环境。

## 3.19 PKI

PKI（公钥基础设施）负责签发、分发、验证和吊销数字证书，为零信任通信提供密码学信任基础。

每个工作负载需要拥有私钥和对应证书。验证方通过信任链确认证书由可信 CA 签发，并通过主题或 URI SAN 识别 SPIFFE ID。

## 3.20 CA

CA（Certificate Authority，证书颁发机构）是信任锚，使用自己的私钥签发证书。验证方使用 CA 公钥验证签名，从而信任证书中的身份。

Root CA 的私钥必须严格保护。生产环境通常让 Root CA 离线保存，只用于签发中间 CA。

## 3.21 Intermediate CA

层次化 CA 结构把根信任与日常签发分离：

```text
Root CA（离线）
└── Intermediate CA（在线签发）
    └── Workload Certificate
```

如果 Intermediate CA 私钥泄露，可以吊销并替换中间证书，而不必更换根信任。中间 CA 仍应限制用途、权限和有效期。

## 3.22 mTLS

普通 TLS 由客户端验证服务器；mTLS（双向 TLS）要求双方都提供证书并证明持有对应私钥。

完成握手后，双方都能从证书中取得经过验证的身份，例如 SPIFFE ID，并据此执行授权。mTLS 提供的核心价值是**双向身份认证和加密通道**，而不只是“多一层加密”。

## 3.23 TLS 1.3

TLS 1.3 更适合零信任通信：

- 典型完整握手为 1-RTT，支持会话恢复和 0-RTT；
- 移除 RSA 密钥交换、CBC 等旧机制，强制使用 AEAD 密码套件；
- 基于 ECDHE 的密钥交换提供前向保密；
- 握手更简洁，暴露的身份和协商信息更少。

0-RTT 存在重放风险，应只用于幂等请求，或配合应用层防重放机制。安全敏感操作不应仅依赖 Early Data 的语义。

## 3.24 本章总结

一套零信任体系需要多个组件协同：

| 层次 | 组件 | 解决的问题 |
| --- | --- | --- |
| 用户身份 | IdP / OIDC / OAuth 2.0 | 证明用户是谁，授权应用访问 |
| 服务身份 | SPIFFE / SPIRE | 为工作负载提供稳定身份 |
| 授权 | OPA / PDP / PEP | 计算并执行访问决策 |
| 通信 | PKI / mTLS / TLS 1.3 | 认证双方并保护传输 |
| 流量治理 | Service Mesh | 透明执行安全与流量策略 |
| 审计 | Logs / Metrics / Traces | 记录行为、发现异常、支持追责 |

组件本身不能替代架构原则。只有形成“身份可证明、策略可集中、执行可落地、行为可审计”的闭环，零信任才真正成立。

下一步请阅读[请求生命周期](RequestLifecycle.md)，观察这些组件如何参与一个具体请求。
