---
name: openapi-inference-dashboard-inventory
type: reference
created: 2026-12-01
updated: 2026-12-02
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

## 2026-12-01 四视角预览入口与复核

**Why**　[开放平台与 Inference · 业务与技术总览](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-inference-four-views/6742a7b)已在主 Grafana 的「Sand.ai 开放平台」文件夹新增。按开放平台业务、平台技术、Inference 业务、Inference 技术四行查看客户使用、接入派发、推理交付、队列和算力。旧业务／服务看板与专题通过链接下钻。

**How to apply**　读取 UID `openapi-inference-four-views` 的线上定义，对照本地 `.local/dashboard-review-20261201/four-receipt.json` 的版本、UID、所在文件夹、行序和数据面板总数。固定同一绝对时间段和数据源，按面板 ID、ref 重放各查询，对照 `four-check.json` 的起止时间、有效点、空结果和错误。面板数取发布回执，查询数取该次完整回放，当前值以在线定义为准。北京时间范围选择器控制趋势窗口。标题标有「近 24 小时」的组织和资金卡读取截至观察点的滚动快照，积分扣退各取对应结算或退款时间。Inference 的成功视频请求分钟与同批成功数结合判读，GPU 采样覆盖与同点 Ready 对照。切换范围时复核完整桶和快照新鲜度。 打开线上看板滚动到各行，对照同目录的 `four-ui.json` 与 `four-render.json`，分别检查标题是否挂载和每张数据面板是否绘出曲线或数值。

## 2026-12-02 生产推理变更、告警与恢复查证

**Why**　开放平台受理、Athena 终态和客户收到的回调发生在不同阶段。生产变更评审需要分别确认发布范围、当前生效的告警和发生故障时的业务结果。2026-12-02 北京时间 11:29 回读时，主 Grafana 的 `Inference-V2-Alerts` 文件夹有 8 条规则，其中 6 条启用、2 条暂停。暂停的两条分别看整体和逐集群的连续一分钟无成功任务，后者的规则更新时间为当日 00:13。复核其他时点时重新读取线上状态。[Grafana 告警规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/list)

**How to apply**

1. 从架构页核对业务入口、系统边界和实际执行侧。从上线文档实例核对涉及系统、用户影响和回滚策略，再对照发布批次的版本、实施和验收回执。[推理平台部署架构图](https://j0yswlgboxz.feishu.cn/wiki/DYFmwpBADihVLSkb91Mcvf9Dn7b) · [上线文档实例](https://j0yswlgboxz.feishu.cn/wiki/R8JewFhHpilEtUkGxcGcKBAenzb) · [推理服务上线对齐](https://j0yswlgboxz.feishu.cn/wiki/O4K7wThWTiUwT1k1EjOcELXknId)
2. 在 `Inference-V2-1m` 核对复合成功产出规则和独立零成功规则的启停及适用范围，在 `Inference-V2-5m` 核对端到端耗时、PE、预处理与待推理阶段耗时。以各规则的表达式和评估周期为准。通知送达和恢复要查对应触发记录。本次核对位置为开放平台工作区 `.local/inference-production-plan-20261202/grafana.json`、`alert-rule-details.json`。
3. 从历史故障报告的项目范围开始，分别验证推理任务终态、人工恢复结果和上游回调。本轮运行方案保存在开放平台工作区 `docs/production-inference-change-alert-plan-20261202.md`，为待评审草案，所提流程与规则调整尚未实施。[推理中台故障报告](https://j0yswlgboxz.feishu.cn/wiki/TuOvwpAgSikPBLkWllAcAfCpnsf)
4. 跨团队评审时，用总表核对 15 个链路模块的上下游和交接点，逐项认领主备负责人，再评审相关变更步骤、告警条件与升级路径。人员与决定以评审稿的最新记录为准。[线上推理链路、变更 SOP 与告警方案｜跨团队评审稿](https://j0yswlgboxz.feishu.cn/docx/QxxidkGy9oeacOxFvBrc21CqnBd)
