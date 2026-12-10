# TLS

[HTTP](http.md) 提到 HTTPS 是 HTTP over TLS/SSL。本文按 RFC 补齐 TLS 1.3 的握手流程、密钥协商、加密套件、证书链与 SNI。

以下以 **TLS 1.3（RFC 8446，2018-08）** 为准；TLS 1.2 的 RSA 握手描述见 [HTTP](http.md)，两者流程不同，不要混用。

## 握手流程概览

RFC 8446 §2、Figure 1 将完整握手分为三个阶段：密钥交换、服务器参数、认证。简化消息流如下：

```text
ClientHello
        -> ServerHello
        -> {EncryptedExtensions}
        -> {CertificateRequest*}
        -> {Certificate*}
        -> {CertificateVerify*}
        -> {Finished}
        <- {Certificate*}
        <- {CertificateVerify*}
        <- {Finished}
        <-> Application Data
```

- `*` 表示可选或依场景出现；`{}` 表示消息由握手流量密钥保护。
- `ServerHello` 之后的消息均加密（§4.3.1）。
- 除 0-RTT 外，应用数据不得在发送 `Finished` 前发送（§2）。
- 若服务器不支持客户端提供的 `(EC)DHE` 组，可发送 `HelloRetryRequest`，客户端用修正后的 `ClientHello` 重试（§2.1、§4.1.4）。

## 密钥协商

TLS 1.3 支持三种基本模式（RFC 8446 §2）：

1. `(EC)DHE`
2. `PSK-only`
3. `PSK + (EC)DHE`

要点：

- 客户端在 `ClientHello` 中提供 `cipher_suites`、`supported_groups`、`key_share`、`signature_algorithms` 与可选 PSK 参数（§4.1.1、§4.1.2）。
- 服务器选择协议版本、加密套件、DHE 组与 key share；若 groups 无交集，必须以 `handshake_failure` 或 `insufficient_security` 中止（§4.1.1）。
- 密钥调度使用 HKDF（§7.1），流量密钥由 traffic secrets 派生（§7.2、§7.3）。
- `PSK + (EC)DHE` 同时具备 PSK 与前向安全；`PSK-only` 不提供前向安全（§2.2）。

## 加密套件协商

TLS 1.3 删除了遗留算法，仅保留 AEAD 算法；cipher suite 现在只表示 **AEAD 算法 + HKDF hash** 的组合（§1.2）。

- 客户端按偏好降序列出加密套件；服务器从中选择一个写入 `ServerHello.cipher_suite`（§4.1.2、§4.1.3）。
- 无法协商共同参数时中止握手（§4.1.1）。
- 客户端收到自己未提供的套件必须中止（§4.1.3）。
- 使用 PSK 时，客户端应至少提供一个与 PSK 关联 hash 相符的套件（§4.1.2）。

## 证书链：从叶子证书到信任锚

RFC 5280 §6 定义 X.509 认证路径验证。典型路径为：

```text
最终实体证书 → 零个或多个中间 CA 证书 → 信任锚
```

验证时逐张检查：

1. 用父 CA 公钥验证子证书签名；
2. 检查 `issuer` / `subject` 链接及 AKI/SKI；
3. 当前时间必须落在 `notBefore` 与 `notAfter` 之间；
4. CA 证书需满足 `basicConstraints.cA=TRUE`，签发证书需 `keyUsage.keyCertSign`，并遵守 `pathLenConstraint`；
5. 未知或不可处理的**关键扩展**必须拒绝；
6. 通过 CRL 或 OCSP 等机制检查吊销状态。

信任锚来自本地可信配置，而不是因为某张证书“自己签自己”。TLS 1.3 中，`CertificateVerify` 是对整个握手 transcript 的签名，`Finished` 是对握手的 MAC，用于密钥确认与握手完整性（RFC 8446 §4.4.3、§4.4.4）。

## SNI：同一 IP 端口托管多个域名

RFC 6066 定义 `server_name(0)` 扩展，即 SNI（Server Name Indication）：

- 客户端在 `ClientHello` 中携带 `server_name`，当前定义的是 `host_name` 类型，值为完全限定 DNS 主机名，不含结尾点，不允许字面 IPv4/IPv6 地址。
- 作用：帮助服务器在同一网络地址与端口上选择正确证书、应用相应安全策略，并可参与会话恢复决策。
- 若服务器使用该信息，应在 `ServerHello` 中回一个空的 `server_name` 扩展；会话恢复时不得返回该扩展。
- 若服务器不理解名称，可发送致命 `unrecognized_name(112)` 告警并中止，或继续握手。
- 依赖应用层名称与 SNI 一致的服务端，必须检查应用协议中是否出现了不同名称。

## 0-RTT 的代价

当客户端与服务端共享 PSK 时，客户端可在第一 flight 发送 early data（RFC 8446 §2.3）。但 0-RTT 数据：

- **不具前向安全**；
- **跨连接无重放保证**。

服务端可用单用途 ticket、记录 ClientHello、新鲜度检查等方式限制重放风险（§8）。

## 参考

- RFC 8446 — *The Transport Layer Security (TLS) Protocol Version 1.3*，IETF，2018-08：<https://www.rfc-editor.org/rfc/rfc8446.txt>
- RFC 5280 — *Internet X.509 Public Key Infrastructure Certificate and CRL Profile*，IETF，2008-05：<https://www.rfc-editor.org/rfc/rfc5280.txt>
- RFC 6066 — *Transport Layer Security (TLS) Extensions: Extension Definitions*，IETF，2011-01：<https://www.rfc-editor.org/rfc/rfc6066.txt>
