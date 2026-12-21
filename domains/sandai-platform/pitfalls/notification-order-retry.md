---
name: sandai-notification-order-retry
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [sandai, athena, celery, callback]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# Athena 通知重试耗尽后同 ID 回调受阻

**Why:** 2026-12-21 在 Dev 独立 Redis 和自有 HTTP 接收端对照[旧版](https://github.com/world-sim-dev/athena-admin/blob/cfebdd9a39395f836e983f862d87d723b7aa30cb/ApiService/notification.py)与 [PR 937](https://github.com/world-sim-dev/athena-admin/blob/492dd315e1ba3f48b7dab9cf6c78e354aa0cab18/ApiService/notification.py#L211-L284)。连续 503，允许重试一次，两版均在第二次失败后保留顺序队首。Celery 的 retry 在传入 exc 且次数超限时可重抛原异常，单独捕获 MaxRetriesExceededError 的清理分支可能不执行。删除目标 Redis Stream 写入后仍有 broker 和顺序键。

**How to apply:** 在隔离队列用不同 task ID 发送相同 notification_id。首条连续 503，次条改用可成功的接收端。对照接收次数、Worker 的 order wait exhausted、顺序列表队首及 TTL。本地复现次条在到达 HTTP 之前耗尽等待次数。不能仅凭 broker 队列空判断送达。压测按去重成功回调数计吞吐，注明回调时延和分位数，独立 ID 的快响应结果不能推断同 ID 顺序等待或跨网 HTTPS 容量。参见[回调查证入口](../refs/inference-concurrency-dashboard-entrypoints.md)。
