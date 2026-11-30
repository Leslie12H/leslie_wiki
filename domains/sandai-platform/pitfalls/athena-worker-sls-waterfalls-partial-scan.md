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

#### 查证扫描上限和索引可用性

2026-11-30 对固定复现窗的 Worker 搜索词做同条件计数。索引分析覆盖完整回看区间，命中 8,218,248 条，Scan 只返回最早 1,000,000 条，最大日志时间在北京时间 18:54:51。实际触发的分片或实例配额未单独确认。上海 `athena` 的 `job_id:` 字段搜索明确返回字段未配置索引，同一七分钟和同一批 24 个 Job，仅切换全文 ID 预筛后，模型执行合计有效样本从 16 个降至 0 个，验证不能用正文 ID 检索代替模型阶段关联。保留原任务队列和产物上报的执行逻辑，排查或修复对准 132-C 和 120-A 的 Worker 取数。Scan 模式下追加 `allow_incomplete=false` 的同窗结果仍有相同截断。[SQL 完全精确的适用范围](https://help.aliyun.com/zh/sls/sql-completely-accurate)。

#### 06 分开取 Worker 生命周期和模型阶段

2026-11-30 发布 v57 修复 [06](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) 的 Worker 取数。132-C 改为单独查接单、开跑和上报，避免模型日志抢占扫描上限。132-D 和 120-A 将所选结束时刻前 16 分钟划成四段，合并日志后匹配 Job 和原有同次尝试条件。模型内部取数范围写在趋势标题和阶段统计范围，覆盖表显示 Worker 上报和完整模型样本。长窗口以趋势悬浮的 Worker 有效样本核对实际覆盖，六小时窗口前部仍需另行复核。

在[原国内空白复现窗](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?from=1796038930533&to=1796042530533&var-entry_region=cn&var-org_id=all&viewPanel=117)按发布 SQL 回算同任务七段，并从阶段统计表核对 Worker 上报与完整模型样本。发布前复算 8,448 个七段齐全任务；发布后浏览器核对 117、121 已绘制，131 显示最近 500 个任务中 403 个 Worker 上报、400 个完整模型样本。模型子图按完整样本绘制；水印看独立采样覆盖。
