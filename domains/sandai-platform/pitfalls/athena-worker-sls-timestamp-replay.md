---
name: athena-worker-sls-timestamp-replay
type: pitfall
created: 2026-12-07
updated: 2026-12-07
tags: [sandai-platform, athena, grafana, sls, observability]
links: [athena-worker-sls-waterfalls-partial-scan, inference-concurrency-dashboard-entrypoints, inference-worker-restart-alert, openapi-organization-task-volume]
---

# Worker SLS 的补传、计数和扫描完整性

**Why:** Worker 正文里的应用事件时间、SLS 的索引时间 `__time__` 与服务端接收时间 `__tag__:__receive_time__` 是三个不同时间。若旧日志以接近到达的索引时间写入，按索引分钟做的看板可以同时出现最后一桶有值、错误次数偏高以及事件实际早已发生。日志量集中在一个部署时，共享 Logstore 的 Scan 查询还可能漏掉同一窗口里其他执行组的记录。[SLS 时间戳口径](https://help.aliyun.com/zh/sls/how-to-resolve-data-caliber-differences-between-query-analysis-and-stream-processing-scenarios)

## 查证入口

- 先读线上 [Inference 日志 841](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-logs-v2-draft?viewPanel=841) 和 [分阶段排障 222](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft?viewPanel=222) 的 Query。Worker 的 `athena` 和控制面的 `inference-prod` 是两个库。分执行组的成功率、产出和失败原因用 Athena Job 终态核对。对齐逻辑执行组和部署标签，cp16 的 monolithic、coord 和 publisher 分开看。
- 在 SLS 用小时间窗同时统计接收时间减索引时间、接收时间减解析后的应用时间。报告可解析条数、延迟分位数和超过阈值条数，注明是日志条目或去重事件。没有正文时间的相同文本可能来自高频循环，同 Pod 同正文的无时间戳重复次数不能当作采集倍数。对带时间戳的相同正文按部署、Pod 和正文分组，再量化不同接收秒上的重现。
- 先跑索引计数，再在同一绝对时间窗切 Scan。直接用 SLS 响应里的 `progress`、最早及最晚时间戳核对覆盖。Grafana 转成 DataFrame 后可能只显示 HTTP 200，`allow_incomplete=false` 也不能代替回读。索引检索层先排除高量部署，重查业务关心的组；只在 SQL 里写排除条件仍可能已让高量部署进入扫描。
- 日志看板的 Worker 频次、Top、最近日志，技术看板的重启、逐 Job 日志及发布明细，与 [06 并发资源](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) 的 Worker 估算和阶段瀑布都需要观察实际的日志依赖和样本覆盖。I-8 的生产规则需直接回读排除项。06 的单独 E2E 卡和曲线吃 Zeus 日志，使用跨系统事件的分阶段图还要匹配 Athena 和 Worker。运营组织任务量按 Zeus 日志重建受理与终态，应用指标板的 Prometheus 快照是独立证据。

## 2026-12-07 验证

北京时间 10:59:08–11:01:08，上海 `athena` 同窗索引统计与 Scan 对照，带 `cp16-prod-jke` 的 Scan 返回 `InComplete` 且只覆盖前 12 秒。检索层排除 JKE 后三组范围完整，计数与索引一致。同批有应用时间的 JKE monolithic 日志接收到达 P95 约 36 小时，SC monolithic 补传波次约 67 小时。JKE 的 coord、publisher 同窗是秒级。三台 JKE 节点带正文时间的相同正文样本最多 2–3 份，未带正文时间的相同文本可重复数千次。采集器为何补传、同文多次出现各有多少来自源端与采集端，需以源文件、采集配置和采集运行记录确定。实际结果以重新查询为准。

**How to apply:** 判断交付或生产影响时用 Athena 终态和双区 Zeus 指标，把日志用来解释已发生的任务。判断是否恢复时同时验收正文事件新鲜度、同事件重复、同窗 Scan 覆盖与线上面板样本，单看最后一分钟能否出值会漏掉补传。
