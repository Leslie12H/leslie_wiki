---
name: sisyphus-run-notification-utc
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, mysql, outbox, notification]
links: [sisyphus]
---

# 运行通知的 UTC 到期时间与独立读回

**Why**　MySQL 的 DATETIME 不带时区。普通通知入队使用会话 NOW(6)，Worker 使用 UTC 参数判断到期时，+08:00 会话刚创建的任务可能晚八小时才被领取。2026-12-15 的隔离复现测量了到期谓词，未等待八小时，也未查询生产环境。GitHub 审查通知走独立队列写入路径。

**How**　以两个独立连接操作同一临时迁移库，让生产者和消费者分别使用 +08:00 和 UTC。通过真实终态入口生成投递，首次消费后查投递表和 outbox，再消费一次核对接收器没有重复收到请求。配置本地接收替身返回可重试错误时，还要在重试到期前后分别核对状态。手动重发以旧投递 ID 贯穿入队、接收和读回，接口返回 pending 时继续查 Worker 的最终回执。

复现入口为本机 `~/Downloads/sisyphus-qa-1215/后端功能代码审查.md` 的普通通知条目，以及 `~/Downloads/sisyphus-qa-1215-v2/第二版回归报告.md` 的三个重发入口。业务代码从 Sisyphus 仓库 `backend/internal/modules/runs/queries/runs.sql` 的 EnqueueOutboxTask 和 `outbox_typed.go` 的领取逻辑查起。
