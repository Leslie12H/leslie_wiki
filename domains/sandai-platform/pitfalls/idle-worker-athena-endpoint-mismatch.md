---
name: idle-worker-athena-endpoint-mismatch
type: pitfall
created: 2026-12-07
updated: 2026-12-07
tags: [sandai, athena, worker, batch, celery, production]
links: [offline-batch-api-test-entrypoints, inference-concurrency-dashboard-entrypoints]
---

# Idle Worker 消费后未开跑的环境核对

**Why:** 2026-12-07 上海生产 Batch 首两条 `10461496`、`10461497` 投递到北京 broker 的 `idle_priority.magi-2-idle.latest`，Celery 在北京时间 00:25:25 记录 `SUCCESS`、`result=null`。同秒 ALB 和 Dev 应用日志都记录了指向 `athena-dev.sandaii.cn` 的精确 Job 查询。两次 HTTP 200 的响应大小都是 112 字节，符合 Athena 携带 trace ID 的业务 404 `Job not found` 响应。未记录原始响应体。此后生产 Job 仍为 pending，未写启动时间或 Worker 会话。在线、就绪、开启 idle 的心跳说明池有可用注册容量，仍需用指定任务的实际消费及 GPU 开跑证据验收。 [ALB 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) · [Dev 应用日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-dev?slsRegion=cn-shanghai)

**How to apply:** 按生产 Job ID、已记录的 Celery 任务 ID 和精准时间对齐 broker 回执、ALB Host、后端环境及 Athena 状态。尤其核对 Worker 实际的 `API_SERVICE_URL`，以及状态预查的业务码。Worker 将响应体里的业务 404 视为 `not_found`，由 coordinator 正常结束 Celery 任务而跳过 GPU 派发。已写派发标记的 pending Job 可继续占用 idle 策略槽位。先比对同组正常任务的状态查询和开跑回报，确认部署地址，再对原 Job 使用受控恢复接口，复核实际开跑、终态和完整文件交付。 [Worker 状态预查](https://github.com/world-sim-dev/athena/blob/ca14550255720bb6f722579c59a7364f1e5c7e73/runtime/pipeline/serving_pipeline/admin_adapter/job_status.py#L32-L85) · [Coordinator 短路](https://github.com/world-sim-dev/athena/blob/ca14550255720bb6f722579c59a7364f1e5c7e73/athena/disagg/runner/coordinator.py#L1105-L1127) · [原 Job 恢复接口](https://github.com/world-sim-dev/athena-admin/blob/751aa771b6c375312bc575c053ad4872623c2bbb/ApiService/controllers/job.py#L395-L410)
