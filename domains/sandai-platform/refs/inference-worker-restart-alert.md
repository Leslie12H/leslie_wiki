---
name: sandai-inference-worker-restart-alert
type: reference
created: 2026-12-04
updated: 2026-12-04
tags: [sandai, inference, worker, grafana, alert]
links: [sandai-inference-concurrency-dashboard-entrypoints, athena-role-drain-terminal-dip]
---

# 推理 Worker 重启丢任务告警

**Why**　这条 P1 用 Worker 日志识别推理中途疑似因重启中断的 Job。查询从最近一次推理开始时间出发，寻找同一 Pod 后续启动信号，并排除已有结束或报错日志的 Job。确认客户影响时，按 Job ID 核对 Athena 终态与上层 API 返回。

**How to apply**　从 [Grafana 规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-worker-restart-lost-jobs/view) 读取当前统计窗口、阈值、等待时长和接收点。计数为整数，要求至少 N 个时，可以用严格大于 N−1 的阈值表达式，并在 Grafana 预览 N−1 与 N。保存后核对规则详情和最近评估时间。旧评估仍显示 Firing 时，等新评估完成再判断告警状态。
