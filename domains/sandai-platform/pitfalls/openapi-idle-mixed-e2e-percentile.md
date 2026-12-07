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

## 2026-12-07 看板发布

- 06 v62 的顶部 2 与趋势 107 改用按国内和美西分别选择的 Zeus 在线耗时直方图，显示成功样本，保留 P50/P75/P90/P95 与均值。趋势为每 5 分钟看此前 30 分钟，顶部随所选时段。按组织筛选仍用于分阶段日志，在线看板的全区指标无组织维度。在线在途卡明确显示 Athena 在途（已派发），08 可直接跳转。 [06 线上](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)
- 08 v4 按所选时段末读当时已发布的最新策略，处理左闭右开窗口与跨午夜。当前水位区分派发后待开跑、已开跑未终态、临近截止及超期待结算。闲时耗时保留开跑前等待与开跑到 Athena 完成。策略窗口只反映时间与启用条件，真正可派发还由合格执行组、空槽、在线队列及 Redis 探针决定。 [08 线上](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-batch-api)
- Inference 技术 v37 的 300/133/140 和两条卡住任务查询变量，以及 Inference 业务 v12 的 343，均使用与 I-4 一致的闲时排除条件，保留早期空队列标签。核验时 343、300 各阶段合计、140 返回行数与 I-4 都是 7。I-4 线上定义通过发布前后比对。 [技术视角](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft) · [业务视角](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-business-v2-draft?viewPanel=343)
- 固定回放 2026-12-07 09:20，国内 107 在线 P95 为 746.66 秒，与平台同窗的在线直方图相等，美西为 987.65 秒。08 策略回放确认 10:19 启用、10:20 关窗、11:30 新版本的窗口已开；另测了跨午夜的下一窗口计算。用查询配置版本和绝对窗口复验，数字会随区间变化。
