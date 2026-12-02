# WebSocket

WebSocket 在单个长期连接上提供双向消息通信。它适合实时通知、聊天、协同编辑和游戏，但连接生命周期、重连、鉴权和背压需要由应用自行设计。

## 工作方式

1. 客户端通过 HTTP/1.1 发起协议升级请求。
2. 服务器返回 `101 Switching Protocols`。
3. 双方在 TCP/TLS 连接上发送 WebSocket 帧。
4. 任意一方可发送 Close 帧，完成关闭握手。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: HTTP Upgrade + Sec-WebSocket-Key
    Server-->>Client: 101 Switching Protocols
    Client->>Server: Text / Binary Frame
    Server-->>Client: Text / Binary Frame
    Client->>Server: Close Frame
    Server-->>Client: Close Frame
```

## 握手请求

客户端发送一个带有特殊头部的HTTP请求来发起WebSocket连接：

```http
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

- `Upgrade` 与 `Connection` 表示协议升级。
- `Sec-WebSocket-Key` 是客户端随机值。
- `Sec-WebSocket-Version: 13` 表示当前规范版本。

服务器收到请求后，会进行验证，并返回如下响应：

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

- `101 Switching Protocols` 表示协议升级成功。
- `Sec-WebSocket-Accept` 由客户端 Key 和固定 GUID 计算得到。

## 帧结构

WebSocket通过数据帧（frames）在客户端和服务器之间传输数据。数据帧有不同类型，用于表示文本数据、二进制数据、控制信息等。每个数据帧都包含帧头和有效负载。

| 部分 | 作用 |
| --- | --- |
| FIN | 是否为消息最后一帧 |
| Opcode | 文本、二进制、Ping、Pong、Close |
| Mask | 客户端发往服务器的帧必须掩码 |
| Payload length | 有效载荷长度 |
| Payload | 实际应用数据 |

## 关闭与重连

连接关闭时，客户端或服务器发送一个关闭帧，通知对方关闭连接。对方收到关闭帧后，发送一个确认关闭帧，随后连接关闭。

## 优点与应用

WebSocket的主要优点在于它的实时性和效率：

- **低延迟**：由于无需每次都建立新连接，通信延迟大大降低。
- **减少网络开销**：长时间保持一个连接，减少了连接建立和关闭的开销。
- **双向通信**：允许服务器主动向客户端推送消息，适用于需要实时更新的应用场景。

典型应用：

- 实时聊天与客服
- 实时通知与行情推送
- 在线游戏
- 协同编辑

WebSocket 并不会自动提供消息可靠投递、权限隔离或水平扩展能力，这些仍需应用层协议、持久化、鉴权和网关配置共同保证。
