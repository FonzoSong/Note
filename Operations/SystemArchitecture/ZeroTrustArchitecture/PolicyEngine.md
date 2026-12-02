# Policy Engine 与统一授权

> 本章介绍 PDP、PEP、PIP、PAP，使用 OPA 与 Rego 演示策略决策，并比较 RBAC、ABAC、PBAC 的设计边界。

## 9.1 什么是 Policy Engine

认证解决“你是谁”，授权解决“你能做什么”。Policy Engine（策略引擎）进一步解决“谁来决定允许还是拒绝，以及依据是什么”。

在传统应用中，权限通常直接写在业务代码里：

```go
if user.Role == "admin" {
    return true
}
if user.Department == "finance" && order.Amount < 10000 {
    return true
}
return false
```

随着服务和语言数量增长，这些条件会散落在不同位置，难以统一修改、测试和审计。零信任更推荐：

> 业务负责业务，Policy Engine 负责授权决策。

Policy Engine 接收主体、资源、动作和环境上下文，返回可执行的决策。它不处理订单、支付等业务逻辑，只回答一个确定问题：

```text
Should this request be allowed?
```

## 9.2 为什么需要策略引擎

假设商城最初只有支付、库存和订单三个服务，每个服务都各自写权限判断。服务增长到几十个后，同类用户在不同服务中可能出现不一致权限；安全策略变化时，也需要逐个修改和发布。

集中式策略引擎带来以下能力：

- 统一策略源和默认拒绝规则；
- 复用用户、资源、环境等上下文；
- 使用版本控制、代码评审和自动化测试管理策略；
- 把决策结果和策略版本写入审计；
- 让业务服务只关注资源和动作，不重复实现授权算法。

```mermaid
flowchart LR
    Request[请求] --> PEP[策略执行点]
    PEP --> PDP[策略决策点]
    PDP --> Policies[版本化策略]
    PDP --> Attributes[身份 / 设备 / 资源属性]
    PDP --> Decision{Allow / Deny}
    Decision --> PEP
```

集中决策并不等于所有请求都调用一个远程中心。PDP 可以嵌入应用、作为本地 Sidecar 或节点服务运行，以兼顾一致性和延迟。

## 9.3 PDP、PEP、PIP、PAP

现代授权体系常采用四组件模型。

### 策略执行点（PEP）

PEP 位于请求路径上，负责拦截请求、收集必要上下文、调用 PDP，并严格执行返回结果。它不应自行改写决策。

常见 PEP：

- API Gateway，例如 Kong、APISIX；
- Service Mesh Sidecar，例如 Envoy；
- Kubernetes Admission Controller；
- 应用中间件或服务入口。

```mermaid
sequenceDiagram
    participant User
    participant PEP as Envoy（PEP）
    participant PDP as OPA（PDP）
    participant Backend

    User->>PEP: HTTP 请求
    PEP->>PDP: 授权查询
    PDP-->>PEP: Allow / Deny
    alt Allow
        PEP->>Backend: 转发请求
        Backend-->>PEP: 响应
        PEP-->>User: 响应
    else Deny
        PEP-->>User: 403 Forbidden
    end
```

### 策略决策点（PDP）

PDP 接收主体、资源、动作和上下文，加载策略并计算决策。常见实现包括 OPA、Cedar 和商业 XACML 引擎。

```text
Request Context + Policy → Decision
```

### 策略信息点（PIP）

PIP 为 PDP 提供请求中未直接携带的属性，例如用户部门、组成员、设备合规状态、资源标签和风险分。

常见数据源：

- LDAP / Active Directory；
- 用户中心和 HR 系统；
- Kubernetes API；
- CMDB / 资产系统；
- 风险引擎与 IAM。

```text
Request → need department → PIP → PDP
```

PIP 引入外部调用后会增加延迟和可用性风险，因此应缓存、设置超时，并明确属性不可用时是拒绝还是降级。

### 策略管理点（PAP）

PAP 负责策略的编写、审核、测试、发布和回滚。现代实现通常把策略放在 Git 中，通过 CI 测试、生成 Bundle，再分发到 PDP。

```mermaid
flowchart LR
    Git[Git 仓库] --> PR[Pull Request]
    PR --> Review[代码评审]
    Review --> Test[opa test]
    Test --> Build[构建 Bundle]
    Build --> Deploy[灰度发布到 PDP]
```

## 9.4 Open Policy Agent

OPA 是 CNCF 毕业项目，也是云原生环境常见的通用策略引擎。

主要特点：

- **通用**：可用于 API、Kubernetes、服务网格、Terraform 和 CI 策略。
- **Policy as Code**：策略是代码，可版本化、测试和审查。
- **高性能**：编译策略并优化查询，支持低延迟决策。
- **本地部署**：可嵌入服务，也可作为 Sidecar、DaemonSet 或独立服务。
- **标准输入输出**：接收 JSON 输入，返回 JSON 决策。

OPA 不理解“用户”“Pod”或“支付”的业务含义。它只执行：

```text
Input + Data + Policy → Result
```

业务语义必须由输入 Schema、策略和属性模型共同定义。

## 9.5 OPA 工作流程

```mermaid
flowchart LR
    Client --> Gateway[Gateway / PEP]
    Gateway --> OPA[OPA / PDP]
    OPA --> Gateway
    Gateway --> Backend[业务服务]
```

查询输入示例：

```json
{
  "subject": {
    "id": "alice",
    "roles": ["finance"],
    "device_managed": true
  },
  "resource": {
    "service": "payment",
    "path": "/payments"
  },
  "action": "POST",
  "context": {
    "risk_score": 18,
    "time": "2026-11-14T10:00:00+08:00"
  }
}
```

返回结果应同时包含决策与原因，便于审计：

```json
{
  "allow": false,
  "reason": "amount_exceeds_limit",
  "policy_version": "2026.11.1"
}
```

网络调用失败、策略加载失败或输入不完整时，应默认拒绝，而不是静默放行。

## 9.6 Rego

Rego 是 OPA 使用的声明式策略语言，强调描述 **What**，而不是逐步说明 **How**。

```text
SQL 之于数据库
Rego 之于 OPA
```

Rego 通过规则表达“在什么条件下决策为真”。多个条件默认按 AND 组合，多条同名规则之间形成 OR。未匹配任何允许规则时由默认值拒绝。

## 9.7 Rego 基础语法

最简单的允许规则：

```rego
package authz

default allow := false

allow if {
    input.subject.roles[_] == "admin"
}
```

请求为：

```json
{
  "subject": {
    "roles": ["admin"]
  }
}
```

则 `allow` 为 `true`。

规则体内的多个表达式默认是 AND：

```rego
allow if {
    input.subject.roles[_] == "finance"
    input.action == "POST"
    input.context.risk_score < 30
}
```

多条同名规则形成 OR：

```rego
allow if {
    input.subject.roles[_] == "admin"
}

allow if {
    input.subject.roles[_] == "security"
}
```

集合成员和路径匹配：

```rego
allow if {
    input.subject.roles[_] in {"admin", "ops", "security"}
}

allow if {
    startswith(input.resource.path, "/api/payment")
}
```

策略应显式校验输入结构，避免缺字段导致意外匹配或被宽松默认值放行。

## 9.8 一个完整授权策略

假设需要满足：

- `payment` 服务可以调用 `inventory`；
- `payment` 服务可以写入数据库；
- `order` 服务不得访问 Redis；
- 未明确允许的请求一律拒绝。

请求输入：

```json
{
  "source": {
    "spiffe_id": "spiffe://prod.example.com/payment"
  },
  "destination": {
    "service": "inventory"
  },
  "action": "POST"
}
```

策略：

```rego
package workload.authz

default allow := false

payment_id := "spiffe://prod.example.com/payment"

allow if {
    input.source.spiffe_id == payment_id
    input.destination.service == "inventory"
    input.action == "POST"
}

allow if {
    input.source.spiffe_id == payment_id
    input.destination.service == "database"
    input.action == "WRITE"
}
```

对于 `payment → inventory POST`，规则匹配，结果为 `true`。对于未定义路径，`default allow := false` 生效。

这正是 **Default Deny（默认拒绝）**：没有明确允许的访问不能自动通过。

## 9.9 Policy as Code

Policy as Code 将策略视为需要生命周期管理的软件资产。

```mermaid
flowchart LR
    Repo[Git Repository] --> PR[Pull Request]
    PR --> Review[Review]
    Review --> Test[Unit Test]
    Test --> Bundle[OPA Bundle]
    Bundle --> Prod[Production PDP]
```

主要收益：

- **可追溯**：每次变更都有 commit、作者和评审记录；
- **可测试**：用输入样例验证 allow / deny 和边界条件；
- **可回滚**：发现问题可快速恢复上一版本；
- **可审计**：决策结果可关联策略版本；
- **可分发**：Bundle 统一推送到多个 PDP，减少环境漂移。

应建立的测试至少包括：

| 测试类型 | 目标 |
| --- | --- |
| 正向用例 | 合法访问确实允许 |
| 反向用例 | 越权、缺字段、默认路径确实拒绝 |
| 边界用例 | 金额、时间、风险阈值 |
| 回归用例 | 策略变更不破坏既有权限 |
| 属性缺失 | PIP 不可用时的失败关闭行为 |

## 9.10 RBAC

RBAC 通过角色绑定权限：

```mermaid
flowchart LR
    User --> Role --> Permission
```

示例：

| 角色 | 权限 |
| --- | --- |
| Admin | 全部管理操作 |
| Finance | 支付查询与退款 |
| Developer | CI/CD 与测试环境 |

优点：

- 模型简单，业务人员易于理解；
- 决策性能高；
- 主流系统支持广泛。

缺点是角色可能快速膨胀，例如 Finance、Finance Manager、Finance Auditor、Finance ReadOnly 等。角色组合复杂后，难以表达时间、风险、设备等动态条件。

## 9.11 ABAC

ABAC 根据主体、资源、环境和动作属性计算决策：

| 属性类别 | 示例 |
| --- | --- |
| Subject | 部门、角色、职级、认证强度 |
| Resource | 类型、标签、所属项目、机密级别 |
| Environment | 时间、地点、IP、设备姿态、风险分 |
| Action | 读取、写入、删除、部署 |

示例策略：

```text
Department = Finance
AND Time < 18:00
AND Amount < 10000
AND Device = Managed
AND Risk < 30
```

ABAC 灵活且粒度细，但属性来源、Schema、冲突和治理成本更高。属性过期或不可信会直接污染授权决策。

## 9.12 PBAC

PBAC 由统一策略引擎承载多种授权模型，不局限于角色或单一属性：

```text
Request Context → OPA / Rego → Decision
```

策略可组合：

- RBAC 风格的角色检查；
- ABAC 风格的属性判断；
- 风险驱动的多因素认证要求；
- 资源标签与租户隔离；
- 基于工作负载身份的服务调用限制。

PBAC 不是取代 RBAC 和 ABAC 的某种神秘算法，而是把不同模型纳入统一策略治理。实际落地通常从 RBAC 起步，再逐步加入 ABAC 和风险条件。

## 9.13 RBAC、ABAC 与 PBAC 对比

| 维度 | RBAC | ABAC | PBAC |
| --- | --- | --- | --- |
| 决策依据 | 角色 | 属性 | 统一策略与组合条件 |
| 灵活性 | 低 | 高 | 很高 |
| 策略复杂度 | 低 | 中 | 高 |
| 可扩展性 | 受角色数量限制 | 较强 | 强，但需治理 |
| 可解释性 | 较好 | 依赖属性来源 | 需记录策略原因 |
| 典型实现 | 内置 RBAC | 属性式 PDP | OPA / Rego 等 |

选择模型时应优先考虑可解释性、权限边界和维护成本，而不是单纯追求表达力。

## 9.14 Kubernetes 中的策略

Kubernetes 原生 RBAC 控制“哪个用户或 ServiceAccount 可以对哪种 API 资源执行什么操作”。它不能表达所有业务和配置约束，例如：

- 只允许工作时间部署；
- 镜像必须来自受信任仓库；
- Pod 必须设置资源限制；
- 禁止特权容器；
- Ingress 域名必须在白名单内。

Kubernetes Admission Controller 可以在对象写入前执行策略。OPA Gatekeeper 使用 `ConstraintTemplate` 和 `Constraint` 将 Rego 策略应用到集群资源。

```mermaid
flowchart LR
    Client[kubectl / API Client] --> API[Kubernetes API Server]
    API --> AuthN[Authentication]
    AuthN --> RBAC[RBAC Authorization]
    RBAC --> Admission[Admission Controller]
    Admission --> Gatekeeper[OPA Gatekeeper]
    Gatekeeper --> Rego[Rego Policies]
    Rego --> Decision{Admit / Reject}
```

Gatekeeper 适合执行集群基线，但不应把所有业务授权都塞进 Kubernetes 准入控制器。API 级访问、服务通信和数据访问仍需各自的 PEP。

## 9.15 Envoy 与 OPA

Envoy 的 External Authorization（`ext_authz`）可以把请求属性发送给 OPA，并依据返回 Header 或状态执行允许或拒绝。

```mermaid
sequenceDiagram
    participant Client
    participant Envoy as Envoy（PEP）
    participant OPA as OPA（PDP）
    participant Backend

    Client->>Envoy: HTTP 请求
    Envoy->>OPA: ext_authz 查询
    OPA-->>Envoy: 200 Allow / 403 Deny
    alt Allow
        Envoy->>Backend: 转发
        Backend-->>Envoy: 响应
        Envoy-->>Client: 响应
    else Deny
        Envoy-->>Client: 403 Forbidden
    end
```

优势包括：后端无需内嵌授权 SDK、策略集中管理、可按 Header、路径、JWT Claims 和服务身份决策、OPA 可在本地低延迟运行。

生产设计需要注意：

- 限制 ext_authz 超时；
- 禁止 PDP 故障时自动放行；
- 对决策缓存设置严格失效条件；
- 不把不可信的用户 Header 直接作为授权事实；
- 记录决策原因、策略版本和请求关联 ID。

## 9.16 云原生统一授权架构

```mermaid
flowchart TD
    User[User / Client] --> Gateway[API Gateway]
    Gateway --> OIDC[OIDC / OAuth 2.0]
    OIDC --> Token[JWT]
    Gateway --> MeshPEP[Mesh / Envoy PEP]
    MeshPEP --> OPA[OPA PDP]
    OPA --> PIP[PIP 属性]
    OPA --> Policies[Rego Policies]
    OPA --> Decision{Decision}
    Decision -->|Allow| Service[Microservice]
    Decision -->|Deny| Denied[403 / Audit]
    Service --> DB[数据库代理]
```

各层职责：

| 组件 | 职责 |
| --- | --- |
| OIDC / OAuth 2.0 | 认证用户并签发 Token |
| API Gateway | 协议入口、Token 校验、基础限流 |
| Envoy / Mesh | 工作负载身份、mTLS、请求拦截 |
| OPA | 结合身份与属性作授权决策 |
| PIP | 提供实时用户、设备和资源属性 |
| Microservice | 执行业务逻辑和关键业务复核 |
| Audit | 记录主体、资源、决策与结果 |

统一授权并不是让一个中心决定所有请求。更准确的模型是“集中治理、分布式执行”：策略和版本统一，PEP 和 PDP 尽量靠近请求，避免中心瓶颈。

## 9.17 本章总结

授权体系通常从硬编码走向 RBAC、ABAC、PBAC 和 Policy as Code。

| 能力 | 推荐方案 |
| --- | --- |
| 用户身份认证 | OIDC + OAuth 2.0 |
| Token 载体 | JWT |
| 授权模型 | PBAC，按需组合 RBAC/ABAC |
| 策略引擎 | OPA |
| 策略语言 | Rego |
| 策略管理 | Git + CI + Bundle |
| 默认行为 | Default Deny |
| 权限边界 | Least Privilege |
| 决策审计 | 策略版本 + 原因 + Trace ID |

身份回答“是谁”，策略回答“是否允许”，PEP 负责执行，PIP 提供上下文，PAP 管理策略生命周期。只有这几部分形成可验证的闭环，授权体系才能既灵活又可解释。

下一步请阅读[性能分析](PerformanceAnalysis.md)，量化这些安全组件的延迟与资源成本。
