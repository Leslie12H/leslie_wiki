---
name: openapi-idle-queue-hourly-completions
type: reference
created: 2026-12-06
updated: 2026-12-06
tags: [sandai-platform, openapi, athena, grafana, batch, idle]
links: [openapi-organization-task-volume, inference-concurrency-dashboard-entrypoints, offline-batch-api-test-entrypoints]
---

# 开放平台闲时队列完成量

**Why**　2026-12-06 在开放平台双区每小时完成任务图加了闲时队列。Zeus 在线交付的 Prometheus 计数器按首次公开终态计数，Batch 任务在这套在线指标之外。闲时线取 Athena Job 的完成时间，便于看到受策略窗口和空槽约束的实际产出。[Zeus Batch 发布版本](https://github.com/world-sim-dev/zeus/commit/e228020dbc8fe1162f8e5bc56f5bd73731d73048) · [Athena 闲时调度 ADR](https://github.com/world-sim-dev/athena-admin/blob/e6454730b1faec1bf642f4a4511a4ee3e3f590bf/ApiService/docs/adr/0005-idle-queue-policy-snapshots.md)

**How to apply**　打开 [国内 345](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=345) 和 [美西 346](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=346)，沿 Grafana 保存的 SQL 回读取数。按 Athena Job 的生产项目、队列和完成时间分组，统计成功、失败和取消，按小时结束时刻画在右轴。截止过期另查。固定一个窗口，在 Athena 只读连接按 project、queue、status 汇总，与两条曲线核对。检查无任务小时补零，以及数据源查询报错时的面板状态。查看空白生产时段时，先查闲时受理及在途，再查生效策略的时区、时间窗、执行组和支持闲时的 Worker 槽位。当前策略及运行量以生产回读为准。[Infer 技术视角](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft)
