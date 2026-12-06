---
name: athena-reference-lease-rollout-errors
type: pitfall
created: 2026-12-06
updated: 2026-12-06
tags: [sandai-platform, athena, preprocess, rollout, reference-media]
links: [openapi-inference-dashboard-inventory, openapi-idle-queue-hourly-completions]
---

# Athena 前处理滚动发布时的素材租约冲突

**Why**　2026-12-06 北京时间 20:29:04–20:33:35，Athena Admin 生产前处理滚动期间，两个 ReplicaSet 的日志共出现 62 条 `database transaction failed, rolling back`。结构化异常都是 `ReferenceLeaseBusy`，意思是素材准备租约仍由另一 Worker 持有。当前发布版捕获该异常并按剩余租约退避重试。该时段双区创建和共享建单 5xx 无同步上升。日志条数无法给出独立任务数。[发布回执](https://github.com/world-sim-dev/athena-admin/actions/runs/47649271965) · [生产版的重试处理](https://github.com/world-sim-dev/athena-admin/blob/e6454730b1faec1bf642f4a4511a4ee3e3f590bf/ApiService/preprocess.py#L452-L455)

**How to apply**　按告警时间在 Inference 控制面日志查看 `preprocess-worker`，以 ERROR 索引缩小范围，再用结构化 `message` 和 `exception` 分组。用 Pod 对齐滚动前后的 ReplicaSet、首末时间和恢复。需要确认客户影响时，用相同时间窗比较建单 5xx、前处理积压、公开交付及任务级证据。遇到真实数据库异常时沿异常类别和连接指标追查。[控制面日志](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-logs-v2-draft?viewPanel=808) · [推理建单](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft?viewPanel=110)
