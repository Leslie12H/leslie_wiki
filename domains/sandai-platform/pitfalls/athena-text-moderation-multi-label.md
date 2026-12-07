---
name: athena-text-moderation-multi-label
type: pitfall
created: 2026-12-07
updated: 2026-12-07
tags: [sandai-platform, openapi, athena, aliyun-green, moderation]
links: [sandai-platform-content-review-unavailable, sandai-inference-concurrency-dashboard-entrypoints]
---

# Athena 输入文本审核汇总原因与 Green 原始标签

**Why:** 2026-12-04 的上海生产案例中，Athena 输入文本审核终态保留一个拒绝原因，阿里云 Green 原始回执同时返回多个标签。原始回执的命中词表没有逐词到标签的映射。同一个词在审核模型中触发的风险和它在原提示词里的意思需要分别核对。

**How to apply:** 用 Zeus 任务 ID 关联 Athena `jobs.request_id`，点查 `job_moderation.input_review.items`。先确认阻断项是文本、素材或成片。文本项带偏移时，沿当次 Athena `input_targets` 实现核对切片长度和起点。用条目的 `review_id` 对应 [Green 文本审核结果](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai) 的 `DataId`，再核对送审片段 SHA-256 与条目的 `reference`。按送审时刻缩到秒级，并区分 Athena 单值原因与 Green 的 `Labels`、`riskTips`、`riskWords`。保留少量词语上下文供人工复核，并用原回执确认供应商是否提供了词与标签的对应关系。因供应商调用异常未完成审核的情况沿[内容审核不可用的查证方法](content-review-unavailable.md)回查。

现场证据见 API 工作区 `.local/task-877521965220677-20261207/` 的 `review.json`、`fragment.json` 和 `green.json`。原提示词和审核回执详情保留在原始授权入口。

## 2026-12-07 文本风险等级与阻断条件

Green 文本回执的 `riskLevel` 用于说明风险。核对平台为何拒绝时，沿当次部署的 [Green 客户端 `outcome`](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/clients/green.py) 查文本分支如何用 `labels` 匹配阻断项，再与 `job_moderation` 的实际终态对账。2026-12-07 的生产样例证实，中风险文本命中阻断标签也会被拒绝。实物回执与短句语境见 API 工作区 `.local/task-878525743234693-20261207/`。
