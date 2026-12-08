---
name: batch-create-429-active-limit-idle-window
type: pitfall
created: 2026-12-08
updated: 2026-12-08
tags: [sandai, openapi, zeus, athena, batch, 429]
links: [offline-batch-api-test-entrypoints, sandai-api-platform-development-entrypoints]
---

# Batch 创建 429 与未结束批次上限

**Why**　2026-12-08 上海生产的 `POST /v2/batches` 同一调用来源在北京时间 21:05:39–21:53:41 收到 9 次 202，随后在 22:09:41–23:17:00 收到 34 次上游 429，期间该来源没有新的创建成功。该来源也成功查询了目标组织的 9 个批次。只读回溯 `batch_job.create_time` 与 `finished_at`，确认首次和末次拒绝时该组织都已有 10 个运行批次，组织没有覆盖值，命中生产表现与代码默认上限一致。Zeus 把创建请求频控和运行批次上限映射到同一个 `429 rate_limit_exceeded`，单看响应无法区分。

**How to apply**　用已知 Task ID 在上海 Zeus 定位组织，再按同一区域查询组织 Batch 配额及历史窗口内仍运行的批次。对照 ALB 方法、路径、上游状态及同一调用来源的已知 Batch 查询，不用同站点稍后的 202 判断该组织已恢复。用 `batch_job_item.task_id` 关联 Athena `jobs.request_id`，核对实际模型、队列、开跑与结算；按事故时间读取已经发布的 `idle_queue_policy_releases`，窗口以实际模型为准。2026-12-08 该组织 43 条子任务均在 `test-magi-2-latest-prod` 的 `idle` 队列等待，当时处于该模型的放行窗口之外。完成窗口决定截止时间，批次结束后才释放活跃批次配额。

- [上海 ALB 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) · [Zeus Batch 创建和限额检查](https://github.com/world-sim-dev/zeus/blob/90ce58dd95bb4dcabec9f0909976e68474d6d35d/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java#L92-L110) · [Athena 作业看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks) · [离线 Batch API 验收入口](../refs/offline-batch-api-test-entrypoints.md)
- 本次只读取证以 API 工作区 `.local/batch-429-prod-20261208/` 的 DMS、ALB 和 Athena 匹配结果为准。事故发生时的 Redis 全局值没有独立取样。
