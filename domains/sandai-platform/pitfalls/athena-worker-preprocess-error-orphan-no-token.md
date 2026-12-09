---
name: athena-worker-preprocess-error-orphan-no-token
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai-platform, athena, zeus, worker, dns, coordinator]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# Worker 前处理失败后，协调器丢弃无法回报的错误

**Why**　2026-12-08 北京时间，国内 Zeus 任务 `879037860648005` 关联 Athena Job `11440501`。23:55:01 Athena 前处理完成并派发，S5000 Worker 随即接单。23:56:30，Worker 下载参考图片时遇到 OSS 域名解析错误，重试耗尽后向协调器发送失败消息。23:58:32，协调器收到消息并记录 `orphan result has no token, cannot report — dropping`。2026-12-09 回读时 Athena 仍显示 `pending`，无开跑或完成时间。数据库中的待推理时间涵盖该状态滞留，实际 Worker 接单可从日志获证。单笔日志没有定位 DNS 解析故障的基础设施原因。[Athena 任务详情](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?orgId=1&from=1796745240000&to=1796745620000&var-job_id=11440501&var-matched_job_id=11440501)

**How to apply**　用 Zeus `task_submitted` 关联 Athena 任务，从 Athena `_inference_queued_at` 和参考准备中的 `inference_task_id` 锁定首次派发。再查负责该任务的 Worker `RECV`、CPU 前处理原始异常以及 `sent error`，对齐协调器收到消息和回报结果。协调器重启附近的接管样本有助于核对 `orphan result`，但要逐 Job 区分接管成功与缺少回报凭据。比较相邻同模型、同队列任务的实际开跑和终态，可判断单笔待处理是否随队列整体积压。核查错误消息携带的上下文以对应部署版本为准。只记录错误类型、Job ID 与时刻，保留源日志引用。[Worker 错误回报](https://github.com/world-sim-dev/athena/blob/36406acf3d9db11fb68a7b9a5dc58611e2c6dcfa/athena/disagg/runner/worker.py#L761-L790) · [协调器接管分支](https://github.com/world-sim-dev/athena/blob/36406acf3d9db11fb68a7b9a5dc58611e2c6dcfa/athena/disagg/runner/coordinator.py#L523-L556) · [分阶段计时](../refs/inference-concurrency-dashboard-entrypoints.md)
