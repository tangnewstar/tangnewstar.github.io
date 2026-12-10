# gRPC 与 Thrift

[Netty](netty/index.md) 与 [Dubbo](dubbo/index.md) 已有专门文档，本文补齐 gRPC 与 Apache Thrift。

## gRPC

gRPC 是跨语言 RPC 框架：用 `.proto` 定义服务、方法、参数与返回类型，服务端实现接口，客户端持有 stub，调用体验接近本地对象（gRPC 官方 *Introduction to gRPC*）。

### 核心组成

- **IDL**：`.proto` 文件定义 `service` 与 `message`；字段带编号。
- **序列化**：默认使用 Protocol Buffers，也支持 JSON；官方推荐 proto3，以获得更完整的语言支持并避免 proto2/proto3 互操作问题。
- **代码生成**：`protoc` + gRPC 插件生成客户端 stub、服务端接口与消息类型代码。
- **传输**：gRPC 通常基于 HTTP/2；HTTP/2 提供二进制帧、多路复用、头部压缩与连接级/流级流控（RFC 9113 §1、§2、§5）。

### 四种调用方式

| 方式 | 客户端 | 服务端 | 典型场景 |
|---|---|---|---|
| Unary RPC | 1 个请求 | 1 个响应 | 普通方法调用 |
| Server streaming | 1 个请求 | 响应流 | 日志、行情推送 |
| Client streaming | 请求流 | 1 个响应 | 批量上传 |
| Bidirectional streaming | 请求流 | 响应流 | 聊天、实时通信 |

### HTTP/2 带来的机制

RFC 9113 定义：

- 基本单位是 **frame**，每条请求/响应交换关联一个 **stream**；同一连接可并发存在多个 stream，帧可交错传输；
- 流控基于 `WINDOW_UPDATE` 帧，是**逐跳**、基于信用、方向性的机制，同时作用于单条 stream 与整个连接；
- 初始流控窗口为 65535 字节，只有 DATA 帧受流控，控制帧不受流控；
- 多路复用消除的是 HTTP 层的队头阻塞；HTTP/2 仍运行在 TCP 之上，TCP 层队头阻塞并未解决。

## Apache Thrift

Thrift 官方文档把网络栈自顶向下分为四层：

```text
Server
Processor
Protocol
Transport
```

### 分层职责

| 层 | 职责 |
|---|---|
| Server | 服务运行模型：创建 Transport、Protocol、Processor，等待连接并交给 Processor |
| Processor | 编译器生成，读取请求、调用用户 handler、写回响应 |
| Protocol | 内存结构与线上 wire format 的映射：binary、compact、json 等 |
| Transport | 字节如何传：TSocket、TBufferedTransport、TFramedTransport、TMemoryBuffer、TSSLSocket 等 |

Thrift Protocol 是**流式设计**，开始序列化字符串或 list 前不需要提前知道长度或元素数量。Transport 与序列化逻辑解耦，是 Thrift 的核心设计。

### 常见服务端模型

| 模型 | 特点 |
|---|---|
| `TSimpleServer` | 单线程阻塞，适合测试 |
| `TThreadedServer` | 每连接一个线程 |
| `TThreadPoolServer` | 线程池处理连接，生产常见 |
| `TNonblockingServer` | 非阻塞 IO，事件驱动 |
| `THsHaServer` | Half-Sync/Half-Async，IO 非阻塞 + 业务线程池 |

### 与 gRPC 的对比小结

> 以下为基于上述官方文档的归纳，不是官方结论。

- 两者都是 IDL 驱动、代码生成型 RPC 框架。
- gRPC 更聚焦 HTTP/2 + Protocol Buffers，天然支持流式调用与 HTTP/2 生态。
- Thrift 把 Transport 与 Protocol 显式解耦，可组合多种传输、编码与服务端模型。

## 参考

- gRPC — *Introduction to gRPC*，最后修改 2024-11-12：<https://grpc.io/docs/what-is-grpc/introduction/>
- RFC 9113 — *HTTP/2*，IETF，2022-06：<https://www.rfc-editor.org/rfc/rfc9113.txt>
- Apache Thrift — *Documentation*：<https://thrift.apache.org/docs/>
- Apache Thrift — *Concepts*：<https://thrift.apache.org/docs/concepts.html>
