# mTLS 深入解析

> 本章从 TLS 1.3 握手、证书链和密钥交换出发，解释 mTLS 如何为零信任提供双向身份认证与可信加密通道。

## 7.1 TLS 解决了什么问题

把 TLS 只理解为“加密数据”只说对了大约三分之一。TLS 同时提供：

| 安全属性 | 没有 TLS 时的风险 | TLS 提供的能力 |
| --- | --- | --- |
| 机密性 | 数据被窃听 | 对称加密保护传输内容 |
| 完整性 | 请求或响应被篡改 | AEAD/MAC 检测篡改 |
| 身份认证 | 中间人冒充服务端 | 证书链验证服务端身份 |

在零信任中，身份认证尤其关键。客户端访问 `https://bank.example.com` 时，不仅要确保通信不能被旁观，还要确认对端确实是银行服务器。如果连接对象是攻击者，通道再强也没有意义。

TLS 的基本顺序是：先验证对端身份，再协商会话密钥，最后保护应用数据。

## 7.2 没有 TLS 的风险

假设内部服务使用明文 HTTP：

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Switch as 网络节点
    participant Attacker as 攻击者
    participant Server as 服务端

    Client->>Switch: HTTP 请求
    Switch-->>Attacker: 可读取数据包
    Attacker->>Switch: 篡改请求
    Switch->>Server: 修改后的请求
```

攻击者可以窃听令牌和业务数据、修改金额或订单状态、劫持会话，也可以伪造响应中断连接。明文协议把“网络可达”错误地转化为“内容可信”。

## 7.3 TLS 在协议栈中的位置

TLS 位于可靠传输协议与应用协议之间：

```text
HTTP/2、gRPC、MySQL、Redis
              ↓
             TLS
              ↓
             TCP
              ↓
             IP
```

TLS 负责四件事：

1. 验证服务器身份；
2. 在不安全信道上协商共享密钥；
3. 使用对称密码保护应用数据；
4. 校验数据完整性。

因此 HTTPS、gRPC over TLS、MySQL TLS 和 Kafka TLS 都可以复用相同密码学基础。

## 7.4 TLS 1.3 握手生命周期

TLS 1.3 将大多数握手信息合并到一次往返中：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端

    C->>S: ClientHello<br/>supported_versions、key_share、cipher suites
    S->>C: ServerHello<br/>selected cipher、key_share
    S-->>C: Encrypted Extensions
    S-->>C: Certificate / CertificateVerify / Finished
    C->>S: Finished
    Note over C,S: 握手完成，后续使用对称密钥
    C->>S: Application Data
```

TLS 1.3 的证书和握手后半部分在 ServerHello 之后通常已受握手密钥保护。完整 1-RTT 指双方在第一次网络往返后即可开始应用数据交换。

## 7.5 ClientHello

ClientHello 通常包含：

- 支持的 TLS 版本，例如 TLS 1.3；
- 客户端随机数和会话标识；
- 支持的密码套件；
- `key_share` 中的 ECDHE 临时公钥；
- SNI（Server Name Indication）；
- ALPN 协商，例如 `h2` 或 `http/1.1`；
- 会话恢复所需的 PSK 扩展。

示例：

```text
TLS 1.3
Cipher Suite: TLS_AES_128_GCM_SHA256
Key Share: x25519
SNI: bank.example.com
ALPN: h2
```

SNI 用于告诉服务器客户端想访问哪个主机名，但它本身不等于服务器身份证明。服务器身份仍由证书验证完成。

## 7.6 ServerHello

服务器从客户端提供的能力中选择一组参数：

- TLS 版本；
- 密码套件；
- ECDHE 临时公钥；
- 是否接受 PSK 会话恢复；
- 应用协议。

ServerHello 之后，双方可以根据各自的临时私钥和对端临时公钥计算相同的共享密钥。TLS 1.3 强制使用 ECDHE 或基于 PSK/DHE 的前向安全组合。

## 7.7 证书与证书链

服务器发送证书链。终端证书通常包含：

| 字段 | 作用 |
| --- | --- |
| Subject / SAN | 域名或其他身份标识 |
| Issuer | 签发者 CA |
| Validity | 生效和过期时间 |
| Public Key | 验证签名、参与证书验证 |
| Key Usage / EKU | 限定证书用途 |
| Signature | 由签发 CA 生成的数字签名 |

客户端至少需要校验：

1. 当前时间在有效期内；
2. 访问的域名与 SAN 匹配；
3. 证书签名和密钥用途正确；
4. 证书链能到达受信任根；
5. 证书未被吊销，且信任域符合预期。

```text
Leaf Certificate
    ↓ 由 Intermediate CA 签发
Intermediate CA
    ↓ 由 Root CA 签发
Root CA（信任锚）
```

在 SPIFFE 场景中，服务身份通常写入 URI SAN，例如 `spiffe://prod.example.com/payment`。验证方不能只看 CN，应明确检查 SAN、信任域和证书扩展。

## 7.8 密钥交换与前向保密

旧式 RSA 密钥交换由客户端用服务器公钥加密预主密钥。服务器长期私钥一旦泄露，攻击者就可以解密以前录制的会话。

TLS 1.3 使用 **ECDHE（Elliptic Curve Diffie-Hellman Ephemeral）**：

1. 客户端生成临时私钥 `a` 和公钥 `A = aG`；
2. 服务器生成临时私钥 `b` 和公钥 `B = bG`；
3. 双方交换临时公钥；
4. 客户端计算 `aB`，服务器计算 `bA`，得到相同的共享秘密；
5. 双方通过 HKDF 派生握手密钥和应用数据密钥。

攻击者即使记录所有公钥，也不能在椭圆曲线离散对数难题下计算出共享秘密。

## 7.9 Forward Secrecy

每次连接使用新的 ECDHE 临时密钥，会话结束后临时私钥被销毁。服务器长期证书私钥只用于签名证明身份，不用于直接解密每次会话密钥。

因此，即使未来长期私钥泄露，攻击者也无法恢复过去记录的 TLS 会话。这种属性称为 **Forward Secrecy（前向保密）**。

金融、医疗等高监管行业通常要求前向保密。TLS 1.3 的默认设计更有利于满足该要求。

## 7.10 AES-GCM 与硬件加速

握手完成后，应用数据使用 AEAD 密码套件，例如 AES-GCM 或 ChaCha20-Poly1305。AEAD 同时提供加密和完整性校验。

现代 x86 和 ARM 处理器通常提供 AES 硬件指令或加密扩展，使吞吐量大幅提升。对称加密通常不是长连接业务的瓶颈，真正的固定开销更多来自首次握手、代理处理、序列化和可观测性。

算法性能仍受消息大小、连接复用、CPU 架构和实现质量影响。不要把“普遍很快”误解为“任何配置都没有成本”。

## 7.11 会话恢复

TLS 提供会话恢复，避免每次连接都执行完整非对称握手。

### TLS 1.2 的 Session ID 与 Session Ticket

- Session ID：服务器保存会话状态，客户端下次携带 ID 恢复；
- Session Ticket：服务器把会话状态加密成票据交给客户端，减少服务器存储压力。

### TLS 1.3 的 PSK

TLS 1.3 用 PSK 表达会话恢复：

- **1-RTT 恢复**：ClientHello 携带 PSK，服务器确认后缩短完整证书和密钥协商流程；
- **0-RTT**：客户端在第一个消息中发送 Early Data。

0-RTT 不具备完整的前向保密，且可能被重放。它只适合幂等请求，或配合一次性令牌、时间窗口和服务端去重。支付、转账、创建订单等有副作用的操作通常不应直接接受 0-RTT 数据。

## 7.12 为什么需要 mTLS

普通 TLS 只验证服务端。客户端通过后续登录证明用户身份，但服务与服务的调用关系仍需独立证明。

Payment 调用 Order 时，Order 必须确认调用者确实是 Payment，而不是被攻陷的测试 Pod 或任意进程。mTLS 要求双方都提供证书：

```mermaid
sequenceDiagram
    participant C as 调用方 Payment
    participant S as 被调用方 Order

    C->>S: ClientHello + key share
    S->>C: ServerHello + 服务端证书
    S->>C: CertificateRequest
    C->>S: 客户端证书 + CertificateVerify
    C->>S: Finished
    S->>C: Finished
    Note over C,S: 双向证书验证完成
```

双方完成证书链验证和签名证明后，才会得出经过认证的身份，例如各自的 SPIFFE ID。mTLS 的核心价值是**双向身份认证**，而不只是“加密两次”。

## 7.13 mTLS 在零信任中的位置

```mermaid
flowchart LR
    SPIRE[SPIRE] --> SVID[签发短期 SVID]
    SVID --> Identity[SPIFFE 身份]
    Identity --> TLS[mTLS 双向认证]
    TLS --> Channel[可信加密通道]
    Channel --> Policy[基于身份的授权]
    Policy --> Service[业务服务]
```

现代服务网格通常先用 SPIFFE 身份取得 SVID，通过 mTLS 建立可证明身份的通道，再执行请求级授权。授权策略经常依赖 SPIFFE ID；如果没有可靠的服务身份，访问控制只能退回到 IP 或标签。

mTLS 证明“谁在连接”，但不能替代业务授权。它也不自动证明用户身份或业务数据权限，这些仍需 Token、策略和业务校验。

## 7.14 TLS 1.2 与 TLS 1.3 的差异

| 维度 | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| 完整握手 | 通常 2-RTT | 通常 1-RTT |
| 密钥交换 | 可包含 RSA 等旧方案 | 强制前向安全方案 |
| 密码套件 | 组合多、协商复杂 | 精简，只保留 AEAD |
| 握手加密 | 部分消息明文 | ServerHello 后更多内容受保护 |
| 会话恢复 | Session ID / Ticket | PSK，支持 1-RTT / 0-RTT |
| 历史安全性 | 旧配置可能缺少 PFS | 默认设计更现代 |

TLS 1.3 通常更快，但性能比较必须固定 CPU、消息大小、连接复用和网络 RTT。跨区域公网的首要成本可能是网络往返，而不是密码学计算。

## 7.15 TLS 为什么通常不是主要瓶颈

在正确配置的生产系统中：

- HTTP/2 或 gRPC 连接池复用连接，完整握手只偶尔发生；
- 会话恢复和长连接摊薄握手成本；
- AES-NI 等硬件加速降低对称加密成本；
- 证书轮换由 SPIRE、Istiod 或平台自动完成；
- 代理、序列化、策略评估和日志常比 TLS 本身消耗更多 CPU。

这不意味着 TLS 可以随意配置。证书链验证错误、频繁握手、OCSP 阻塞、过大证书链和 0-RTT 重放仍可能造成明显问题，应通过连接指标、握手耗时和 P99 延迟持续验证。

## 7.16 用 Wireshark 分析 TLS 1.3

Wireshark 适合排查证书不匹配、协议协商失败、会话恢复和握手延迟。

1. **ClientHello**
   - 查看 supported versions、SNI、cipher suites、ALPN 和 `key_share`。
2. **ServerHello**
   - 查看服务器选择版本、套件和 `key_share`。
3. **Encrypted Extensions**
   - TLS 1.3 下后续握手语义被加密，Wireshark 可能显示为 Application Data。
4. **Certificate**
   - 需要导入 `SSLKEYLOGFILE` 或测试环境中的会话密钥才能解密。
5. **CertificateVerify**
   - 验证对端持有证书对应私钥，而不是只复制了公开证书。
6. **Finished**
   - 校验握手消息完整性，防止降级或篡改。
7. **Application Data**
   - 检查是否进入稳定的加密数据传输阶段。

排查 mTLS 时重点确认：客户端是否发送证书、服务端是否请求客户端证书、双方信任锚是否一致、客户端证书 EKU 和 URI SAN 是否匹配策略，以及证书是否已过期。

## 7.17 本章总结

mTLS 为零信任提供两个基础能力：证明通信双方身份，并保护通信内容。

1. TLS 1.3 用 ECDHE 提供前向保密，用 AEAD 保护数据。
2. 证书链验证必须同时检查信任锚、SAN、有效期、用途和吊销状态。
3. mTLS 让双方都证明身份，是从“网络可达”转向“身份可信”的关键步骤。
4. 会话恢复和连接复用把完整握手成本摊销到大量请求。
5. mTLS 证明服务身份，但授权仍需要策略引擎和请求上下文。

在 Service Mesh 中，SPIFFE 身份、自动证书轮换和 mTLS 共同构成服务通信的信任基础。

下一步请阅读[身份认证体系](AuthenticationSystem.md)，进一步区分用户、机器、服务与设备身份。
