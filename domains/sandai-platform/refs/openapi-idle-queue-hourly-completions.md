---
name: openapi-idle-queue-hourly-completions
type: reference
created: 2026-12-06
updated: 2026-12-09
tags: [sandai-platform, openapi, athena, grafana, batch, idle]
links: [openapi-organization-task-volume, inference-concurrency-dashboard-entrypoints, offline-batch-api-test-entrypoints]
---

# 开放平台闲时队列完成量

**Why**　2026-12-06 在开放平台双区每小时完成任务图加了闲时队列。Zeus 在线交付的 Prometheus 计数器按首次公开终态计数，Batch 任务在这套在线指标之外。闲时线取 Athena Job 的完成时间，便于看到受策略窗口和空槽约束的实际产出。[Zeus Batch 发布版本](https://github.com/world-sim-dev/zeus/commit/e228020dbc8fe1162f8e5bc56f5bd73731d73048) · [Athena 闲时调度 ADR](https://github.com/world-sim-dev/athena-admin/blob/e6454730b1faec1bf642f4a4511a4ee3e3f590bf/ApiService/docs/adr/0005-idle-queue-policy-snapshots.md)

**How to apply**　打开 [国内 345](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=345) 和 [美西 346](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=346)，沿 Grafana 保存的 SQL 回读取数。按 Athena Job 的生产项目、队列和完成时间分组，统计成功、失败和取消，按小时结束时刻画在右轴。截止过期另查。固定一个窗口，在 Athena 只读连接按 project、queue、status 汇总，与两条曲线核对。检查无任务小时补零，以及数据源查询报错时的面板状态。查看空白生产时段时，先查闲时受理及在途，再查生效策略的时区、时间窗、执行组和支持闲时的 Worker 槽位。当前策略及运行量以生产回读为准。[Infer 技术视角](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft)

## 2026-12-09 受理批次、输入行和闲时 Job 对账

**Why**　开放平台 Batch 受理会先在 Zeus 账本记录一个批次及 JSONL 行总数，图片准备或行校验可发生在生成建单前。Grafana 闲时受理面板直接数 Athena idle Job。没有创建生成任务的失败行不进入该口径。标为「批次进度」的 Athena group 可为多个开放平台 Batch 共用的 default。

**How to apply**　冻结同一个北京时间窗口。固定起止时按地域回读 POST /v2/batches 的入口状态，按 Zeus batch_job.create_time 查询新批次数、total_count，再按 batch_job_item.task_id 对齐 Athena jobs.request_id。HTTP 202 按请求计数，批次去重以账本主键为准。复跑 [08 受理 · 每 5 分钟](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-batch-api?viewPanel=32)、[08 批次进度](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-batch-api?viewPanel=61) 和 [业务交付 Batch（闲时）](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=367)，核对界面行、Athena 状态和两个区域来源覆盖。向用户解释提交量时使用 Zeus 账本，分析闲时执行与交付时沿 Athena 状态。
