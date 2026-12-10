# Jetty、Undertow 与 Nginx

[Tomcat](tomcat.md) 已有专门文档，本文补齐 Jetty、Undertow 与 Nginx 反向代理。

## Jetty 12

Jetty 官方文档将架构拆分为 Jetty Server、Connectors and Protocols、Threading Architecture 与 I/O Architecture 等主题。这里重点记录线程模型。

### 线程模型

Jetty 把处理过程抽象为“生产者 / 消费者”：线程产生任务，也由线程消费任务。任务通常是 `Runnable`，也可能实现 `Invocable` 以声明自己是否可能阻塞（Jetty 12 *Jetty Threading Architecture*）。

三种执行策略：

| 模式 | 行为 | 特点 |
|---|---|---|
| Produce-Consume | 生产者自己执行任务 | CPU 缓存友好；但阻塞任务会造成队头阻塞 |
| Produce-Execute-Consume | 生产者提交给 `Executor`，由 worker 执行 | 避免阻塞生产；缓存 locality 较差，队列可能增长 |
| Execute-Produce-Consume | 当前线程执行刚生产的任务，另找线程接管后续生产 | 兼顾缓存友好与不阻塞生产 |

默认策略是 `AdaptiveExecutionStrategy`（旧称 EatWhatYouKill），结合 `Invocable` 与 `TryExecutor` 判断：

- 非阻塞任务可用 Produce-Consume；
- 阻塞任务应使用 Produce-Execute-Consume 或 Execute-Produce-Consume；
- 若有可立即接管生产的线程，倾向 Execute-Produce-Consume；否则使用 Produce-Execute-Consume。

### QueuedThreadPool 要点

- 队列必须是**无界**的：Jetty 是异步服务器，某些内部任务必须执行，任务被拒绝可能导致服务器无法推进；限制并发应使用 QoS 等机制，而不是有界队列。
- `maxThreads` 需覆盖租赁线程：`maxThreads = L + H`，其中 `L` 是最大租赁线程数（connector 的 acceptor/selector、reservedThreads 等），`H` 是并发处理请求的线程数。
- `reservedThreads=0` 会禁用预留线程，此时不使用 Execute-Produce-Consume。
- Java 21 起支持虚拟线程，可通过 `setVirtualThreadsExecutor()` 配置；Java 19~23 中从虚拟线程调用 `Selector.select()` 会 pin carrier thread，因此 selector 数必须小于 carrier thread 数。

## Undertow 2.4

Undertow 基于 XNIO（对 Java NIO 的轻量抽象）。一个服务通常由三部分组成：XNIO worker、connector/listener、handler chain。

### IO 线程与 worker 线程

- **IO threads**：执行非阻塞任务，一个 IO thread 负责多个连接；阻塞会导致其他连接“挂住”。
- **worker task pool**：执行阻塞任务，例如 Servlet 调用、阻塞 IO。
- 非阻塞 handler 默认运行在 IO thread；需要阻塞时先 `exchange.dispatch(this)`，当前调用栈返回后再切换到 worker 线程。
- `HttpServerExchange` 不是线程安全的，但可通过 dispatch 在线程间传递（存在 happens-before 关系）。

文档给出的经验值：IO threads 通常每 CPU 核心 2 个；阻塞任务线程可更高，约每核心 10 个，需按负载调整。

### Handler 链

Undertow 没有全局容器概念，应用由嵌入程序自行组装 handler：

```java
public interface HttpHandler {
    void handleRequest(HttpServerExchange exchange) throws Exception;
}
```

handler 通过构造函数显式指定下一个 handler，没有固定 pipeline；每个 handler 可决定下一个调用谁。请求由 listener 创建 `HttpServerExchange`，root handler 执行后若未结束 exchange，Undertow 调用 `endExchange()` 收尾。

常见 listener 包括 HTTP/1.1、HTTPS、AJP 与 HTTP/2；HTTP/2 可通过 ALPN、prior knowledge 或 HTTP Upgrade 建立。从 2.4 起，Servlet 与 WebSocket 实现迁移到独立的 Undertow EE 项目，核心能力在 Undertow Core。

## Nginx 反向代理

Nginx 的 `ngx_http_proxy_module` 负责把请求转发到后端。核心流程：`location` 匹配 → `proxy_pass` 指定后端 → `proxy_set_header` 改写请求头 → 转发 → 处理响应。

```nginx
location /api/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_connect_timeout 5s;
    proxy_send_timeout    60s;
    proxy_read_timeout    60s;

    proxy_next_upstream error timeout http_502 http_503 http_504;
}
```

要点：

- `proxy_pass` 可指向 IP、域名、UNIX socket 或 upstream server group；带 URI 时会替换匹配的 `location` 部分。
- `proxy_set_header` 默认会把 `Host` 改为 `$proxy_host`、`Connection` 改为 `close`，需要显式传递客户端信息。
- `$proxy_add_x_forwarded_for` = 原始 `X-Forwarded-For` + `$remote_addr`。
- `proxy_next_upstream` 默认在 `error timeout` 时切换后端；只有尚未向客户端发送响应时才能切换，非幂等请求默认不会在已发送后重试。
- `proxy_buffering` 与 `proxy_request_buffering` 默认开启，分别控制响应缓冲与请求体缓冲。

## 参考

- Eclipse Jetty 12 — *Jetty Threading Architecture*：<https://jetty.org/docs/jetty/12/programming-guide/arch/threads.html>
- Eclipse Jetty 12 — *Operations Guide*（架构章节目录）：<https://jetty.org/docs/jetty/12/operations-guide/index.html>
- Undertow 2.4 Docs：<https://undertow.io/undertow-docs/undertow-docs-2.4/index.html>；文档索引：<https://undertow.io/documentation.html>
- NGINX — *Module ngx_http_proxy_module*：<https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
