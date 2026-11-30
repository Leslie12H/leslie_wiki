---
name: athena-worker-sls-waterfalls-partial-scan
type: pitfall
created: 2026-11-30
updated: 2026-11-30
tags: [sandai, athena, grafana, sls, observability]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# 06 瀑布因 Worker 日志扫描不完整而空白

**Why:** 2026-11-30 的[国内入口固定时间窗](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?from=1796038930533&to=1796042530533&var-entry_region=cn&var-org_id=all&viewPanel=117)中，Zeus 成功任务和 Athena 建单能按 Job ID 对齐。Worker 的大窗口扫描只返回了回看窗口起点附近的记录，和这些成功任务的 Job ID 没有交集。明细子窗口仍有创建、派单和前处理样本，所以阶段 P95 排行可以有柱；主链路和 Worker 内部瀑布分别要求同任务主链路及模型子阶段齐全，后处理子图可保留行名。按原时段末尾的成功任务点查七分钟 Worker 日志，找回同批 Job 并复算出七段齐全的样本。

**How to apply:** 在 [06](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) 固定入口、组织和时间，分别回读 132 的 Zeus、Athena、Worker 原始数据与 120 的样本范围、各阶段 n 和 matched。查询返回 200 时仍核对各源 Job ID 交集、Worker 时间覆盖和 SLS 完整性，再用相同候选 Job 的短窗口确认接单、上报及模型细分事件。排查或调整取数时，在可用索引预滤、按 Job ID 和时间分批缩小 Worker 扫描，保留重复尝试校验并显式显示未完成的扫描，按相同公开成功窗口回测。[阿里云扫描分析限制](https://help.aliyun.com/zh/sls/scan-based-analysis-syntax)。
