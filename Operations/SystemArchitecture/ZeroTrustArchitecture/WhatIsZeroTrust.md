# 什么是零信任

> 本章解释零信任的信任模型、身份边界、持续验证与最小权限，并对比常见授权模型。

## 2.1 零信任不是产品，而是信任模型

“部署 Service Mesh 就是零信任吗？”“启用 mTLS 就是零信任吗？”“已经有 VPN 就不需要零信任吗？”，这些问题的答案都是“不”。Service Mesh、mTLS 和 VPN 都可以成为实施零信任的工具，但不能单独构成零信任体系。

零信任首先是一种 **Trust Model（信任模型）**，它回答一个根本问题：

> 系统凭什么相信一次访问？

任何访问控制最终都会落到“允许”或“拒绝”。传统架构与零信任的区别，不在于是否画了防火墙，而在于作出判断时使用了什么证据。

```mermaid
flowchart LR
    Request[访问请求] --> Decision{是否允许？}
    Decision -->|是| Resource[访问资源]
    Decision -->|否| Deny[拒绝请求]
```

## 2.2 传统信任模型：你在哪里？

传统网络主要依据 **Network Identity（网络身份）** 判断信任，例如源 IP、VLAN、VPN 和办公网络。

```mermaid
flowchart LR
    Client[客户端] --> Check{来自企业内网？}
    Check -->|是| Allow[允许访问]
    Check -->|否| Deny[拒绝访问]
```

系统真正验证的是网络位置，而不是用户身份、设备状态、服务合法性或当前风险。因此它回答的是“你在哪里”，而不是“你是谁”。

## 2.3 零信任的信任模型：你是谁，当前是否可信？

零信任把判断依据迁移到 **Digital Identity（数字身份）** 和访问上下文。一次访问通常需要经过身份认证、设备或工作负载检查、授权策略评估和风险判断。

```mermaid
flowchart LR
    Request[请求] --> AuthN[身份认证]
    AuthN --> Posture[设备 / 工作负载检查]
    Posture --> AuthZ[授权策略评估]
    AuthZ --> Risk[风险评估]
    Risk --> Decision{允许访问？}
    Decision -->|是| Resource[资源]
    Decision -->|否| Deny[拒绝]
```

系统需要综合以下信息：

- 用户身份；
- 服务和工作负载身份；
- 设备身份与安全状态；
- 请求资源、动作和上下文；
- 权限与策略；
- 当前风险分数。

例如，系统不再只相信 `10.1.2.3`，而会同时检查：

```text
用户：alice@company.com
设备：受管 MacBook，磁盘已加密，EDR 正常
服务：spiffe://prod.example.com/payment
证书：有效，身份与信任域匹配
权限：payment:refund
风险：低
```

真正的变化是：**信任从网络位置迁移到了可验证的身份与上下文**。

## 2.4 为什么身份才是新的边界

考虑两名员工：一人在办公室，一人在家。传统模型会把二者都映射到“可信网络”。如果攻击者窃取了 VPN 账号并登录，系统仍然只能看到合法来源 IP，却看不到背后的攻击者。

```mermaid
flowchart LR
    Attacker[攻击者] --> Credential[窃取 VPN 凭据]
    Credential --> LAN[企业内网]
    LAN --> Data[敏感系统]
```

容器环境更能说明问题。Pod 的 IP 可能今天是 `10.244.5.17`，重建后变成 `10.244.8.21`。IP 无法表明它是支付服务、订单服务还是临时调试 Pod。稳定身份应独立于网络位置：

```text
spiffe://prod.example.com/payment
spiffe://prod.example.com/order
spiffe://prod.example.com/inventory
```

无论 Pod 被调度到哪个节点，身份和授权关系都应保持一致。因此，现代系统的边界是 **Identity Boundary**，网络边界只是承载通信的物理或逻辑范围。

## 2.5 Never Trust, Always Verify

**Never Trust, Always Verify** 常被误解为“什么都不相信”。更准确的解释是：

> 不要因为主体过去通过过一次验证，就无限期信任它。

传统系统常见做法是登录后建立 8 小时会话，期间默认放行。但会话期间可能发生 Token 被盗、设备感染恶意软件、用户权限被撤销、证书过期或风险等级变化。零信任要求这些变化能在后续访问中被感知。

持续验证不等于每个请求都重新输入密码。通常应重新检查：

```mermaid
flowchart LR
    Request[请求] --> Token[Token 有效性]
    Token --> Identity[主体状态]
    Identity --> Permission[权限与策略]
    Permission --> Posture[设备 / 工作负载状态]
    Posture --> Risk[实时风险]
    Risk --> Decision{允许？}
```

验证对象是 **访问上下文（Context）**，不是重复执行登录动作。

## 2.6 持续验证哪些主体

### 用户

检查用户是否仍处于启用状态、是否完成 MFA、权限是否变化、会话是否被撤销，以及登录位置和行为是否异常。

### 服务与工作负载

检查服务身份是否真实、证书是否有效、SPIFFE ID 是否匹配、工作负载是否通过平台证明，以及调用关系是否符合策略。

### 设备

设备状态通常称为 **Device Posture（设备姿态）**，包括磁盘加密、EDR 状态、系统补丁、Root 或越狱状态、企业注册状态等。设备不合规时，即使用户身份正确，也可以被限制或拒绝访问。

### API 与客户端

检查 JWT 签名和声明、Scope、Token 生命周期、调用频率、客户端身份，以及是否存在异常重放或批量探测行为。

```mermaid
flowchart LR
    User[用户] --> Identity[身份与上下文]
    Service[服务] --> Identity
    Device[设备] --> Identity
    API[API 客户端] --> Identity
    Identity --> Policy[统一授权决策]
```

## 2.7 最小权限原则

**Principle of Least Privilege（最小权限原则）** 要求主体只获得完成当前任务所需的最小权限，并且只在必要时间内持有这些权限。

例如，支付服务可以读取订单、扣减库存，但不应访问 HR、薪酬或 CRM。即使网络技术上可达，也必须被授权策略拒绝。

最小权限的直接价值是限制攻击面：攻击者即使控制支付服务，也只能获得支付服务当前拥有的有限能力，不能借它继续横向访问所有系统。

## 2.8 常见授权模型

最小权限是目标，授权模型则提供实现方法。

| 模型 | 判断依据 | 主要优点 | 主要局限 | 典型场景 |
| --- | --- | --- | --- | --- |
| RBAC | 主体所属角色 | 简单、成熟、性能好 | 角色粒度较粗，可能角色爆炸 | OA、ERP、企业后台 |
| ABAC | 主体、资源、环境和动作属性 | 灵活、粒度细 | 策略和属性治理复杂 | 金融、医疗、政府 |
| PBAC | 统一策略及其组合条件 | 集中治理、动态扩展 | 依赖策略平台与治理流程 | 微服务、云原生 |
| ReBAC | 主体与资源之间的关系 | 适合复杂共享与协作 | 关系建模成本较高 | 文档协作、知识库、社交平台 |

### RBAC

RBAC 先把角色分配给主体，再把权限分配给角色。

```mermaid
flowchart LR
    User[用户] --> Role[角色]
    Role --> Permission[权限集合]
```

例如管理员、开发者、测试人员分别获得不同的资源权限。RBAC 易于理解和实施，但组织复杂后容易产生大量近似角色。

### ABAC

ABAC 根据属性组合动态计算权限，例如：

```text
Department = Finance
Location = Beijing
Time = Work Hours
Risk < 30
Device = Managed
```

ABAC 不必预先定义所有角色，适合细粒度和动态场景，但需要可靠地整合用户、资源与环境属性。

### PBAC

PBAC 把授权交给统一策略引擎，策略可以组合 RBAC、ABAC、风险和合规条件。业务代码只提交请求上下文并执行决策，不需要内嵌权限规则。

```text
allow if:
  department == "finance"
  and risk < 30
  and device.managed == true
```

策略可以独立版本化、测试和发布，是现代零信任平台常见的落地方式。

### ReBAC

ReBAC 根据主体与资源之间的关系判断权限。例如，文档所有者可以编辑，协作者可以评论，组织成员可以查看。

```mermaid
flowchart LR
    Alice -->|owner| Document
    Bob -->|editor| Document
    Team -->|viewer| Document
```

它适合协作场景，但关系图和权限传播规则需要谨慎设计。

## 2.9 持续验证的工程手段

### Token Rotation

Access Token 应短生命周期，例如 5 至 15 分钟；过期后通过 Refresh Token 获取新 Token。每次轮换都应检查会话、设备和风险状态，缩小凭据泄露后的攻击窗口。

### Continuous Authentication

持续认证在请求链路中检查 Token 有效性、用户状态、权限、设备合规性和策略条件。高风险请求可以触发 MFA 或重新认证，而不是无条件放行。

### Device Posture

设备姿态是动态变化的。上午合规的终端可能在下午关闭 EDR 或安装恶意软件。持续采集设备状态可以实时降权、隔离或断开访问。

### Risk Score

风险评分把多个信号组合成可执行策略。例如：

| 信号 | 风险变化 |
| --- | ---: |
| 常用办公地点 | +0 |
| 新设备登录 | +15 |
| 异常海外 IP | +30 |
| 短时间内多次失败登录 | +20 |
| 检测到恶意软件 | +50 |

策略可以规定：风险低于 30 时直接访问，30 至 60 时要求 MFA，达到 60 则拒绝。分数和阈值只是示例，必须在业务风险容忍度内校准。

## 2.10 本章总结

1. 零信任首先改变“为什么允许一次访问”，而不是简单增加安全设备。
2. 网络位置、IP 和 VLAN 不再代表可信主体，身份与访问上下文成为核心边界。
3. “持续验证”不等于反复登录，而是持续检查身份、权限、设备和风险。
4. 最小权限通过 RBAC、ABAC、PBAC、ReBAC 等模型实现，现代平台通常采用组合策略。
5. Token 轮换、持续认证、设备姿态和风险评分共同构成动态访问控制。

下一步请阅读[核心组件](CoreComponents.md)，了解这些原则如何映射到 IdP、策略引擎、服务网格和 PKI。
