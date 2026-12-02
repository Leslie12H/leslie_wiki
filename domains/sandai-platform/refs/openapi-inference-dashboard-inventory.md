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

## 2026-12-02 五张独立预览看板

**Why**　同一批任务可先在 Athena 结束，稍后才由 Zeus 对客户公开终态。分别核对客户交付、推理执行和现金充值时，从对应入口开始。[开放平台业务](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-preview-v1/001bcc8) · [开放平台技术](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-preview-v1/6f7cf16) · [Inference 业务](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-business-preview-v1/53eeac2) · [Inference 技术](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-preview-v1/64c4928) · [营收](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-revenue-preview-v1/123ec49)

**How to apply**

1. 平台成功率按首次公开终态计，分母含成功、失败、取消。Inference 成功率取成功 Job ÷（成功＋失败），分母排除取消、过期和在途。按创建批次比较时对齐任务年龄。Athena 在途卡和技术板首行都只统计近 24 小时建单且仍 pending/running 的 Job，七个阶段互斥，证据不足单列。全历史非终态曾超过保护性查询上限，更早未决另查。Job 更新时间只说明记录写入。
2. 外部供应商图只覆盖留有供应商 Job ID、尝试历史或尝试计数的记录，空窗要复核识别范围。营收板按原币显示充值入账毛额，任务积分扣退另计。净收入仍待对齐现金退款与履约确认。
3. 在开放平台工作区 `.local/dashboard-split-20261202/`，按板名匹配 `receipt-*.json` 和 `checks-*.json`，核对 UID、文件夹、回读版本、固定时间窗、错误及空结果，再对照 `ui-state.json` 和截图检查页面。逐区切换时确认数据源与图例，保留没有供应商样本的窗口。

## 2026-12-01 双区 Athena 自然分钟回放

**Why**　同一分钟内新受理和完成的 Job 可以来自不同批次。即使持续有受理且成功交付量为零，能否计算成功率仍取决于该分钟有多少可确认终态。2026-12-01 北京时间 22:22 至 22:26 可用于复核这三条序列。[分钟级看板展示方案与回放图](https://j0yswlgboxz.feishu.cn/docx/QxxidkGy9oeacOxFvBrc21CqnBd)

**How to apply**

1. 在 Inference 业务板选择双区开放平台项目，以北京时间取左闭右开区间 `[22:22, 22:27)`。在 Athena PostgreSQL 的 `public.jobs` 按 Job 主键计数，项目取 `magi-prod-cn`、`magi-prod-global`，模型沿用回放中的非空、非 CI 筛选。受理按 `created_at`，成功交付按 `status=succeeded` 的 `completed_at`，各自落入五个自然分钟。国内、海外按项目拆分。逐分钟值、原查窗和筛选条件见开放平台工作区 `.local/dashboard-actionable-20261202/minute-cohort.json`。
2. 严格成功率的分子为成功数，分母为有 `completed_at` 的成功与失败数，取消和过期另计。分母为零显示「无可确认终态样本」。回放另列缺失 `completed_at` 的失败 Job，按 `updated_at` 估算归桶，建单回看上限见回执，加入这些失败后的分母须标「估算」。缺失完成时间的成功 Job 也单查，在回执中保留为独立字段。
3. 平台业务板的 `rate(counter[5m]) × 60` 表示过去五分钟平均每分钟速率。逐桶回放应使用事件时间与完整自然分钟边界。查询成功、桶已结束、源数据已覆盖该分钟时才可补零，将源数据确认完整的最后一分钟标为水位，迟到或缺采集时留空。水位展示的设计与现网可见字段在评审稿中分开核对。

## 每周线上问题与分钟级观测

**Why**　2026-11-26 至 2026-12-02 的生产复盘显示，任务最终成功时可能已重跑整段 GPU；审核系统也可能在没有给出任何内容判定时使任务失败。只看业务终态会遗漏前者，按审核阶段统一豁免会遗漏后者。

**How to apply**　按[当周复盘与观测清单](https://j0yswlgboxz.feishu.cn/docx/HXrSdNmgjobcBExy2dLceZhAnRg)回查有证据的事件窗口、原因和对应看板。需要归因发布失败时，从[主视频发布失败 Job](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-preview-v1/64c4928?viewPanel=28)到[换 Worker 后实际重跑 GPU](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-preview-v1/64c4928?viewPanel=29)，按首轮执行组查看[逐 Job 明细与原始异常](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-preview-v1/64c4928?viewPanel=31)。审核按已取得明确的策略拒绝、服务技术错误和原因未明拆分，对照 Zeus 的首次公开终态与 Athena 的供应商决策，再判断系统指标是否豁免。
