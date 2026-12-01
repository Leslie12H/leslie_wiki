---
name: aliyun-vpc-peering-redis
type: reference
created: 2026-12-01
updated: 2026-12-01
tags: [aliyun, vpc, peering, redis, tair]
links: [ack-node-scale-down-topology-spread-cni]
---

# 阿里云跨 VPC 访问 Redis 的路由与验证

**Why:** 同一应用能访问对端 MySQL，只证明到该数据库的路径可用。Redis 域名可能解析到其他地址或交换机。TCP 建连超时发生在 Redis 账号认证之前，仅凭超时无法定位哪一侧丢包。

**How to apply:**

1. 从应用运行环境解析 Redis 私网域名，列出实际目的地址和端口。确认发起连接的源地址，包括可能的地址转换，再找到两端资源所在交换机绑定的路由表。
2. 在 VPC 控制台核对对等连接两端、状态和生效路由。去程查 Redis 目的地址，回程查实际客户端源地址。两边已有覆盖目标且下一跳正确的路由即可；需补路由时先确认共享路由表的影响范围。控制台可按协议和端口分别分析两个方向。[阿里云 VPC 对等连接](https://help.aliyun.com/zh/vpc/vpc-peer-to-peer-connection)
3. 核对客户端出站规则、沿途 ACL 和服务端访问控制。托管 Tair 的白名单应覆盖实际客户端来源。回到应用运行环境测试 TCP，再按应用原有认证和 TLS 设置发送 `PING`，最后验收依赖 Redis 的业务操作。[阿里云 Tair 连接准备](https://help.aliyun.com/zh/redis/user-guide/connection-preparation)
