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

## 核对 Alchemy 部署与生产入口

`jd-s5000-jke-idle` 是 Athena 心跳的逻辑组，`jd-s5000-jke` 是 Alchemy 的物理资源池。使用当前有权的 Alchemy 会话，先用逻辑组、模型和运行副本定位完整部署名，再确认 coordinator 或实际消费者持有的 `API_SERVICE_URL`。只有部署属于分离式 coordinator 且运行版本支持热更新时，才使用 `ops coord set-broker --api-service-url` 按部署组更新这一个字段。配置通过该组 coordinator 的运行时状态生效。上海 ACK 的 Athena API 工作负载与 Alchemy Worker 归属不同。 [部署认证和控制命令](https://github.com/world-sim-dev/athena/blob/5c74a82157afc387fd7379a211613db5801eeb89/docs/disagg/README.md#L23-L31) · [地址更新实现](https://github.com/world-sim-dev/athena/blob/5c74a82157afc387fd7379a211613db5801eeb89/athena/disagg/devtools/coordinator_ctrl.py#L159-L172)

2026-12-07，在同一物理池选取常规生产对照 Job `10471610`、`10471614`、`10471668`。三个 Job 的状态查询和启动回报都经 `athena-staging.sandaii.cn` 实际进入 `inference-prod`。部署验收用真实 Host、后端环境和同 Job 状态回读确认归属。下一次仍需实时复核。 [上海 ALB 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) · [上海生产 Athena 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai)

## 2026-12-07 原作业恢复和成片交付

确认目标 Worker 组地址已切换后，先按原 Job 的项目、模型、队列、批次截止时间、旧 Celery ID 及空 Worker 会话核对范围。通过 Athena 的 `POST /public/api/v1/jobs/{id}/refresh-status?force_rerun=true` 恢复原两条 pending Job。该操作清除旧投递标记，原 idle Dispatcher 依照已发布策略重新领取同一 Job。应用前确认旧 Celery 已确认消费。恢复接口两次返回 HTTP 200 和业务 200。按新 Celery ID、生产 ALB 的状态查询与 PATCH，以及 Athena 的 `running` 和终态独立回读。 [恢复接口](https://github.com/world-sim-dev/athena-admin/blob/751aa771b6c375312bc575c053ad4872623c2bbb/ApiService/controllers/job.py#L395-L410) · [Idle 派发标记](https://github.com/world-sim-dev/athena-admin/blob/751aa771b6c375312bc575c053ad4872623c2bbb/ApiService/models/job.py#L655-L674)

同一原批次的 Job `10461496`、`10461497` 于北京时间 00:59:44 分别向生产 Athena 回报开跑，并在 01:00:31.052 与 01:00:31.446 完成。首个成功 Job `10461496` 对应 Zeus 任务 `878337718848965`。通过同一组织的生产开放平台读取该任务的输出地址，HTTP 200 完整下载 MP4，共 4,269,059 字节。实际长度等于 Content-Length，FFmpeg 全片解码通过，共 130 帧，1920×1080，5.20 秒。该证据覆盖首条视频文件交付。 [Athena 任务详情](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=10461496)
