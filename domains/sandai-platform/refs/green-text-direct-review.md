---
name: sandai-platform-green-text-direct-review
type: reference
created: 2026-11-30
updated: 2026-12-11
tags: [sandai-platform, aliyun-green, moderation, text]
links: [sandai-platform-content-review-unavailable, sandai-inference-concurrency-dashboard-entrypoints]
---

# Green 独立文本送审与回执核对

**Why** 需要逐条检查提示词时，可以直接取得 Green 文本回执，避免为审核结果创建视频生成任务。直送结果只覆盖本次送入的文本和所选账号、地域、服务的规则。核对实际开放平台任务时，仍需确认 Athena 对应的输入审核及应用判定。

**How to apply**

1. 确认送审目的地、数据范围和费用。通过已登录的 [Green TextModeration 调试入口](https://api.aliyun.com/api/Green/2022-03-02/TextModeration) 选择对应地域和 Service。2026-11-30 验证的是上海和 `comment_multilingual_pro`。复刻指定平台口径时，重新核对应用的地域、Service 和账号配置。字段与费用以 [Green 多语言服务文档](https://help.aliyun.com/zh/document_detail/613935.html) 为准。
2. 每条文本单独作为 `ServiceParameters.content`，附唯一 `dataId`。完成收费调用确认后，等回执的 `Data.dataId` 与本条一致，再保存 `RequestId`、`Code`、`Labels` 和 `Reason` 的风险字段。连续调用时结果页可能仍显示上一条回执，用 `dataId` 验证当前回执后再继续。确认状态不明时先查调用记录。
3. `Code=200` 表示调用成功。标签为空且无风险字段时，记录为未检出风险标签。供应商错误码要单独记录。直送覆盖原文。要判断平台任务的实际输入、增强后文本、素材或成片审核，沿 [内容审核查证入口](../pitfalls/content-review-unavailable.md) 回查对应任务。

## 生产长提示词的分段回执

2026-11-30 验证了长提示词输入拒绝的回查路径。Zeus 的 `MODERATION_INPUT_REJECT` 只能定位到输入审核。按 Zeus 派单事件关联 Athena Job ID，再查同 Job 的 `moderation stage decided`，确认 `stage`、`item` 和 `reason`。例如 `stage=input`、`item=prompt`、`reason=regional` 标明首段提示词被拒。`regional` 的定义参见 [Green 多语言服务标签](https://help.aliyun.com/zh/document_detail/613935.html)。

用任务详情的原始提示词，按当次 Athena 实现的字符边界计算分段 SHA-256。[Athena 输入审核分段实现](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/services/moderation.py) 是回查入口。2026-11-30 的实测首段为 600 字符，偏移 0。按决策时间和标签缩小 [Green 上海文本历史回执](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai) 的查询范围，对回执的 `Content` 计算同样的哈希。内容哈希、时间和标签都吻合且候选唯一时，再关联 `RequestId`、`DataId` 和 `Reason.riskWords`。哈希缺失或候选并列时，保留关联不确定性。逐镜抽取文本的审核结论不能外推到整份任务原文的分段结果。

### 后续文本分段被拒时核对素材审核状态

**Why** 2026-12-11 国内 V2 样例已返回 `202`，随即在 Athena 输入审核阶段失败。任务含参考图，审核账本显示拒绝项为 `prompt:1800`，原因 `regional`。参考图在终态仍为 `pending`。 [Athena Job 12795838](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=12795838&from=1796986150000&to=1796986260000)

**How to apply** 用 Zeus 任务 ID 关联 `jobs.request_id`。交叉检查 `jobs.state.failed_item`、`job_moderation.input_review.items` 和各项的状态。`prompt:<offset>` 的后缀为零基字符偏移。优先读该次 `input_review` 的 `text_chunk_size` 和 `text_chunk_overlap`，缺字段时用实际分段键序列和 Athena 代码验证旧版默认值。此样例为 600 字符无重叠，`prompt:1800` 对应第 1,801–2,400 个字符。`pending` 表示该项未形成审核结论。需要具体命中词时，再按上文核对供应商回执。 [分段代码](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/services/moderation.py#L70-L99) · [Green 标签](https://help.aliyun.com/zh/document_detail/613935.html)

2026-12-11 追加回查证实，即使 Athena 审核项缺少 `receipt`，已有的 `review_id` 仍可按 Green 历史回执的 `DataId` 筛选。用同一分段的 SHA-256 与条目 `reference`、回执 `Content` 逐一核对。此样例的 `regional_Controversial` 命中出现在普通时长描述内。人工判断疑似误判时，核对 `riskWords` 所在的短语及原文位置，并保留供应商 Request ID 供复核。 [Green 文本历史回执](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai)
