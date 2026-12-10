# DNS

DNS 把域名解析为 IP 地址等资源记录。本文按 RFC 1035 梳理递归/迭代查询、缓存与 TTL、资源记录与区域传输，并补充 CDN 的典型接入方式。

## 解析模型：resolver 隐藏分布式细节

RFC 1035 的模型是：

```text
用户程序 → resolver（解析器） → 名称服务器 → 可能继续参照其他名称服务器
```

resolver 向用户隐藏分布式数据库的细节。它至少知道一个名称服务器；查询后可能得到最终答案，也可能得到一个指向其他服务器的 **referral（参照）**，再继续查询。

## 递归查询与迭代查询

| 模式 | 谁去跑完整个查询链 | 关键标志 |
|---|---|---|
| 递归 | 名称服务器代替客户端完成查询并返回最终结果 | 客户端设置 `RD=1`（Recursion Desired）；响应中 `RA` 表示服务器是否支持递归 |
| 迭代 | resolver 自己根据 referral 逐台服务器查询 | 服务器返回答案或指向其他服务器的参照 |

要点：

- RFC 1035 明确说明递归查询支持是**可选的**。
- stub resolver 可把递归查询交给已知提供递归服务的服务器，并使用中央缓存。
- 一次用户查询可能需要多次网络访问；resolver 需处理名称服务器故障，可查询保存冗余数据的其他服务器。
- 提供递归服务的名称服务器应并行处理递归请求，不能因等待 TCP 数据或子请求而阻塞 UDP 查询。

## 缓存与 TTL

名称服务器管理两类数据：

- **权威数据**：保存在 zone 中，是某个域子树的完整数据库；
- **缓存数据**：由 resolver 获取，可能不完整，用于提升重复访问性能，最终超时丢弃。

RR 中的 `TTL` 表示该记录可缓存多久（单位秒）：

- `TTL=0` 表示只能用于当前事务，不应缓存；
- SOA 中的 `MINIMUM` 是区域内 RR 的 TTL 下限：响应时取 `max(RR TTL, SOA.MINIMUM)`；
- 权威数据优先于缓存数据，即权威数据会“隐藏”缓存数据；
- resolver 用请求开始时间戳判断缓存是否可用于当前请求，因此 `TTL=0` 的记录仍可用于当前事务。

## 资源记录与区域传输

通用 RR 格式：

```text
NAME | TYPE | CLASS | TTL | RDLENGTH | RDATA
```

常见 TYPE：

| 类型 | 含义 |
|---|---|
| `A` | IPv4 主机地址 |
| `NS` | 权威名称服务器 |
| `CNAME` | 别名对应的规范名称 |
| `SOA` | 区域授权开始记录 |
| `PTR` | 域名指针，常用于反向解析 |
| `MX` | 邮件交换，数值越小优先级越高 |
| `TXT` | 文本字符串 |

区域传输：

- 每个 zone 应由多个名称服务器冗余支持；辅助服务器通过区域传输从主服务器获取 zone。
- `AXFR`（QTYPE=252）请求传输整个 zone。
- 区域刷新必须使用 **TCP**（DNS 端口 53），因为需要可靠传输；普通查询推荐 UDP 端口 53。
- TCP 上的 DNS 消息前有 2 字节长度字段。
- SOA 中的 `SERIAL`、`REFRESH`、`RETRY`、`EXPIRE`、`MINIMUM` 控制版本比较与刷新行为。

## CDN：DNS 与反向代理的结合

> 以下为厂商公开文档描述的接入方式，不是 IETF DNS 标准本身。

Cloudflare 官方文档说明，当域名使用 proxied 记录接入其反向代理时：

1. DNS 返回 Anycast IP，而不是直接暴露源站 IP；
2. 用户连接到就近的边缘节点，而不是远端源站；
3. 边缘节点缓存源站响应，后续相同内容可直接从边缘返回；
4. 无缓存或需要源站内容时，节点回源获取并缓存；
5. 同时可获得负载均衡、隐藏源站 IP、TLS 处理等能力。

这解释了为什么 DNS 结果不总是“源站 IP”：CDN 场景下解析到的是边缘接入地址。

## 参考

- RFC 1035 — *DOMAIN NAMES - IMPLEMENTATION AND SPECIFICATION*，1987-11：<https://www.rfc-editor.org/rfc/rfc1035.txt>
- Cloudflare Docs — *How Cloudflare DNS works*，页面更新 2026-04-20：<https://developers.cloudflare.com/fundamentals/concepts/how-cloudflare-works/>
