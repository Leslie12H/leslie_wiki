---
name: sandai-platform-green-text-direct-review
type: reference
created: 2026-11-30
updated: 2026-11-30
tags: [sandai-platform, aliyun-green, moderation, text]
links: [sandai-platform-content-review-unavailable, sandai-inference-concurrency-dashboard-entrypoints]
---

# Green 独立文本送审与回执核对

**Why** 需要逐条检查提示词时，可以直接取得 Green 文本回执，避免为审核结果创建视频生成任务。直送结果只覆盖本次送入的文本和所选账号、地域、服务的规则。核对实际开放平台任务时，仍需确认 Athena 对应的输入审核及应用判定。

**How to apply**

1. 确认送审目的地、数据范围和费用。通过已登录的 [Green TextModeration 调试入口](https://api.aliyun.com/api/Green/2022-03-02/TextModeration) 选择对应地域和 Service。2026-11-30 验证的是上海和 `comment_multilingual_pro`。复刻指定平台口径时，重新核对应用的地域、Service 和账号配置。字段与费用以 [Green 多语言服务文档](https://help.aliyun.com/zh/document_detail/613935.html) 为准。
2. 每条文本单独作为 `ServiceParameters.content`，附唯一 `dataId`。完成收费调用确认后，等回执的 `Data.dataId` 与本条一致，再保存 `RequestId`、`Code`、`Labels` 和 `Reason` 的风险字段。连续调用时结果页可能仍显示上一条回执，用 `dataId` 验证当前回执后再继续。确认状态不明时先查调用记录。
3. `Code=200` 表示调用成功。标签为空且无风险字段时，记录为未检出风险标签。供应商错误码要单独记录。直送覆盖原文。要判断平台任务的实际输入、增强后文本、素材或成片审核，沿 [内容审核查证入口](../pitfalls/content-review-unavailable.md) 回查对应任务。
