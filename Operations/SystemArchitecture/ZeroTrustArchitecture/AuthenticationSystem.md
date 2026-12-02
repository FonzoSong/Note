# 身份认证体系

> 本章梳理从本地账号到工作负载身份的演进，并解释 OAuth 2.0、OIDC、JWT、PKCE 与 Kubernetes 身份体系如何共同支撑零信任。

## 8.1 身份认证与授权

在访问控制中，必须区分两个问题：

- **Authentication（认证，AuthN）**：你是谁？
- **Authorization（授权，AuthZ）**：你可以做什么？

认证失败时，系统不应继续执行授权判断；认证成功也不代表拥有全部权限。零信任要求每个访问主体都能被识别并持续验证。

现代系统中的主体不止人类用户，还包括：

- 服务和工作负载；
- 设备；
- API 客户端；
- 自动化任务；
- Serverless 函数。

一个典型请求链路可能为：

```text
User → Identity Provider → API Gateway → Service Mesh → Microservice → Database
```

每段链路都需要明确“当前主体是谁”和“它是否有权访问当前资源”。密码、Token、证书、平台证明都是证明身份的手段，不应被误当作授权本身。

## 8.2 身份认证的发展

身份系统经历了从本地、集中目录、联邦身份到云原生身份的演进。

### 第一阶段：本地账号

操作系统或单个应用保存用户名和密码，例如 Linux `/etc/passwd`、Windows Local Account。

```text
username + password → Operating System
```

这种模式简单，但无法跨系统统一管理，也难以处理离职、轮换和审计。

### 第二阶段：企业目录

LDAP 和 Active Directory 集中保存员工、组和组织结构。

```text
User → LDAP Directory → Applications
```

该阶段实现了集中管理，但目录协议主要面向企业内网，缺少适合现代 API、移动端和云原生应用的 Token 机制。

### 第三阶段：联邦身份

SAML、OAuth 2.0 和 OIDC 让一个 IdP 向多个应用提供可验证身份，实现跨组织单点登录与有限授权。

```text
Identity Provider → Third-party Application
```

### 第四阶段：云原生身份

微服务和容器化使身份边界扩展到工作负载。Kubernetes ServiceAccount、SPIFFE 和云 IAM 能在运行时为工作负载提供短期凭据。

云原生身份通常具备以下特点：

- 短生命周期，自动轮换；
- 不依赖 IP 或主机名；
- 每个工作负载有唯一标识；
- 通过平台证明或密码学证据验证。

## 8.3 用户、机器、服务与设备身份

### 人类身份

Human Identity 代表真实用户，例如员工、客户或管理员。标准流程为：

1. 用户从浏览器或客户端登录 IdP；
2. IdP 执行 MFA；
3. IdP 签发 ID Token 和 Access Token；
4. 客户端携带 Token 访问应用；
5. 应用验证签名、有效期、issuer、audience 和 Scope；
6. 验证通过后建立会话或执行授权。

应用不应直接接触用户密码。密码只在 IdP 中验证，其他系统只接收经过验证的 Token，减少凭据暴露面。

### 机器身份

Machine Identity 用于自动化任务、CI/CD、定时任务、服务进程或云资源。典型链路为：

```text
Frontend Service → Backend Service → Database
```

Backend 必须向 Database 证明自己是合法后端。IP 白名单和静态密码无法表达生命周期、工作负载来源和权限边界。

现代机器身份通常要求：

- Short-lived Credential（短期凭据）；
- 自动轮换；
- Attestation（平台证明）；
- 明确的信任域和 Audience。

例如 Kubernetes ServiceAccount Token、SPIFFE SVID、AWS IAM Role、Azure Workload Identity。

### 服务身份

Service Identity 是机器身份的一种特化，强调服务间通信必须拥有明确、可验证的身份。

例如 `payment-service` 调用 `order-service`：

```http
GET /orders
Authorization: Bearer <token>
```

Order 服务需要验证 Token 或 mTLS 证书，提取 `spiffe://company.example.com/payment-service` 等主体标识，再执行授权策略。策略因此可以基于逻辑服务身份，而不是会变化的 IP。

### 设备身份

Device Identity 表示终端身份、登记状态和安全姿态。设备不是“用户的一部分”，而是独立证据来源，可用于判断是否允许访问高敏感资源。

## 8.4 OAuth 2.0

OAuth 2.0 是授权框架，不是认证协议。它解决的问题是：应用如何在不接触用户密码的情况下，获得访问资源所需的有限权限。

| 角色 | 职责 |
| --- | --- |
| Resource Owner | 资源拥有者，通常是用户 |
| Client | 请求访问资源的应用 |
| Authorization Server | 验证授权并签发 Token |
| Resource Server | 保存受保护资源 |

抽象流程如下：

```mermaid
sequenceDiagram
    participant Client
    participant AS as Authorization Server
    participant RS as Resource Server

    Client->>AS: 授权请求
    AS-->>Client: Access Token
    Client->>RS: Bearer Token
    RS-->>Client: Protected Resource
```

Scope 表达授权的功能范围，例如 `orders:read` 和 `payments:write`。Access Token 不应包含超出调用方所需范围的权限。

## 8.5 OAuth 授权模式

### 授权码模式

授权码模式最适合有后端的 Web 应用：

1. 浏览器重定向到授权服务器；
2. 用户完成认证并同意授权；
3. 授权服务器返回一次性 Authorization Code；
4. 后端用 Code 和客户端凭据换取 Token；
5. 客户端使用 Access Token 调用 API。

Access Token 不直接暴露给浏览器，可结合 PKCE 防止授权码被替换使用。

### 客户端凭证模式

该模式没有用户参与，适用于服务到服务、定时任务和 CI/CD：

```text
Service A → Authorization Server → Access Token → Service B
```

Service A 使用自己的 `client_id` 和 `client_secret` 或更强的工作负载证明获取 Token。Token 代表 Service A 自身，而不是某个用户。

### 密码模式

密码模式要求客户端直接获取用户密码，扩大凭据暴露面。现代 OAuth 2.1 已移除该模式，遗留系统也应优先迁移。

### 公共客户端

移动端、SPA 和桌面应用无法安全保存 `client_secret`。它们应使用 Authorization Code + PKCE，而不是把“秘密”硬编码在客户端。

## 8.6 OIDC

OIDC 在 OAuth 2.0 之上增加身份层：

> OIDC = OAuth 2.0 + ID Token + UserInfo Endpoint

ID Token 是 JWT，包含用户身份声明：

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

客户端验证 ID Token 的签名、issuer、audience、有效期和 nonce 后，可以确认登录用户。ID Token 用于认证，Access Token 用于访问 API，二者不能混用。

| 维度 | OAuth 2.0 | OIDC |
| --- | --- | --- |
| 主要目标 | 授权 | 身份认证 |
| 核心 Token | Access Token | ID Token + Access Token |
| 回答的问题 | 能访问什么 | 谁完成了登录 |
| 典型场景 | API 授权 | 登录、SSO |

## 8.7 JWT

JWT 是紧凑、自包含的 Token 格式，由三部分组成：

```text
Base64Url(Header).Base64Url(Payload).Base64Url(Signature)
```

Header 示例：

```json
{
  "alg": "ES256",
  "typ": "JWT",
  "kid": "key-2026-11"
}
```

Payload 示例：

```json
{
  "sub": "user123",
  "role": "admin",
  "iss": "https://idp.example.com",
  "aud": "payments",
  "exp": 1720000000
}
```

签名由签发方私钥生成，验证方通过 `kid` 找到对应公钥并验证。JWT 的 Base64Url 内容只是编码，不是加密；任何人都能看到 Payload，因此不得放入密码、私钥或敏感个人信息。

JWT 的优点是自包含、便于跨服务传递；缺点是难以即时撤销、Payload 可能过大。常见风险和对策包括：

| 风险 | 对策 |
| --- | --- |
| Token 被重放 | 短有效期、`jti`、受众限制、防重放机制 |
| 算法混淆 | 固定允许算法，禁止 `none`，按 `kid` 查找密钥 |
| 错误信任 Payload | 始终先验证签名和 Claims，再读取身份属性 |
| 无法撤销 | 缩短有效期、Refresh Token 轮换、维护撤销策略 |

## 8.8 Access Token 与 Refresh Token

Access Token 应短生命周期，例如数分钟到一小时，以降低泄露影响。Refresh Token 生命周期较长，用于在 Access Token 过期后静默获取新 Token。

```mermaid
sequenceDiagram
    participant Client
    participant AS as Authorization Server

    Client->>AS: Refresh Token
    AS->>AS: 校验会话、设备与撤销状态
    AS-->>Client: 新 Access Token
    AS-->>Client: 轮换后的 Refresh Token
```

Refresh Token 的安全要求：

- 只发送给授权服务器，不发送给普通资源服务器；
- 使用 Rotation，每次成功后旧 Token 失效；
- 检测重复使用，发现疑似窃取时撤销整个会话族；
- 存储在受保护介质中，避免写入日志或共享文件。

## 8.9 PKCE

公共客户端使用授权码模式时，攻击者可能截获 Authorization Code。PKCE 增加一个只有原始客户端知道的验证值：

1. 客户端生成高熵随机值 `code_verifier`；
2. 对它计算 SHA-256，得到 `code_challenge`；
3. 授权请求携带 `code_challenge`；
4. 服务器保存挑战并与授权码关联；
5. 客户端用 Code + `code_verifier` 换取 Token；
6. 服务器重新计算哈希并比对。

攻击者即使截获授权码，没有 `code_verifier` 也无法换取 Token。PKCE 应作为授权码模式的默认配置，移动端和 SPA 尤其必须启用。

## 8.10 Kubernetes 中的身份

Kubernetes 将用户身份与工作负载身份分开处理。

### 用户身份

API Server 可通过 OIDC 集成外部 IdP，验证用户 ID Token，并把用户和组映射到 RBAC 规则。集群不应为每个员工手工创建长期客户端证书。

### 工作负载身份

Pod 绑定 ServiceAccount 后，可获得短生命周期 Projected ServiceAccount Token。它用于访问 Kubernetes API，通常带有明确 Audience，并由 API Server 通过 TokenReview 或公钥验签。

### 云平台身份

Kubernetes 工作负载可以换取云资源访问凭据：

| 云平台 | 机制 | 典型结果 |
| --- | --- | --- |
| AWS | IRSA / EKS Pod Identity | Pod 获得临时 AWS 凭据 |
| Azure | Microsoft Entra Workload Identity | Pod 获得 Entra Token |
| Google Cloud | Workload Identity Federation | KSA 模拟 GCP 服务账号 |

这些机制避免把长期云访问密钥写入 Secret。配置时必须限制 ServiceAccount、命名空间、信任关系和可扮演角色的范围。

## 8.11 LDAP

LDAP 是访问目录服务的标准协议，Active Directory 和 OpenLDAP 广泛用于保存组织、用户和组。

```text
cn=alice, ou=engineering, dc=company, dc=com
```

优点是成熟、企业集成广；缺点是协议和 Schema 复杂，不适合直接作为现代 Web/API 的认证前端。零信任架构通常把 LDAP 作为 IdP 的上游目录，通过 OIDC、SAML 或 OAuth 2.0 对外提供身份。

## 8.12 Kerberos

Kerberos 是基于对称密钥和票据的认证协议，核心是 TGT（Ticket Granting Ticket）和服务票据。

优点是密码不直接在网络传输、支持双向认证、票据有时效；缺点是依赖严格时间同步、跨域和互联网部署复杂。Windows 域环境仍大量使用 Kerberos，但现代互联网应用通常通过 IdP 或联邦协议接入。

## 8.13 SAML

SAML 使用 XML Assertion 实现企业联合身份。用户访问 Service Provider 时被重定向到 Identity Provider，认证后 IdP 签发 Assertion，SP 验证后建立会话。

SAML 在传统企业 SSO 中占据重要位置，优点是成熟、支持广泛；缺点是 XML 冗长、签名与加密配置复杂、移动端和 SPA 集成较弱。零信任迁移期间通常需要 OIDC 与 SAML 并存。

## 8.14 OIDC 与现代身份

OIDC 的优势包括：

- 基于 JSON/JWT，易于 Web 和 API 处理；
- 通过 Discovery 自动发现端点；
- 支持 PKCE、动态注册、会话管理和登出扩展；
- 与 OAuth 2.0 Access Token 模型自然衔接。

Kubernetes、Grafana、GitLab、Argo CD 等云原生工具普遍支持 OIDC。它适合作为现代用户身份入口，但不能替代工作负载身份和服务通信认证。

## 8.15 协议比较

| 能力 | Kerberos | LDAP | SAML | OAuth 2.0 | OIDC |
| --- | --- | --- | --- | --- | --- |
| 主要定位 | 票据认证 | 目录访问 | 企业联邦 | API 授权 | 身份认证 |
| 认证能力 | 强 | 有 | 强 | 本身不负责认证 | 强 |
| 授权能力 | 有限 | 有限 | 有限 | 强 | 结合 OAuth 2.0 |
| 互联网友好度 | 低 | 低 | 中 | 高 | 高 |
| API 友好度 | 低 | 低 | 中 | 高 | 高 |
| 云原生适配 | 低 | 中 | 中 | 高 | 高 |

协议没有绝对优劣，选择取决于已有身份源、应用类型、用户群体和合规要求。

## 8.16 零信任身份平面

推荐架构将多种身份类型组合起来：

```mermaid
flowchart TD
    Human[用户] --> OIDC[OIDC / IdP]
    Device[设备] --> Posture[设备姿态与风险]
    Workload[工作负载] --> SPIFFE[SPIFFE / SPIRE]

    OIDC --> UserToken[ID Token + Access Token]
    Posture --> Context[访问上下文]
    SPIFFE --> SVID[mTLS SVID]

    UserToken --> Gateway[API Gateway]
    Context --> Gateway
    Gateway --> Service[Service Mesh / 服务]
    SVID --> Service
    Service --> AuthZ[统一授权策略]
    AuthZ --> Resource[数据 / 外部资源]
```

身份平面需要满足以下要求：

- 用户身份通过 OIDC 统一登录和 MFA；
- API 访问通过短期 Access Token + Scope 授权；
- 工作负载使用 SPIFFE SVID + mTLS；
- 自动化任务使用平台证明换取短效凭据；
- 设备姿态和风险作为持续验证信号；
- 所有身份事件进入审计与告警系统。

## 8.17 本章总结

身份认证演化路径可概括为：

```text
本地密码 → 企业目录 → SAML SSO → OAuth 2.0 / OIDC → Workload Identity
```

生产环境的关键实践：

| 场景 | 推荐做法 |
| --- | --- |
| 用户登录 | OIDC + MFA |
| API 授权 | OAuth 2.0 + Access Token Scope |
| Token 格式 | JWT，先验签后读取 Claims |
| 长期会话 | Refresh Token Rotation |
| 公共客户端 | Authorization Code + PKCE |
| 工作负载 | SPIFFE/SPIRE 短期 SVID |
| 自动任务 | 平台证明 + 短期云凭据 |
| 服务通信 | mTLS + 基于身份的授权 |

零信任中的“身份”不是只看用户姓名，而是确认每一个访问主体都拥有可验证、可撤销、范围受限的凭据。身份是后续所有授权、加密和审计的前提。

下一步请阅读[策略引擎](PolicyEngine.md)，了解身份证据如何转化为具体访问决策。
