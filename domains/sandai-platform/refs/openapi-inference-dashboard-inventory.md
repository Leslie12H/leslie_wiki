---
name: openapi-inference-dashboard-inventory
type: reference
created: 2026-12-01
updated: 2026-12-01
tags: [sandai-platform, inference, grafana, observability]
links: [openapi-organization-task-volume, sandai-inference-concurrency-dashboard-entrypoints]
---

# 开放平台与 Inference 看板盘点入口

**Why**　2026-12-01 梳理业务趋势和技术排障视角时发现，美西独立 Grafana 与主 Grafana 都有相同 UID 的平台业务、服务看板，版本和查询可不同。主 Grafana 内也能读取美西生产数据。盘点时要分别记录看板所在实例、数据入口地区、推理执行池，以及指标采用的时间边界。

**How to apply**

1. 在[主 Grafana](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v1) 和[美西 Grafana](https://grafana-cn-8t84id9nh01.grafana.aliyuncs.com/d/openapi-business-v1) 分别读目录、仪表盘定义与数据源清单。以实例、文件夹、UID、版本定位实体，展开 row 后核对逐面板 target 和变量。主实例从「Sand.ai 开放平台」「Inference」两文件夹进入，目录外的旧版或专项看板单列。阿里云原生 [CMS 主视图](https://cms.console.aliyun.com/hybrid-monitor/dashboard2/custom/bqr0ki00956g4iku1pfwlcu059)与[双区对照](https://cms.console.aliyun.com/hybrid-monitor/dashboard2/custom/5dt4f1qdcp013goi13jdw9t9uc)另查。
2. 检查实际查询绑定的 Prometheus、Zeus/Athena/Worker SLS、Athena PostgreSQL、云资源指标或 APM，再用同一绝对时间窗口抽查返回值。Prometheus 侧记录环境、实际标签、分母和快照新鲜度，SLS 侧额外记录扫描范围与关联覆盖。组织归属查[组织任务量](openapi-organization-task-volume.md)，跨系统阶段与共享池的口径查[并发资源](inference-concurrency-dashboard-entrypoints.md)。
3. [02 任务运行](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks?viewPanel=7)按创建时间分桶、以查询当下任务状态着色。复算完成吞吐应以成功终态和 `completed_at` 分桶，较近的创建桶要保留未决。[Magi-2 利用率专项](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/magi2-worker-utilization?viewPanel=7)的成功视频时长取有效请求时长。要考察实际成片秒数，另核产物媒体元数据。利用率和成本参考同时检查在线样本是否覆盖完整小时、执行区间配对和计价覆盖率。
4. 规划故障检测前，先检查主 Grafana 的[告警规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/list)。按文件夹和 `Inference-V2-5m` 组回读终态成功率、E2E P95、积压零完成、PE 和前处理／待推理耗时等规则，单独核对阈值、评估、静默与通知送达。回读能证明规则配置，历史触发和投递需另查记录。

2026-12-01 的主／美西实例目录和抽查回执在开放平台工作区 `.local/dashboard-review-20261201/{cn,us,probes}.json`。当日评审稿见 `docs/openapi-inference-dashboard-proposal-20261201.md`。重新盘点时用在线定义刷新数量、版本和告警状态。
