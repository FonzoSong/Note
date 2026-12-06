# 一次零信任请求的生命周期

> 本章跟随一次支付请求，依次观察认证、网关校验、服务网格、mTLS、策略决策、业务复核、数据访问和审计。

## 4.1 场景与总体链路

用户 Alice 登录银行 App 后点击“立即支付”。请求会依次经过 API 网关、服务网格、策略执行点、支付服务和数据库。

```mermaid
sequenceDiagram
    participant User as 用户 Alice
    participant GW as API 网关
    participant IdP as 身份提供者
    participant Mesh as 服务网格
    participant PDP as 策略引擎
    participant Pay as 支付服务
    participant DB as 数据库

    User->>GW: POST /pay + Access Token
    GW->>GW: 本地验证 JWT 与 Claims
    GW->>Mesh: 转发请求并附加可信身份
    Mesh->>PDP: 查询是否允许访问
    PDP-->>Mesh: Allow
    Mesh->>Pay: mTLS 加密转发
    Pay->>Pay: 复核调用者与用户权限
    Pay->>DB: 使用短期凭据执行扣款
    DB-->>Pay: 执行结果
    Pay-->>GW: 支付结果
    GW-->>User: 成功响应
```

这条链路体现了零信任的基本分工：身份提供者签发凭据，网关验证用户，网格证明服务身份，策略引擎作出授权决策，业务服务进行纵深复核，审计系统记录全过程。

## 4.2 用户认证

认证发生在业务请求之前。银行 App 可能要求：

- 用户名、密码与 MFA；
- Passkey、Face ID 或 FIDO2 无密码认证。

IdP 认证成功后通常返回：

| Token | 用途 | 生命周期 |
| --- | --- | --- |
| Access Token | 调用受保护 API | 短，通常 5～15 分钟 |
| ID Token | 表达用户登录身份 | 随 OIDC 会话 |
| Refresh Token | 静默刷新 Access Token | 较长，可轮换和撤销 |

现代系统常使用无状态 JWT，因为它便于水平扩展和在服务间传播。无状态不等于永久有效，Access Token 必须短生命周期，并通过 Refresh Token、撤销机制和风险控制降低泄露影响。

```mermaid
sequenceDiagram
    participant User as 用户
    participant IdP as 身份提供者
    participant GW as API 网关

    User->>IdP: 凭据 + MFA
    IdP-->>User: Access Token / ID Token / Refresh Token
    User->>GW: Authorization: Bearer <Access Token>
```

MFA 通常需要数百毫秒到数秒，登录属于低频操作；JWT 签发通常在数毫秒到数十毫秒范围内。

## 4.3 API 网关校验

网关不仅做反向代理，还承担入口安全职责：

- 验证 JWT 签名、有效期、issuer、audience 和 Scope；
- 执行速率限制与 WAF 规则；
- 校验请求结构和关键 Header；
- 注入可信用户标识、Trace ID 等上下文；
- 记录入口审计事件；
- 把干净请求转发给服务网格。

网关通常先用 JWKS 缓存 IdP 公钥，再在本地验签，不必每次调用 IdP。

```mermaid
flowchart TD
    Request[JWT 到达] --> Kid[提取 kid]
    Kid --> Key{本地 JWKS 命中？}
    Key -->|是| Verify[验证签名]
    Key -->|否| Refresh[刷新 JWKS]
    Refresh --> Verify
    Verify --> Claims{Claims 合法？}
    Claims -->|否| Reject[拒绝：401]
    Claims -->|是| Context[注入可信身份上下文]
    Context --> Forward[转发到网格]
```

网关注入的身份 Header 必须清理用户原始输入中的同名字段，并只信任由网关签发的上下文，否则会形成身份伪造风险。JWKS 刷新失败时，网关应按既定降级策略处理，而不是无限期信任过期密钥。

## 4.4 服务网格接管流量

请求离开网关后进入服务网格。网格提供：

- 服务身份和工作负载身份；
- 自动 mTLS；
- 基于身份的访问控制；
- 负载均衡、重试、超时和熔断；
- 指标、日志和追踪。

经典 Sidecar 模式为每个 Pod 部署独立代理：

```mermaid
flowchart LR
    subgraph PodA[Pod A]
        AppA[应用 A] --> ProxyA[Envoy A]
    end
    subgraph PodB[Pod B]
        ProxyB[Envoy B] --> AppB[应用 B]
    end
    ProxyA -->|mTLS| ProxyB
```

Ambient Mesh 则让节点级 ztunnel 处理 L4 安全和 mTLS，只在需要 L7 策略时引入 Waypoint：

```mermaid
flowchart LR
    Gateway[入口网关] --> ZT1[本节点 ztunnel]
    ZT1 --> ZT2[对端 ztunnel]
    ZT2 --> WP{需要 L7？}
    WP -->|是| Waypoint[Waypoint Proxy]
    WP -->|否| Service[支付服务]
    Waypoint --> Service
```

具体延迟取决于硬件、连接复用和代理配置，应以真实流量基准为准。

## 4.5 mTLS 与连接复用

mTLS 不是每个请求都重新握手。连接建立时，双方验证证书并证明持有私钥；后续请求通常复用 TLS 会话或长连接。

```mermaid
sequenceDiagram
    participant C as 客户端代理
    participant S as 服务端代理

    C->>S: ClientHello + key share
    S->>C: ServerHello + 证书 + CertificateRequest
    C->>S: 客户端证书 + CertificateVerify + Finished
    S->>C: Finished
    Note over C,S: 后续请求复用安全通道
```

在服务网格中，证书由 SPIRE 或 Istiod 自动轮换，连接池也会预热上游连接。完整握手延迟通常是毫秒级，而会话复用和 Keep-Alive 后，大多数请求只承担对称加密成本。

## 4.6 策略引擎决策

网格或网关作为 PEP，在转发前向 PDP 查询是否允许访问。输入可能包含：

```json
{
  "source": {
    "spiffe_id": "spiffe://bank.example.com/payment",
    "namespace": "prod"
  },
  "destination": {
    "service": "order",
    "path": "/api/orders"
  },
  "action": "POST"
}
```

OPA 中的策略可以是：

```rego
package bank.authz

default allow := false

allow if {
    input.source.spiffe_id == "spiffe://bank.example.com/payment"
    input.destination.service == "order"
    input.action == "POST"
}
```

四个核心角色如下：

| 组件 | 职责 |
| --- | --- |
| PEP | 拦截请求并执行决策 |
| PDP | 根据策略和上下文计算决策 |
| PIP | 提供用户、设备或资源属性 |
| PAP | 管理策略的编写、审核、发布与版本 |

PDP 应尽量部署在请求路径附近，例如本地 Sidecar、嵌入式库或节点级服务。远程调用会增加网络依赖和延迟，还会把策略中心变成单点瓶颈。

## 4.7 业务服务二次校验

请求到达支付服务后，业务层仍应进行关键复核：

- 从 mTLS 连接中取得并验证调用方的 SPIFFE ID；
- 验证 JWT Scope 是否包含所需权限；
- 校验用户是否有权操作当前订单或账户；
- 验证租户隔离，防止跨租户访问；
- 执行金额、频率和幂等性等业务规则。

```mermaid
flowchart TD
    Request[收到请求] --> SPIFFE{调用方身份可信？}
    SPIFFE -->|否| Deny[拒绝：403]
    SPIFFE -->|是| Scope{Scope 足够？}
    Scope -->|否| Deny
    Scope -->|是| Ownership{资源归属正确？}
    Ownership -->|否| Deny
    Ownership -->|是| Business[执行业务逻辑]
```

纵深防御的意义在于：即使网格策略配置错误，应用层仍能阻止关键越权操作。反之，如果应用直接把网关注入的 Header 当作真实身份，也会扩大攻击面。

## 4.8 数据库访问

数据库不应成为零信任链路的盲区。长期静态密码和固定 IP 白名单不符合动态访问控制要求。常见做法包括：

- 通过 Vault 等系统申请短期数据库凭据；
- 通过数据库代理验证工作负载身份并转发连接；
- 使用云数据库的 IAM 动态鉴权；
- 对查询执行、敏感字段访问和数据导出进行审计。

```mermaid
flowchart LR
    Pay[支付服务] --> Broker[数据库代理 / 动态凭据]
    Vault[Vault] -.-> Broker
    Broker --> DB[(数据库)]
    Broker -.-> Audit[审计]
```

数据库代理应只暴露必要协议和端口，并限制工作负载可访问的库、表和操作。否则攻击者仍可能通过代理横向访问全部数据。

## 4.9 审计与追踪

一次完整请求至少应记录以下信息：

| 字段 | 说明 |
| --- | --- |
| User ID | JWT `sub` 或内部用户标识 |
| Device ID | 设备指纹或受管设备标识 |
| Source IP | 原始请求来源 |
| SPIFFE ID | 调用工作负载身份 |
| JWT `jti` | Token 唯一标识，用于检测重放 |
| Policy Decision | 允许或拒绝、策略版本与原因 |
| Trace ID | 全链路追踪标识 |
| Latency | 各阶段耗时 |
| Resource / Action | 被访问资源与操作 |

审计日志应异步、批量写入，避免阻塞请求主路径。数据需要进入防篡改或集中审计系统，并设置保留周期与访问权限。

## 4.10 端到端时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as 网关
    participant M as 服务网格
    participant P as 策略引擎
    participant S as 支付服务
    participant D as 数据库
    participant O as 审计系统

    U->>G: HTTPS + Bearer Token
    G->>G: 验证 JWT 与 Claims
    G->>M: 转发 + 可信身份上下文
    M->>M: 建立或复用 mTLS
    M->>P: 授权查询
    P-->>M: Allow
    M->>S: 加密请求
    S->>S: 复核身份、Scope、资源归属
    S->>D: 使用短期凭据执行事务
    D-->>S: 成功
    S-->>G: 响应
    G-->>U: 支付成功
    G--)O: 异步审计
    S--)O: 异步审计
```

实际延迟主要由网络 RTT、代理处理、策略复杂度、业务逻辑和数据库决定。不能仅凭组件数量推断性能，必须分别测量首次握手、稳态请求和尾部延迟。

## 4.11 控制平面与数据平面

零信任系统通常分为两层。

### 控制平面

负责低频但关键的管理工作：

- IdP 管理用户与凭据；
- SPIRE 或 Istiod 签发证书；
- 策略仓库编写、测试和分发规则；
- 服务发现和路由配置；
- 审计、合规与配置监控。

### 数据平面

负责每一个业务请求：

- 验证或携带用户身份；
- 建立和复用 mTLS；
- 执行 PDP 决策；
- 执行路由、超时、限流和重试；
- 生成指标、日志和追踪。

控制平面不参与每个实时业务请求。它把证书、策略和配置提前分发到数据平面，使请求路径可以在本地完成低延迟决策。控制平面的可用性、配置一致性和更新安全性仍然至关重要。

## 4.12 本章总结

一次零信任请求不是“登录一次、后续放行”，而是一条持续收集证据和执行策略的链路：

1. IdP 认证主体并签发短期凭据。
2. 网关验证用户 Token，并注入可信上下文。
3. 服务网格证明工作负载身份，建立 mTLS 通道。
4. PDP 根据身份、资源、动作和风险作出授权决策。
5. 业务服务复核关键权限和业务边界。
6. 数据库使用短期凭据和代理访问。
7. 审计系统记录访问结果和全链路证据。

控制平面与数据平面分工，使安全配置能够集中治理，又不会让每个请求都依赖控制平面。

下一步请阅读[Kubernetes 中的零信任](ZeroTrustInKubernetes.md)，了解这些环节在容器平台中的具体落点。
