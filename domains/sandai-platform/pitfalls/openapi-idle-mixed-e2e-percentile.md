---
name: openapi-idle-mixed-e2e-percentile
type: pitfall
created: 2026-12-07
updated: 2026-12-07
tags: [sandai-platform, openapi, athena, grafana, batch, idle]
links: [openapi-idle-queue-hourly-completions, inference-concurrency-dashboard-entrypoints, openapi-batch-dispatcher-telemetry-coverage, offline-batch-api-test-entrypoints]
---

# 闲时任务混入在线 E2E 的尾延迟

**Why:** 06 的成功任务 E2E 从 Zeus 首次成功日志和任务 ID 计算建单至公开成功。2026-12-07 回读 v60，107 的 `task_finished` 按 task ID 聚合，未约束业务交付模式。已确认的 Batch 成功任务也发出符合条件的日志。顶部 2 复用同一数据源，P95 和最大值覆盖所选区间。107 的曲线每五分钟重算此前 30 分钟，闲时长任务集中完成、在线量偏低时，小比例长任务可以主导滚动 P95，而整个区间的 P95 仍低。 [06 顶部卡](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=2) · [06 国内曲线](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=107)

2026-12-07 北京时间 09:10、09:15、09:20、09:25 的四个 30 分钟窗口，超过一小时的首次成功日志样本依次为 66/1206、66/1332、78/1443、78/1586，比例在约 5% 上下来回。同期的 Athena 闲时成功数分别为 66、66、78、78。09:20 旧混合 P95 为 30248.328 秒，Zeus 在线完成耗时直方图同窗估计 P95 为 746.66 秒，Athena 国内非闲时创建至完成 P95 为 605.47 秒。该窗闲时组开跑前等待 P95 为 31785.69 秒，实际开跑至 Athena 完成 P95 为 46.68 秒。两系统终态与分位数实现各自独立，应保留各自统计定义。 [开放平台交付趋势](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=9) · [08 闲时分段](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-batch-api?viewPanel=19)

**How to apply:** 在线交付默认看按地区独立的 Zeus 在线完成直方图和样本数。需要精确最大值、分位数或按组织过滤时，从任务类型或 Batch 行与 Job 的明确映射取交付模式，旧数据无法关联时保留未知。仅凭 90 分钟日志回看的建单命中会误排合法长尾任务。执行口径从 Athena `queue` 及状态时间戳取数，Batch API 入口和实际调度队列各自标记。回归时复放 5% 边界，核对在线分位数、闲时分段与 Redis 或数据库队列快照的覆盖。

现有 08 有待预处理、预处理中、待派发池、已派发在途及策略版本。显示有效调度窗时从历史版本求当时生效的策略。窗口外待放行、已派发待开跑和临近批次 deadline 的处理口径各异。I-4 曾排除闲时队列，需核对业务卡与诊断表是否仍使用同一判断。闲时应分别看放行机会耗尽、已派发卡住、实际执行失败与到期。 [08 生效策略](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-batch-api?viewPanel=9) · [I-4](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-stuck-jobs/view)
