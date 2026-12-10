# TCP 连接状态与 TIME_WAIT

[Network](network.md) 已介绍三次握手、四次挥手、滑动窗口与拥塞控制。本文补齐 TCP 状态机中最容易被忽略的 `TIME_WAIT`。

## 四次挥手的状态迁移

RFC 9293 §3.6 Figure 12 给出的正常关闭流程如下（假设 Peer A 主动关闭）：

| 步骤 | 报文 | A 的状态 | B 的状态 |
|---|---|---|---|
| 初始 | 双方已建立连接 | `ESTABLISHED` | `ESTABLISHED` |
| 1 | A 发送 `FIN,ACK` | `ESTABLISHED` → `FIN-WAIT-1` | `ESTABLISHED` → `CLOSE-WAIT` |
| 2 | B 的 `ACK` 到达 A | `FIN-WAIT-1` → `FIN-WAIT-2` | `CLOSE-WAIT` |
| 3 | B 发送自己的 `FIN,ACK` | `FIN-WAIT-2` → `TIME-WAIT` | `CLOSE-WAIT` → `LAST-ACK` |
| 4 | A 发送最后一个 `ACK`，开始等待 | `TIME-WAIT` | `LAST-ACK` → `CLOSED` |

A 在 `TIME-WAIT` 等待结束后进入 `CLOSED`。

若双方同时调用 `CLOSE`，双方都会经历 `ESTABLISHED → FIN-WAIT-1`；若先收到对端 `FIN` 而自己的 `FIN` 尚未被确认，则进入 `CLOSING`，收到确认后再进入 `TIME-WAIT`（RFC 9293 §3.6 Figure 13）。

## TIME_WAIT 为什么必须存在

`TIME-WAIT` 不是异常状态，而是可靠关闭的组成部分。RFC 9293 §3.3.2、§3.6 给出两个理由：

1. **保证最后一个 ACK 生效**  
   主动关闭方发出的最后一个 `ACK` 可能丢失。若对端未收到，会重发 `FIN`。主动关闭方停留在 `TIME-WAIT`，才能再次发送 `ACK`，完成可靠关闭。

2. **让旧连接的残留报文消散**  
   网络中的延迟或重复报文可能属于旧连接。若同一四元组（源/目的 IP、源/目的端口）被立即复用，这些旧报文可能被新连接误收。`TIME-WAIT` 限制了连接复用速度。

## 为什么要等 2MSL

- **MSL** = Maximum Segment Lifetime，报文段在网络中的最大生存时间。
- RFC 9293 §3.6.1（MUST-13）要求主动关闭连接的一方在 `TIME-WAIT` 停留 **2 × MSL**。
- RFC 未把 MSL 固定为某个常量；§3.4.2 以 2 分钟为例，此时 2MSL 为 4 分钟，并说明这是工程选择，可按经验调整。
- 若启用 TCP Timestamp Options，规范建议采用改进算法放宽 `TIME-WAIT` 限制（§3.6.1 SHLD-4）。

## 常见误区

- `TIME-WAIT` 本身不代表连接出错，它是协议要求的状态。
- `TIME-WAIT` 出现在**主动关闭方**，不是被动关闭方。
- 看到大量 `TIME-WAIT` 时，先看连接关闭模式与四元组复用情况；具体调优参数不属于 RFC 规定，需结合操作系统实现评估。

## 参考

- RFC 9293 — *Transmission Control Protocol (TCP)*，IETF，2022-08，§3.3.2、§3.4.1、§3.4.2、§3.6、§3.6.1：<https://www.rfc-editor.org/rfc/rfc9293.txt>
