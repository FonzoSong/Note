# 零信任高性能调优

> 本章聚焦生产系统的性能热点：代理规模、策略缓存、JWT 验签、连接复用、序列化、可观测性和 NUMA 亲和性。

## 11.1 TLS 为什么通常不再是主要瓶颈

早期 CPU 缺少密码学加速时，RSA 运算和 AES 加密确实会占用明显资源。现代协议和硬件改变了成本结构，性能问题更多转向代理编排、序列化、策略计算和遥测。

### 11.1.1 硬件加速

常见的硬件能力包括：

| 技术 | 作用 |
| --- | --- |
| AES-NI | 加速 AES 轮函数与密钥扩展 |
| CLMUL | 加速 GCM 中的 GHASH |
| SHA Extensions | 加速 SHA-1/SHA-256 |
| ARM Crypto Extensions | 为 ARM 提供 AES 和 SHA 加速 |
| QAT / 专用卸载 | 将部分加密、压缩任务移出主 CPU |

硬件加速让 AES-GCM 的吞吐大幅提升，但结果受算法、消息大小、内存带宽和实现影响。不能用一个固定倍率覆盖所有环境。

### 11.1.2 TLS 1.3 的握手优化

TLS 1.3 主要改进包括：

- 完整握手通常从 2-RTT 降为 1-RTT；
- 删除 RSA 密钥交换、静态 DH、CBC 等旧机制；
- 强制前向安全密钥交换与 AEAD；
- 使用精简的密码套件和 HKDF；
- 支持 PSK 会话恢复，1-RTT 或 0-RTT 继续传输。

0-RTT 只适合幂等请求，或配合防重放机制。它不是一个无条件的性能开关。

### 11.1.3 长连接摊薄握手

HTTP/2、gRPC 和连接池让一条安全连接承载大量请求。若一条 TLS 连接完整握手耗时数毫秒，而连接上发送成千上万个请求，握手成本就会被摊薄到可忽略的水平。

```mermaid
flowchart LR
    Short[大量短连接] --> Handshake[频繁握手]
    Handshake --> CPU[CPU 与 RTT 上升]
    Pool[连接池 + 多路复用] --> Reuse[复用少量连接]
    Reuse --> Low[固定成本被摊销]
```

### 11.1.4 从“加密昂贵”到“编排昂贵”

现代零信任链路的典型成本顺序更接近：

```text
连接管理 → 协议解析 → 策略评估 → 序列化
→ 日志与追踪 → 业务逻辑
```

TLS 主要集中在首次连接和持续对称加密中。前者可由连接复用摊销，后者由硬件加速降低。

### 11.1.5 基准数据的使用原则

公开基准可以帮助建立量级判断，但必须确认：

- CPU 是否支持 AES-NI 或 ARM Crypto；
- 请求大小、并发连接和连接复用比例；
- 是否启用 mTLS、JWT、访问日志和追踪；
- 策略复杂度与 OPA 部署位置；
- 延迟统计是否包含 TCP 建连和网络抖动。

不以同条件复现的基准，不应直接作为容量规划依据。

## 11.2 真正的性能热点

```mermaid
flowchart LR
    Client[客户端] --> Gateway[API Gateway]
    Gateway --> Proxy[Envoy / Mesh]
    Proxy --> PDP[OPA / Policy Engine]
    PDP --> Service[业务服务]
    Service --> Cache[Redis / Database]
    Proxy -.-> Logs[访问日志]
    Proxy -.-> Traces[Trace]
    Service -.-> Metrics[Metrics]
```

### 11.2.1 Sidecar 代理

代理需要完成协议解析、路由、负载均衡、连接池、TLS、重试、超时、限流和遥测。链路每多经过一个代理，就多一次处理和上下文切换。

Sidecar 的成本不是单个 Envoy 有多慢，而是数百到数千个代理的固定资源、配置和升级成本。

### 11.2.2 策略引擎

OPA/Rego 的评估通常比单个对称加密操作更昂贵。以下因素会显著增加成本：

- 大输入 JSON；
- 大规则集和嵌套遍历；
- 每个请求多次调用 PDP；
- 通过 `http.send` 同步访问外部 PIP；
- 高基数缓存导致内存压力。

### 11.2.3 序列化

一个请求可能在网关、代理、服务、队列和日志中重复 JSON 编解码。Go、Java 等语言中的反射、字符串扫描、内存分配和 GC 会共同推高 CPU。

### 11.2.4 可观测性

同步写日志、同步导出 Span、全量访问日志和高基数指标，常常比 mTLS 更影响吞吐和尾延迟。

### 11.2.5 用火焰图定位

不要凭猜测优化。使用 `perf`、`async-profiler`、eBPF Profiling 或云平台 Profiling 观察 CPU 栈，再结合延迟直方图确定长尾来源。

推荐顺序：

1. 修复同步日志和全量追踪；
2. 消除重复序列化；
3. 缓存 JWKS 和策略决策；
4. 启用连接池与协议多路复用；
5. 评估 Ambient Mesh 或节点级代理；
6. 最后再做 NUMA 和 CPU 亲和性等底层优化。

## 11.3 Sidecar 的规模成本

### 11.3.1 数量与固定资源

```text
1000 Pods
  → 1000 Envoy Sidecars
  → 1000 份监听器、连接池、指标和日志状态
  → 1000 条控制平面配置流
```

每个 Sidecar 需要保存：

- 监听器、路由、上游集群和端点；
- 连接池与 TLS 会话；
- 指标计数器和配置版本；
- 访问日志、追踪和过滤器状态。

即使 Pod 流量很低，这些固定内存和 CPU 仍然存在。

### 11.3.2 配置传播

Pod 扩缩容、Service 变化和证书轮换会触发 xDS 配置更新。上千个 Sidecar 同时接收大配置会增加控制平面 CPU、网络带宽和代理内存压力。

应关注：

- xDS 推送耗时；
- ACK/NACK 比例；
- 配置版本收敛时间；
- 控制平面连接数；
- Sidecar 配置内存和增量更新比例。

### 11.3.3 请求路径

Sidecar 会增加协议解析、过滤器链、用户态与内核态切换、Socket 拷贝和连接管理。链路中多个服务串行调用时，累计延迟会叠加。

### 11.3.4 隔离与共享的取舍

Sidecar 提供清晰的工作负载隔离，但资源无法跨 Pod 共享。Ambient Mesh 用节点级 ztunnel 共享 L4 能力，降低固定成本，但节点代理本身成为共享安全边界，需要更严格的资源隔离、升级和故障处理。

## 11.4 Ambient Mesh

### 11.4.1 架构对比

```mermaid
flowchart TD
    subgraph SidecarMode[Sidecar 模式]
        A1[Pod A] --> E1[Envoy A]
        B1[Pod B] --> E2[Envoy B]
    end

    subgraph AmbientMode[Ambient 模式]
        A2[Pod A] --> ZT[节点 ztunnel]
        B2[Pod B] --> ZT
        ZT --> WP[Waypoint（按需）]
    end
```

ztunnel 处理：

- 工作负载身份；
- mTLS；
- L4 转发；
- 基础 L4 授权；
- L4 遥测。

Waypoint 处理：

- HTTP/gRPC 路由；
- JWT 与 Header 策略；
- 请求级授权；
- 限流、故障注入和 L7 遥测。

### 11.4.2 资源效率

Ambient 的收益来自共享和按需：

- L4 代理按节点部署，不再每个 Pod 一份；
- 无 L7 需求的流量不经过 Waypoint；
- 配置和连接状态更少；
- ztunnel 可独立升级。

实际节省比例取决于每个节点的 Pod 密度、流量模型、L7 使用比例和指标基数，不能直接套用固定百分比。

### 11.4.3 延迟与安全边界

Ambient 缩短了部分 L7 处理路径，但 L4 流量仍需经过节点代理和 TLS。若所有请求都通过 Waypoint，L7 成本仍然存在。

节点共享还意味着：

- 节点代理资源争用影响同节点多个 Pod；
- 代理漏洞或配置错误影响范围更大；
- 需要严格的 Namespace、RBAC、升级和容量管理；
- 可观测性必须能按工作负载区分共享 ztunnel 的流量。

### 11.4.4 生产建议

- 先测量 L4/L7 流量比例；
- 默认启用 ztunnel，只为明确需要 L7 策略的服务创建 Waypoint；
- 限制访问日志和指标标签基数；
- 对 ztunnel 的 CPU、内存、连接数和 P99 建立告警；
- 保留 Sidecar 作为强隔离或定制化场景的选择。

## 11.5 策略决策缓存

### 11.5.1 缓存模型

```mermaid
flowchart LR
    Request[请求] --> Extract[提取用户、资源、动作、上下文]
    Extract --> Key[构造缓存 Key]
    Key --> Cache{命中？}
    Cache -->|是| Return[返回决策]
    Cache -->|否| OPA[OPA 评估]
    OPA --> Store[写入缓存]
    Store --> Return
```

缓存 Key 必须包含所有影响决策的字段。示例维度：

- 主体 ID、角色、组、认证强度；
- 资源服务、路径、租户和资源标签；
- HTTP 方法或业务动作；
- 设备姿态、风险等级和时间窗口；
- 策略版本和信任域。

如果遗漏任一决策因素，就可能复用错误权限，形成越权漏洞。

### 11.5.2 可缓存内容

可缓存：

- 完整 Allow/Deny 决策；
- Rego Partial Evaluation 产生的预计算查询；
- 短期稳定的外部属性，例如组关系；
- JWKS 公钥和证书信任包。

不应长期缓存：

- 依赖实时余额、配额或撤销状态的决策；
- 来自不可信或未验证来源的属性；
- 超出 Token 剩余有效期的身份结果。

### 11.5.3 失效策略

| 事件 | 处理 |
| --- | --- |
| 用户或服务权限变化 | 主动失效相关主体 |
| 策略发布 | 清空或切换 Namespace 缓存 |
| 组关系变化 | 按组或用户失效 |
| Token 过期 | TTL 不超过 `exp` |
| 密钥轮换 | 按 `kid` 失效 JWKS 与验签缓存 |
| 风险等级跃升 | 按用户/设备主动失效 |

### 11.5.4 实现示意

```go
type DecisionKey struct {
    Subject       string
    Resource      string
    Action        string
    PolicyVersion string
}

func GetDecision(ctx context.Context, key DecisionKey) (Decision, error) {
    if d, ok := cache.Get(key); ok {
        return d, nil
    }

    d, err := pdp.Evaluate(ctx, key)
    if err != nil {
        return Decision{}, err
    }
    if d.TTL > 0 {
        cache.Set(key, d, d.TTL)
    }
    return d, nil
}
```

生产实现还需要单飞（singleflight）、容量上限、并发控制、指标和失效广播，避免缓存击穿或内存无界增长。

## 11.6 JWT 验签缓存

### 11.6.1 为什么可缓存

如果一个 Token 在短时间内被大量请求重复携带，每次执行非对称签名验证会造成浪费。可将 Token 指纹映射到已验证 Claims。

禁止直接用原始 Token 作为日志字段或无限期缓存 Key。通常使用 SHA-256 指纹，并配置容量上限。

### 11.6.2 有效期

缓存 TTL 应取以下最小值：

```text
min(配置的最大 TTL, Token exp - 当前时间, 撤销信息有效期)
```

同时检查 `nbf`、受众和 issuer。到达密钥轮换或撤销事件时，应使对应条目失效。

### 11.6.3 安全检查

- 先验签，再缓存；
- 不缓存无效 Token；
- 限制缓存条目数和大小；
- 以 `kid` 和 issuer 区分密钥来源；
- 对 `jti` 一次性语义或实时撤销要求单独处理；
- 不把缓存写入不受保护的共享存储。

```go
claims, ok := jwtCache.Get(tokenHash)
if !ok {
    claims, err = verifyJWT(token, jwks)
    if err != nil {
        return Unauthorized
    }
    ttl := min(maxTTL, time.Until(claims.ExpiresAt))
    jwtCache.Set(tokenHash, claims, ttl)
}
```

## 11.7 TLS 会话恢复

### 11.7.1 Session ID 与 Ticket

- **Session ID**：服务器保存会话状态，客户端用 ID 恢复。需要共享状态，水平扩展较复杂。
- **Session Ticket**：服务器把加密票据交给客户端，客户端下次携带票据恢复，服务器无须保存每个会话。

### 11.7.2 TLS 1.3 PSK

TLS 1.3 用 PSK 声明恢复身份：

- 1-RTT 恢复减少完整证书和密钥交换；
- 0-RTT 可在首包携带 Early Data。

0-RTT 可能被重放，且不完整提供前向保密。应只在幂等请求上使用，并配置票据密钥轮换和防重放窗口。

### 11.7.3 运维检查

- 监控新连接比例、完整握手比例和恢复成功率；
- 确认负载均衡器共享票据密钥或使用合适的会话策略；
- 证书和票据密钥轮换期间保留短暂重叠；
- 检查恢复失败是否集中在某个上游或节点。

## 11.8 连接池与多路复用

短连接会同时触发 TCP 握手、TLS 握手、慢启动和 TIME_WAIT。

```text
差：1000 请求 → 1000 TCP + 1000 TLS
好：1000 请求 → 少量 TCP/TLS → 1000 Streams
```

### 11.8.1 关键参数

Envoy 或客户端连接池常见参数：

| 参数 | 作用 |
| --- | --- |
| `max_connections` | 最大连接数 |
| `connect_timeout` | 建立连接超时 |
| `idle_timeout` | 空闲连接回收 |
| `max_requests_per_connection` | 连接最大请求数 |
| `max_concurrent_streams` | HTTP/2 并发流上限 |

### 11.8.2 HTTP/2

HTTP/2 通过二进制分帧在一个连接上并发多个 Stream，降低连接和握手数量。仍需关注：

- TCP 层队头阻塞；
- 单连接负载不均；
- 服务端 `SETTINGS_MAX_CONCURRENT_STREAMS`；
- 连接上限与重试造成的流量放大。

### 11.8.3 负载均衡

长连接可能让请求集中在少数连接上。可使用 `least_request`、主动健康检查、区域感知和合理的最大请求数轮换。轮换太频繁会重新增加握手成本，太慢则可能积累内存或尾部问题。

### 11.8.4 经验规则

- 内部微服务优先使用 HTTP/2/gRPC；
- 连接池按上游实例数而非全局总数配置；
- 用容量测试寻找连接数与并发流的最优点；
- 对 P99、重试率、连接创建速率和上游并发限制一起观察。

## 11.9 序列化优化

### 11.9.1 JSON 成本

JSON 可读性好，但常见成本包括：

- 反射字段映射；
- Unicode 扫描和转义；
- 临时对象分配和 GC；
- 在网关、代理、服务和日志链路中重复解析。

一个请求多次 Marshal/Unmarshal 后，序列化很容易成为 CPU 火焰图中的大块。

### 11.9.2 格式比较

| 格式 | 优点 | 代价 |
| --- | --- | --- |
| JSON | 通用、可读、生态广 | 反射、重复解析、体积较大 |
| Protobuf | 紧凑、强类型、生成代码快 | 需要 Schema 和代码生成 |
| FlatBuffers | 可零解析读取 | API 复杂，生态较小 |
| MessagePack | 类 JSON 的二进制编码 | 仍需解析，可读性较差 |
| Cap'n Proto | 接近零拷贝 | 工具链和生态限制 |

### 11.9.3 优化方法

1. 内部服务统一使用 Protobuf + gRPC；
2. 网关只转换一次外部 JSON；
3. 代理只按 Header、路径和 JWT 决策时，不解包 Body；
4. 大对象使用流式解析，只提取必要字段；
5. 对低频但高频重复的不变对象缓存序列化结果；
6. 为日志和审计定义独立精简字段，不复制完整业务对象。

## 11.10 异步审计

同步审计位于请求关键路径：

```text
请求 → 业务处理 → 同步写数据库/磁盘 → 响应
```

它会把网络 I/O、fsync、锁竞争和数据库连接池压力直接传递给用户。

### 11.10.1 异步架构

```mermaid
flowchart LR
    Request[请求] --> Service[业务服务]
    Service --> Queue[内存队列 / Kafka]
    Service --> Response[立即响应]
    Queue --> Consumer[审计消费者]
    Consumer --> Store[(审计存储)]
```

请求线程只负责生成事件并入队。批量写入、压缩和重试由后台完成。

### 11.10.2 可靠性

异步不能等同于“允许丢失”。需要设计：

- 生产确认和副本策略；
- 本地缓冲与断线重放；
- 死信队列；
- 基于事件 ID 的幂等写入；
- 队列水位、积压量和丢弃数告警；
- 高风险事件的更强持久化等级。

## 11.11 异步分布式追踪

### 11.11.1 请求路径

每个 Span 需要生成上下文、记录时间戳、传播 Trace Header、添加属性并导出。同步导出 Collector 会把可观测性后端纳入业务延迟。

### 11.11.2 Batch Processor

OpenTelemetry 等 SDK 通常在内存中缓冲 Span，由后台批量发送：

```text
Business thread → Span queue → background exporter → Collector
```

需要限制队列大小、批大小、超时和丢弃策略。队列满时应明确降级，而不是无限占用内存。

### 11.11.3 采样

可以组合多种采样策略：

- 概率采样；
- 自适应采样；
- 错误或高延迟请求强制采样；
- 高风险用户和关键事务提高采样率。

Trace 的目标是找到问题，而不是永久保存所有请求的完整细节。

### 11.11.4 延迟影响

异步批处理通常只让请求线程承担微秒级入队成本。真正开销位于后台序列化、网络传输和存储，必须通过 Collector 容量和采样控制。

## 11.12 日志优化

### 11.12.1 同步日志陷阱

同步日志可能包含：

- 字符串格式化；
- 分配临时对象；
- 文件锁和系统调用；
- 磁盘刷新；
- 日志代理发送拥塞。

详细请求日志开启后再叠加高 QPS，容易让 I/O 成为主要限制。

### 11.12.2 异步与结构化

```mermaid
flowchart LR
    Thread[业务线程] --> Buffer[无锁 / 有界缓冲]
    Buffer --> Writer[后台日志线程]
    Writer --> Sink[文件 / Collector]
```

结构化日志应使用固定字段和受控编码，避免在热路径拼接长字符串。敏感数据在进入日志前脱敏。

### 11.12.3 采样与级别

| 日志类型 | 建议 |
| --- | --- |
| Error | 默认全量，按错误类型限速防风暴 |
| Warn | 分类采样 |
| Info | 请求级采样或关闭 |
| Debug | 默认关闭，通过运行时开关短时开启 |

### 11.12.4 轮转与压缩

日志应批量写入、按大小或时间轮转、压缩归档，并设置保留策略。压缩在后台完成，避免阻塞业务线程。

## 11.13 NUMA、CPU 与网络亲和性

NUMA 系统中，CPU 访问本地内存比远程节点内存更快。网络代理对内存延迟、缓存命中与中断处理较敏感。

### 11.13.1 优化手段

- 使用 `cpuset` 或 `taskset` 绑定进程；
- 让线程与缓冲区处于同一 NUMA 节点；
- 对齐网卡多队列、IRQ 和工作线程；
- Kubernetes 使用 CPU Manager 与 Topology Manager；
- Envoy `concurrency` 与分配的 CPU 核数匹配；
- 监控跨 NUMA 访问、缓存未命中和重传。

### 11.13.2 注意事项

过度绑定会降低故障转移和弹性，可能把一个节点的瓶颈放大为全局问题。应先确认存在跨 NUMA 瓶颈，再做拓扑绑定。

## 11.14 最终参考架构

```mermaid
flowchart TD
    Client[客户端] -->|HTTP/2 / HTTP/3| Gateway[Gateway]
    Gateway -->|JWKS 缓存 + JWT 验签| ZT1[本节点 ztunnel]
    ZT1 -->|mTLS| ZT2[对端 ztunnel]
    ZT2 --> NeedL7{需要 L7？}
    NeedL7 -->|是| Waypoint[Waypoint + OPA 缓存]
    NeedL7 -->|否| Service[业务服务]
    Waypoint --> Service
    Service --> DB[数据库代理 / 短期凭据]
    Service -.-> Kafka[Kafka 异步审计]
    Service -.-> OTel[OTel Collector]
    Kafka --> AuditDB[(审计存储)]
    OTel --> TraceDB[(Trace / Metrics 后端)]
```

核心设计原则：

| 原则 | 具体措施 |
| --- | --- |
| 连接复用 | HTTP/2 / HTTP/3、连接池、Keep-Alive |
| 固定成本摊销 | TLS 会话恢复、连接预热 |
| 避免重复计算 | JWKS、JWT 和策略决策缓存 |
| 减少数据搬运 | 避免重复序列化，使用二进制协议 |
| 可观测性异步化 | 日志、审计、Trace 批量导出 |
| 代理共享 | Ambient ztunnel，L7 按需 Waypoint |
| 故障精确 | 缓存有过期，PDP 故障默认关闭 |
| 硬件亲和 | 仅在测量证明有效时启用 NUMA 绑定 |

## 11.15 本章总结

高性能零信任的目标不是减少安全能力，而是减少安全能力的重复成本。

推荐优化顺序：

1. 连接复用与 TLS 会话恢复；
2. JWKS 与 JWT 验签缓存；
3. OPA 输入瘦身与决策缓存；
4. Sidecar 配置精简，并评估 Ambient；
5. 审计、日志和追踪异步批量；
6. Protobuf、流式解析与零拷贝；
7. NUMA 与 CPU 亲和性；
8. 全链路性能回归与故障注入。

最终应同时满足：

> 连接尽可能复用，计算尽可能缓存，I/O 尽可能异步，代理尽可能共享，协议尽可能高效，故障时仍然默认拒绝。

性能调优不能以削弱身份、加密、授权或审计为代价。正确做法是缩短路径、减少重复、明确预算，并让所有缓存和异步机制都具备可验证的安全边界。
