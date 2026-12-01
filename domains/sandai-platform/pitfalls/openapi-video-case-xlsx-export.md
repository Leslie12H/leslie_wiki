---
name: sandai-openapi-video-case-xlsx-export
type: pitfall
created: 2026-12-01
updated: 2026-12-01
tags: [sandai, api-platform, zeus, athena, export, excel]
links: [sandai-api-platform-development-entrypoints]
---

# 批量抽样导出视频案例到 Excel

**Why:** 2026-12-01 从两个组织随机抽样时，Zeus 终态日志并非每条都带组织信息。用终态行里的组织字段直接筛选会漏掉成功案例。长提示词和前处理步骤也可能让单个输入 JSON 超过 Excel 的 32,767 字符上限，直接写入会留下截断的 JSON。任务和 Job ID 应保留为文本，避免表格按数值显示或改写。

**How to apply:** 先固定受理窗口及终态观察截止，从生产 Zeus 受理摘要取得组织及公开任务 ID，再按任务 ID 关联成功终态。双区日志字段和分片计数校验沿 [Higgsfield 历史 SLA 的复算入口](../refs/higgsfield-sla-history.md) 回查。对两个组织的合并候选池去重，固定随机种子打乱，再按随机顺序分批核对 Athena 正式 Job 和视频 OSS 产物，详情缺失时继续取后续随机候选。任务的对外模型与实际执行模型在同一行分别保留。输入输出取 Athena 落记录时，应声明它对应的链路阶段，原始 HTTP 请求及 Zeus 交付资产需要各自的事实源。

主表保留约定表头与原字段顺序。超长 JSON 写到同一工作簿的附表，按任务 ID、字段、分段序号归组，主表保留指针。回读成品核对样本行数、ID 文本类型、OSS 地址及 JSON 分段拼接完整性。知识库只记方法及入口，业务记录留在授权交付位置。
