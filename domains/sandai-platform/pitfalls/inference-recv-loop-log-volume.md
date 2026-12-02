---
name: inference-recv-loop-log-volume
type: pitfall
created: 2026-12-02
updated: 2026-12-02
tags: [sandai, inference, sls, grafana, error-rate]
links: [sandai-inference-concurrency-dashboard-entrypoints, athena-worker-sls-waterfalls-partial-scan]
---

# 从协调器刷屏追到任务影响

**Why**　2026-11-30 的生产 Worker 洪峰中，同一个协调器 Pod 在接收循环反复打印带有 Too many open files 的 OSError，异常编号是 24。一次底层故障可写出大量日志。仅凭日志量无法推算失败、取消或重复计算的任务数。观测到文件描述符耗尽时，引发耗尽的代码位置仍须另查。[生产日志复盘](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-production-log-levels?from=1795604400000&to=1796209200000)

**How to apply**　按级别索引核对每个时间桶，在明细中按部署、Pod、模块、归一化首行和任务标识计算重复打印。记录 SLS 索引级别与 JSON 正文级别的冲突。优先查结构化日志字段和异常栈，再用 Athena Job 终态、失败阶段和错误码验证任务影响。要认定换 Worker 重跑，核对同一 Job 的主产物发布失败栈和不同 Pod 的后续 GPU 开跑时间。[Worker 扫描限制复盘](athena-worker-sls-waterfalls-partial-scan.md) · [任务与集群查询入口](../refs/inference-concurrency-dashboard-entrypoints.md)

分钟告警观察每分钟新增 ERROR 的速率。回放时要覆盖平稳高位、突然放量、连续爬升及新的高峰，在规则详情核对线上生效的阈值和接收渠道。[控制面规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inference-log-new-error-ctrl-1m/view) · [Worker 规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inference-log-new-error-worker-1m/view)
