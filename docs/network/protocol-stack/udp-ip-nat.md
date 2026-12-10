# UDP、IP、路由与 NAT

[Network](network.md) 已有 UDP/TCP 概览，本文按 RFC 补齐 UDP 首部与校验和、IP 数据报、路由基本概念与 NAT 的工作方式。

## UDP：最小协议机制的数据报

RFC 768 将 UDP 定义为基于 IP 的数据报协议，使用 IP 协议号 **17**。它提供“最少协议机制”，不保证送达、不保证顺序、不提供重复保护；需要可靠有序数据流的应用应使用 TCP。

### 首部

UDP 首部固定 **8 字节**，包含 4 个 16 位字段：

| 字段 | 说明 |
|---|---|
| Source Port | 源端口，可选；不用时填 0，默认可作为回复端口 |
| Destination Port | 目的端口，含义依赖目的 IP 地址 |
| Length | 整个 UDP 数据报长度，含首部与数据，最小值为 8 |
| Checksum | 16 位反码和的反码 |

### 校验和

校验和覆盖三部分：

1. 来自 IP 首部的**伪首部**：源地址、目的地址、协议、UDP 长度；
2. UDP 首部；
3. UDP 数据，必要时在末尾补 0 字节凑成 2 字节倍数。

伪首部用于防止数据报被错误路由。若计算结果为 0，发送时写作全 1；传输值为全 0 表示发送方未生成校验和。

## IP：无连接的数据报服务

RFC 791 定义的 IP 是主机到主机的无连接数据报服务。它不建立连接、不维护虚电路，也不提供可靠传输：没有端到端确认、没有重传、没有流量控制，仅校验首部；错误通过 ICMP 报告。

### IP 首部关键字段

| 字段 | 作用 |
|---|---|
| Version / IHL | IPv4 版本；首部长度，最小 20 字节，最大 60 字节 |
| Total Length | 整个 IP 数据报长度，最大 65535 字节 |
| Identification / Flags / Fragment Offset | 分片标识、DF/MF 标志与分片偏移 |
| Time to Live | 每处理一次至少减 1，为 0 时销毁，防止无限循环 |
| Protocol | 上层协议号，如 TCP、UDP、ICMP |
| Header Checksum | 仅校验 IP 首部；TTL 等字段变化后需重算 |
| Source / Destination Address | 32 位源/目的地址 |

### 分片与重组

- 当数据报超过下一跳 MTU 时需要分片；数据部分按 **8 字节边界**切分，`Fragment Offset` 以 8 字节为单位。
- `DF=1` 禁止分片，必须分片且无法分片时丢弃数据报；`MF=1` 表示后面还有分片。
- 重组依据四元组：`Identification`、源地址、目的地址、协议。重组在目的主机完成。
- RFC 791 给出的重组定时器初始建议值为 15 秒。

## 路由：Name、Address、Route 的区别

RFC 791 对三个概念做了清晰区分：

- **Name**：要找什么；
- **Address**：在哪里；
- **Route**：如何到达。

IP 模块根据目的地址选择路径并交给网关转发。网关实现 IP，用于在不同网络间转发数据报。`TTL` 每跳递减，防止无法交付的数据报无限循环；`TOS` 字段可影响下一跳网络或网关的选择（这是协议字段的官方定义，不等同于现代网络中的具体 QoS 实现）。

## NAT：私网访问公网的边界转换

RFC 3022 描述的传统 NAT 部署在 stub domain 边界，私网地址可在不同域中重复使用，私网与全局地址空间不能重叠。

### Basic NAT 与 NAPT

| 类型 | 映射关系 | 说明 |
|---|---|---|
| Basic NAT | 私网 IP ↔ 全局 IP | 只转换 IP，不转换端口；并发主机数受全局地址池限制 |
| NAPT | `(私网 IP, 私网端口)` → `(公网 IP, 分配端口)` | 多个私网主机共享一个公网 IP，是最常见的家用/SOHO 形式 |

默认会话从私网主动发起、单向流出。外部主动访问私网主机需要预配置的**静态地址映射**或**静态端口映射**。同一会话的所有报文必须经过同一 NAT 路由器，否则状态不同步会导致断流。

### 转换带来的修改与限制

- 需修改 IP 地址与 IP 校验和；TCP/UDP 端口变化后还需重算传输层校验和，因为其伪首部包含 IP 地址。
- NAPT 下还需转换 ICMP Query ID；ICMP 错误报文中嵌入的 IP 头与端口也可能需要调整。
- 主要限制：
  - 破坏端到端 IP 语义；
  - 外部主动入站困难；
  - Basic NAT 地址池可能耗尽；
  - NAPT 主要支持 TCP、UDP 与 ICMP Query；
  - 出站 TCP/UDP 分片在 NAPT 下通常失败，因为只有第一个分片含端口信息；
  - ALG 无法解析或修改加密载荷；
  - NAT 隐藏内部主机地址，追踪真实来源更困难。

## 参考

- RFC 768 — *User Datagram Protocol*，1980-08：<https://www.rfc-editor.org/rfc/rfc768.txt>
- RFC 791 — *Internet Protocol*，1981-09：<https://www.rfc-editor.org/rfc/rfc791.txt>
- RFC 3022 — *Traditional IP Network Address Translator (Traditional NAT)*，2001-01：<https://www.rfc-editor.org/rfc/rfc3022.txt>
